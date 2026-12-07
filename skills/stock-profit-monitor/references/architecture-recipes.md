# 买方个股监控台 · 架构与代码配方参考（Architecture Recipes v2.6 · 反乐观穿透 & 三栖版）

本文件提供经实战真机验证的 **A 股、港股与日股（TSE）零依赖公开数据抓取**、跨币种汇率桥接、反乐观三情景估值校准、多股模块化存储、局域网只读硬拦截及核心 CSS 布局片段。

---

## 1. 国内环境最稳的零依赖公开行情与监管披露接口组合（纯标准库 `urllib.request`）

严禁直连美版 Yahoo Finance API（极易 `HTTP 429`）或在国内 TLS 握手超时的 Stooq，以及返回 `405/403` 的 Kabutan/IRBank。以下接口全部经本机实测秒级响应：

### 1.1 实时股票报价：A股 / 港股 / 美股（腾讯 `qt.gtimg.cn`）+ 日股（东财东证专线 `MktNum=176`）
- **A 股 / 港股 / 美股（`http://qt.gtimg.cn/q=sh603871,hk02498,usHSAI`）**：
  - 注意索引差异：A 股 `PB` 在 `[46]`；**港股 `[46]` 是英文名，港股 `PB` 在 `[58]`、已发行股数（不含库存股）在 `[69]`**；美股 `PB` 在 `[51]`。
- **日股批量实时报价（东方财富东京证券交易所专线 `MktNum=176`，`<0.25s`）**：
  - **URL**（务必携带请求头 `Referer: https://quote.eastmoney.com/`）：
    `https://push2.eastmoney.com/api/qt/ulist.np/get?fltt=2&secids=176.6479,176.6594,176.6981,176.6762,176.6481,176.6861,176.6723&fields=f12,f14,f2,f3,f4,f9,f15,f16,f17,f18,f20,f23`
  - **字段映射**：`f12` 四位日股代码（如 `6479`）、`f14` 中文名称（`美蓓亚三美`）、`f2` 最新日元现价（`JPY`）、`f3` 涨跌幅%、`f4` 涨跌额、`f9` 动态 PE、`f15` 最高、`f16` 最低、`f17` 今开、`f18` 昨收、`f20` 总市值（日元）、`f23` PB。
  - *注意*：单股接口 `api/qt/stock/get` 易断连，务必统一使用批量接口 `ulist.np/get`（同时拉取主股 + 6 支日股同业对标）！若极端网络波动，可用 `https://finance.yahoo.co.jp/quote/6479.T` 静态 HTML 作为备援。

### 1.2 前复权 60 日日 K 线（A/港股腾讯 `ifzq` + 日股东财 `push2his`）
- **A 股 / 港股**：`https://web.ifzq.gtimg.cn/appstock/app/fqkline/get?param=hk02498,day,,,60,qfq`（兼容读取 `qfqday` 或 `day`）。
- **日股（东证前复权日 K 线）**：
  - **URL**（带 `Referer: https://quote.eastmoney.com/`）：
    `https://push2his.eastmoney.com/api/qt/stock/kline/get?secid=176.6479&fields1=f1,f2,f3&fields2=f51,f52,f53,f54,f55,f56&klt=101&fqt=1&lmt=60&end=20500101`
  - `data['klines']` 每项为 `"YYYY-MM-DD,open,close,high,low,vol"` 字符串；同时可从近 250 日 K 线计算精确 52 周最高/最低价。

### 1.3 实时跨币种汇率桥接（港元 · 日元 · 美元 · 人民币全覆盖）
- **新浪实时外汇（带 `Referer: https://finance.sina.com.cn`）**：
  `http://hq.sinajs.cn/list=fx_shkdcny,fx_susdcny,fx_sjpycny,fx_susdjpy`
  - `fx_shkdcny`：`1 HKD -> CNY`（如 `0.8515`）；
  - `fx_sjpycny`：`1 JPY -> CNY`（如 `0.041513`，即每 `100 日元 ≈ 4.1513 人民币`）；
  - `fx_susdjpy`：`1 USD -> JPY`（如 `160.35`，用于对比日企官方下半期汇率假设 `USD/JPY 155`）。
- **免 Key JSON 汇率备援**：`https://open.er-api.com/v6/latest/JPY` 与 `https://open.er-api.com/v6/latest/HKD`。

### 1.4 三市场一手官方公告 PDF 直链
- **A 股**：东财公告中心 `np-anotice-stock.eastmoney.com/api/security/ann?...&ann_type=A&stock_list=603871`
- **港股**：港交所披露易官方直连 `www1.hkexnews.hk/search/titleSearchServlet.do?...&stockId={stock_id}&lang=zh`（拼接 `https://www1.hkexnews.hk{FILE_LINK}` 直达官方繁体中文 PDF）。
- **日股（东证 TDnet 适时开示官方 PDF 直链 + 公司官网 IR 双源）**：
  1. **东证 TDnet 实时披露与官方 PDF 直链**（Yahoo!ファイナンス适时开示页，免登录静态 HTML 直含 PDF CDN 地址）：
     `https://finance.yahoo.co.jp/quote/6479.T/disclosure`
     正则提取 `<a href="(https://finance-frontend-pc-dist\.west\.edge\.storage-yahoo\.jp/disclosure/\d+/[A-Za-z0-9]+\.pdf)"[^>]*>(.*?)</a>` 及对应披露日期，涵盖日英双语《決算短信》《自己株式の取得状況》《株式の売出し / 売出価格決定》等全部东证一手 PDF！
  2. **公司官网 IR 新闻流**：如 `https://www.minebeamitsumi.com/corp/investors/` 或英文 IR 页提取最新官方简报与演示材料 PDF。
- **中日英三语公告情绪自动打标**：
  - `减持|減持|配售|売出し|下方修正|減損|訴訟|诉讼|警告|风险|風險|贷款|貸款|終止|终止` → `risk`；
  - `分红|派息|増配|配当|回购|購回|自己株式の取得|自己株式消却|上方修正|増益|過去最高|中标|激励|決算短信|業績` → `positive`。

### 1.5 日股专属治理与季中高频筹码通道（对等港股 SDI / 港股通 / 沽空）
1. **东证周度信用取引残高（`東証信用買残 / 売残 / 信用倍率`）**：
   - **URL**：`https://finance.yahoo.co.jp/quote/6479.T/margin`（静态 `<table>` 直出最近数周数据：`[日付, 売残, 買残, 売残増減, 買残増減, 信用倍率]`）。
   - **买方信号判读**：常态下蓝筹制造业信用买残远大于卖残（信用倍率 `10x–70x`）；当公司公告「政策保有株売出し（老股配售）」定价窗口期时，套利对冲资金借券做空锁定配售价差，会导致 **`信用売残` 单周暴增、信用倍率骤降至 `1x–2x`**，而在交割日（受渡日）后迅速平仓恢复常态！
2. **JPX 法定机关投资者空売り残高（`>0.5%` 强制报告与平仓追踪）**：
   - **URL**：`https://karauri.net/6479/`（解析 JPX 每日法定空头报告汇总表：`[計算日, 空売り者(外资投行名), 残高割合%, 増減率, 残高数量(株), 増減量, 備考]`）。
   - **买方信号判读**：重点识别外资投行（如 Morgan Stanley MUFG、Barclays、Goldman Sachs）是在持续加空，还是在事件定价后大幅减空触发 **`報告義務消失`（降至 `<0.5%` 法定披露线以下，代表空头回补完毕）**！

---

## 2. 三市场交易时段判定与多股模块化守护架构

```python
def is_trading_session(now_cn, market: str = "HK") -> bool:
    """All boundaries evaluated in Beijing Time (UTC+8)."""
    if now_cn.weekday() >= 5:
        return False
    hm = now_cn.hour * 100 + now_cn.minute
    mkt = market.upper()
    if mkt == "HK":
        # 港交所：09:00-12:05（含开市前竞价）与 13:00-16:15（含收市竞价）
        return (900 <= hm <= 1205) or (1300 <= hm <= 1615)
    if mkt == "JP":
        # 东京证券交易所（JST 09:00-11:30, 12:30-15:30 延长收盘新制 = 北京时间 08:00-10:35, 11:30-14:35）
        return (800 <= hm <= 1035) or (1130 <= hm <= 1435)
    # A 股（沪深北）：09:15-11:35 与 12:55-15:05
    return (915 <= hm <= 1135) or (1255 <= hm <= 1505)
```

### 多市场统一工作台物理隔离目录结构（推荐标准）
```text
data/
  hub_auth.sqlite3               # 全局共享管理员账号、会话 Cookie、CSRF 与局域网免登录只读开关
  stocks/
    02498.HK/
      monitor.sqlite3            # 速腾聚创独立财务事实表、SOTP 参数、周录防抖与晨报
      market_cache.json          # 港股快慢双通道缓存
      market_history.jsonl       # 港股日度历史沉淀
      filings/*.pdf              # 港交所披露易官方 PDF 原件
    6479.T/
      monitor.sqlite3            # 美蓓亚三美独立财务事实表、事业部 EV/OP SOTP 参数、周录与晨报
      market_cache.json          # 日股快慢双通道缓存（东证行情+日元汇率+TDnet+信用残+JPX机构空头）
      market_history.jsonl       # 日股日度历史沉淀
      filings/*.pdf              # 东证 TDnet 決算短信/補足資料/売出し公告 PDF 原件
```

---

## 3. 严苛买方三情景 SOTP 估值校准配方（v2.6 反乐观铁律）

1. **隐含单价反推校验**：`implied_asp = segment_revenue / segment_units`，预测期 ASP 不得无故高于最近两季真实隐含均价。
2. **损益二次穿透公式**：
   - 硬科技成长股：`core_operating_profit = underlying_gross_profit - (rd_exp + sm_exp + ga_exp)`（剥离 `FVTPL` 理财/参股公允价值浮盈与政府补助）；
   - 日股/盈利复合体：`core_net_profit = parent_net_profit - non_operating_fvtpl_eval_gain * (1 - effective_tax_rate)`，同步输出 `core_pe = price / (core_net_profit / shares_excl_treasury)`。
3. **远期贴现与总部等倍扣减**：
   - 总部未分配费用倍数 `hq_mult` 对齐业务分部加权倍数 `sum(seg_ev) / sum(seg_op)`；
   - 远期公允价值贴现：`present_fair_px = forward_fair_px / ((1 + ke) ** discount_years)`；
   - 尚未自由现金流转正标的：`usable_net_cash = max(0, broad_net_cash - forward_12m_cash_burn) * haircut_ratio`（`haircut_ratio` 取 `0.50–0.70`）。
4. **三情景期望价值**：`expected_px = p_bear * bear_px + p_base * audited_base_px + p_bull * bull_px`（满足 `p_bear + p_base + p_bull == 1.0`）。

---

## 4. macOS `LaunchAgent` 部署避坑铁律（Desktop 目录 TCC 权限）
- 若工作目录位于 `~/Desktop/...`，macOS `launchd` 直接执行未 Apple 系统签名的第三方二进制（如 `~/.local/bin/python3` uv Python）会触发 TCC 静默挂起。
- **标准解法**：`LaunchAgent` 调用 `/bin/zsh run-server.zsh` 守护脚本，默认优先使用 Apple 系统签名 `/usr/bin/python3`（注意保持代码兼容 Python 3.9：`from __future__ import annotations`，避免运行期 `match/case` 或 `isinstance(x, a | b)`），并用 `/usr/bin/python3 -m unittest` 双重校验单测通过！

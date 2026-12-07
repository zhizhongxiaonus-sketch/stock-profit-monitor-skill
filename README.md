# 📈 买方个股盈利监控台（A股 · 港股 · 日股三栖版 v2.5） & 温润墨绿 UI 套件

一套经过 **A 股、港股（HKEX）与日股（东京证券交易所 TSE Prime）** 实战打磨的 AI 编程助手技能套件，兼容 **Antigravity 原生插件**，同时支持 **Claude Code / Cursor / Codex** 等支持 `SKILL.md` 标准的工具。

> 本仓库基于 [hyfg1024-dot/stock-profit-monitor-skill](https://github.com/hyfg1024-dot/stock-profit-monitor-skill)（MIT License，原 A 股 `v2.3`）深度扩展至 **A 股 + 港股 + 日股三市场全覆盖与多股统一工作台架构（`v2.5`）**。

安装后，只需对你的 AI 编程助手说一句话，就能为任意 **A 股（如 `600519`）、港股（如 `02498.HK` 速腾聚创）或日股（如 `6479.T` 美蓓亚三美）** 从零搭建或合并整合一套服务**未来 1–2 年个人买方投资决策**的本地监控驾驶舱，彻底告别“满屏 UNKNOWN、跨币种错位、行情滞后、排版杂乱”的半成品看板。

---

## ✨ 套件包含哪两个技能？

| 技能名称 | 定位 | 适用场景 |
| :--- | :--- | :--- |
| **`stock-profit-monitor`**（`v2.5`） | **A 股 · 港股 · 日股买方盈利、现金流、治理与筹码监控台规范** | 从零搭建或合并多市场个股（含硬科技、红筹开曼架构、日股跨国精密制造复合体）的个人买方盈利、治理与筹码研究台 |
| **`jiayou-ui-design`**（`v1.0`） | **温润纸感 × 深墨绿 × `1680px` 宽幅工作台 UI 设计语言** | **不限于股票！** 适用于任意 Web 看板、监控台、数据分析台或管理后台的 1:1 统一视觉与版面规范 |

---

## 🎯 v2.5 三市场（A 股 · 港股 · 日股）1:1 对等能力矩阵

| 买方研究模块 | A 股（沪深北） | 港股（HKEX / 港股通） | 日股（TSE Prime / 日经225） |
| :--- | :--- | :--- | :--- |
| **实时行情与 60 日 K 线** | 腾讯实时报价 + 前复权日线 | 腾讯港美股报价（修正 PB `[58]` 索引）+ 前复权日线 | 东财东证专线（`176.XXXX`）批量实时报价 + `250日/60日` 复权日线 |
| **跨币种汇率桥接** | 原币 `CNY` | `HKD/CNY` & `USD/CNY` 实时折算，严防港元市值直除人民币财报 | `100JPY/CNY` & `USD/JPY` 双桥接，实时对比官方下半期汇率假设 |
| **股本与会计制式** | 总股本 / 归母净利 | 扣除《月报表》**库存股份（Treasury Shares）**；Non-IFRS 经调整口径 | 日本 **`3月期`财年**与自然月同步标注；扣除《決算短信》**自己株式**；IFRS 商誉体检 |
| **官方一手 PDF 直链** | 东财公告中心 PDF | **港交所披露易（`hkexnews.hk`）**官方中文 PDF 直链 | **东京证交所 TDnet** 日英双语官方 PDF（決算短信 / 補足資料 / 売出し） |
| **`❖ 治理结构` 专版** | 实控人画像、质押、分红 vs 薪酬、T+2 董监高变动 | 创始人一致行动核查、回购 vs SBC、**14A 章关连交易与高管贷款暗哨**、SDI 权益变动 | 社长并购复利与竞购纪律、**总还原性向 vs 役员报酬**、东证 PBR 改革与**政策保有株卖出し**穿透 |
| **`◎ 筹码结构` 专版** | 股东户数 `gdrs`、两融、大宗交易、公募重仓 | 开曼家族信托 `IS_ZJ` 穿透去重、**沪深港股通南向流水**、日度沽空率、回购/配售锚、公募重仓 | 信托银行口/外资/金融安定股东/单元株四阵营、**东证周度信用買残・売残・信用倍率**、**JPX 机构空头 `>0.5%` 平仓信号** |
| **交易时段自动守护** | `09:15–11:35` / `12:55–15:05` | `09:00–12:05` / `13:00–16:15` | 北京时间 `08:00–10:35` / `11:30–14:35`（含东证延长收盘新制） |

---

## 🏗 多市场统一工作台（Multi-Stock Hub）标准架构

当在同一看板中同时研究跨市场多支个股时，本规范采用**单端口共享网关 + 分标的物理隔离仓**设计：

```text
data/
  hub_auth.sqlite3               # 全局共享管理员登录、CSRF 与局域网免登录只读安全开关
  stocks/
    02498.HK/                    # 港股独立数据仓（SQLite底稿、行情缓存、历史快照、披露易PDF）
    6479.T/                      # 日股独立数据仓（SQLite底稿、行情缓存、历史快照、TDnet PDF）
```

- **零第三方依赖**：后端纯 Python 标准库（`http.server` / `sqlite3` / `urllib.request` / `Decimal`，兼容 macOS 系统签名 `/usr/bin/python3` Python 3.9+），前端纯原生 HTML/CSS/JS + 深色原生 SVG 作战沙盘。
- **局域网免登录只读硬隔离**：支持 `--host 0.0.0.0` 同局域网手机/平板免密只读看盘，后端对一切未登录 `POST` 写接口硬拦截返回 `401`。

---

## 🚀 一键安装

```bash
git clone https://github.com/zhizhongxiaonus-sketch/stock-profit-monitor-skill.git
cd stock-profit-monitor-skill

# 1. 安装为 Antigravity 全局原生插件（默认，推荐）
./install.sh

# 2. 或安装到指定项目工作区的 .agents/skills/
./install.sh --target workspace /path/to/your-project

# 3. 也支持安装到 Claude Code / Codex / Antigravity 独立技能目录
./install.sh --target claude
./install.sh --target codex
./install.sh --target antigravity-skills
```

---

## 💬 激活示例提示词

- 「用 `stock-profit-monitor` 为 `6479.T`（美蓓亚三美）搭建日股买方盈利、现金流、治理与筹码监控台，并整合进现有多市场工作台」
- 「用 `stock-profit-monitor` 为 `02498.HK`（速腾聚创）搭建一套港股买方盈利与筹码监控台」
- 「用 `stock-profit-monitor` 为 `600519`（贵州茅台）搭建一套个人买方个股盈利监控台」
- 「用 `jiayou-ui-design` 统一我这个 Web 看板的温润纸感深墨绿宽幅版面风格」

---

## 🙏 致谢与开源协议

- 上游原项目：[hyfg1024-dot/stock-profit-monitor-skill](https://github.com/hyfg1024-dot/stock-profit-monitor-skill)
- 开源协议：[MIT License](./LICENSE)

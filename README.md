# 📈 买方个股盈利监控台（A股 · 港股 · 日股三栖物理深度与实战闭环版 v2.7） & 温润墨绿 UI 套件

一套经过 **A 股、港股（HKEX）与日股（东京证券交易所 TSE Prime）** 实战打磨的 AI 编程助手技能套件，兼容 **Antigravity 原生插件**，同时支持 **Claude Code / Cursor / Codex** 等支持 `SKILL.md` 标准的工具。

> 本仓库基于 [hyfg1024-dot/stock-profit-monitor-skill](https://github.com/hyfg1024-dot/stock-profit-monitor-skill)（MIT License，原 A 股 `v2.3`）深度扩展至 **A 股 + 港股 + 日股三市场全覆盖、多股统一工作台、反乐观三情景穿透审计与产业物理深度实战闭环体系（`v2.7`）**。

安装后，只需对你的 AI 编程助手说一句话，就能为任意 **A 股（如 `603871.SH` 嘉友国际）、港股（如 `02498.HK` 速腾聚创）或日股（如 `6479.T` 美蓓亚三美）** 从零搭建或合并整合一套服务**未来 1–2 年个人买方投资决策**的本地监控驾驶舱，彻底告别“满屏 UNKNOWN、跨币种错位、行情滞后、排版杂乱”的半成品看板。

---

## ✨ 套件包含哪两个技能？

| 技能名称 | 定位 | 适用场景 |
| :--- | :--- | :--- |
| **`stock-profit-monitor`**（`v2.7`） | **A 股 · 港股 · 日股买方盈利、物理深度、反乐观审计与复盘闭环规范** | 从零搭建、审计或合并多市场个股（内置隐含ASP与二级物理转换、倒推隐含成长PE+5年分位、贴现SOTP+5×5/黑天鹅矩阵、冻结预测零残差复盘与宿敌对决） |
| **`jiayou-ui-design`**（`v1.1`） | **温润纸感 × 深墨绿 × `1680px` 宽幅工作台 UI 设计语言** | **不限于股票！** 适用于任意 Web 看板、监控台、数据分析台或管理后台的 1:1 统一视觉、防撞侧栏切换舱与深色 SVG 沙盘规范 |

---

## 🎯 v2.7 三市场（A 股 · 港股 · 日股）1:1 对等与反乐观物理穿透矩阵

- **v2.7 买方穿透七大铁律**：① 季报反推真实隐含 ASP + 一线二级物理吨位/单车周转弹性；② 损益表二次剥离 FVTPL 浮盈/汇兑 + 附注级超期预付款、明股实债与 OCI 排雷；③ 远期 SOTP 贴现 + 总部等倍扣减 + 动态净现金双扣减 + **倒推隐含成长倍数与 5 年 PE/股息分位**；④ `Bear / Audited Base / Bull` 三情景概率加权 + **`5×5` 敏感性与黑天鹅压力测试**；⑤「合理折价 vs 真实错杀」定量归因 + 头号宿敌对决 + 可证伪逻辑验真卡；⑥ **不可变盈利预测冻结快照 & 季报零残差复盘闭环**；⑦ 组合角色定性、仅管理员可见的实盘分批止盈止损双轨账本与 3 条一票否决清仓红线。

| 买方研究模块 | A 股（沪深北） | 港股（HKEX / 港股通） | 日股（TSE Prime / 日经225） |
| :--- | :--- | :--- | :--- |
| **实时行情与 60 日 K 线** | 腾讯实时报价（精确 `[46]` PB / `[67][68]` 52W / `[72]` 股本）+ 大宗期货（如焦煤 `JM0`）+ 前复权日线 | 腾讯港美股报价（修正 PB `[58]` 索引）+ 前复权日线 | 东财东证专线（`176.XXXX`）批量实时报价 + `250日/60日` 复权日线 |
| **跨币种汇率桥接** | 原币 `CNY` + 境外高占比标的接入 `USD/CNY` 与 OCI 折算差额 | `HKD/CNY` & `USD/CNY` 实时折算，严防港元市值直除人民币财报 | `100JPY/CNY` & `USD/JPY` 双桥接，实时对比官方下半期汇率假设 |
| **股本与会计制式** | 总股本 & 扣除回购库存股后的差异化分红基数；附注暗哨穿透 | 扣除《月报表》**库存股份（Treasury Shares）**；Non-IFRS 经调整口径 | 日本 **`3月期`财年**与自然月同步标注；扣除《決算短信》**自己株式**；IFRS 商誉体检 |
| **官方一手 PDF 直链** | 东财公告中心 PDF（`pdf.dfcfw.com` 直链 + `SHA-256` 锁库） | **港交所披露易（`hkexnews.hk`）**官方中文 PDF 直链 | **东京证交所 TDnet** 日英双语官方 PDF（決算短信 / 補足資料 / 売出し） |
| **`❖ 治理结构` 专版** | 实控人减持锚、回购注销 vs 非注销、超期预付/明股实债暗哨、T+2 董监高变动 | 创始人一致行动核查、回购 vs SBC、**14A 章关连交易与高管贷款暗哨**、SDI 权益变动 | 社长并购复利与竞购纪律、**总还原性向 vs 役员报酬**、东证 PBR 改革与**政策保有株卖出し**穿透 |
| **`◎ 筹码结构` 专版** | 股东户数 `gdrs`、日度两融（`RPTA_WEB_RZRQ_GGMX`）、大宗交易、北向与公募同配 | 开曼家族信托 `IS_ZJ` 穿透去重、**沪深港股通南向流水**、日度沽空率、回购/配售锚、公募重仓 | 信托银行口/外资/金融安定股东/单元株四阵营、**东证周度信用買残・売残・信用倍率**、**JPX 机构空头 `>0.5%` 平仓信号** |
| **交易时段自动守护** | `09:15–11:35` / `12:55–15:05` | `09:00–12:05` / `13:00–16:15` | 北京时间 `08:00–10:35` / `11:30–14:35`（含东证延长收盘新制） |

---

## 🏗 多市场统一工作台（Multi-Stock Hub）标准架构

当在同一看板中同时研究跨市场多支个股时，本规范采用**单端口原生 SPA 共享网关 + 同市场 `<slug>` 防碰撞模块 + 分标的物理隔离仓**设计（严禁 `<iframe>` 拼装导致内外排雷割裂）：

```text
data/
  hub_auth.sqlite3               # 全局共享管理员登录、CSRF 与局域网免登录只读安全开关
  stocks/
    02498.HK/                    # 港股独立数据仓（SQLite底稿、行情缓存、历史快照、披露易PDF）
    6479.T/                      # 日股独立数据仓（SQLite底稿、行情缓存、历史快照、TDnet PDF）
    603871.SH/                   # A股独立数据仓（SQLite底稿、冻结预测复盘、行情缓存、上交所PDF）
```

- **零第三方依赖**：后端纯 Python 标准库（`http.server` / `sqlite3` / `urllib.request` / `Decimal`，兼容 macOS 系统签名 `/usr/bin/python3` Python 3.9+），前端纯原生 HTML/CSS/JS + 深色原生 SVG 作战沙盘（支持地理走廊与 `5×` 战术放大镜）。
- **局域网免登录只读与隐私硬隔离**：支持 `--host 0.0.0.0` 同局域网手机/平板免密只读看盘，后端对一切未登录 `POST` 写接口硬拦截返回 `401`，并自动隐藏个人实盘持仓账本与敏感审计日志。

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

- 「用 `stock-profit-monitor` 为 `603871.SH`（嘉友国际）搭建 A 股买方盈利、物理运量、倒推隐含 PE 与冻结预测复盘监控台，并整合进现有多市场工作台」
- 「用 `stock-profit-monitor` 为 `6479.T`（美蓓亚三美）搭建日股买方盈利、现金流、治理与筹码监控台，并整合进现有多市场工作台」
- 「用 `stock-profit-monitor` 为 `02498.HK`（速腾聚创）搭建一套港股买方盈利与筹码监控台」
- 「用 `jiayou-ui-design` 统一我这个 Web 看板的温润纸感深墨绿宽幅版面风格」

---

## 📜 永久升级日志（Append-Only）

每次迭代的触发背景、新增铁律、标杆校准对照与工程避坑均永久追加保存，绝不覆盖历史版本：
- 完整演进档案：[CHANGELOG.md](./CHANGELOG.md)（同时镜像同步至 [skills/stock-profit-monitor/references/CHANGELOG.md](./skills/stock-profit-monitor/references/CHANGELOG.md)）

---

## 🙏 致谢与开源协议

- 上游原项目：[hyfg1024-dot/stock-profit-monitor-skill](https://github.com/hyfg1024-dot/stock-profit-monitor-skill)
- 开源协议：[MIT License](./LICENSE)

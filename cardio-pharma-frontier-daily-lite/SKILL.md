---
name: cardio-pharma-frontier-daily-lite
display_name: 心血管相关医药前沿日报（Integrated Lite）
display_name_en: Cardiovascular Pharma Frontier Daily (Integrated Lite)
description: 生成一份「X 每日简报」形态的晨间日报：热点汇总（政治、社会新闻、AI 圈、股票投资、医学、有趣的技术）、内容审核、节日与节气；医学栏仅收录海外监测名单内、心血管相关、且符合一手信源门槛的条目，无合格内容时整节不出现。吸收 WorkBuddy 0.9.2 信源纪律与永久屏蔽清单，格式与内容口径以既有 X 简报标准为主。触发词：X 每日简报、晨间日报、心血管医药日报、医药前沿日报。
description_zh: 0.9.3 integrated lite：以 WorkBuddy 0.9.2 信源纪律为底，整合既有「X 每日简报」输出形态；医药三类信息（新开临床、适应症/申报、商业交易）融入医学栏，剔除国内药企与非心血管条目，空栏不写「无」。
description_en: Version 0.9.3, integrated lite. One X-style daily briefing with medicine folded into the 医学 section; overseas cardiovascular-only watchlist; primary-source discipline from WorkBuddy 0.9.2; no empty “无” placeholders.
examples_zh:
- "生成今日晨间日报 / X 每日简报"
- "按本技能规则写今天的 X 每日简报样稿"
- "检索窗口内海外药企心血管相关临床、适应症与交易，并入今日简报医学栏"
examples_en:
- "Generate today's X-style morning briefing per this skill"
- "Fold qualifying overseas cardiovascular pharma items into today's 医学 section"
version: 0.9.3
version_name: integrated lite
---

# 心血管相关医药前沿日报（Integrated Lite）

版本：**0.9.3 integrated lite**（在 WorkBuddy 0.9.2 信源纪律之上，整合既有「X 每日简报」形态与筛选规则）。

## 零、绝对红线：永久屏蔽信源（最高优先级，无任何例外）

1. **同花顺、东方财富永久屏蔽**：生成日报任一栏目时，一律不得打开、检索、引用、转述其内容，也不得作为检索起点、交叉核对、数据核对、热度或行情参考。
2. **域名与别名清单**（命中即放弃）：`10jqka.com.cn`、`m.10jqka.com.cn`、`news.10jqka.com.cn`、同花顺财经、同花顺 iFinD、同花顺问财；`eastmoney.com`、`forex.eastmoney.com`、`finance.eastmoney.com`、东方财富网、东方财富 Choice、天天基金、股吧。
3. **同类财经门户等同处理**：雪球、证券之星、和讯、财联社、第一财经、每日经济新闻、界面新闻、财新等以行情、个股快讯、财报摘要、公告搬运、榜单盘点为主业的财经门户与资讯聚合站，及其频道页、快讯页、转载页，一律不作信源。
4. **"永不"的含义**：不受时间、栏目、用途、事件重要性、来源唯一性影响。某事件只在此类来源出现时，回到一手来源核实；一手确无披露则整条不写，不以屏蔽来源补位。
5. **成稿自查（必做）**：保存或交付前逐字检索成稿，确认不含 `同花顺`、`东方财富`、`10jqka`、`eastmoney` 字样及其链接；命中则替换为一手来源或删除该条。

## 一、用途与触发

本技能输出**一份**结构化 Markdown 日报，形态固定为「**X 每日简报**」，**不再**另附独立的医药 MNC 三段报，也**不**扩写「今日重点提醒」「权威期刊专栏」「AI 热门博主」等独立章节（AI 圈、有趣的技术仍按既有 X 热点规则收录）。

固定三大块：

1. **热点汇总**：政治、社会新闻、AI 圈、股票投资、**医学**（仅当日有合格条目时出现）、有趣的技术。
2. **内容审核**：监测账号取自配置项（见 @references/config-template.md），勿把个人姓名、邮箱、本机路径写死在技能包内。
3. **节日与节气**：今天及未来两天；**只写有节日/节气的日期**，没有则不写该日，也不写「窗口内无…」。

医药侧（新开临床、新增适应症/申报、商业交易）的合格条目**融入**热点汇总的「医学」小栏，规则见第四节与 @references/focus-and-rules.md。

触发示例：「生成今日晨间日报」「写今天的 X 每日简报」「按技能出今日样稿」。

## 二、首次使用配置（必需）

1. 首次成稿前，向用户索取一个**本地存档目录的绝对路径**（若用户要求「仅对话展示、不写文件」，本次可跳过并存档说明）。未取得路径前不得猜测或使用示例路径写入文件。
2. 将路径写入工作区配置：`<当前工作区>/config/cardio-pharma-frontier-daily/config.md`（目录不存在则创建）。字段见 @references/config-template.md。该配置**不随技能包分发**。
3. **内容审核**用的 X 账号句柄写入配置项 `review_x_handle`（示例占位即可，勿写死真实个人信息）。
4. 后续运行先读配置；用户更换目录或审核账号时只更新对应字段。

## 三、输入约定

1. **时区**默认 `Asia/Shanghai`（北京时间）。
2. **医药采集窗口**：前一日 **09:00** 至当日约 **08:30**（可按配置调整）。ClinicalTrials.gov 等以数据时间戳为准；打不开监管原文时须说明「未能独立核验」，不得装作已核验。
3. **X 热点窗口**：按既有 X 每日简报惯例（通常覆盖「昨日」热点；美股等跨时区事项在采集说明中写清覆盖区间）。与昨日简报重复的数据本身不重复罗列，可只保留新的市场反应或后续进展。
4. 输出文件名建议：`YYYY-MM-DD日报.md` 或用户指定名称。本技能不含定时调度；自动化由客户端另行配置。

## 四、执行流程

1. **读取配置与参考**：配置文件 → @references/watchlist.md（海外监测名单）→ @references/focus-and-rules.md → @references/sources.md → @references/report-template.md。
2. **采集 X 热点**：按权威媒体原帖与既有简报口径整理政治、社会新闻、AI 圈、股票投资、有趣的技术；措辞区分「已证实 / 存疑 / 报道转述」，不擅自裁断未确认事实。
3. **采集医药（融入医学栏）**：
   - 仅针对 @references/watchlist.md 中的**海外**企业（**不采、不写国内药企**）。
   - 仅保留**心血管相关**（药物/器械/影像/AI 心血管，以及与心血管明显交叉的代谢或免疫项目）。血液瘤、纯肿瘤、非交叉领域等**不写**。
   - 信源门槛以一手为主：公司官网/IR、中国内地与香港交易所公告、ClinicalTrials.gov、监管（FDA/NMPA/同等，**能打开才引**）、Endpoints、BioPharma Dive；官方 X 只当线索，须回源。
   - 吸收 0.9.2 永久屏蔽与二手排除清单（公众号、腾讯新闻、动脉网、空之客、深蓝观、财经门户等），见 @references/sources.md。
   - **不要**为贴标签去猎期刊 TOC；**不要**单独输出医药三段报。
   - 与热点汇总中已有条目**重复**的不写。
4. **筛选与空栏规则（关键）**：
   - 医学小栏：**没有符合要求的内容时，整节不出现**；不要写「无」「重症：无」「器械：无」等占位。
   - 节日与节气：只列有节日/节气的日期；空白日期不写。
   - 不编造事件、数据、链接；无法确认宁可舍弃。
5. **成稿**：严格按 @references/report-template.md 的「X 每日简报」结构输出。文件头可用简短采集范围说明；**不要**加入生日提醒、会员/优惠到期提醒等非常规栏目。
6. **自查后交付**：完成第零节关键字自查；确认无国内药企、无非心血管医学条目、无空「无」占位、无技能包禁止写入的个人敏感信息。

## 五、质量约束

1. 不编造试验、批准、交易、金额或 URL；监管页面打不开时明确「未能独立核验」。
2. 监测名单内企业一视同仁，不设固定排序或「特别关注」。
3. 量化数据须附出处；公司新闻稿不能假装成已打开的监管原文。
4. 成稿不得出现同花顺、东方财富及其域名；不得以公众号、动脉网、腾讯新闻等二手源入选医学栏。
5. 技能包与成稿惯例中，勿写入用户真实姓名、生日、邮箱、机器 ID、本机绝对路径、券商/VPS、会员优惠等与本包无关的个人信息或过期栏目。

## 六、参考文件

- @references/sources.md — 信源与检索策略、永久屏蔽清单
- @references/focus-and-rules.md — 领域侧重、医学融入与筛选规则
- @references/report-template.md — 与已认可样稿一致的输出模板
- @references/watchlist.md — 海外监测名单（已剔除国内药企）
- @references/config-template.md — 本地配置字段

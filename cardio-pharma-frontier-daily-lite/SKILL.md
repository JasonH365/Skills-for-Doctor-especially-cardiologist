---
name: cardio-pharma-frontier-daily-lite
display_name: 心血管相关医药前沿日报（Multi-Agents Lite）
display_name_en: Cardiovascular Pharma Frontier Daily (Multi-Agents Lite)
description: 用两条独立采集流加一条汇总流，生成可回溯的医药 Markdown 日报与周五周报。前沿流覆盖心血管及交叉领域、影像/器械、AI 与权威期刊；MNC 流按 25 家药企追踪新开临床、适应症/申报与商业交易，仅用官方与登记类来源。首次使用必须由用户提供本地存档目录。触发词：心血管日报、医药前沿日报、MNC 日报、医药日报汇总。
description_zh: 0.9.1 multi-agents lite version。免费 Lite 版，不绑定特定产品，不含个人或本机路径。
description_en: Version 0.9.1, multi-agents lite. A free, product-agnostic skill pack that combines a therapeutic-area frontier briefing with a 25-company official-source MNC briefing, then merges them into one deliverable.
examples_zh:
- "首次使用：先配置本地存档目录，再按多执行者流程生成今日日报"
- "只跑 MNC 采集流，生成今日 25 家药企三段式简报"
- "把今天的前沿稿和 MNC 稿汇总去重后交给我"
- "按本周规则写周五周报并汇总"
examples_en:
- "First time: set my local archive directory, then generate today's multi-agent daily briefing"
- "Run only the MNC stream for today's 25-company official-source briefing"
- "Merge today's frontier and MNC drafts, deduplicate, and deliver one report"
version: 0.9.1
version_name: multi-agents lite version
---

# 心血管相关医药前沿日报（Multi-Agents Lite）

版本：0.9.1 multi-agents lite version

## 一、用途与触发

本技能生成结构化 Markdown 日报（及每周五周报），由三条职责分开的执行流组成：

1. **前沿采集流**：心血管及交叉领域的医药前沿日报，含重点提醒、深度解读、三类信息与整体观察。来源包括行业公众号、企业官方主页与权威期刊。细则见 @references/focus-and-rules.md、@references/sources-frontier.md、@references/report-template-frontier.md。
2. **MNC 采集流**：针对默认 25 家药企的官方源简报，只输出新开临床研究、新增临床适应症/申报、商业交易动向。不检索公众号，也不为该流单独翻查期刊目录。细则见 @references/watchlist.md、@references/sources-mnc.md、@references/mnc-rules.md、@references/report-template-mnc.md。
3. **汇总流**：合并两份稿、去掉同一主题的重复或实质相似条目，只向用户交付一份。编排、写入权限与日程见 @references/orchestration.md；周报见 @references/weekly.md。

触发示例：「生成今日心血管医药前沿日报」「跑今日 MNC 三段式简报」「汇总今天两份日报」「写本周五周报」。

单执行者也可按顺序依次完成三流；多执行者时务必遵守各自的来源规则，不得互相改写。

## 二、首次使用配置（必需）

1. 首次生成日报前，必须向用户索取一个**本地存档目录的绝对路径**。未取得该路径前不得写入文件，也不得自行猜测或使用示例路径。用户明确要求「仅在对话中展示、不写文件」时，本次可跳过配置，并在回报中说明未归档。
2. 建议用户把存档目录设在其知识库内的专用子目录，便于检索与长期沉淀；仅提供通用示意，**不得假定任何特定知识库结构，也不得把示例目录名当作用户路径**。最终路径以用户明确提供的为准。
3. 将用户提供的路径写入当前工作区配置文件：`<当前工作区>/config/cardio-pharma-frontier-daily/config.md`。目录不存在时先创建。字段与示例见 @references/config-template.md。该配置文件仅存于用户本机工作区，不随技能包分发，也不应提交到 git。
4. 后续运行先读取该配置文件；用户要求更换目录时更新对应字段并保留其他配置。用户提供相对路径时，先基于当前工作区解析为绝对路径再保存。
5. 写入前确认存档目录存在；不存在时创建，创建失败则停止并告知用户，不得擅自改用其他目录。

## 三、输入约定

1. 默认时间窗口见各流规则：前沿流默认过去 24 小时；MNC 流推荐「前一日 09:00 至当日约 08:30」（配置时区，默认 `Asia/Shanghai`）。用户另指定周期时以用户要求为准。
2. 输出目录取自配置中的 `archive_dir`。日报文件名：`YYYY-MM-DD日报.md`；周报文件名：`YYYY-MM第X周周总结.md`。日期与周次规则见 @references/weekly.md。用户单次指定其他路径时，以本次要求为准且不改写配置文件。
3. 默认写入 Markdown 文件；用户明确要求仅在对话中展示时，不写文件。
4. 本技能不包含定时调度。需要每日或每周自动生成时，在客户端另行配置自动化，技能本身只负责单次检索与成稿。推荐日程见 @references/orchestration.md。

## 四、执行流程

1. **读取配置**：先读取 `<当前工作区>/config/cardio-pharma-frontier-daily/config.md` 获取存档目录；再按本流职责加载对应参考文件。用户提供的企业名单或公众号清单与默认值冲突时，以用户提供值为准，且仅对本次任务生效，除非用户要求改写默认文件。
2. **按流检索与成稿**：
   - 前沿采集流按 @references/sources-frontier.md 与 @references/focus-and-rules.md 检索、筛选，按 @references/report-template-frontier.md 写入。
   - MNC 采集流按 @references/sources-mnc.md 与 @references/mnc-rules.md 检索、筛选，按 @references/report-template-mnc.md 写入。
   - 汇总流按 @references/orchestration.md 与 @references/report-template-merged.md 合并去重后交付；周报按 @references/weekly.md。
3. **写入文件**：
   - 路径取自 `archive_dir`。目标文件不存在时新建。采集流在文件已存在时必须**追加**，并标注写入者与写入时间，严禁覆盖其他写入者内容。
   - 汇总流可以对同一文件做定稿整理（合并实质相同条目、去掉重复），但不得删掉仍有独立信息的条目，也不得用一流规则改写另一流的事实表述。
   - 文件开头写明生成时间、生成者（或各流写入者）、来源说明与时间范围；文末附来源清单。
4. **对话回报**：
   - 采集流默认不在对话中输出日报全文，只报告生成时间、文件路径、条目数量，以及是否有重点提醒（仅前沿流）。
   - 汇总流向用户交付最终版全文（或用户指定的交付方式）。采集流在汇总完成前不单独向用户发送全文，除非用户明确要求先看某一流的原稿。

## 五、质量约束

1. 不编造事件、数据、试验编号、批准、交易、金额或链接；无法确认的条目宁可舍弃。引用预印本或二次转载时注明证据级别。
2. 保持术语一致，区分事实与判断；量化数据须附出处。
3. 追踪名单中的企业一视同仁，按事件重要性与来源可靠性筛选，不因在名单内而放宽标准，也不设固定排序或「特别关注」优先级。
4. 已发表论文应给出可核对的文献链接（如 PubMed）；尚未见刊写「尚未见刊，暂无 PMID」。
5. 公司新闻稿不能代替监管机构官方页面来确认获批或受理；交易条款以官方披露为准。

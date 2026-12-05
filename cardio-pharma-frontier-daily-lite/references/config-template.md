# 本地配置模板

本模板由技能在首次运行时复制到用户当前工作区：`<当前工作区>/config/cardio-pharma-frontier-daily/config.md`。
该文件只保存在用户本机，不随技能包分发，也不应提交到 git。

## 必填字段

- **archive_dir**：用户提供的本地存档目录绝对路径。建议指向用户知识库内的一个专用子目录，例如 `<你的知识库根目录>/<你的归档文件夹>`（此处仅为占位示意，不代表任何固定结构）。技能不得自行填写示例值，必须由用户明确提供。

## 可选字段

- **timezone**：用户时区，默认 `Asia/Shanghai`。
- **writer_name**：写入者名称，默认取当前执行者名称；多写入者共用同一目录时用于追加标注。
- **role**：本次执行角色，可选 `frontier`（前沿采集流）、`mnc`（MNC 采集流）、`merger`（汇总流）。未填写时按用户当次指令决定。
- **lookback_hours**：前沿采集流的检索时间窗口，默认 24。
- **mnc_window_start**：MNC 流窗口起始，默认「前一日 09:00」（按 `timezone`）。
- **mnc_window_end**：MNC 流窗口结束，默认「当日 08:30」（按 `timezone`）。
- **extra_watchlist**：用户自定义追加追踪的企业，逗号分隔；留空则采用默认名单。

## 示例内容（仅示意，路径需替换）

```markdown
archive_dir: /path/to/your-vault/your-archive-folder
timezone: Asia/Shanghai
writer_name: <当前执行者名称>
role:
lookback_hours: 24
mnc_window_start: previous_day_09:00
mnc_window_end: today_08:30
extra_watchlist:
```

## 使用规则

1. 每次运行先读取该文件；文件不存在或 `archive_dir` 为空时，先执行首次使用配置流程。
2. 用户更换目录时只更新 `archive_dir`，其余字段保留；用户临时指定输出路径时不改写本文件。
3. 写入前确认 `archive_dir` 存在；不存在则创建，创建失败时停止并告知用户。

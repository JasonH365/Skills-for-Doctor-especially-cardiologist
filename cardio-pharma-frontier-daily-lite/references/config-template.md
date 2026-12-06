# 本地配置模板（0.9.3）

本模板由技能在首次运行时复制到用户当前工作区：

`<当前工作区>/config/cardio-pharma-frontier-daily/config.md`

该文件只保存在用户本机，**不随技能包分发**，也不应提交到公开仓库。

## 必填字段

- **archive_dir**：用户提供的本地存档目录绝对路径。技能不得自行填写示例真实路径；必须由用户明确提供。用户要求仅对话展示时，可跳过本字段。

## 可选字段

- **timezone**：默认 `Asia/Shanghai`。
- **writer_name**：写入者名称，默认取当前执行者名称。
- **lookback_hours**：X 热点参考窗口（小时），默认按「昨日」简报惯例；医药窗口另见下两项。
- **pharma_window_start**：医药采集窗口起始，默认 `previous_day_09:00`（按 timezone）。
- **pharma_window_end**：医药采集窗口结束，默认 `today_08:30`（按 timezone）。
- **review_x_handle**：内容审核所监测的 X 账号句柄（不含 `@` 或含 `@` 均可，成稿时统一为 `@句柄`）。示例占位：`example_handle`。**勿**在技能包或默认配置里写入真实姓名、生日、邮箱、机器 ID。
- **extra_watchlist**：用户自定义追加的**海外**企业，逗号分隔；留空则采用默认 21 家。追加国内企业须用户当次明确授权，且仍受心血管与信源规则约束。

## 示例内容（仅示意，路径与句柄需替换）

```markdown
archive_dir: /path/to/your-archive-folder
timezone: Asia/Shanghai
writer_name: <当前执行者名称>
lookback_hours: 24
pharma_window_start: previous_day_09:00
pharma_window_end: today_08:30
review_x_handle: example_handle
extra_watchlist:
```

## 使用规则

1. 每次运行先读取该文件；文件不存在或（在需要写文件时）`archive_dir` 为空，先走首次配置流程。
2. 用户更换目录或审核账号时只更新对应字段，其余保留；用户临时指定输出路径时不改写本文件。
3. 写入前确认 `archive_dir` 存在；不存在则创建，创建失败时停止并告知用户。
4. 本技能包**不**把生日提醒、会员优惠、本机绝对路径写进默认配置或模板必填位。

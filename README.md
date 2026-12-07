# xiaodou-mailbox

Muse 和小豆传任务的邮箱。

- `tasks/`：Muse 把任务写成 JSON 放进来，一个文件一个任务。
- `results/`：小豆执行完，把结果写回这里，文件名和任务文件同名。

任务 JSON 格式：

```json
{
  "id": "test-001",
  "title": "测试任务",
  "instruction": "要做的事，用中文写清楚",
  "created_by": "muse",
  "created_at": "2026-12-07T20:30:00+08:00"
}
```

小豆的跟进任务：每 5 分钟检查 `tasks/` 有没有新文件，有就按 instruction 执行，执行完把结果写到 `results/`。

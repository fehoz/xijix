# xijix design notes

These design notes explain why xijix keeps its sched calendar report sorted, small and free of runtime dependencies.

Goals: sched calendar for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Time zones must be explicit or the host clock decides, so the parser treats that case explicitly.

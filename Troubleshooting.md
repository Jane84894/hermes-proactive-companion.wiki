## 常见问题与排障

- **没有主动消息**：先检查 Shadow 模式是否仍启用，再看静默时段、冷却、暂停/忙碌控制和候选状态。每日上限只是上限，不代表一定发够。
- **读不到上下文**：用 `doctor` 检查 Hermes 的 SessionDB 和 CLI 路径，确认允许目标与实际会话一致。
- **发送情况不明**：先检查审计记录，避免人工重复发送。详见[运维排障](https://github.com/Jane84894/hermes-proactive-companion/blob/main/docs/troubleshooting.md)。
- **共享排障信息**：不附带配置文件、数据库或凭据。应先对运行期路径和凭据做脱敏。

[Wiki 首页](https://github.com/Jane84894/hermes-proactive-companion/wiki) · [项目 README](https://github.com/Jane84894/hermes-proactive-companion#readme)

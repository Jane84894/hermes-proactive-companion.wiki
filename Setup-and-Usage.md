## 安装与使用

1. 先配置好 Hermes Agent 的模型和消息通道；本项目是扩展，不单独提供聊天传输。
2. 在 Hermes 使用的 Python 环境安装当前项目（`python3 -m pip install -e .`）。按 README 在 `~/.hermes/companion/` 创建私有配置文件，从示例复制 `config.toml` 和 `persona.toml`，不给其他用户读权限。
3. 使用 `hermes-companion --config ~/.hermes/companion/config.toml doctor` 检查路径和配置。保持示例的 `mode = "shadow"`、`outbound_delivery_enabled = false`，在 `reviews` 中验收草稿。
4. 发出真实消息前核对目标账号、静默时段、冷却和每日上限。启用 live 模式和打开发送必须同时满足，且只面向被允许的目标。

[Wiki 首页](https://github.com/Jane84894/hermes-proactive-companion/wiki) · [项目 README](https://github.com/Jane84894/hermes-proactive-companion#readme)

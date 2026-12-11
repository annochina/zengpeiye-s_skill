---
name: naviai-manip-lerobot-cleaner-convert-gui
description: 维护 Naviai Manip LeRobot Cleaner Converter GUI 的 MCAP 消息时间戳约定；处理 Header.stamp、MCAP log_time 或相关转换规则时使用。
---

# Naviai Manip LeRobot Cleaner Converter GUI

## MCAP 消息时间戳约定

- 处理 `std_msgs/Header` 消息时，时间戳必须来自该消息自身的 `stamp`。
- `Header.stamp` 缺失或无效（包括零时间戳）时，必须让转换明确报错；**绝对禁止回退到 MCAP `log_time`**。不能静默替换时间源。
- `std_msgs/String` 本身没有时间戳，可以按明确配置使用 MCAP `log_time`；这不适用于 `std_msgs/Header`。
- 对同时兼容多种消息类型的话题，应按实际消息结构区分时间戳策略：直接 `Header` 严格使用 `stamp`，无时间戳字段的消息才可使用配置允许的 MCAP 时间。
- 新增或修改时间戳策略时，应添加覆盖有效 Header 时间戳、无效 Header 时间戳报错，以及无 Header 消息既定策略的回归测试。

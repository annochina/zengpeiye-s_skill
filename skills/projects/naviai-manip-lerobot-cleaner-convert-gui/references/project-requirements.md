# 项目要求记录

## 基本信息

- 项目名称：Naviai Manip LeRobot Cleaner / Converter 统一配置
- Git 仓库：`naviai_data_collection/naviai-manip-lerobot-cleaner-convert-gui`
- 项目目录：`/home/zhenpeiye/source/src/naviai-manip-lerobot-cleaner-convert-gui`
- 负责人/确认人：zpy
- 要求版本：统一 YAML 第一版
- 最后确认日期：2026-09-04
- 当前状态：开发中

## 1. 目标

- 要解决的问题：用同一份标准 YAML 表达 Observation GUI、ROS1 recorder、LeRobot Converter/Cleaner 三个软件所需配置的最大并集，topic 和消息类型只维护一次。
- 非目标：本次不部署远程机器人，不修改 `_delivery` 仓库，不为未知硬件猜测 robot ID、图像尺寸或消息频率。
- 使用场景和用户：WA1/WA2 数据可视化、选择话题、ROS1 MCAP 采集、MCAP 转换及 LeRobot 质量检测。

## 2. 输入与输出

| 项目 | 内容 | 类型/单位/范围 | 来源或去向 | 状态 |
|---|---|---|---|---|
| 输入 | WA1/WA2 话题、消息类型、selector、可选组、采集质量参数、显示参数和清洗参数 | YAML | 三个软件现有配置 | 已确认 |
| 输入 | 时间源 | `header` 或 `bag` | 转换任务 | 已确认 |
| 输出 | 标准模板 YAML | YAML 映射和列表 | 三个软件的配置事实源 | 已确认 |
| 输出 | 已解析运行 YAML | 只含本次已选话题 | Converter 和 recorder | 已确认 |

## 3. 验收标准

- [ ] WA1/WA2 的标准模板能明确区分始终启用话题和用户可选话题。
- [ ] 最终运行 YAML 不包含未选择的 optional stream，也不残留含 topic 的选项目录。
- [ ] Converter 当前 contract loader 可直接加载最终运行 YAML。
- [ ] recorder 所需的 `required`、`queue_capacity`、`min_hz`、`annotations` 和任务元数据来自同一模板。
- [ ] 可视化和 Cleaner 所需配置在同一模板中有唯一来源和明确提取边界。
- [ ] WA1 胸口 RGB 可选；深度开关至少同时加入头部和胸口深度。
- [ ] WA2 左右手 target_positions/joint_states 独立选择；任一独立手话题启用时删除旧合并手话题；target_positions 启用时同侧 joint_states 必须启用。
- [ ] 时间源全局唯一，缺失或混用时报错，严禁回退。
- [ ] 聚焦测试和现有 Converter 测试通过。

## 4. 硬性约束

- 平台、操作系统或运行环境：保持当前 Python/FastAPI Converter 和 ROS1 recorder 配置兼容。
- 性能、实时性或容量：采集队列和最低频率只使用已验证值，不新增猜测值。
- 兼容性和版本：保留现有前端 topic option key 和历史请求兼容入口。
- 安全、合规或发布限制：配置不得包含密码、token 或管理员明文密码。
- 不允许改变的现有行为：WA1/WA2 相机联动、低成本模式、OmniGripper 替换、指尖压力处理、遥操动作开关和 operate mode 行为。

## 5. 关键接口

| 接口 | 方向 | 数据/信号类型 | 单位、尺寸、范围 | 协议/版本 | 上游 | 下游 | 状态 |
|---|---|---|---|---|---|---|---|
| 标准模板 | 文件输入 | YAML | WA1/WA2 | 本地文件 | 配置维护者 | ConverterContractService | 已确认 |
| topic options | 服务输出 | JSON | 布尔选项 | HTTP/FastAPI | 标准模板 | Web 前端 | 已确认 |
| runtime contract | 文件输出 | YAML | 仅已选流 | Converter contract | ConverterContractService | Converter / recorder | 已确认 |
| visualization config | 文件派生 | YAML | 显示组件参数 | Observation GUI | 标准模板 | Observation GUI | 待实现适配 |
| cleaner config | 文件派生 | YAML | 顶层 `check` | Cleaner config | 标准模板 | Cleaner | 待实现适配 |

## 6. 依赖项

- 上游项目或服务：`observationguilite-master`。
- 下游消费者：`nav_ros1rec-5fcc4e9`、LeRobot Converter、Cleaner。
- 硬件、数据或账号依赖：实际机器人 `robot_id` 和现场 topic schema 由部署环境提供。
- 外部工具、库和版本：PyYAML、FastAPI、Converter contract loader。
- 需要用户确认的事项：未来是否要求 Observation GUI 和 recorder 直接读取模板文件，而不是读取由模板生成的运行文件。

## 7. 潜在歧义与决策

| 问题 | 影响 | 当前解释 | 确认人/来源 | 日期 |
|---|---|---|---|---|
| “标准 YAML”是交集还是并集 | 决定 schema 是否保留 consumer 专用字段 | 使用三个软件功能的最大并集 | 用户 | 2026-09-04 |
| 可选话题是否留在运行文件 | recorder 会递归扫描所有 `topic` | 模板保留可选目录，运行文件物理移除未选项和选项目录 | 用户要求与代码审计 | 2026-09-04 |
| `required` 的含义 | 容易与 UI 是否默认勾选混淆 | `required` 表示选中后缺失即失败；是否可选由 option group 决定 | 用户要求与代码审计 | 2026-09-04 |
| DAS_FINGER 是否纳入 WA1/WA2 改造 | 其 paired-input contract 与 WA 系列不同 | 本次保持现有格式和行为，只清理确认为冗余的公共字段时才触碰 | 当前任务范围 | 2026-09-04 |

## 8. 最容易返工的地方

- 把 UI 可选性和 recorder 的 `required` 混成一个布尔值。
- 运行 YAML 残留 `optional_streams`，导致 recorder 录入未选话题。
- 可视化和 Converter 对 `type` 字段含义不同，直接合并造成解析冲突。
- WA2 分手话题与旧合并手话题同时出现。
- `bag` 模式下单流 `align` 隐式使用 `header`。
- 为通用模板写入某一台机器专属的 robot ID 或未经验证的频率。

## 9. 变更记录

| 日期 | 变更 | 原因/来源 | 影响的接口或验收标准 | 确认人 |
|---|---|---|---|---|
| 2026-09-04 | 建立统一 YAML 项目要求 | 用户要求三个软件功能最大并集 | 标准模板、运行 contract、可选/必选规则 | zpy |

---
name: lerobot-dataset
description: LeRobot 数据集领域 Skill。处理 LeRobot Dataset v2.1、ROS1/ROS2 rosbag 数据采集与转换、元数据、时间同步、数据校验、训练前准备或数据集发布时使用。
---

# LeRobot Dataset v2.1 + ROS

## 适用范围

- 目标格式：LeRobot Dataset `v2.1`，不是当前的 Dataset `v3.0`。
- 原始输入：ROS 1 `.bag`、ROS 2 `rosbag2` 目录（`metadata.yaml` + `mcap`/`sqlite3`）或等价的 ROS 消息导出物。
- 主要产物：按 episode 划分的 Parquet 数据、相机 MP4/PNG、`meta/*.json`/`*.jsonl` 元数据。
- 适用请求：数据采集、rosbag 回放与解析、ROS 到 LeRobot 转换、格式修复、完整性检查、训练前数据准备和 Hub 发布。

不要把 v3.0 的 `meta/tasks.parquet`、`meta/episodes/` 或多 episode `file-*.parquet` 结构写入 v2.1 数据集。若用户没有明确版本，先读取仓库依赖和数据集 `meta/info.json` 再决定；不得凭当前安装版本推断数据格式。

## 已核对的规范

以 Hugging Face LeRobot `v0.3.3` 的 v2.1 实现作为兼容基线。官方转换器明确规定：v2.1 使用逐 episode 统计 `meta/episodes_stats.jsonl`，删除旧的 `meta/stats.json`，并把 `meta/info.json.codebase_version` 更新为 `v2.1`。官方 v2.1 结构和字段实现见：

- [LeRobot v0.3.3 v2.0 → v2.1 converter](https://github.com/huggingface/lerobot/blob/v0.3.3/src/lerobot/datasets/v21/convert_dataset_v20_to_v21.py)
- [LeRobot v0.3.3 dataset utilities and path templates](https://github.com/huggingface/lerobot/blob/v0.3.3/src/lerobot/datasets/utils.py)
- [LeRobot v0.3.3 dataset loader](https://github.com/huggingface/lerobot/blob/v0.3.3/src/lerobot/datasets/lerobot_dataset.py)
- [LeRobot official v2.1/v3.0 layout comparison](https://github.com/huggingface/lerobot/blob/main/docs/source/porting_datasets_v3.mdx)

ROS 录包命令与存储边界以官方实现为准：

- ROS 1：[`rosbag` API 与工具文档](https://docs.ros.org/en/noetic/api/rosbag/html/)，常用命令为 `rosbag record`、`rosbag info`、`rosbag play`。
- ROS 2：[`rosbag2` 官方 README](https://github.com/ros2/rosbag2)，常用命令为 `ros2 bag record`、`ros2 bag info`、`ros2 bag play`；存储插件至少区分 `mcap` 和 `sqlite3`。

这些来源只定义工具和文件行为；“哪个 ROS topic 映射到哪个 LeRobot feature”属于项目数据契约，必须从仓库配置、消息类型和用户要求中确认，不能臆造 topic 名称。

## v2.1 目录与元数据契约

典型目录如下。`chunk` 默认按 `info.json.chunks_size` 分组，官方基线默认每 chunk 1000 个 episode；实际值以 `info.json` 为准。

```text
dataset/
├── data/
│   └── chunk-000/
│       ├── episode_000000.parquet
│       └── episode_000001.parquet
├── videos/
│   └── chunk-000/
│       ├── observation.images.front/
│       │   └── episode_000000.mp4
│       └── observation.images.wrist/
│           └── episode_000000.mp4
├── images/                         # 仅在不使用视频编码时使用
└── meta/
    ├── info.json
    ├── episodes.jsonl
    ├── episodes_stats.jsonl
    └── tasks.jsonl
```

必须保持以下关系：

- `meta/info.json` 是 schema 的权威入口，至少核对 `codebase_version`, `fps`, `robot_type`, `total_episodes`, `total_frames`, `total_tasks`, `total_videos`, `total_chunks`, `chunks_size`, `splits`, `data_path`, `video_path` 和 `features`。
- `data_path` 使用 v2.1 的逐 episode 路径模板：`data/chunk-{episode_chunk:03d}/episode_{episode_index:06d}.parquet`。
- 视频使用逐 episode MP4 路径：`videos/chunk-{episode_chunk:03d}/{video_key}/episode_{episode_index:06d}.mp4`；无视频时 `video_path` 应为 `null`。
- `meta/episodes.jsonl` 每行至少描述 `episode_index`、`tasks` 和 `length`；`length` 必须等于对应 Parquet 的行数。
- `meta/tasks.jsonl` 将整数 `task_index` 映射到任务文本；同一任务文本不得在转换中产生多个 ID。
- `meta/episodes_stats.jsonl` 每行以 `episode_index` 和 `stats` 保存该 episode 的 feature 统计。v2.1 不应继续依赖全局 `meta/stats.json` 作为规范输入。
- 每个 Parquet 行应保留 LeRobot 的基础字段：`timestamp`、`frame_index`、`episode_index`、`index`、`task_index`；机器人状态、动作和相机 feature 按 `info.json.features` 声明。
- `timestamp` 是 episode 内时间（秒），`frame_index` 从 0 连续递增，`episode_index` 在 episode 内恒定；`index` 在整个数据集内唯一并按数据集顺序递增。
- 图像 feature 使用 `observation.images.<camera_name>` 命名；状态使用 `observation.state` 或更具体的 `observation.state.<part>`；动作使用 `action` 或 `action.<part>`。名称、dtype、shape、names 必须与 Parquet 实际 schema 一致。

## ROS → LeRobot 映射规则

转换前先建立可审计的 mapping（YAML/JSON 或项目已有配置），至少写明 ROS distro、bag storage、topic、消息类型、字段路径、时间戳来源、目标 feature、单位、shape、采样策略和缺失数据策略。下面是 ROS 2 类型命名的示意；ROS 1 对应类型通常写成 `sensor_msgs/JointState`、`trajectory_msgs/JointTrajectory` 和 `sensor_msgs/Image`，必须以实际 bag 的类型为准。

```yaml
fps: 30
time_source: message_header_stamp
features:
  observation.state:
    topic: /robot/joint_states
    type: sensor_msgs/msg/JointState
    fields: [position]
    unit: rad
  action:
    topic: /robot/joint_command
    type: trajectory_msgs/msg/JointTrajectory
    fields: [points[-1].positions]
    unit: rad
  observation.images.front:
    topic: /camera/front/image_raw
    type: sensor_msgs/msg/Image
    encoding: bgr8
```

映射时遵守：

1. `observation.state` 是测得的机器人状态；`action` 是控制器实际接收的目标/命令。不能用当前状态代替动作，也不能仅凭 topic 名称猜测二者语义。
2. 相机必须记录原始 `encoding`、分辨率、时间戳和 frame ID；转换到 MP4 前统一颜色通道和尺寸，并把编码参数写入 feature 或数据卡。
3. 以一个明确的主时间轴和 `fps` 对齐多 topic。对每个 topic 明确使用精确匹配、最近邻、前值保持或线性插值；动作默认不做未经声明的线性插值。
4. 优先使用消息内 `header.stamp`；只有消息没有 header 时才使用 bag 接收时间，并在 mapping/数据卡中标记该降级。ROS 2 的 `/clock` 仅在仿真场景且录包时启用了 sim time 才作为时钟依据。
5. 对无法对齐、时间倒退、重复时间戳、缺失动作或相机帧不要静默填 0。应按项目契约丢弃 frame/episode、显式填充并记录，或终止转换。
6. 单位、关节顺序、坐标系、左右手/多臂命名和 gripper 范围必须作为 contract 固化；角度、长度、速度和力矩不得混用。
7. episode 边界必须可复现：使用显式 episode 标记、任务切换、录制 start/stop 或项目定义的 reset 事件，并记录边界规则。不要仅按 bag 文件边界猜 episode。

## ROS 采集、回放与转换工作流

### 1. 采集前

- 读取 ROS distro、LeRobot 版本、Python 环境、时钟模式和 bag storage；确认目标确实是 v2.1。
- 用 `rostopic list`/`rostopic type`/`rostopic hz`（ROS 1）或 `ros2 topic list`/`ros2 topic type`/`ros2 topic hz`（ROS 2）核对 topic、类型、发布频率和 QoS。
- 明确要录的观测、动作、任务/episode 标记、`/tf`/`/tf_static`、`/clock` 和诊断 topic。默认只录必要 topic，避免把未经审查的控制 topic 在回放时接入真实机器人。
- 检查磁盘空间、时钟同步、相机编码、关节顺序、控制器状态和急停；保存录包命令、环境版本和 topic manifest。

### 2. 录包与回放

ROS 1 示例：

```bash
rosbag record -O episode_source.bag /robot/joint_states /robot/joint_command /camera/front/image_raw
rosbag info episode_source.bag
rosbag play episode_source.bag
```

ROS 2 示例：

```bash
ros2 bag record -o episode_source --topics /robot/joint_states /robot/joint_command /camera/front/image_raw
ros2 bag info episode_source
ros2 bag play episode_source
```

ROS 2 需要固定存储格式时显式指定 `--storage mcap` 或 `--storage sqlite3`，并把生成的 `metadata.yaml` 与存储文件一起保存。若使用 QoS override，保存 override YAML；不要只凭“能录到”判断数据完整。

回放用于离线转换时，优先直接读取 bag；必须回放时使用隔离的 ROS graph/domain、只读提取节点和 topic remap，禁止把 `action`/command topic 原样发布到真实执行器。任何会驱动机器人运动的回放都需要人工确认和独立安全措施。

### 3. 转换

1. 运行 `rosbag info` 或 `ros2 bag info`，记录 topic 类型、消息数、起止时间、duration、storage id 和序列化信息。
2. 加载 mapping，解码消息，按主时间轴生成统一 frame 表；保留源 topic、源时间戳和缺失原因到转换日志或扩展 feature。
3. 按 episode 边界分组，生成 Parquet、视频/图像和四类元数据文件；不要边转换边推送 Hub。
4. 计算每个 episode 的统计并写 `episodes_stats.jsonl`，再检查按 episode 聚合后的统计与参考统计一致。
5. 先在本地加载并抽样回放/可视化，最后才执行 Hub 上传；上传时固定 repo revision/tag 和转换器版本。

## 校验清单

按以下顺序验证，任何失败都要保留最小复现样本和命令：

- **来源层**：bag 可被对应 ROS 工具打开；`metadata.yaml`/`.bag` 完整；topic 类型和消息数量符合 manifest；没有明显丢包、时间倒退或异常频率。
- **结构层**：所有 v2.1 必需文件存在；路径模板、chunk 编号、episode 编号和 `info.json` 计数一致；没有把 v3 文件混入 v2.1。
- **Parquet 层**：每个 episode 行数等于 `episodes.jsonl.length`；基础列齐全；dtype/shape 与 `features` 一致；`frame_index`、`episode_index`、`index` 和 `timestamp` 满足连续性与单调性。
- **视频层**：每个视频与对应 camera feature、episode 和 chunk 对应；帧数/时间戳、分辨率、颜色通道和 `fps` 可解释；视频解码失败应阻断发布。
- **语义层**：动作与状态的单位、顺序、坐标系和范围经过人工抽样；task 文本、`task_index` 和 episode 映射无歧义；相机视角命名稳定。
- **统计层**：`episodes_stats.jsonl` 覆盖所有 episode 和数值 feature；统计没有 NaN/Inf；聚合统计与抽样原始值一致；不要用空统计绕过校验。
- **加载层**：用目标 LeRobot 版本加载本地 `root`，抽取首/中/尾 episode 和带相机的样本；确认 `delta_timestamps`、DataLoader 和训练入口能读取。若运行的是 v3-only 版本，先确认其 v2.1 backward compatibility 或使用 v2.1 兼容环境。
- **安全层**：转换与验证不会发布未经授权的动作；Hub token、机器人地址和内部路径不写入 Skill、数据卡或日志。

## 版本迁移边界

- v2.0 → v2.1：优先使用官方 `lerobot.datasets.v21.convert_dataset_v20_to_v21`，不要手工删除 `stats.json` 或伪造 `episodes_stats.jsonl`。转换后复核统计，再固定 `v2.1` revision/tag。
- v2.1 → v3.0：只有用户明确要求或目标工具只支持 v3.0 时才迁移；使用官方 v3 converter，并重新检查 video feature、image stats 和 metadata。迁移后的目录不再是本 Skill 的 v2.1 目标产物。
- ROS 1 ↔ ROS 2：先确定 bag 的原生格式、消息定义和时间语义；`ros1_bridge` 不是数据格式转换器，不能跳过消息类型、QoS、时间戳和 topic contract 的核对。

## 交付要求

交付转换结果时同时报告：输入 bag 与 ROS/LeRobot 版本、mapping 文件、主时间轴/fps、episode 分段规则、丢弃/填充数量、输出目录、校验命令、未验证项和可回滚的 Hub revision。没有这些信息时，将结果标记为“未完成规范验证”，不要声称数据集符合 v2.1。

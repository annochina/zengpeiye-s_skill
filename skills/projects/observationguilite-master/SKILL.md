---
name: observationguilite-master
description: 项目专属 Skill：维护 Observation GUI 的录制控制、状态展示、远程操作和与 ROS1 recorder/转换 GUI 的联调；进入 observationguilite-master 项目时使用。
---

# Observationguilite Master

## 项目范围

本项目负责 Observation GUI 的采集控制、状态展示和远程录制交互，并与以下同级项目共同组成完整链路：

- 当前仓库：`observationguilite-master`
- ROS1 recorder：`../nav_ros1rec-5fcc4e9`
- 清理/转换 GUI：`../naviai-manip-lerobot-cleaner-convert-gui`

路径边界：可视化主源码固定为 `/home/zhenpeiye/source/src/observationguilite-master`；`/home/zhenpeiye/source/src/observationguilite-master_delivery` 是带 `_delivery` 后缀的交付版本，不是主源码。除非用户明确要求发布或同步交付物，否则只修改主源码仓库。

修改录制按钮、状态机、ready 检查、上传路径、ROS service 或默认 contract 时，必须检查 recorder 和转换 GUI 的对应接口。

## Skill 发现

进入本项目时优先加载本目录的项目专属 Skill；当前项目中的 `common/`、`domain/` 和本项目 Skill 目录均为软链接，分别指向统一共享库和 `~/.agents/skills/projects/observationguilite-master`。需要跨项目修改时，再进入目标项目根目录并加载目标项目自己的专属 Skill，不使用其他项目的专属约定替代本项目约定。

## 远程主机约定

- `orin`：`naviai@192.168.217.100`。
- `pico`：`nav01@192.168.217.66`。

凭据不得写入仓库、Skill、日志、提交信息或命令行参数。使用本机 SSH config、SSH key 或私有凭据管理器；远程操作先做只读检查，涉及同步或删除时先 dry-run。

## 标准工作流

1. 先阅读本 Skill 和仓库根目录的 `AGENTS.md`。
2. 修改录制控制或状态展示前，确认 `/ncc_record_toggle`、`/ncc_record_cancel` 以及 readiness contract 的兼容性。
3. 跨仓库变更时沿着 Observation GUI → ROS1 recorder → 转换 GUI 的数据流检查调用方和错误处理。
4. 保留任务日志、转换日志及其他运行日志；不要让清理或同步操作删除日志。
5. 完成后运行受影响的 GUI/脚本检查，并核对远程命令不会输出敏感凭据。

## CHANGELOG 强制约定

- 每次更新本项目都必须同步修改项目根目录的 `CHANGELOG.md`，包括代码、配置、文档、脚本、测试、修复、重构以及主源码到交付版本的同步；不得以“只是同步文件”或“只是普通编辑”为由跳过。
- 记录本次更新的用户可见结果、关键影响文件和验证方式，沿用现有日期标题与分类格式；不得写入密码、token 或其他敏感信息。
- 若本次更新同时涉及主源码和 `/home/zhenpeiye/source/src/observationguilite-master_delivery`，两边的 `CHANGELOG.md` 都必须更新，且内容应能对应同一项交付变更。
- 在最终回复前检查 `git diff --check`，确认代码/配置变更和对应 CHANGELOG 均已包含在工作结果中。

## Recorder 根路径环境契约

- recorder 本地/远程部署会把绝对路径写入系统环境变量 `REMOTE_PROJECT_ROOT`，默认文件为 `/etc/environment`。
- GUI 读取优先级为：进程环境 > `/etc/environment` > `remote_control.yaml`；`REMOTE_PROJECT_ROOT` 是远程启动脚本、控制脚本、contract、录制目录和状态文件的统一基准路径。
- 系统环境更新后重新登录或重启 GUI 容器；需要自定义系统环境文件时使用 `NAV_ROS1REC_SYSTEM_ENV_FILE`。

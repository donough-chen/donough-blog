# 机器人系统工程师 · 专业技能学习资料总纲

> 适用对象：具备一定 Linux / Python 基础，正在向「机器人系统集成 / 现场调试 / 部署运维」方向进阶的工程师（含嵌入式、上位机、测试、售后转岗）。  
> 覆盖范围：你给出的 5 个能力域（操作系统与工程基础、机器人软件栈、硬件与电气、部署与性能优化、运维体系与规范）。  
> 整理时间：2026-12。资料链接均做过一次可用性核对，标注说明见下。

---

## 0. 怎么用这份文档

### 0.1 标记约定

| 标记     | 含义                      |
| ------ | ----------------------- |
| `[必读]` | 该领域的「母文档」，遇到分歧以它为准      |
| `[实操]` | 需要动手敲命令/跑代码才有用，只看不练等于没学 |
| `[视频]` | 视频课，适合破冰和建立直觉           |
| `[书]`  | 系统性强、值得买/借纸质书的          |
| `[中文]` | 中文资料（其余为英文）             |
| `[参考]` | 查阅型，不必通读，出问题再翻          |
| `[注意]` | 有版本/时效陷阱，见括号说明          |

### 0.2 三条学习路径（按你的现状选一条）

- **路径 A：转岗/入行（0→1，约 12 周）** → 第 2 章 Phase 1→4 顺序走，第 3 章按需查，重点补 3.2 与 3.3。
- **路径 B：已在做机器人调试，想系统化（约 6 周）** → 直接看第 1 章能力地图自评，只补打 3 分以下的格；把第 5 章方法论工具箱真正落到项目里。
- **路径 C：带团队/做标准（约 3 周）** → 3.5 运维体系 + 第 5 章 + 第 8 章书目，其余当索引。

### 0.3 一条重要提醒

这份清单里 **70% 的能力只能靠「复现一个真实故障」获得**。所以每一节末尾都给了「实操清单」，请把它们当成作业，而不是选读。没有条件的，用第 6 章的 5 个自建项目造出条件（仿真 + 虚拟总线 + 二手硬件，总成本可控制在千元级）。

---

## 1. 能力地图：五个域分别对应什么岗位能力

| 域           | 关键能力                                                                                          | 可交付物（证明你会）                              | 常见岗位指向                     |
| ----------- | --------------------------------------------------------------------------------------------- | --------------------------------------- | -------------------------- |
| 1 操作系统与工程基础 | Linux 进程/服务/日志/串口/网络排障；Python 自动化；读懂并改 C++ 节点；Git/Docker/Shell                                | 一套可复用的设备初始化脚本 + 自动化测试套件 + Docker 化的编译环境 | 机器人软件工程师、测试开发、现场应用工程师（FAE） |
| 2 机器人软件栈    | ROS 2 通信与 QoS 排障、tf2、rosbag2 复现、ros2_control、仿真建模、Nav2/MoveIt2 调参                             | 能离线复现现场问题的 rosbag + 仿真回归用例              | ROS 应用工程师、系统集成工程师          |
| 3 硬件与电气     | CAN/CAN-FD、EtherCAT（DC 同步/抖动）、RS485、驱动器三环与报错定位、相机/手眼/零位标定、时间同步、电源与安全回路、示波器                    | 一份整机「上电—使能—标定—联动」检查表；一份总线抖动测试报告         | 硬件测试、电控/运控工程师、整机调试工程师      |
| 4 部署与性能优化   | Jetson/JetPack、TensorRT/ONNX Runtime、量化、延迟与帧率剖析、绑核、PREEMPT_RT                                 | 端到端延迟分解表（采集→推理→控制）+ 优化前后对比              | 边缘部署工程师、性能优化工程师            |
| 5 运维体系与规范   | Prometheus+Grafana、节点健康与订阅诊断、触发式录包、版本矩阵、灰度/A-B OTA、回滚、Runbook、5Why/Postmortem、ISO 10218 与电池安全 | 一套 Runbook + 故障知识库 + 一次完整的 Postmortem   | 运维/交付工程师、技术负责人、合规对接人       |

**自评方法**：每行按 0–3 打分（0 没接触 / 1 看过 / 2 独立做过 / 3 能教人并能处理异常）。低于 2 的就是接下来的学习目标。

---

## 2. 分阶段学习路线

### Phase 1 · 地基（第 1–3 周）

- **目标**：把 Linux 当「可控工具」而不是黑盒；能用 Python 把一个重复动作变成脚本；能改一个 ROS 2 C++ 节点的参数并重新编译。
- **主线**：3.1 全部 + 3.2.1 的官方 Beginner 教程。
- **过关自测（能做到才算过）**：
  1. 不看笔记写出「查某服务为什么起不来」的完整路径：`systemctl status` → `journalctl -u -b -p err` → `dmesg` → 依赖/权限/端口三查。
  2. 给自己的一块 USB 串口设备写一条 udev 规则，得到固定别名 `/dev/robot_base`，拔插后仍有效。
  3. 用 `tcpdump` 抓一次 ROS 2 话题流量，并用 `iperf3` 测出两台机器之间的实际带宽。
  4. 写一个 100 行的 pandas 脚本，把一份 `ros2 bag` 导出的 CSV 做成 3 张图。
  5. 在一个已有 ROS 2 包里改一个参数、加一行日志，`colcon build --packages-select` 通过并跑起来。

### Phase 2 · 机器人软件栈（第 4–7 周）

- **目标**：能独立搭一套最小系统（1 个硬件接口 + 1 个关节轨迹控制器 + 仿真），能解释任何一次「收不到数据」。
- **主线**：3.2.1 ROS 2 核心 → 3.2.2 ros2_control → 3.2.3 工具链 → 3.2.4 仿真 → 3.2.5 Nav2/MoveIt2。
- **过关自测**：
  1. 说出 RELIABLE/BEST_EFFORT、TRANSIENT_LOCAL/VOLATILE 四象限的组合规则，并解释「发布者 BEST_EFFORT、订阅者 RELIABLE 为什么会不通」。
  2. 用 `tf2_tools view_frames` 导出一棵树，定位一次「TF 断链 / 时间戳超前」故障。
  3. 用 `ros2 bag record` 录一段异常数据，离线 `play --clock` 复现，并说明怎么让仿真时间与节点时间一致。
  4. 用 `ros2_control` 的 mock 组件跑通 `joint_state_broadcaster` + `joint_trajectory_controller`，再换成一个自己写的硬件接口。
  5. 在 Gazebo（新版本）或 MuJoCo 里搭一个 6 轴或差速底盘，能从 URDF/xacro 加载并接收指令。

### Phase 3 · 硬件与电气（第 8–12 周）

- **目标**：能和硬件工程师对话不落下风；能独立完成一条 CAN 链路和一条 EtherCAT 链路的联调与抖动评估。
- **主线**：3.3.1 总线 → 3.3.2 执行器 → 3.3.3 标定与时间同步 → 3.3.4 电源与安全 → 3.3.5 仪器。
- **过关自测**：
  1. 用 `vcan0` 虚拟总线 + `candump/cansend/cangen` 完成收发，并读出 error counter 判断 bus-off。
  2. 用 IgH 或 SOEM 让 2 个以上从站进 OP 态，打开 DC，读出 `0x092c` 系统时间差并给出抖动数值。
  3. 说清电流环/速度环/位置环的带宽关系，解释「为什么位置环必须套在速度环外面」，并能用上位机改三环增益观察阶跃响应。
  4. 完成一次相机内参标定（棋盘格/AprilGrid），给出重投影误差；再用 Kalibr 或 easy_handeye2 做一次手眼标定并做精度验证。
  5. 画出一台设备的急停/使能/抱闸/限位安全回路图，说明断线时各自落到什么状态（fail-safe 原则）。
  6. 用示波器抓 CAN 差分波形和电源纹波，算出位时间与 120Ω 终端电阻是否符合预期。

### Phase 4 · 部署与性能（第 13–15 周）

- **目标**：能在 Jetson 上把「帧率不够 / 延迟抖动大」问题拆成可度量的几段，并逐段优化。
- **主线**：3.4 全部。
- **过关自测**：
  1. 用 `tegrastats`/`jtop` 说清当前 CPU/GPU/内存/功耗模式瓶颈在哪。
  2. 用 `trtexec` 导出 ONNX→engine，对比 FP32/FP16/INT8 的延迟与精度，量化前先做校准集。
  3. 做一次端到端打点：图像采集时间戳 → 推理完成 → 控制指令发出，画出 P50/P95/P99。
  4. 配好 PREEMPT_RT 或至少 isolcpus + `chrt` + 网卡中断绑核，用 `cyclictest` 给出优化前后的最大延迟。

### Phase 5 · 体系化（第 16 周起，长期）

- **目标**：把个人经验变成团队资产：可执行的 Runbook、可检索的故障知识库、可审计的发布流程、能过评审的安全文档。
- **主线**：3.5 全部 + 第 5 章方法论工具箱。
- **过关自测**：
  1. 写一份「新机 30 分钟上线」Runbook，让没做过的人照着能跑通。
  2. 完成一次真实故障的 Postmortem（含时间线、根因、5Why、行动项、责任人与截止时间）。
  3. 画出固件/软件版本矩阵，说清每个组合的兼容性结论与验证方式。
  4. 设计一套 A/B 分区 OTA：签名校验、断电恢复、失败自动回退、回滚验证。
  5. 对照 ISO 10218-1/-2:2025 与 ISO/TS 15066（已并入），列出你的产品的适用条款与差距清单。

---

## 3. 分模块资料索引

> 每小节格式：**核心资料表** + **实操清单**。表内「用途」列是给你的取舍建议，不要全都通读。

### 3.1 操作系统与工程基础

#### 3.1.1 Linux（Ubuntu 20.04/22.04）系统、服务与排障

| 资料                                                                                                                                   | 类型    | 用途                                                                   |
| ------------------------------------------------------------------------------------------------------------------------------------ | ----- | -------------------------------------------------------------------- |
| [Ubuntu Server 官方文档](https://documentation.ubuntu.com/server/)                                                                       | 文档    | `[参考]` 网络、存储、服务管理的基线                                                 |
| [systemd 手册（freedesktop man pages）](https://www.freedesktop.org/software/systemd/man/latest/)                                        | 文档    | `[必读][参考]` `systemd.service` / `systemd.exec` / `systemd.unit` 三篇必看  |
| [systemd for Administrators（0pointer 系列）](https://0pointer.de/blog/projects/systemd-for-admins-1.html)                               | 博客    | `[必读]` 作者是 systemd 主创，讲清设计动机，比 man 好懂                                |
| [Writing udev rules（reactivated.net）](https://reactivated.net/writing_udev_rules.html)                                               | 文档    | `[必读][实操]` udev 规则的权威入门，串口/相机固定设备名靠它                                 |
| [ip(8) 手册](https://man7.org/linux/man-pages/man8/ip.8.html) · [iproute2 源码与示例](https://www.kernel.org/pub/linux/utils/net/iproute2/) | 手册    | `[参考]` `ip -s link`、`ip -details link show`；`ss -tulpen`、`man tc` 同理 |
| [Bash 参考手册（man7）](https://man7.org/linux/man-pages/man1/bash.1.html)                                                                 | 手册    | `[参考]` 语法细节（参数展开、`set -o`、trap）查这里，比搜博客可靠                            |
| [tcpdump 官网](https://www.tcpdump.org/) + [Wireshark 文档](https://www.wireshark.org/docs/)                                             | 工具    | `[实操]` 抓包与解码，配合 Wireshark 看 pcap                                     |
| [iperf3（ESnet）](https://software.es.net/iperf/)                                                                                      | 工具    | `[实操]` 带宽/丢包/抖动测试                                                    |
| [Linux Performance（Brendan Gregg 工具图谱）](https://www.brendangregg.com/linuxperf.html)                                                 | 资料    | `[参考]` 排查卡顿/占用的总地图                                                   |
| [OSTEP：Operating Systems: Three Easy Pieces](https://ostep.org/)                                                                     | 书（免费） | `[书]` 进程/调度/内存/文件系统，只读并发与调度两章即可                                      |
| [Linux 命令行的艺术 / linuxcommand.org](https://linuxcommand.org/)                                                                         | 教程    | `[中文可选]` Shell 基本功补漏                                                 |

**实操清单**

- 把 4 个常用动作脚本化：`dev_init.sh`（建 udev 规则、加 dialout 用户组、开内核模块）、`net_check.sh`、`log_collect.sh`（一键打包 journal + dmesg + 关键配置）、`bag_clean.sh`。
- 在 Ubuntu 22.04 上从零写一个 systemd service（`Restart=on-failure`、`RestartSec=2`、`StandardOutput=journal`、`Environment=`、`LimitMEMLOCK=infinity`），并验证崩溃后自动拉起。
- 用 `socat -d -d pty,raw,echo=0 pty,raw,echo=0` 造一对虚拟串口，测试你的串口解析代码在「断线重连」「粘包」「半包」下的表现。

#### 3.1.2 Python（SDK 调用、自动化测试、日志解析、pandas）

| 资料                                                                                                                                             | 类型    | 用途                                      |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | ----- | --------------------------------------- |
| [Python 官方教程](https://docs.python.org/zh-cn/3/tutorial/)                                                                                       | 文档    | `[中文]` 补齐类型注解、上下文管理器、dataclass          |
| [pandas 官方 User Guide](https://pandas.pydata.org/docs/user_guide/index.html) + [10 分钟入门](https://pandas.pydata.org/docs/user_guide/10min.html) | 文档    | `[必读][实操]` 时间序列重采样、groupby、rolling      |
| [Python for Data Analysis（Wes McKinney，免费在线）](https://wesmckinney.com/book/)                                                                   | 书（免费） | `[书]` pandas 作者写的，比任何二手中文教程准确           |
| [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/)                                                                   | 教程    | `[实操]` 文件批量处理、正则、Excel 自动化              |
| [pytest 官方文档](https://docs.pytest.org/)                                                                                                        | 文档    | `[必读][实操]` fixture、参数化、`--junitxml` 出报告 |
| [python-can](https://python-can.readthedocs.io/) / [cantools](https://github.com/cantools/cantools)                                            | 工具    | `[实操]` DBC 解码、CAN 日志解析，机器人日志分析高频用       |
| [paramiko](https://www.paramiko.org/) / [pyserial](https://pyserial.readthedocs.io/)                                                           | 工具    | 远程执行与串口 SDK 调用的常用库                      |
| [Ruff](https://docs.astral.sh/ruff/) + [pre-commit](https://pre-commit.com/)                                                                   | 工具    | `[实操]` 代码规范自动化，团队协作门槛最低的工程化             |

**实操清单**

- 把「一台上位机/驱动器」的 SDK 调用封装成一个类：连接、超时重试、异常码翻译表、结构化日志（JSON lines）。
- 写一个 pytest 用例集，对 ROS 2 节点做冒烟测试（起 launch → 等话题出现 → 校验值 → 关停）。
- 用 pandas 处理 `candump -L` 日志：算帧率、周期抖动（相邻时间差标准差）、丢帧（序号跳变）。

#### 3.1.3 C++（能读能改）与构建系统

| 资料                                                                                                                                            | 类型 | 用途                                                                        |
| --------------------------------------------------------------------------------------------------------------------------------------------- | -- | ------------------------------------------------------------------------- |
| [learncpp.com](https://www.learncpp.com/)                                                                                                     | 教程 | `[必读]` 只读到「类与继承 + STL 容器 + 智能指针」即可读懂 ROS 2 源码                             |
| [cppreference](https://en.cppreference.com/w/)                                                                                                | 手册 | `[参考]` 查语法与标准库，不要通读                                                       |
| [CMake 官方 Tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html) + [Modern CMake](https://cliutils.gitlab.io/modern-cmake/) | 文档 | `[必读]` `target_link_libraries` 的 PUBLIC/PRIVATE、`find_package`、install 规则 |
| [colcon 官方教程](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Colcon-Tutorial.html)                                         | 文档 | `[实操]` `--packages-select`、`--symlink-install`、`--cmake-args`             |
| [ROS 2 代码风格与 C++ 特性使用规范](https://docs.ros.org/en/jazzy/The-ROS2-Project/Contributing/Code-Style-Language-Versions.html)                       | 文档 | `[参考]` 读源码时理解为什么这么写                                                       |
| [ROS 2 设计文档](https://design.ros2.org/)                                                                                                        | 文档 | `[必读]` 理解执行器（executor）、回调组、生命周期节点的设计意图                                    |
| 《C++ Primer》第 5 版 / 《Effective Modern C++》                                                                                                    | 书  | `[书]` 前者当字典，后者读 `unique_ptr`、移动语义、lambda 几章                               |

**实操清单**

- 改一个真实的 ROS 2 C++ 节点：加一个参数（声明、读取、动态回调）、加一个发布者、把日志改成 `RCLCPP_DEBUG` 分级。
- 用 `colcon build --packages-select <pkg> --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release`，并解释 `--symlink-install` 解决了什么痛点。
- 读 `ros2/demos` 里的 `composition` 与 `executor` 示例，说清「单线程 vs 多线程执行器 + 互斥回调组」对控制循环的影响。

#### 3.1.4 Git / Docker / Shell

| 资料                                                                                                                                | 类型    | 用途                                                       |
| --------------------------------------------------------------------------------------------------------------------------------- | ----- | -------------------------------------------------------- |
| [Pro Git（中文版）](https://git-scm.com/book/zh/v2)                                                                                    | 书（免费） | `[中文][必读]` 第 3 章分支、第 6 章 GitHub 协作、第 7 章 reset/rebase 原理 |
| [Git 官方：submodule](https://git-scm.com/docs/git-submodule)                                                                        | 文档    | `[实操]` 子模块固定 commit 的特性，正是固件/驱动版本锁定的天然工具                 |
| [Learn Git Branching](https://learngitbranching.js.org/?locale=zh_CN)                                                             | 交互练习  | `[中文][实操]` 20 分钟把 rebase/cherry-pick 练成肌肉记忆              |
| [语义化版本 2.0.0（中文）](https://semver.org/lang/zh-CN/) + [Conventional Commits](https://www.conventionalcommits.org/zh-hans/v1.0.0/)   | 规范    | `[必读]` tag 发版与自动生成 changelog 的基础                         |
| [Docker 官方 Get Started](https://docs.docker.com/get-started/) + [《Docker — 从入门到实践》（中文）](https://yeasy.gitbook.io/docker_practice) | 文档/书  | `[中文]` 镜像分层、多阶段构建、`--network host`、`--privileged` 的代价    |
| [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html) + [ShellCheck](https://www.shellcheck.net/)       | 规范/工具 | `[实操]` Shell 脚本写错不报错是常态，静态检查必备                           |
| [Bash 手册](https://www.gnu.org/software/bash/manual/)                                                                              | 文档    | `[参考]` `set -euo pipefail`、数组、陷阱处理                       |

**实操清单**

- 用 Git 子模块管理「驱动 SDK + 你的应用」，演示两种发版：应用 tag、整体 tag，并能一键切回旧版本。
- 写一个多阶段 Dockerfile：builder 阶段编译 ROS 2 包，runtime 阶段只保留依赖，镜像体积压到 1/3 以下；说明为什么 ROS 2 容器里常要 `--network host`（DDS 多播/发现）。
- 用 `docker compose` 起一套「ROS 2 节点 + Foxglove bridge」，并验证数据能出到浏览器。

---


### 3.2 机器人软件栈

#### 3.2.1 ROS 2 核心（Humble / Jazzy）

| 资料                                                                                                                                                 | 类型    | 用途                                                                              |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | ----- | ------------------------------------------------------------------------------- |
| [ROS 2 官方文档（Jazzy）](https://docs.ros.org/en/jazzy/) / [Humble](https://docs.ros.org/en/humble/)                                                    | 文档    | `[必读]` 以你实际用的发行版为准，别混看                                                          |
| [Tutorials 索引](https://docs.ros.org/en/jazzy/Tutorials.html)                                                                                       | 教程    | `[实操]` Beginner 全套 + Intermediate 里的 Composition / QoS / tf2 / rosbag2 / Launch |
| [QoS 设置概念说明](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Quality-of-Service-Settings.html)                                           | 文档    | `[必读]` 兼容性矩阵，排障第一武器                                                             |
| [tf2 教程](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Tf2/Tf2-Main.html)                                                                   | 教程    | `[必读]` 静态广播、时间戳、`lookupTransform` 的异常处理                                         |
| [rosbag2 仓库](https://github.com/ros2/rosbag2)                                                                                                      | 代码/文档 | `[参考]` 录制、回放、切分、格式转换、事件处理器                                                      |
| [ros2/demos 与 ros2/examples](https://github.com/ros2/demos)                                                                                        | 代码    | `[必读]` 所有通信模式的「标准答案」，抄结构比自己猜快                                                   |
| [ROS 2 执行器与回调组设计文档](https://design.ros2.org/)                                                                                                      | 文档    | `[必读]` 理解回调饿死、死锁、优先级问题                                                          |
| [动手学 ROS 2（鱼香ROS，中文在线）](https://fishros.com/d2lros2/)                                                                                              | 教程    | `[中文][视频]` 国内最成体系的免费中文教程，含建模仿真、Nav2、ros2_control、MoveIt2、真机实战                   |
| [古月居 · ROS 2 入门 21 讲](https://www.guyuehome.com/) / [古月学院](https://class.guyuehome.com/)                                                           | 课程    | `[中文][视频]` 视频+图文，适合破冰；配套电子书见 [book.guyuehome.com](https://book.guyuehome.com/)  |
| 《ROS 2 机器人开发：从入门到实践》（桑欣，机械工业出版社 2024，ISBN 9787111758068）                                                                                           | 书     | `[中文][书]` 鱼香ROS 作者著，覆盖建模/仿真/Nav2/真机/进阶（C++ 与 Python 双实现），与在线教程互补                |
| [ROS Discourse](https://discourse.ros.org/) · [Robotics Stack Exchange](https://robotics.stackexchange.com/) · [ROS Index](https://index.ros.org/) | 社区    | `[参考]` 提问前先搜 Discourse；包是否支持某发行版查 Index                                         |

**关键认知（比资料更重要）**

- **QoS 兼容性**：发布者 RELIABLE、订阅者 BEST_EFFORT 可以通；发布者 BEST_EFFORT、订阅者 RELIABLE **不通**。历史深度不匹配不影响连接但会丢旧消息。TRANSIENT_LOCAL 发布者才能给「迟到的订阅者」补发历史（如 map、静态描述）。
- **DDS 发现失败**是「收不到数据」最常见原因：域 ID 不同、多播被防火墙/交换机挡、同一主机多网卡。排查顺序：`ROS_DOMAIN_ID` → `ip link show lo` 多播标志 → 防火墙 → `ros2 multicast send/receive` → RMW 选择。
- **仿真时间**：`use_sim_time:=true` 的节点只认 `/clock`；回放 bag 必须 `--clock`，否则 TF 全部报「extrapolation into the future/past」。
- **版本陷阱**：ROS 1 Noetic 已 EOL；Gazebo Classic（gazebo11）已于 2025-01 EOL，新项目请用新版 Gazebo（Harmonic/Ionic 系列）或 MuJoCo；Jazzy 对应 Ubuntu 24.04，Humble 对应 22.04。

**实操清单**

- 用 `rqt_graph` + `ros2 topic info -v` 定位一次 QoS 不兼容，并写出最小复现包。
- 写一个带生命周期管理的节点（configure/activate/deactivate），用 `ros2 lifecycle set` 驱动。
- 用 `composition` 把「相机驱动 + 检测节点」放进同一进程，对比进程内零拷贝前后的延迟。
- 触发式录包：不要用「人在现场按 Ctrl+C」的思路。用 rosbag2 的事件处理器（Recorder event handler）或自建 trigger 节点，配合环形缓存，实现「报警前 10s + 后 5s」自动落盘，并保证 `split` 与磁盘配额不会写爆。

#### 3.2.2 ros2_control

| 资料                                                                                                                                                  | 类型 | 用途                                                                                                       |
| --------------------------------------------------------------------------------------------------------------------------------------------------- | -- | -------------------------------------------------------------------------------------------------------- |
| [ros2\_control 官方文档（Jazzy）](https://control.ros.org/jazzy/)                                                                                         | 文档 | `[必读]` 从「Concepts → Hardware Components → Controllers → Controller Manager」顺序读                           |
| [ros2\_control\_demos](https://github.com/ros-controls/ros2_control_demos)                                                                          | 代码 | `[必读][实操]` 从 1 个关节到多接口、GPIO、机器人示例；先跑通再改                                                                  |
| [ros2\_controllers 仓库](https://github.com/ros-controls/ros2_controllers)                                                                            | 代码 | `[参考]` `joint_trajectory_controller`、`joint_state_broadcaster`、`force_torque_sensor_broadcaster` 的参数全在这里 |
| [Hardware Components 编写指南](https://control.ros.org/jazzy/doc/ros2_control/doc/index.html)                                                           | 文档 | `[必读]` `on_init/on_configure/on_activate/read/write` 生命周期与错误处理约定                                         |
| [gz\_ros2\_control](https://github.com/ros-controls/gz_ros2_control) / [mujoco\_ros2\_control](https://github.com/ros-controls/mujoco_ros2_control) | 插件 | `[实操]` 仿真里复用同一套 controller 配置，是「离线复现」的关键                                                                 |
| [Controller Manager 命令行文档](http://control.ros.org/jazzy/doc/ros2_control/controller_manager/doc/userdoc.html)                                       | 文档 | `[参考]` spawner 参数、`--activate-as-group`、`--unload-on-configure-failure`                                  |

**要点**

- 硬件接口 = 三件事：状态接口（position/velocity/effort）、命令接口、以及「什么时候读、什么时候写」。实时循环里禁止动态内存分配、禁止日志刷屏、禁止阻塞 IO。
- `joint_state_broadcaster` 是所有可视化的前提；它没起来，RViz2 里的机器人就是「僵尸」。
- 轨迹控制器的 `state_publish_rate`、`cmd_vel` 超时、`allow_nonzero_velocity_at_trajectory_end` 是最常被现场问题踩到的三个参数。

**实操清单**

- 先用 mock 组件 + 简单 URDF 跑通 `jsb + jtc`，手写一条 `FollowJointTrajectory` goal 观察轨迹执行。
- 再写一个真实硬件接口：CAN 收发走独立线程，`read()` 从环形缓冲取最新状态，`write()` 投入发送队列，绝不阻塞。
- 用 `ros2 control list_hardware_interfaces` 验证 `command_interfaces` 是否为 `available`，并制造一次接口 unavailable 的故障练习定位。

#### 3.2.3 常用工具：RViz2 / rqt / Foxglove Studio / PlotJuggler

| 资料                                                                                                                      | 类型 | 用途                                                                      |
| ----------------------------------------------------------------------------------------------------------------------- | -- | ----------------------------------------------------------------------- |
| [Foxglove 文档](https://docs.foxglove.dev/)                                                                               | 文档 | `[必读][实操]` 布局（Layout）、3D 面板、原始消息查看、与 `foxglove_bridge` 联用               |
| [PlotJuggler 仓库与文档](https://github.com/facontidavide/PlotJuggler)                                                       | 工具 | `[必读][实操]` 时序曲线分析神器，支持 ROS 2 topic 实时与 bag 离线；配合 `ros2 bag` 定位「什么时候开始抖」 |
| [PlotJuggler 仓库](https://github.com/facontidavide/PlotJuggler)（README 里有插件说明与 transform 编辑器用法）                          | 代码 | `[参考]` 做时间对齐、把 `/joint_states` 拆成多轴曲线、写 Lua 变换                          |
| [rqt 仓库](https://github.com/ros-visualization/rqt) 与 `rqt_plot` / `rqt_console` / `rqt_graph` / `rqt_reconfigure`       | 工具 | `[实操]` 动态改参、看日志级别、看计算图                                                  |
| [RViz2 用户指南（ROS 2 文档内）](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/RViz/RViz-User-Guide/RViz-User-Guide.html) | 文档 | `[参考]` Display 配置、Fixed Frame 报错的含义                                     |

**实操清单**：把「一次现场异常」的 bag 用 PlotJuggler 打开，画出「指令 vs 实际位置误差」「总线周期抖动」「控制周期抖动」三条曲线，找出第一个偏离时刻。这是从「猜」到「证」的分水岭。

#### 3.2.4 仿真：Gazebo / MuJoCo

| 资料                                                                                                  | 类型  | 用途                                                                                               |
| --------------------------------------------------------------------------------------------------- | --- | ------------------------------------------------------------------------------------------------ |
| [Gazebo 官方文档（新 Gazebo）](https://gazebosim.org/docs)                                                 | 文档  | `[必读]` 选与你 ROS 版本匹配的 Gazebo 发行版（Humble→Fortress/Garden 起，Jazzy→Harmonic）；注意 Gazebo Classic 已 EOL |
| [ros\_gz 仓库](https://github.com/gazebosim/ros_gz)                                                   | 代码  | `[实操]` `ros_gz_bridge` 话题桥接、`gz sim` 启动参数                                                        |
| [MuJoCo 文档](https://mujoco.readthedocs.io/en/stable/)                                               | 文档  | `[必读]` 接触力学、执行器模型、`mjcf` 与 URDF 的差异                                                              |
| [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie)                             | 模型库 | `[实操]` 现成的机械臂/足式模型，直接当参考                                                                         |
| [mujoco\_ros2\_control](https://github.com/ros-controls/mujoco_ros2_control)                        | 插件  | `[实操]` 用同一套 ros2_control 配置跑 MuJoCo，最省事的「仿真回归」方案                                                 |
| [urdf/xacro 教程（ROS 2 文档）](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/URDF/URDF-Main.html) | 教程  | `[必读]` 建模是一切仿真的前提                                                                                |

**为什么值得投入**：仿真不是为了「好看」，而是为了两件事——(1) 现场问题离线复现（把 bag 里的指令喂给仿真，复现控制异常）；(2) 回归验证（改控制器/改参数后自动跑一遍）。所以仿真模型的第一标准是「和真机的惯量、摩擦、延迟对得上」，不是「长得像」。

#### 3.2.5 上层：Nav2 / MoveIt2

| 资料                                                                                                                                                                                         | 类型 | 用途                                                                                |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -- | --------------------------------------------------------------------------------- |
| [Nav2 官方文档](https://docs.nav2.org/)                                                                                                                                                        | 文档 | `[必读]` 概念、配置指南、行为树、`nav2_bringup`                                                 |
| [Nav2 · 导航概念](https://docs.nav2.org/rolling/getting_started/navigation_concepts/) · [首次机器人配置指南](https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/) | 文档 | `[必读]` 先把概念和「新机器人从零配置」这条路径读一遍，能省掉大量试错                                             |
| [Nav2 · 调参指南（Tuning Guide）](https://docs.nav2.org/rolling/configuration_and_development/tuning_guide/index.html)                                                                           | 文档 | `[必读][实操]` costmap 膨胀、controller 选择、恢复行为；`[注意]` 路径随版本变动，若 404 从 docs.nav2.org 首页进 |
| [Nav2 · 配置与开发索引](https://docs.nav2.org/rolling/configuration_and_development/)                                                                                                             | 文档 | `[参考]` 里面对应你所用发行版的子路径，注意 URL 里的版本段                                                |
| [MoveIt 2 文档与教程](https://moveit.picknik.ai/)                                                                                                                                               | 文档 | `[必读]` Setup Assistant、规划组、`moveit_controllers` 与 ros2_control 对接                 |
| [MoveIt 2 示例仓库](https://github.com/moveit/moveit2_tutorials)                                                                                                                               | 代码 | `[实操]` 从 panda 示例改起最快                                                             |

**调参顺序经验**：先保证 TF/里程计可信 → 再调局部代价地图与控制器（能否稳定到点）→ 再调全局规划器与恢复行为 → 最后才动定位（AMCL/SLAM）。顺序反了会陷入「越调越乱」。

---

### 3.3 硬件与电气

#### 3.3.1 总线：CAN / CAN-FD / RS485

| 资料                                                                                                                                                                                     | 类型 | 用途                                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -- | ------------------------------------------------------------------- |
| [Linux 内核 SocketCAN 文档](https://docs.kernel.org/networking/can.html)                                                                                                                   | 文档 | `[必读]` 接口配置、RAW 套接字、错误帧、`CAN_RAW_ERR_FILTER`                        |
| [can-utils 仓库](https://github.com/linux-can/can-utils)                                                                                                                                 | 工具 | `[必读][实操]` `candump/cansend/cangen/canplayer/cansniffer/canbusload` |
| [can-utils 中文详解（鲲弘电子文档中心）](https://docs.kunhong-elec.com/zh/tutorials/can/SocketCAN/can-utils.html)                                                                                    | 文档 | `[中文][实操]` 每个工具的参数讲得比 man 清楚，含 CAN FD 示例                            |
| [CSS Electronics · CAN bus 入门](https://www.csselectronics.com/pages/can-bus-simple-intro-tutorial) 与 [CAN FD 专题](https://www.csselectronics.com/pages/can-fd-flexible-data-rate-intro) | 教程 | `[必读]` 物理层、仲裁、位定时、采样点，图多易懂                                          |
| [python-can](https://python-can.readthedocs.io/) · [cantools](https://github.com/cantools/cantools)                                                                                    | 工具 | `[实操]` DBC 解析、自动化测试、日志转 CSV                                         |
| SocketCAN 官方 `vcan` 虚拟化                                                                                                                                                                | 手册 | `[实操]` 无硬件也能练全套命令                                                   |

**实操清单**

- 在无硬件环境练 `vcan0` 全套；有硬件后练 `ip link set can0 up type can bitrate 1000000`、`... dbitrate 5000000 fd on`、`ip -details -statistics link show can0` 读 error counter。
- 造三种故障并解释现象：(1) 终端电阻缺失 → 反射/错误帧增多；(2) 波特率不匹配 → 大量错误帧/无法通信；(3) 只接 CANH 不接 CANL → 完全无法仲裁。
- 写一个 CAN 压力测试：`cangen -g 0` 打满 + `canbusload` 看负载百分比，再评估你的控制周期是否还有余量。

#### 3.3.2 EtherCAT：从站扫描、DC 同步、抖动排查

| 资料                                                                                                                             | 类型 | 用途                                                 |
| ------------------------------------------------------------------------------------------------------------------------------ | -- | -------------------------------------------------- |
| [EtherCAT Technology Group（ETG）](https://ethercat.org/)                                                                        | 官方 | `[参考]` 规范、一致性测试、行业资料入口                             |
| [Beckhoff InfoSys](https://infosys.beckhoff.com/)                                                                              | 文档 | `[必读]` 从站对象字典、CoE/PDO 映射、Distributed Clocks 原理讲得最细 |
| [IgH EtherCAT Master 官方文档](https://docs.etherlab.org/)（[1.6 PDF](https://docs.etherlab.org/ethercat/1.6/pdf/ethercat_doc.pdf)） | 文档 | `[必读]` 第 3 章 DC（偏移补偿、漂移补偿、传输延迟）是理解「为什么抖」的根         |
| [SOEM（Simple Open EtherCAT Master）](https://github.com/OpenEtherCATsociety/SOEM)                                               | 代码 | `[实操]` 用户态、上手快，适合原型与诊断工具                           |
| [IgH EtherCAT 详解系列（wsg1100 博客园）](https://www.cnblogs.com/wsg1100)                                                              | 博客 | `[中文][实操]` 从环境搭建到 DC 配置、API 用法逐步讲，含时序测量输出解读        |
| [IgH 1.5.2 文档（官网下载）](https://etherlab.org/download/ethercat/ethercat-1.5.2.tar.bz2)                                            | 文档 | `[参考]` 国内大量项目仍跑 1.5.x，寄存器说明通用                      |

**核心概念（必须能讲清）**

- 状态机：`INIT → PRE-OP → SAFE-OP → OP`；卡在 PRE-OP 多为 ESI/PDO 映射或 SM 配置问题；卡在 SAFE-OP 多为 SM 看门狗或输出未使能。
- **WKC（Working Counter）**&#x662F;通信是否成功的唯一判据，不匹配必须立刻安全回退。
- DC：主站计算偏移、从站漂移补偿、传输延迟测量三步；验证看从站 `0x092c` 系统时间差（ns 级）。Sync0 是周期触发，多个从站 Shift 之和必须小于周期，否则踩周期边界导致抖动爆炸。
- 抖动三来源：主站调度（需 RT + 绑核）、网卡中断（需隔离/专用驱动）、总线拓扑与时序（需 DC 配置正确）。

**实操清单**

- `ethercat master` / `ethercat slaves -v` / `ethercat pdos` / `ethercat sdos` 看拓扑与对象字典；`ethercat reg_read -p4 -tsm32 0x92c` 周期读系统时间差。
- 用 `dc_user`/`ec_sample` 示例改出「1kHz 周期 + 每周期打点」的程序，用 `MEASURE_TIMING` 类统计输出 period/exec/latency，画出分布。
- 故意不绑核、不开 RT，先测一版抖动，再开 RT + isolcpus + IRQ 亲和，对比数据并写结论。

#### 3.3.3 执行器：驱动器调试、三环、MIT 模式、报错定位

| 资料                                                  | 类型 | 用途                                           |
| --------------------------------------------------- | -- | -------------------------------------------- |
| [ODrive 文档](https://docs.odrive.com/)               | 文档 | `[实操]` 电流环带宽、编码器校准、参数整定流程，是理解 FOC 的最佳免费教材    |
| [SimpleFOC 文档](https://docs.simplefoc.com/)         | 文档 | `[实操]` 从原理到代码，力矩/速度/位置三环实现清晰                 |
| [moteus / mjbots 文档](https://mjbots.com/)（配合 mjlib） | 文档 | `[参考]` 面向机器人关节的 MIT 模式（位置-速度-力矩混合）实现与调试经验    |
| 各厂家驱动器手册与「报错码表」                                     | 手册 | `[必读]` 现场 90% 的问题靠错误码 + 手册定位，务必把错误码整理成自己的速查表 |

**核心概念**

- 三环由内到外：电流环（力矩，带宽最高，通常 kHz 级）→ 速度环 → 位置环。外环带宽必须显著低于内环，否则振荡。
- **MIT 模式**：一条指令里混合目标位置、速度、力矩/前馈与刚度/阻尼增益（`kp`、`kd`），本质是「PD + 前馈」的关节级阻抗控制，调试要点是先让 `kd` 足够抑制振荡，再逐步加 `kp`。
- 报错定位四步：读原始错误码 → 查手册含义 → 判断是「配置/通信/硬件/逻辑」哪类 → 复现（能否稳定复现决定优先级）。

**实操清单**

- 做一张驱动器错误码速查表（Excel 或 md），含：码值、含义、可能原因、现场处理动作、是否需断电。
- 用阶跃指令观察「电流环/速度环/位置环」响应，记录超调、稳态误差、振荡频率，理解增益与带宽的关系。

#### 3.3.4 传感与标定

| 资料                                                                                                                             | 类型 | 用途                                                    |
| ------------------------------------------------------------------------------------------------------------------------------ | -- | ----------------------------------------------------- |
| [Kalibr 官方 Wiki](https://github.com/ethz-asl/kalibr/wiki)                                                                      | 文档 | `[必读]` 多相机、相机-IMU、卷帘快门、时间偏移估计的理论与用法                   |
| [kalibr-ros2（ROS 2 移植）](https://github.com/ShijiaPeng03/kalibr-ros2)                                                           | 代码 | `[实操]` 在 ROS 2 环境跑 Kalibr 的实践文档（含 IMU yaml、bag 转换）    |
| [allan\_variance\_ros](https://github.com/ori-drs/allan_variance_ros) · [imu\_utils](https://github.com/gaowenliang/imu_utils) | 工具 | `[实操]` 静置采数据估 IMU 噪声密度与随机游走，Kalibr 的必需输入              |
| [OpenCV 相机标定教程](https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html)                                               | 教程 | `[实操]` 棋盘格内参、畸变模型、重投影误差                               |
| [image\_pipeline（camera\_calibration）](https://github.com/ros-perception/image_pipeline)                                       | 工具 | `[实操]` ROS 2 里的 `cameracalibrator`，比 OpenCV 脚本更贴近实战   |
| [easy\_handeye2（ROS 2 手眼标定）](https://github.com/marcoesposito1988/easy_handeye2)                                               | 工具 | `[必读][实操]` eye-in-hand / eye-on-base 两种模式、采样质量要点、精度评估 |
| [linuxptp](https://linuxptp.nwtime.org/) + [Linux 内核时间戳文档](https://docs.kernel.org/networking/timestamping.html)               | 文档 | `[必读]` `ptp4l`/`phc2sys`/`pmc`，gPTP（802.1AS）配置与验证     |
| [ROS 2 时钟与时间设计](https://design.ros2.org/articles/clock_and_time.html)                                                          | 文档 | `[必读]` 节点时间来源、`use_sim_time` 语义，理解「对时」和「打时间戳」是两件事     |
| 激光雷达/相机厂家 ROS 2 驱动仓库                                                                                                           | 代码 | `[实操]` 确认驱动是否支持硬件时间戳（这是对时效果的上限）                       |

**标定经验（比资料更值钱）**

- 相机内参：标定板要覆盖画面各区域（尤其边角，畸变主要在那里），姿态要有倾斜，别只正面平移；关注重投影误差而不是「看起来准」。
- 手眼标定：**旋转激励**远比平移重要——绕各轴正反大角度旋转，样本旋转分布越散越稳；每个样本都要稳定识别到标定板；标定后必须用 evaluate 做误差验证，并与抓取精度要求对比。
- 关节零位：机械零位、编码器零位、软件零位是三回事，必须定义清楚并在文档里写死；零位标定要有「可重复的基准工装」。
- 时间同步：分层——硬件层 PTP/gPTP 对齐时钟，驱动层用硬件时间戳，应用层统一用同一时钟源；只在应用层「取收到的时间」是伪同步，抖动会淹没精度。验证方法：拍手或打光脉冲同时进相机与 IMU，看时间差分布。

#### 3.3.5 电源、安全回路与仪器

| 资料                                                                                                     | 类型 | 用途                                           |
| ------------------------------------------------------------------------------------------------------ | -- | -------------------------------------------- |
| [Battery University](https://www.batteryuniversity.com/)                                               | 资料 | `[必读]` 锂电池充放电、温度、循环寿命、衰减机制                   |
| [UNECE · 危险货物试验和标准手册](https://unece.org/transport/dangerous-goods/manual-tests-and-criteria)（第 38.3 节） | 规范 | `[参考]` UN38.3 测试项（T1–T8）原文                   |
| [GB 标准全文公开系统](https://openstd.samr.gov.cn/bzgk/gb/)                                                    | 规范 | `[中文]` 查电池、机械/电气安全的国标（GB 31241、GB/T 11291 等） |
| 示波器厂商入门手册（Tektronix《XYZs of Oscilloscopes》/ Keysight 同类资料）                                             | 手册 | `[必读]` 探头补偿、带宽、采样率、触发、差分测量、接地安全              |
| 万用表/钳形表厂家安全等级说明（CAT 等级）                                                                                | 手册 | `[参考]` 测量高压/大电流前先搞清仪表等级                      |

**安全回路设计原则（必须内化）**

- **失效导向安全（fail-safe）**：断线 = 急停。所以急停用常闭触点、使能回路串接、抱闸「失电抱闸」。
- 使能（enable）≠ 上电；急停必须真正切断动力（或触发 STO），不能只发软件指令。
- 限位：硬限位（开关）+ 软限位（编码器/参数）+ 机械限位（挡块）三重，任何一重失效都不应导致损机。
- 上电时序与下电时序要写进 Runbook：谁是主电源、谁是逻辑电源、掉电时执行器如何收尾（是否先抱闸再断使能）。
- 现场电控柜检查要点：急停回路、使能回路、抱闸供电、温升与散热、电压跌落（大电流启动瞬间的母线跌落是否触发欠压保护）。

**实操清单**：用示波器做三件事——(1) 测 CANH/CANL 差分波形（隐性/显性电平、边沿、位时间）；(2) 测 24V 母线纹波与电机启动时的跌落；(3) 测抱闸动作时的电流尖峰与地弹。三项做完，你对「电气噪声导致通信异常」会有质的感觉。

---

### 3.4 部署与性能优化（Jetson / TensorRT / 实时性）

| 资料                                                                                                                                                                                                       | 类型    | 用途                                                                         |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- | -------------------------------------------------------------------------- |
| [NVIDIA Jetson 文档](https://docs.nvidia.com/jetson/) + [JetPack 下载](https://developer.nvidia.com/embedded/jetpack)                                                                                        | 文档    | `[必读]` 版本对应关系（JetPack 版本 ↔ L4T ↔ CUDA ↔ Ubuntu）、刷机                         |
| [Jetson AI Lab](https://www.jetson-ai-lab.com/)                                                                                                                                                          | 教程    | `[实操]` 预编译 wheel、容器镜像、`jetson-containers`，省掉大量编译时间                         |
| [jetson-stats（jtop）](https://github.com/rbonghi/jetson_stats)                                                                                                                                            | 工具    | `[必读][实操]` 功耗模式、频率、温度、GPU 利用率一屏看完                                          |
| [TensorRT 文档](https://docs.nvidia.com/deeplearning/tensorrt/)                                                                                                                                            | 文档    | `[必读]` `trtexec`、动态形状、FP16/INT8、CUDA Graph、DLA                             |
| [ONNX Runtime 文档](https://onnxruntime.ai/docs/)                                                                                                                                                          | 文档    | `[参考]` 跨平台部署与 Execution Provider 选择                                        |
| [Ubuntu Real-time](https://ubuntu.com/real-time) · [PREEMPT\_RT 内核文档](https://docs.kernel.org/scheduler/sched-rt-group.html) · [rt-tests 源码](https://git.kernel.org/pub/scm/utils/rt-tests/rt-tests.git) | 文档/工具 | `[必读]` RT 内核获取方式（新版主线已合入 PREEMPT_RT，需内核开 `CONFIG_PREEMPT_RT`）、`cyclictest` |
| [perf 与火焰图（Brendan Gregg）](https://www.brendangregg.com/perf.html) · [Linux 性能工具图谱](https://www.brendangregg.com/linuxperf.html)                                                                         | 资料    | `[参考]` CPU 热点分析，样板命令都在页面上                                                  |

**性能优化方法论（顺序不能乱）**

1. **先量**：`tegrastats --interval 1000` / `jtop` 看三件事——在不在最大性能模式（`nvpmodel`）、是否降频（温度/功耗墙）、瓶颈在 CPU 还是 GPU 还是 Memory。
2. **再拆**：端到端延迟 = 采集 + 传输 + 预处理 + 推理 + 后处理 + 发布。逐段打点（用同一时钟源），画 P50/P95/P99，不要只看平均值。
3. **后优化**，按性价比排序：
   - 形状固定 + FP16（最省事，通常 1.5–2×）；
   - INT8（需校准集，收益大但有精度风险，必须逐类验证）；
   - CUDA Graph / 多流（减少 launch 开销，适合小模型高频）；
   - 降低输入分辨率或裁剪 ROI（收益最大，但要评估对任务指标的影响）；
   - 零拷贝：相机到 GPU 的 DMA、进程内共享内存。
4. **实时性**：隔离 CPU（`isolcpus` / cgroup cpuset）、关键线程 `SCHED_FIFO` + `mlockall`、网卡 IRQ 绑到非实时核、关闭省电/调频（`jetson_clocks`）。用 `cyclictest -p 80 -i 1000 -D 60s` 报最大延迟，而不是只看平均。
5. **验证**：优化前后同一负载、同一输入集、同一测量脚本，结论才成立。

**常见坑**

- Jetson 上 `TensorRT` 版本随 JetPack 绑定，`trtexec` 生成的 engine **不可跨设备/跨版本迁移**，交付物必须是「模型 + 构建脚本」而不是只给 engine。
- INT8 校准集必须来自真实部署分布；用 COCO 图校准、现场是低照度红外，掉点会很惨。
- PREEMPT_RT 不是万灵药：用户态优先级反转、页错误、内存分配、日志输出才是抖动主因，先把这些干掉再谈 RT。

---

### 3.5 运维体系与规范

#### 3.5.1 监控与可观测性（Prometheus + Grafana + 现场诊断）

| 资料                                                                                                                    | 类型 | 用途                                                           |
| --------------------------------------------------------------------------------------------------------------------- | -- | ------------------------------------------------------------ |
| [Prometheus 官方文档](https://prometheus.io/docs/introduction/overview/)                                                  | 文档 | `[必读]` 数据模型、PromQL、抓取配置、`node_exporter`、`textfile` collector |
| [Grafana 文档](https://grafana.com/docs/)                                                                               | 文档 | `[必读]` 数据源、面板、告警规则、变量与模板                                     |
| [ROS 2 diagnostics（diagnostic\_updater）](https://github.com/ros/diagnostics/tree/ros2)                                | 工具 | `[必读][实操]` 节点健康、话题订阅频率/延迟诊断，输出 `/diagnostics`                |
| [ros2 doctor](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Getting-Started-With-Ros2doctor.html) | 工具 | `[实操]` 一键体检（网络、RMW、平台）                                       |
| [foxglove\_bridge](https://github.com/foxglove/ros-foxglove-bridge)                                                   | 工具 | `[实操]` 远程可视化与现场数据回传                                          |

**监控落地思路（机器人场景与 Web 不同）**

- 三类指标要分清：**资源类**（CPU/GPU/内存/温度/磁盘/网络）、**业务类**（控制周期抖动、话题频率、延迟、队列溢出、错误码计数）、**状态类**（模式、使能、急停、电量、故障码）。
- 机器人常无固定网络：用「边缘聚合 + 断网缓存 + 恢复补传」架构；采集端用 `textfile` collector 把 ROS 侧指标写成文件，避免给实时线程加负担。
- **订阅诊断**优先于资源监控：`joint_states` 频率掉了比 CPU 高 20% 更致命。做法：每个关键话题挂一个 watchdog 节点，统计「最近 N 秒收到多少条、最大间隔」，超阈值写指标 + 触发录包 + 告警。
- 告警要「可执行」：每条告警必须对应一条 Runbook 链接，否则会训练出「告警疲劳」。

#### 3.5.2 版本与发布（版本矩阵、配置管理、灰度、OTA、回滚）

| 资料                                                                                                          | 类型    | 用途                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----- | -------------------------------------------------- |
| [RAUC（A/B 分区 OTA）](https://rauc.io/)                                                                        | 工具/文档 | `[必读]` bundle 签名、slot 切换、`rauc status`/`mark`、断电恢复 |
| [SWUpdate](https://sbabic.github.io/swupdate/)                                                              | 工具    | `[参考]` 嵌入式常见方案，支持双分区与回滚                            |
| [Mender](https://mender.io/)                                                                                | 平台    | `[参考]` 商业化的 OTA 平台方案，看它的设计文档也有价值                   |
| [OSTree](https://ostreedev.github.io/ostree/)                                                               | 工具    | `[参考]` 原子化文件系统更新（内容寻址）                             |
| [U-Boot 文档](https://docs.u-boot.org/)（环境变量、`bootcount`、双分区启动）                                               | 文档    | `[参考]` A/B 启动的底层机制                                 |
| [语义化版本（中文）](https://semver.org/lang/zh-CN/) · [Git tag 与 submodule](https://git-scm.com/docs/git-submodule) | 规范    | `[中文]` 版本号规则与依赖锁定                                  |

**版本矩阵要包含的维度**：硬件版本（PCB rev / 关节型号 / 传感器型号）、固件版本（驱动器、BMS、MCU、相机）、软件版本（ROS 2 发行版、驱动包、算法包、容器镜像 tag）、配置版本（标定文件、参数 yaml、标定日期）、环境（JetPack/L4T、内核是否 RT）。矩阵里每个组合都要标注「已验证 / 未验证 / 已知问题」。

**OTA 必须回答的五个问题**

1. 升级包完整性：签名 + 哈希校验（不要只做 CRC）。
2. 断电怎么办：写入失败/掉电后仍能启动旧版本（A/B 或 recovery）。
3. 失败怎么回退：启动失败计数 + 自动回滚（`bootcount` + 健康检查）。
4. 无法启动时怎么救：串口/USB 恢复模式，写进 Runbook。
5. 怎么灰度：按设备分组（内测 → 小批量 → 全量），带「暂停/停止扩散」开关。

#### 3.5.3 方法论：分层排查、故障知识库、Runbook、5Why、Postmortem

| 资料                                                                                                                                 | 类型    | 用途                                        |
| ---------------------------------------------------------------------------------------------------------------------------------- | ----- | ----------------------------------------- |
| [Google SRE Book](https://sre.google/sre-book/table-of-contents/) · [SRE Workbook](https://sre.google/workbook/table-of-contents/) | 书（免费） | `[必读][书]` 第 12 章「有效排障」、Postmortem 文化、错误预算 |
| [Google SRE · Postmortem Culture](https://sre.google/sre-book/postmortem-culture/)                                                 | 文章    | `[必读]` 无责复盘（blameless）怎么写、为什么             |
| [PagerDuty Incident Response 文档](https://response.pagerduty.com/)                                                                  | 文档    | `[必读][实操]` 现成的角色分工、时间线模板、复盘模板，可直接抄        |
| [How Complex Systems Fail（Richard Cook）](https://web.mit.edu/2.75/resources/random/How%20Complex%20Systems%20Fail.pdf)             | 论文    | `[必读]` 18 条定律，读完你会重新理解「人为失误」              |
| [Brendan Gregg · USE 方法](https://www.brendangregg.com/usemethod.html)                                                              | 方法    | `[参考]` 资源利用率排查框架（对 CPU/内存/IO/网络通用）        |

**分层排查法（机器人版，建议做成卡片随身带）**

```
第 0 层 现象确认：能不能稳定复现？频率？单机还是批量？上次正常是什么时候、之后改过什么？
第 1 层 供电与安全：电压正常？急停/使能/抱闸状态？保险/断路器？温度？
第 2 层 物理链路：线缆/接头/终端电阻/接地/屏蔽？示波器看波形与纹波？
第 3 层 总线与驱动：CAN/EtherCAT 状态机与错误计数？从站是否在 OP？WKC 对吗？驱动报错码？
第 4 层 中间件：进程活着吗？节点发现了吗？QoS 兼容吗？TF 通吗？时间戳对得上吗？话题频率/延迟正常吗？
第 5 层 应用逻辑：参数对吗？状态机卡在哪？轨迹/规划输入合理吗？日志里第一个 WARN/ERROR 是什么？
第 6 层 算法与数据：模型/标定/数据集是否变更？数值是否漂移？
```

原则：**从下往上、逐层排除，每层都要有「证据」而不是「感觉」**；同一时间只改一个变量。

**5Why 的正确用法**：从「现象」出发连续追问原因，直到落到**可改进的系统因素**（流程/设计/检测缺失），而不是停在「某人疏忽」。示例：位置偏差大 → 为什么？零位标定漂了 → 为什么漂？抱闸松开瞬间力矩冲击 → 为什么有冲击？使能与抱闸时序未定义 → 为什么未定义？上电时序没有设计规范与验收项 ← 这才是要改的地方。

**Postmortem 模板**（配合第 5 章文件可直接用）。

#### 3.5.4 安全合规：ISO 10218 系列 / ISO/TS 15066 / 电池运输

> **重要时效提醒**：ISO 10218-1:2025 与 ISO 10218-2:2025 已于 2025 年 2 月发布，是 2011 版之后的首次重大修订；**ISO/TS 15066 的内容已被整合进新版标准**（协作应用要求进入主标准，不再单列）。做合规文档时务必以 2025 版为准，别再只引 15066:2016。欧盟自 2027-01-20 起适用新版机械法规（EU 2023/1230），这是修订的主要推力之一。

| 资料                                                                                                                                                                        | 类型  | 用途                                                                                  |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- | ----------------------------------------------------------------------------------- |
| [Pilz 中文：ISO 10218 重大修订版解读](https://www.pilz.com.cn/zh-CN/company/news/articles/247444)                                                                                   | 文章  | `[中文][必读]` Class I/II 分类、功能安全要求变化、协作模式，中文里讲得最清楚的一篇                                  |
| [科普中国：机器人安全标准是怎么定的](https://www.kepuchina.cn/article/articleinfo?ar_id=749204\&business_type=100)                                                                         | 文章  | `[中文]` 从「隔离」到「协作」的标准演进脉络，适合团队内科普                                                    |
| [ISO 10218-1:2025 百科条目](https://baike.baidu.com/item/ISO%2010218-1:2025)                                                                                                  | 资料  | `[中文][参考]` 发布节点、适用范围、新增网络安全要求（IEC 62443-3-3 SL2）                                    |
| [SIS 技术解读 PDF（2025 版变化）](https://www.sis.se/globalassets/standardutveckling/tksidor/tk-278/4.-nyheter-och-forbattringar-i-nya-sakerhetsstandarderna-for-robotik.-awo.pdf) | 演示稿 | `[参考]` 条款级对照：安全功能 PL/SIL 要求、SSM 安全距离、Annex L/M/N                                    |
| [ISO 官方（标准购买）](https://www.iso.org/search.html?q=10218)                                                                                                                   | 官方  | 做正式合规必须买正版文本（ISO 10218-1/-2:2025、ISO 12100、ISO 13849-1:2023、IEC 62061、IEC 62443 系列） |
| [UNECE 危险货物试验和标准手册](https://unece.org/transport/dangerous-goods/manual-tests-and-criteria)                                                                                | 规范  | `[参考]` UN38.3（锂电池运输）测试项；再配合 IATA DGR 看运输包装要求                                        |

**2025 版关键变化（做差距分析时逐条对照）**

- 引入 **Class I / Class II** 机器人分类（按质量、最大力、最大速度）；Class I 最低要求 PL b / SIL 1，Class II 要求 PL d / Cat 3 或 SIL 2（HFT=1）或等价 PFH。
- 新增**网络安全**条款（威胁评估、访问控制、安全更新，对接 IEC 62443）。
- 功能安全不再「一刀切」，改为按安全功能逐条确定 PLr/SILr，并给出一致性示例（Annex C/E）。
- 协作应用（PFL / SSM / 手动引导）进主标准，含生物力学限值、碰撞测试与验证协议；SSM 安全距离在 Annex L（规范性），准静态/瞬态接触限值在 Annex M/N。
- ISO 10218-2:2025 按机械生命周期重构条款（布局 → 安全功能 → 防护 → 末端执行器 → 协作应用 → 安装调试 → 维护）。

**现场风险评估要做的动作**：划危险区（reach envelope）→ 列危险源（挤压、冲击、夹持、热、电、激光）→ 评估严重度/暴露度/概率/可避免性 → 定安全功能与 PLr → 验证（距离测量、力度测量、验证记录）→ 形成文档。隔离方案（围栏、光栅、安全门锁）与协作方案（降速、限力、SSM）要能说清取舍。

---

## 4. 高频命令与排障速查

> 只列最常用的，全部建议自己再补一条「我踩过的坑」注释。

### 4.1 Linux / 服务 / 日志

```bash
systemctl status <svc> -l --no-pager
systemctl cat <svc>                    # 看 unit 本身（含 drop-in）
systemctl show <svc> -p ExecStart -p Restart -p Environment
journalctl -u <svc> -b -p warning --no-pager
journalctl -u <svc> --since "10 min ago" -f
journalctl -k -b | grep -iE "usb|tty|can|error"
dmesg -T --level=err,warn | tail -50
systemd-analyze blame | head -20
udevadm info -a -n /dev/ttyUSB0 | head -40
udevadm monitor --udev --property          # 插拔时实时看属性
udevadm control --reload-rules && udevadm trigger
```

udev 规则示例（`/etc/udev/rules.d/99-robot.rules`）：

```udev
SUBSYSTEM=="tty", ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="55d4", MODE="0666", SYMLINK+="robot_base"
KERNEL=="ttyUSB*", MODE="0666", GROUP="dialout"
```

### 4.2 串口 / USB / 网络

```bash
ls -l /dev/serial/by-id/ /dev/serial/by-path/   # 比 ttyUSB0 可靠
stty -F /dev/ttyUSB0 115200 -echo raw
python3 -m serial.tools.miniterm /dev/ttyUSB0 115200
ip -br a; ip r; ip -s link show eth0
ss -tulpen; ss -xp | grep -i ros              # 看 unix socket / 端口占用
ethtool -S eth0 | grep -iE "err|drop"
tcpdump -i any -nn -s0 -w /tmp/cap.pcap 'udp port 8888' -c 200
# ROS 2 同网段发现验证
ros2 multicast send ; ros2 multicast receive
# 带宽与丢包
iperf3 -s
iperf3 -c <ip> -t 30 -P 4 -i 1
ping -M do -s 1472 <ip>                       # 测 MTU 是否 1500
```

### 4.3 ROS 2 排障

```bash
ros2 node list; ros2 node info /node
ros2 topic list -t
ros2 topic info /chatter -v                   # QoS 与发布/订阅者是否匹配，第一现场
ros2 topic hz /chatter; ros2 topic delay /chatter
ros2 topic bw /chatter
ros2 topic echo /chatter --once
ros2 param list /node; ros2 param get /node <p>
ros2 param dump /node > params.yaml
ros2 service call /srv std_srvs/srv/Trigger "{}"
ros2 action list; ros2 action info /act; ros2 action send_goal /act ...
ros2 lifecycle get /node; ros2 lifecycle set /node configure
ros2 doctor --report
ros2 run tf2_tools view_frames
ros2 run tf2_ros tf2_monitor base_link laser
ros2 run tf2_ros tf2_echo base_link laser
# 录制与回放（回放必须带 --clock，节点侧 use_sim_time:=true）
ros2 bag record -a -o bt_001 -b 268435456 -s mcap
ros2 bag info bt_001
ros2 bag play bt_001 --clock --rate 0.5 --loop
# 环境变量排查
echo $ROS_DISTRO $RMW_IMPLEMENTATION $ROS_DOMAIN_ID
```

QoS 覆盖文件示例（`qos.yaml`）：

```yaml
/chatter:
  reliability: best_effort
  durability: volatile
# ros2 topic echo /chatter --qos-profile-overrides-path qos.yaml
```

### 4.4 ros2_control

```bash
ros2 control list_controllers
ros2 control list_hardware_interfaces
ros2 control list_hardware_components
ros2 run controller_manager spawner joint_state_broadcaster
ros2 run controller_manager spawner joint_trajectory_controller \
  --param-file $(ros2 pkg prefix my_bringup)/share/my_bringup/config/controllers.yaml
ros2 control set_controller_state jsb inactive
```

### 4.5 CAN / vCAN

```bash
sudo modprobe vcan
sudo ip link add dev vcan0 type vcan && sudo ip link set up vcan0
candump -L vcan0 > /tmp/can.log &          # -L 带时间戳可读格式
cansend vcan0 123#0011223344556677
cangen vcan0 -g 10 -I 123 -L 8 -D i -n 100
canplayer -I /tmp/can.log
canbusload -r -t -b -c can0@1000000,5000000
cansniffer can0                            # 只看变化的帧
# 真实接口（CAN 2.0）
sudo ip link set can0 up type can bitrate 1000000
# CAN FD
sudo ip link set can1 up type can bitrate 500000 dbitrate 2000000 fd on
ip -details -statistics link show can0     # 错误计数、bus-off、重发
```

### 4.6 EtherCAT（IgH 命令行）

```bash
ethercat master
ethercat slaves -v
ethercat pdos
ethercat sdos
ethercat upload -p0 0x6041 0x00           # 状态字
ethercat reg_read -p4 -tsm32 0x92c        # DC 系统时间差（ns 级）
watch -n0 "ethercat reg_read -p4 -tsm32 0x92c"
dmesg | grep -iE "ethercat|EtherCAT" | tail -40
```

### 4.7 Jetson / 性能 / 实时性

```bash
tegrastats --interval 1000
jtop
sudo nvpmodel -q ; sudo nvpmodel -m 0      # 切最大性能模式（按机型手册确认编号）
sudo jetson_clocks
# 端到端延迟打点后：看 P50/P95/P99（用 python 或 pandas）
# TensorRT 评测
trtexec --onnx=model.onnx --fp16 --saveEngine=model_fp16.engine \
        --minShapes=input:1x3x640x640 --optShapes=input:1x3x640x640 --maxShapes=input:4x3x640x640
trtexec --loadEngine=model_fp16.engine --iterations=200 --warmUp=500 --avgRuns=100 --useCudaGraph
# 实时性
cyclictest -m -p 80 -i 1000 -D 60s -h      # 看 Max latency 而非 Avg
taskset -c 2-5 chrt -f 80 ./control_node   # 绑核 + FIFO 调度
cat /sys/devices/system/cpu/cpu2/cpufreq/scaling_opts 2>/dev/null; cat /proc/cmdline
# 时间同步
ptp4l -i eth0 -f /etc/ptp4l.conf -m
phc2sys -s eth0 -c CLOCK_REALTIME -w -m
pmc -u -b 0 'GET TIME_STATUS_NP'
chronyc sources -v ; timedatectl
```

### 4.8 发布与回滚（以 RAUC 为例，其他方案同理）

```bash
rauc status --detailed
rauc mark                           # 把当前 slot 标为 good，否则重启会回滚
rauc install bundle.raucb
rauc status --output=json
fw_printenv | grep -E "BOOT_ORDER|BOOT_A|BOOT_B|bootcount"
```

### 4.9 指标暴露（textfile collector 思路）

```
/var/lib/node_exporter/textfile_collector/robot.prom
# HELP robot_joint_state_age_seconds 距最近一次 joint_states 的秒数
# TYPE robot_joint_state_age_seconds gauge
robot_joint_state_age_seconds 0.12
robot_can_rx_error_total 0
robot_control_cycle_jitter_us{quantile="0.99"} 180
```

---

## 5. 方法论工具箱

### 5.1 一键信息采集脚本（现场第一件事）

内容清单（写成 `collect.sh`，输出一个带时间戳的 tar 包）：  
版本信息（`/etc/os-release`、镜像/固件版本、`ros2 --help` 前几行、git describe / tag）、配置快照（参数 yaml、标定文件、udev 规则、systemd unit）、运行状态（`systemctl status`、`ros2 node list`、`ros2 topic info -v`、`ps` 关键进程、`ip -s link`、CAN/EtherCAT 状态、`tegrastats` 采样 60s）、日志（近 30 分钟 journal、dmesg）、bag（按触发时段）。**注意脱敏**（IP、序列号、密钥）。

### 5.2 Runbook 模板

```markdown
# Runbook：<任务/告警名称>
适用版本：软件 x.y.z / 固件 a.b.c / 硬件 rev N
触发条件：<什么告警或现象会让人来看这份文档>
前置检查：<电源、急停、网络、权限；预计耗时>
步骤：
  1. ...（每条给出确切命令与期望输出）
  2. ...
失败分支：
  - 若第 2 步报 X → 转《<另一份 Runbook>》
  - 若现象与描述不符 → 立即停止，执行《信息采集》，升级至 <角色>
收尾：状态恢复确认（哪些指标回到正常范围）、需要谁确认、记录到哪里
已知限制：<这套流程在什么情况下不适用>
```

### 5.3 Postmortem 模板

```markdown
# Postmortem：<事件一句话>
日期 / 版本 / 影响面（设备数、时长、客户）
1. 摘要（3 句话：发生了什么、影响多大、现在状态）
2. 时间线（时间 | 谁 | 观察到什么 | 做了什么；精确到分钟，含发现延迟）
3. 影响（业务/安全/数据/合规；有无人员或设备损伤）
4. 根因分析（直接原因 → 5Why → 系统性问题；区分「触发因素」与「根本原因」）
5. 检测与响应评估（多久发现？为什么这么久？告警是否缺失/误报？Runbook 是否够用？）
6. 做得好的 / 做得差的 / 运气好的
7. 行动项（问题 | 类型 预防/检测/缓解 | 负责人 | 截止日期 | 验证方式）
8. 附录（日志、bag、图、复现步骤）
```

### 5.4 故障知识库结构（建议直接建目录，用 Obsidian/Notion 也行）

```
fault-kb/
  00_索引.md                # 按现象、按部件、按错误码三种入口
  01_错误码/                # 驱动器、BMS、相机、驱动器厂商码表（含你的翻译与处理）
  02_现象案例/              # 一例一文件：现象 → 证据 → 根因 → 处理 → 预防
  03_组件/                  # CAN、EtherCAT、相机、IMU、电机、电源
  04_Runbooks/
  05_Postmortems/
  06_版本矩阵/              # 每个已验证组合一份
  07_标定记录/              # 每次标定的日期、方法、误差、责任人与配置
```

**写案例的硬要求**：只记录「能复现、有证据」的结论；每条结论标注证据来源（日志行、波形截图、bag 时间点）；错误码条目必须能在 30 秒内被搜到（关键词包含报错原文）。

---

## 6. 实践项目清单（把知识变成肌肉记忆）

| # | 项目                                                                            | 覆盖能力                            | 验收标准                                                    | 成本               |
| - | ----------------------------------------------------------------------------- | ------------------------------- | ------------------------------------------------------- | ---------------- |
| 1 | **虚拟总线台架**：`vcan0` + Python 写的「假驱动器」+ 你的控制节点                                  | CAN、SocketCAN、Python 自动化测试、日志解析 | 能注入丢帧/延迟/错误帧，测试用例全绿                                     | 0                |
| 2 | **ros2_control 全链路**：自写硬件接口 + 仿真（MuJoCo 或 Gazebo）+ 关节轨迹控制器                    | ROS 2、ros2_control、仿真、TF        | 同一份 controller 配置在仿真与（可选）真机上都能跑；能录 bag 离线复现一次异常         | 0–500（可选二手舵机/电机） |
| 3 | **EtherCAT 双从站 DC 台架**：两个从站（可用带 EtherCAT 的 IO 模块/伺服从站，或二手）+ IgH               | EtherCAT、DC、实时性、绑核              | 1kHz 周期稳定，给出 `0x092c` 抖动统计与优化前后对比报告                     | 800–2000         |
| 4 | **标定流水线**：相机内参 + IMU 噪声估计 + 手眼标定，产出可复用的 yaml 与验证报告                            | 标定、时间同步、Python                  | 重投影误差与手眼误差有量化结论；换一次环境能重复跑出                              | 200（棋盘格/标定板）     |
| 5 | **监控与运维闭环**：Prometheus + Grafana + 话题 watchdog + 触发录包 + 一条 Runbook + 一次模拟故障复盘 | 监控、触发录包、Runbook、5Why、Postmortem | 制造一次「jnt_states 断流」故障，5 分钟内被告警发现、自动录包、按 Runbook 恢复、写出复盘 | 0                |

---

## 7. 社区与信息源（按信噪比排序）

1. **官方文档 + 官方仓库 issue**：绝大多数「版本相关问题」的唯一真理来源。
2. **ROS Discourse**（[discourse.ros.org](https://discourse.ros.org/)）：设计讨论、版本迁移、TSC 决策；比问答站信息层级更高。
3. **Robotics Stack Exchange**（[robotics.stackexchange.com](https://robotics.stackexchange.com/)）：具体技术问答。
4. **GitHub Issues / Discussions**：报错原文搜一次，往往有人已经踩过（尤其是 ros2_control、rosbag2、Nav2）。
5. **中文社区**：鱼香ROS（[fishros.com](https://fishros.com/d2lros2/)、公众号「鱼香ROS」）、古月居（[guyuehome.com](https://www.guyuehome.com/)）、[古月学院](https://class.guyuehome.com/)（课程）、博客园/知乎的专题长文（如 wsg1100 的 IgH 系列质量很高）。
6. **NVIDIA 开发者论坛**：Jetson/TensorRT 版本组合问题基本都有人问过。
7. `[注意]` **CSDN/个人博客**：版本过时与复制粘贴严重，只作为「找到官方文档关键词」的跳板，不要作为结论依据。

---

## 8. 书目清单（按优先级，不必全买）

**必读/常翻**

- 《ROS 2 机器人开发：从入门到实践》桑欣，机械工业出版社 2024（ISBN 9787111758068）——中文，覆盖 C++/Python 双实现与真机实战。
- 《C++ Primer》第 5 版——当字典用，配合 learncpp 读。
- 《Effective Modern C++》——移动语义/智能指针/lambda，读 ROS 2 源码的地基。
- 《Pro Git》——免费在线，中文版。
- 《Python for Data Analysis》（Wes McKinney）——免费在线。
- 《Operating Systems: Three Easy Pieces》（OSTEP）——免费在线，只读调度与并发。
- 《Google SRE 工作手册》——免费在线，排障与复盘方法论。

**按需**

- 《机器人学导论》（Craig）——只补运动学、雅可比、轨迹规划三章，够支撑 MoveIt2/ros2_control 使用。
- 《Modern Robotics》（免费 PDF + 配套课程）——想深入动力学/控制再读。
- 《Docker — 从入门到实践》——中文免费。
- 《Battery University》在线文章——电池安全与寿命的实用参考，比任何「电池科普」靠谱。

---

## 9. 自测清单（打印版，逐项打勾）

**基础工程**

- [ ] 能定位一个起不来的 systemd 服务，并说出根因类别
- [ ] 能写 udev 规则并验证拔插稳定
- [ ] 能抓包并读懂 TCP/UDP 握手与丢包
- [ ] 能写带超时/重试/结构化日志的 SDK 封装
- [ ] 能改 ROS 2 C++ 节点并用 colcon 选择性编译
- [ ] 能用 Docker 做多版本环境隔离并解释网络模式差异

**机器人软件栈**

- [ ] 能解释 QoS 兼容性矩阵并现场定位一次不匹配
- [ ] 能用 tf2 工具定位 TF 断链/时间外推错误
- [ ] 能录制并回放 bag，正确处理 `use_sim_time` 与 `/clock`
- [ ] 能写一个硬件接口并跑通 jsb + jtc
- [ ] 能在仿真里复现一次真机异常
- [ ] 能调通 Nav2 或 MoveIt2 并说明调参顺序

**硬件与电气**

- [ ] 能配置 CAN/CAN-FD 并读错误计数
- [ ] 能让 EtherCAT 从站进 OP 并测 DC 抖动
- [ ] 能解释三环带宽关系与 MIT 模式参数含义
- [ ] 能完成相机内参 + 手眼标定并做精度验证
- [ ] 能设计急停/使能/抱闸/限位安全回路并说明失效行为
- [ ] 能用示波器测 CAN 差分与电源纹波

**部署与性能**

- [ ] 能在 Jetson 上判断性能瓶颈并切换功耗模式
- [ ] 能导出 TensorRT engine 并解释 FP16/INT8 取舍
- [ ] 能做端到端延迟分解并给出 P99
- [ ] 能配置绑核/实时调度并用 cyclictest 验证

**运维与规范**

- [ ] 能搭 Prometheus + Grafana 并配置一条可执行告警
- [ ] 能实现触发式录包（故障前后各 N 秒）
- [ ] 能维护版本矩阵并解释每个组合的验证结论
- [ ] 能设计 A/B OTA 与回滚并验证断电恢复
- [ ] 能写出合格的 Runbook 与 Postmortem
- [ ] 能对照 ISO 10218-1/-2:2025 做差距分析

---

## 10. 后续可以继续做的事

- 把第 4 章命令速查做成团队内部 wiki 或一张 A4 打印卡片。
- 为你的具体硬件（某型号驱动器 / 某型号 LiDAR / 某型号 Jetson）补一份「实测笔记」，这份文档不会写，只有你能写。
- 把第 6 章项目 3 和项目 5 做成团队标准台架，新同事入职第一周就跑一遍。
- 定期（每季度）回看第 3 章的版本陷阱：ROS 发行版支持周期、Gazebo 发行版、JetPack/TensorRT 版本绑定、ISO 标准状态都在变。

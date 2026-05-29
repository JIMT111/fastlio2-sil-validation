# 面试讲解笔记

## 一分钟项目介绍

我做了一个 FAST-LIO2 的 LiDAR + IMU rosbag 离线 SIL 验证。先用 MID360S 采集 `/livox/lidar` 和 `/livox/imu` 原始数据，再用 `ros2 bag play --clock` 离线回放，驱动 FAST-LIO2 输出 `/Odometry`、`/path`、`/cloud_registered` 和 `camera_init -> body` 的 TF。验证时不接 PX4，不发 `/fmu/in/*`，不做 arm / takeoff / offboard，也不使用 fake odom。最后用 topic 频率、timestamp、frame_id、TF tree、RViz 截图和 odom 连续性检查判断 FAST-LIO2 是否稳定。

## 必须掌握的关键点

### 这个 SIL 验证到底验证什么

这里的 SIL 是 Software-In-The-Loop 的离线算法验证，不是 PX4 闭环飞行。它验证的是：

- rosbag 能不能回放原始 LiDAR + IMU。
- FAST-LIO2 能不能用这些原始传感器数据启动并完成初始化。
- FAST-LIO2 能不能持续输出 odometry、path 和 local map。
- 输出的 timestamp、frame_id 和 TF 是否一致。
- odom 是否连续，是否有明显跳变或漂移。

不能把这个阶段说成已经完成真机飞行，也不能说已经接入 PX4 Offboard。

### FAST-LIO2 的输入和输出

FAST-LIO2 的核心输入：

- LiDAR 点云：本项目是 `/livox/lidar`，类型 `livox_ros_driver2/msg/CustomMsg`
- IMU：本项目是 `/livox/imu`，类型 `sensor_msgs/msg/Imu`

FAST-LIO2 的核心输出：

- `/Odometry`：位姿和速度估计
- `/path`：轨迹
- `/cloud_registered`：配准后的局部点云地图
- `/cloud_registered_body`：机体系点云
- `/tf`：本次验证中主要是 `camera_init -> body`

面试时要强调：FAST-LIO2 不是读取外部 odom，而是用 LiDAR + IMU 自己估计 odom。

### 为什么不能做 fake odom

fake odom 只能证明后端节点能收到一个假位姿，不能证明 FAST-LIO2 真的从传感器数据里估计出了位姿。这个阶段的目标是验证真实感知输入到定位建图输出的链路，所以必须录 LiDAR + IMU 原始 bag，再离线回放。

一句话讲法：

```text
我没有用 fake odom，因为 fake odom 会绕过 FAST-LIO2 的核心能力。这里验证的是 FAST-LIO2 能否从 MID360S 的原始点云和 IMU 中稳定估计 odom。
```

### 为什么录 bag 后要离线回放

离线回放有三个价值：

- 同一段输入可以反复验证，便于复现实验。
- 可以把传感器采集和算法验证分开，排查更清楚。
- 可以保留证据，后续调参或对比算法时输入一致。

面试时可以说：先录原始输入，再回放同一个 bag，这样别人可以复现同一段验证，而不是只能看一次现场运行。

### topic list 和 topic hz 的区别

`ros2 topic list` 只能说明 topic 名字存在，不说明有真实数据流。

`ros2 topic hz` 才能说明数据连续发布。本次验证里：

- `/livox/imu` 约 `200 Hz`
- `/livox/lidar` 约 `10 Hz`
- `/Odometry` 约 `10 Hz`
- `/path` 约 `1 Hz`
- `/cloud_registered` 约 `10 Hz`

面试时这点很容易被问，因为很多人只截图 topic list，但没有证明频率稳定。

### timestamp、frame_id 和 TF 为什么重要

FAST-LIO2 输出能不能在 RViz 里正确叠加，取决于三件事：

- 消息 timestamp 是否随回放时间递增。
- 点云、odom、path 的 `frame_id` 是否一致或可通过 TF 转换。
- TF tree 是否存在，例如本次验证的 `camera_init -> body`。

如果 frame 错了，RViz 可能看不到轨迹，或者点云、轨迹、位姿错位。

### odom 连续性怎么判断

不能只说“RViz 看起来正常”，还要做数值检查。基本检查包括：

- 连续两帧位姿差是否突然变大。
- position norm 是否持续单向飘走。
- orientation 是否出现异常跳变。
- topic 是否中断或时间戳倒退。

本次结果里，单段最大位姿步进约 `0.0045 m`，没有观察到明显跳变或漂移。但也要如实说明：本次 bag 运动量较小，只能证明低动态/小运动量下稳定。

### local map 不是全局高精地图

`/cloud_registered` 是 FAST-LIO2 输出的配准点云或局部地图观察结果。它可以证明点云被配准到估计位姿下，并能在 RViz 里形成稳定结构。但它不是已经完成闭环优化的全局高精地图，也不是长期建图成果。

面试时要避免把“局部地图可见”夸大成“完成完整 SLAM 建图系统”。

## 我实际排查过的问题

- 录包失败：一次重录 `mid360s_livox_only_20260529_213015` 没有正常生成 metadata，所以没有作为证据。
- topic 存在不代表有效：必须用 `topic hz` 看 `/livox/imu` 和 `/livox/lidar` 是否持续发布。
- FAST-LIO2 初始化要看日志：本次关注了 `Node init finished`、`IMU Initial Done`、`Initialize the map kdtree`。
- RViz 空白可能是 Fixed Frame 错：本次使用 `camera_init`。
- 只看截图不够：还检查了 `/Odometry`、`/path`、`/cloud_registered` 的频率、timestamp、frame_id 和 TF。
- 运动量不足会限制结论：报告里明确写了低动态/小运动量 caveat。

## 最终证据

- 复现手册：[FASTLIO2_SIL_RUNBOOK.md](FASTLIO2_SIL_RUNBOOK.md)
- 验证报告：[../evidence/fastlio2_sil_validation_20260529.md](../evidence/fastlio2_sil_validation_20260529.md)
- RViz 截图：[../evidence/fastlio2_sil_rviz_20260529.png](../evidence/fastlio2_sil_rviz_20260529.png)
- FAST-LIO2 配置：[../config/fast_lio_mid360s.example.yaml](../config/fast_lio_mid360s.example.yaml)
- RViz 配置：[../config/fastlio2_sil.rviz](../config/fastlio2_sil.rviz)

## 简历写法

可以写成：

```text
完成 FAST-LIO2 LiDAR-IMU 离线 SIL 验证链路，基于 MID360S 原始点云与 IMU rosbag 回放，验证 FAST-LIO2 稳定输出 /Odometry、/path、/cloud_registered 与 TF，并通过 topic 频率、timestamp、frame_id、TF tree、RViz 和 odom 连续性检查完成验收。
```

如果简历空间更短，可以写成：

```text
搭建 FAST-LIO2 离线 SIL 验证流程，使用 MID360S LiDAR+IMU rosbag 回放验证 odom、path、local map、TF 与 RViz 可视化输出稳定性。
```

## 面试官可能追问

### 你为什么先做 FAST-LIO2 SIL，而不是直接接 PX4

先把定位建图链路单独验证清楚。PX4 闭环依赖可靠 odom，如果 FAST-LIO2 本身输出不稳定，后面接 Offboard 只会把问题混在一起。先离线验证感知定位，再进入控制闭环，是为了降低集成风险。

### 你怎么证明不是 fake odom

输入 bag 里只有 `/livox/lidar` 和 `/livox/imu` 原始传感器数据；FAST-LIO2 启动后输出 `/Odometry`、`/path`、`/cloud_registered` 和 `/tf`。验证重点是 FAST-LIO2 根据 LiDAR + IMU 生成 odom，不是外部节点手写 odom。

### 为什么要看 frame_id 和 TF

因为 RViz 里的点云、轨迹和位姿必须在同一坐标体系下才能对齐。frame_id 或 TF 错了，即使 topic 有频率，也可能只是数据显示出来了，空间关系是错的。

### 这次验证有什么不足

这次有效 bag 只有约 `19.5 s`，且运动量较小，所以结论是低动态/小运动量下 FAST-LIO2 输出稳定。下一步应该录制更大平移、转向和更多结构特征的 bag，补充动态漂移压力测试。

## 不能这么说

不要说：

```text
已经完成 PX4 闭环飞行。
```

应该说：

```text
已经完成 FAST-LIO2 的 LiDAR+IMU rosbag 离线 SIL 验证，后续才会接 PX4 闭环。
```

不要说：

```text
已经证明 FAST-LIO2 在所有场景都稳定。
```

应该说：

```text
本次验证证明它在这段低动态 MID360S rosbag 下输出连续、无明显跳变或漂移，强动态和长时间漂移还需要补充数据验证。
```

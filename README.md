# FAST-LIO2 LiDAR+IMU Rosbag 离线 SIL 验证

这个仓库只放 FAST-LIO2 的离线 SIL 验证材料：使用 MID360S LiDAR + IMU 原始 rosbag 回放，验证 FAST-LIO2 是否稳定输出 odom、path 和 local map。

本阶段不接 PX4，不使用 fake odom，不发送 arm / takeoff / offboard 指令，也不修改 PX4 源码。

## 仓库内容

- `docs/FASTLIO2_SIL_RUNBOOK.md`：中文复现手册，包含每条关键命令的目的、通过标准、失败含义和面试讲法。
- `docs/INTERVIEW_NOTES.md`：面试讲解笔记，包含一分钟项目介绍、关键追问、证据和简历写法。
- `config/fast_lio_mid360s.example.yaml`：MID360S + FAST-LIO2 配置参考。
- `config/fastlio2_sil.rviz`：只显示 FAST-LIO2 输出的 RViz 配置。
- `evidence/fastlio2_sil_validation_20260529.md`：2026-05-29 实测验证报告。
- `evidence/fastlio2_sil_rviz_20260529.png`：RViz 验证截图。

仓库不提交 `.mcap`、`.db3`、`.bag` 等 rosbag 大文件。复现者需要自己录包，或把已有 bag 放到自己的机器上。

## 最小复现流程

1. 准备 ROS2、`livox_ros_driver2` 和 FAST-LIO2：

```bash
source /opt/ros/jazzy/setup.bash
source ~/drone_ws/livox_ws_20260524/install/setup.bash
source ~/drone_ws/lio_ws_20260524/install/setup.bash
ros2 pkg prefix livox_ros_driver2
ros2 pkg prefix fast_lio
```

2. 录制 LiDAR + IMU 原始输入：

```bash
export BAGDIR=~/drone_ws/bags
timeout --signal=INT 20s ros2 bag record \
  -o "$BAGDIR/mid360s_livox_only_$(date +%Y%m%d_%H%M%S)" \
  /livox/lidar /livox/imu
```

3. 启动 FAST-LIO2：

```bash
ros2 launch fast_lio mapping.launch.py \
  config_path:=/path/to/this/repo/config \
  config_file:=fast_lio_mid360s.example.yaml \
  rviz:=false
```

4. 回放 rosbag：

```bash
ros2 bag play /path/to/mid360s_livox_only_YYYYMMDD_HHMMSS --clock
```

5. 检查输出：

```bash
ros2 topic hz /Odometry
ros2 topic hz /path
ros2 topic hz /cloud_registered
ros2 topic echo /Odometry --once
ros2 run tf2_tools view_frames
```

6. 打开 RViz：

```bash
rviz2 -d config/fastlio2_sil.rviz
```

## 2026-05-29 验证结论

- rosbag 可正常回放。
- FAST-LIO2 可正常启动。
- 输出 `/Odometry`、`/path`、`/cloud_registered`、`/cloud_registered_body` 和 `/tf`。
- RViz 可看到点云、轨迹和局部地图。
- `/Odometry` 约 `10 Hz`，`/path` 约 `1 Hz`，`/cloud_registered` 约 `10 Hz`。
- TF 为 `camera_init -> body`。
- 单段内最大位姿跳变约 `0.0045 m`，未见明显跳变或漂移。
- 本次包运动量较小，只能说明低动态/小运动量下稳定，不能夸大为强动态漂移压力测试。

完整步骤和验收证据见 [docs/FASTLIO2_SIL_RUNBOOK.md](docs/FASTLIO2_SIL_RUNBOOK.md)、[docs/INTERVIEW_NOTES.md](docs/INTERVIEW_NOTES.md) 和 [evidence/fastlio2_sil_validation_20260529.md](evidence/fastlio2_sil_validation_20260529.md)。

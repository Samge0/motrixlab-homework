# week7 证据文件约定（go1-waypoint-flat · v0.4.0b1）

训练 run：`runs/go1-waypoint-flat/rslrl/torch/ppo/26-12-03_18-56-18-902753`
（128 envs × 1000 iters，seed=42；checkpoint：`checkpoints/latest.pt`）
本套证据为复跑复核版（2026-12-03），与首跑（26-11-29_17-57-03）数值一致。

| 文件名 | 内容 | 来源 |
| --- | --- | --- |
| train_log.png | 训练终端输出（启动参数、reward 上升、Training completed） | logs/train_week7.log 渲染 |
| run_dir.png | 本次运行目录与 checkpoints/latest.pt | 真实目录列表渲染 |
| tb_curve.png | TensorBoard Loss/value 曲线（本次 run 过滤后） | TB 2.20 页面截图 |
| play_video.mp4 | 策略回放录像 15s（A 组条件 slow_radius=0.8） | play.py record_video=true |
| play_frames.png | 上述录像抽帧 2×2（0.5/4/8/12s） | ffmpeg 抽帧拼图 |
| code_cfg.png | cfg.py — WaypointTaskCfg.slow_radius（第 59–68 行） | 训练仓源码渲染 |
| code_env.png | env.py — _update_goal_commands()（第 85–104 行） | 训练仓源码渲染 |
| code_logic.png | logic.py — command_from_target()（第 25–38、59–77 行） | 训练仓源码渲染 |
| groupA_log.png | A 组 [slow-radius-check] 0.8 + 回放遥测 | 探针与 play 日志渲染 |
| groupA_play.mp4 | A 组回放录像 15s（与 play_video 同一段） | play.py 录制拷贝 |
| groupB_log.png | B 组 [slow-radius-check] 1.6 + 回放遥测 | 探针与 play 日志渲染 |
| groupB_play.mp4 | B 组回放录像 15s（slow_radius=1.6） | play.py 录制拷贝 |

实验结束后 cfg.py 的 slow_radius 已恢复 0.8，env.py 中的临时打印已删除；
wrap_np.py 的 episodic_stats 上报与任务注册为本周移植所需的固定改动。

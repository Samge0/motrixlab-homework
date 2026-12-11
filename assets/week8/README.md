# week8 证据文件约定

结营作业（MotrixArena S1 越障导航第一阶段）回填用素材，基础名与 weeks/week8.html 中 figure 的 data-file 一一对应：

| 基础名 | 文件 | 内容 | 来源 |
| --- | --- | --- | --- |
| train_log | train_log.png | 训练启动命令、seed、课程升级与完成横幅（终端风格） | 真实日志 logs/train_wk8_v4.log |
| tb_curve | tb_curve.png | 训练曲线：总奖励 / 离目标距离 / 到达率 / 课程级 | 正式 run tfevents 解析绘制 |
| run_dir | run_dir.png | 运行目录与 checkpoints 一览（终端风格） | 真实目录列表 |
| nav_probe | nav_probe.png | 回放探针：逐秒位置/离目标距离/到达事件（终端风格） | wk8_play_record.py 真实输出 |
| play_video | play_video.mp4 | 第一阶段完整回放（广角机位，约 12 秒） | wk8_play_record.py 录制 |
| play_platform | play_platform.mp4 | 2026 平台近景特写（同一次回放，约 12 秒） | wk8_play_record.py 录制 |
| play_frames | play_frames.png | 回放关键帧 2×2（出发/起伏地形/坡道/平台目标点） | 录像抽帧拼图 |

全部素材来自 2026-12-07/08 本机真实运行：正式训练 run 26-12-07_17-47-49-054923_PPO
（15000 timestep，seed 42）+ stage-5 微调 run 26-12-08_10-20-53-124359_PPO（5000 timestep，
热启动自 agent_15000.pt），回放用微调后的 agent_5000.pt，判定 SUCCESS（t=10.18s 登台，
min_dist 0.187m）。

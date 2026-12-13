# week8 证据文件约定

第八周作业的图片、视频和附件。基础实操与路点练习使用了不同的模型。

| 基础名 | 文件 | 内容 | 来源 |
| --- | --- | --- | --- |
| train_log | train_log.png | 训练启动参数、seed、课程升级与完成记录（日志节选） | 真实日志 logs/train_wk8_v4.log |
| tb_curve | tb_curve.png | 训练曲线：总奖励 / 离目标距离 / 到达率 / 课程级 | TensorBoard Time Series 实截，微调 run 26-12-08_10-20-53-124359_PPO，平滑系数为 0 |
| run_dir | run_dir.png | 运行目录与 checkpoints 一览（VS Code 集成终端截图） | 原图对应的前 5 个 run 与正式训练目录 |
| nav_probe | nav_probe.png | 回放探针：完整 40 秒的逐秒位置、离目标距离与到达事件 | wk8_play_record.py 输出的 wk8_final_cam1/probe.log |
| play_video | play_video.mp4 | 第一阶段完整回放（广角机位，约 12 秒） | wk8_play_record.py 录制 |
| play_platform | play_platform.mp4 | 2026 平台近景特写（同一模型另录，约 12 秒） | wk8_play_record.py --camera 1 |
| play_frames | play_frames.png | 回放关键帧 2×2（出发/起伏地形/坡道/平台目标点） | 录像抽帧拼图 |

train_log.png 和 nav_probe.png 是在 VS Code 集成终端重放原始日志后截取的图片。图中命令行根据执行记录还原，保留 Python 启动参数，省略了环境变量、输出重定向和筛选管道。训练与仿真均未重跑。

基础实操的模型附件为 `agent_5000.pt`。正式训练 run 26-12-07_17-47-49-054923_PPO
（15000 timestep，seed 42）+ stage-5 微调 run 26-12-08_10-20-53-124359_PPO（5000 timestep，
热启动自 agent_15000.pt），回放用微调后的 agent_5000.pt，判定 SUCCESS（t=10.18s 登台，
min_dist 0.187m）。

路点练习使用 `26-12-08_15-59-14-995755_PPO/checkpoints/agent_2000.pt`。`play_route.mp4` 是 wk8_bakeoff_v4 的前 201 帧（10 帧/秒），`route_probe.txt` 是同次回放的完整 probe.log。wp 表示当前目标编号。该次回放未确认两个有效得分点，也未登台。

前 15000 步课程训练截图保留为 tb_pretrain.png，主图 tb_curve.png 对应登台模型的 5000 步微调。

Loss / Value loss 截图为 tb_value_loss.png，来自同一微调 run 的 TensorBoard 页面，未平滑。该指标记录至第 4000 步，模型保存至第 5000 步。

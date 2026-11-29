# assets/week6 证据文件约定表

把对应的截图 / 视频放到本目录（文件名完全一致即可），`weeks/week6.html` 页脚探测脚本会自动显示；png 与 mp4 同时存在时优先显示 png。

| data-file | 内容 | 对应题目 |
| --- | --- | --- |
| `train_log` | PPO 更新已执行、Training completed 的终端截图（真实日志渲染） | 二.1（a） |
| `run_dir` | 本次运行目录及文件截图（含 `checkpoints/latest.pt`、`model_50..499.pt`） | 二.1（a） |
| `tb_page` | TensorBoard 页面证据（runs 侧栏 + Loss/Perf 曲线卡片） | 二.2（b） |
| `tb_curve` | `Loss/value` 曲线卡片截图（本次 128-env 运行） | 二.2（b） |
| `play_screen` | 加载 latest.pt 回放画面（png=2/6/12/26s 帧拼图，mp4=30s 完整录像；12s 帧是摔倒后重置的出生点） | 二.3（c） |
| `groupA_scale_log` | A 组参数生效日志（cfg.py:29 = 0.5 + 探针打印 + 遥测 cmd_vx≈0.5，含 fallen/Episode=1 回合结束行） | 三.3（c） |
| `groupA_play` | A 组回放画面（png=2/6/12/26s 帧拼图，mp4=30s 完整录像） | 三.3（c） |
| `groupB_scale_log` | B 组参数生效日志（cfg.py:29 改为 0.25 + 探针打印 + 遥测 cmd_vx≈0.25，含 7→24s 原地踏步与 timeout 结束行） | 三.3（c） |
| `groupB_play` | B 组回放画面（png=2/6/12/26s 帧拼图，mp4=30s 完整录像） | 三.3（c） |
| `xhs_video` | 经验分享视频（小红书竖屏 68s，OpenFilm+本地 TTS，展示在 week6.html 底部） | 页面底部展示 |

三.1（a）的 cfg / env 代码截图为定位表形式（见页面内表格），不占用本目录文件名。

数据来源说明：所有终端风格图（train_log / run_dir / groupA_scale_log / groupB_scale_log）均由真实命令输出渲染——训练日志 `C:/tmp/week6_train.log`、A/B 探针遥测（`probe_play.py` 输出）与 run 目录实际列表；回放 mp4 为 `scripts/play.py record_video=true` 的原始产物（每次回放会覆盖运行目录中的 play_video.mp4，已按组拷出）。

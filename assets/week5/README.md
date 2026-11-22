# assets/week5 证据文件约定表

把对应的截图 / 视频放到本目录（文件名完全一致即可），`weeks/week5.html` 页脚探测脚本会自动显示；png 与 mp4 同时存在时优先显示 png。不需要的项留空即可，页面保持虚线占位。

| data-file | 内容 | 对应题目 |
| --- | --- | --- |
| `train_log` | PPO 更新已执行、程序正常结束的终端截图 | 二.1（a） |
| `run_dir` | 本次运行目录及文件截图（含 `checkpoints/latest.pt`） | 二.1（a） |
| `tb_page` | TensorBoard 启动命令或页面截图（可与曲线合并为一张） | 二.2（b） |
| `tb_curve` | `Loss/value` 曲线截图 | 二.2（b） |
| `play_screen` | 加载自己模型回放的仿真画面截图或短视频 | 二.3（c） |
| `groupA_scale_log` | A 组参数生效日志（`action_scale=0.1`） | 三.3（c） |
| `groupA_play` | A 组回放画面（同一 checkpoint，参数 `0.1`） | 三.3（c） |
| `groupB_scale_log` | B 组参数生效日志（`action_scale=0.05`） | 三.3（c） |
| `groupB_play` | B 组回放画面（同一 checkpoint，参数 `0.05`） | 三.3（c） |

三.1（a）的 cfg / env 代码截图为定位表形式（见页面内表格），不占用本目录文件名。

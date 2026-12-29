# 已知问题与排查

| 现象 | 排查方式 |
| --- | --- |
| 启动时报 `bind: address already in use` | MediaMTX 的监听端口已被占用。将 `server.rtsp_port` 改为可用端口，并更新播放器地址。若旧端口是另一套 RTSP 服务，向它误推流时可能收到 `ANNOUNCE failed: 403 Forbidden`。 |
| 监控页能打开，RTSP 无法播放 | 检查启动日志、推流开关、播放器使用的端口和流路径，再按[测试策略](06-testing-strategy.md)运行探针。 |
| Windows 上 `encoder: auto` 选择 CPU 编码 | 自动模式仅在 Linux 上用 `nvidia-smi` 判定是否选择 NVENC。硬件和 FFmpeg 均支持时可显式设置 `h264_nvenc`。 |
| 摄像头或视频预览返回 HTTP 503 | 检查对应的 `web_preview`。摄像头启用接口返回 503 时检查设备是否可访问。 |
| 帧处理时卡顿 | 降低输出分辨率以减少帧处理开销，结合[架构](02-architecture.md)检查推流队列及 FFmpeg 编码路径。 |

循环模式下部分视频未继续推流或预览的历史修复记录于提交 `9a44b15`。改动循环逻辑时，用样例检查单文件循环与列表切换。

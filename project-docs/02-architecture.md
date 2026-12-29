# 架构

| 位置 | 职责 |
| --- | --- |
| `main.py`、`src/config.py` | 加载配置，启动服务，处理退出与日志 |
| `src/mediamtx_manager.py` | 准备 MediaMTX 二进制，生成运行时配置，管理子进程 |
| `src/webcam_streamer.py`、`src/video_streamer.py`、`src/rtsp_proxy_streamer.py` | 采集或解码视频帧，维护流状态、推流和预览 |
| `src/effect_processor.py`、`src/gpu_backend.py` | 管理效果配置，探测 CuPy、PyTorch CUDA 和 OpenCV CUDA，按效果选择后端 |
| `src/web_server.py`、`src/templates/index.html` | FastAPI 路由、MJPEG 响应、Jinja2 监控页及原生 JavaScript 控件 |

## 视频链路

OpenCV 读取帧，效果处理器按当前配置处理画面。独立写入线程从有界队列读取 BGR 帧，交给 FFmpeg 编码 H.264 并推送给 MediaMTX。队列满时可丢帧，避免编码背压阻塞采集。FFmpeg 使用 15 帧的 GOP，MediaMTX 的写入队列大小为 2048。切换视频文件时复用 FFmpeg 进程，并尝试插入黑帧过渡。

Web 预览在独立线程池中将画面等比例缩放到 640×360 画布，再编码为 JPEG。队列优先保留新帧，FastAPI 以 MJPEG 响应浏览器。效果配置通过锁更新，采集线程根据配置版本清理过时预览帧。CuPy 可用时，支持的效果可在一次上传和下载之间串联处理。

访问控制见 [API](04-api.md)，运行方式见[环境与启动](08-environments.md)。

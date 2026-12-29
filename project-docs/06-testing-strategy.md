# 测试策略

当前仓库通过手工冒烟和 RTSP 探针验证功能，尚未配置自动化测试框架或覆盖率目标。探针 `tools/test_rtsp_probe.py` 检查指定流的 TCP 连接、OpenCV 打开与帧读取。

1. 按[环境与启动](08-environments.md)启用视频源并启动服务。
2. 在监控页选择 `videos/` 中的样例，检查播放与预览。改动视频控制时验证受影响的暂停、跳转和循环操作，改动效果时同时检查预览和推流画面。
3. 按配置中的端口和路径检查 RTSP。使用默认端口和视频路径时运行：

   ```bash
   ffplay rtsp://localhost:18554/video
   uv run python tools/test_rtsp_probe.py rtsp://localhost:18554/video
   ```

调用探针时显式传入目标 URL。涉及摄像头、代理或 GPU 时，用相应设备或源流验证受影响的路径。

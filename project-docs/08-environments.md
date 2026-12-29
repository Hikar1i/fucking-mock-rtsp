# 环境与启动

本地运行需要 Python 3.11 或更新版本、`uv` 和位于 `PATH` 中的 FFmpeg。在仓库根目录安装依赖并启动。

```bash
uv sync
uv run python main.py
```

Windows 可用 `setup.bat` 检查依赖，再用 `run.bat` 启动。通过 `uv sync --extra gpu` 安装可选的 CUDA 12 CuPy 依赖，也可运行 `install-gpu.sh` 或 `install-gpu.bat` 自动选择依赖。帧效果后端与 FFmpeg 编码器独立选择，详见 [README](../README.md#gpu-加速可选)。

启动前检查 [config.yaml](../config.yaml) 中的启用项、端口和源地址。示例使用 Web 端口 8080、RTSP 端口 18554，以及 `/webcam`、`/video` 和可选的 `/proxy`。实际地址以配置为准。无摄像头时可关闭摄像头并保留视频源。启用代理时填写当前环境的源 URL。

配置说明见 [README](../README.md#配置文件参考)，验证方法见[测试策略](06-testing-strategy.md)。

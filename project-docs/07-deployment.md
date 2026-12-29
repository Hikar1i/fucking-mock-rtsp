# 部署与运行

当前交付方式是在 Windows 或 Linux 上从仓库源码启动。预发布环境、生产部署和自动发布流程为 Unknown。安装和启动命令见[环境与启动](08-environments.md)。

- 启动时复用已有的 MediaMTX 二进制。缺少二进制时，通过 GitHub Releases 尝试下载配置中的版本，失败时再尝试最新版本。
- 程序生成 `bin/mediamtx_runtime.yml`，并关闭 MediaMTX 的 HLS、WebRTC、RTMP 和 SRT 服务。通过 `config.yaml` 调整路径和访问范围。
- 运行日志写入控制台及 `logs/mock_rtsp_YYYYMMDD_HHMMSS.log`，包含 MediaMTX 报错。MediaMTX 启动失败时，程序以非零状态退出，视频源和 Web 服务均不会启动。启动后检查监控页和实际 RTSP 流。在前台按 `Ctrl+C` 停止服务并触发子进程清理。

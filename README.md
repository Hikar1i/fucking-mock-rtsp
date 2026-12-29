# Local Mock RTSP

本地 RTSP 流模拟器，用于摄像头异常检测项目的开发调试。支持将本地摄像头、视频文件，以及**真实 RTSP 摄像头**的画面编码为 RTSP 流，并可通过 Web 页面实时预览和控制，同时支持对视频帧施加多种图像干扰效果。

---

## 目录

- [技术栈](#技术栈)
- [项目功能](#项目功能)
- [安装与启动](#安装与启动)
- [GPU 加速（可选）](#gpu-加速可选)
- [访问地址](#访问地址)
- [Web 监控页面使用教程](#web-监控页面使用教程)
- [配置文件参考](#配置文件参考)
- [REST API](#rest-api)
- [关键技术与架构](#关键技术与架构)

---

## 技术栈

| 层次 | 技术 |
|------|------|
| **语言** | Python 3.11+ |
| **包管理** | [uv](https://docs.astral.sh/uv/) |
| **Web 框架** | FastAPI + Uvicorn |
| **模板引擎** | Jinja2 |
| **视频处理** | OpenCV (`opencv-python`) + NumPy |
| **GPU 加速（可选）** | CuPy (`cupy-cuda12x`) / PyTorch CUDA / OpenCV CUDA（三层自动降级） |
| **视频编码/推流** | FFmpeg（libx264 / h264_nvenc） |
| **RTSP 服务器** | [MediaMTX](https://github.com/bluenviron/mediamtx)（首次启动自动下载） |
| **并发** | Python `threading` + `ThreadPoolExecutor` + `asyncio` |
| **配置** | PyYAML |
| **前端** | 原生 HTML/CSS/JavaScript（无框架） |

---

## 项目功能

- **摄像头 RTSP 推流**：将本地 USB 摄像头编码推送至 RTSP 路径 `/webcam`，无摄像头环境自动跳过（不阻塞启动）
- **视频文件 RTSP 推流**：将 `videos/` 目录中的视频文件推送至 `/video`，支持：
  - 播放 / 暂停 / 跳转 / 快进 / 快退
  - 播放速度调节（0.1× ~ 4.0×）
  - 循环模式：无循环 / 单文件循环 / 播放列表循环
  - 切换到下一个视频时 RTSP 流无缝续流（不断开客户端连接）
- **真实 RTSP 代理**（可选）：拉取真实网络摄像头 RTSP 流，叠加干扰效果后重新推送至 `/proxy`，支持：
  - 断线自动重连（可配置延迟）
  - Web UI 手动重连按钮
  - 与本地摄像头/视频相同的效果控制面板
  - 可通过 `config.yaml` 的 `rtsp_proxy.enabled` 开关，关闭时页面不渲染该列
- **Web 监控页面**（`/`）：最多两列 / 行固定布局，MJPEG 实时预览 + 全套控件
- **图像干扰效果**（摄像头、视频、RTSP 代理均支持）：
  - 高斯噪声 / 椒盐噪声
  - 高斯模糊 / 运动模糊
  - 随机色块遮挡
  - 亮度/对比度调节（合并为一个开关）
  - 马赛克（块大小 + 模糊程度）
  - 颜色干扰（色相偏移 / 饱和度 / 色温 / 明度偏置 / 反相）
  - 纯色蒙版（颜色 + 明度 + 透明度）
  - 全黑画面
  - 摄像头镜像纠正（水平翻转，默认开启，不受干扰开关影响）
- **IP 白名单访问控制**：Web UI 和 RTSP 流均可限制允许访问的 IP 地址
- **跨平台**：Windows（libx264 / h264_nvenc） 与 Linux（同）均可运行
- **GPU 加速**：启动时自动检测 NVIDIA GPU，效果处理自动切换至 GPU 路径（CuPy / PyTorch CUDA），无 GPU 时无缝降级至 CPU

---

## 安装与启动

### 前置依赖

| 依赖 | 说明 |
|------|------|
| Python 3.11+ | [python.org](https://www.python.org/downloads/) |
| uv | `pip install uv` 或见 [官方文档](https://docs.astral.sh/uv/getting-started/installation/) |
| FFmpeg | 需在系统 `PATH` 中可用（[下载](https://ffmpeg.org/download.html)） |

> **MediaMTX** 无需手动安装，程序首次启动时自动下载至 `bin/` 目录。

### 安装步骤

```bash
# 1. 克隆项目
git clone <repo-url>
cd local_mock_rtsp

# 2. 安装 Python 依赖（使用 uv.lock 精确还原）
uv sync
```

### 启动

**Windows（推荐）：**

```bat
run.bat
```

**命令行：**

```bash
uv run python main.py
```

启动后控制台会打印各服务地址，MediaMTX 若未下载会自动下载。

### 停止

按 `Ctrl+C` 优雅退出，所有子进程（MediaMTX、FFmpeg）会自动清理。

---

## GPU 加速（可选）

### 工作原理

`src/gpu_backend.py` 在进程启动时**自动探测**以下后端（按优先级）：

| 优先级 | 后端 | 安装方式 | 说明 |
|--------|------|----------|------|
| 1 | **CuPy** | `uv sync --extra gpu` | NumPy 直接替换，收益最大 |
| 2 | **PyTorch CUDA** | conda `cu12-dev` 环境已内置 | 实测噪声生成 35.5× 加速 |
| 3 | **OpenCV CUDA** | 需 CUDA 编译的 OpenCV（见下文） | Gaussian 模糊 GPU 化 |
| — | **CPU 降级** | 始终可用 | 无 GPU 或 GPU 路径异常时自动回退 |

> 启动日志会打印当前使用的 GPU 后端，例如：
> `GPU backend: PyTorch 2.9.1+cu128 / CUDA 12.8 — device: NVIDIA RTX A4000`

### 实测性能（1024×576 @ NVIDIA RTX A4000）

| 操作 | GPU（PyTorch） | CPU（NumPy） | 加速比 |
|------|----------------|--------------|--------|
| 高斯噪声 + 椒盐噪声 | **0.89 ms** | 31.6 ms | **35.5×** |
| 色相/饱和度调整 | **3.44 ms** | 6.31 ms | **1.8×** |
| 亮度/对比度 | — | 0.19 ms | *CPU 更快，不走 GPU* |

### 安装 GPU 依赖

`uv`/`pyproject.toml` 的 PEP 508 环境标记不支持运行时硬件检测，提供辅助脚本自动判断：

**Linux：**
```bash
bash install-gpu.sh
```

**Windows：**
```bat
install-gpu.bat
```

脚本逻辑：检测到 `nvidia-smi` 成功则执行 `uv sync --extra gpu`（安装 `cupy-cuda12x`），否则执行 `uv sync`。

也可手动安装：
```bash
uv sync --extra gpu   # 有 NVIDIA GPU
uv sync               # 无 GPU
```

### conda 环境（cu12-dev）

在 `cu12-dev` conda 环境中 PyTorch CUDA **已内置**，无需额外安装即可获得 GPU 加速；`cupy-cuda12x` 为可选追加。

### OpenCV CUDA 说明

pip wheel（`opencv-python`）**不包含 CUDA 编译**。如需 `OPENCV_CUDA_AVAILABLE = True`（Gaussian 模糊 GPU 化）：
- 使用 conda-forge 提供的含 CUDA 编译的 OpenCV，**或**
- 从源码编译 OpenCV（`cmake -D WITH_CUDA=ON ...`）

运行时若 OpenCV CUDA 不可用，Gaussian 模糊和马赛克 resize 自动降级至 CPU（已 SIMD 优化，1ms 左右）。

---

## 访问地址

> 以下为默认配置地址，端口可在 `config.yaml` 中修改。

| 用途 | 地址 |
|------|------|
| Web 监控页面 | `http://localhost:8080` |
| 摄像头 RTSP 流 | `rtsp://<本机IP>:18554/webcam` |
| 视频文件 RTSP 流 | `rtsp://<本机IP>:18554/video` |
| 真实 RTSP 代理（需启用） | `rtsp://<本机IP>:18554/proxy` |

> Web 页面的 RTSP URL 栏会自动显示本机真实局域网 IP（以太网/WLAN），若同时存在多个网卡则每行显示一个地址，点击即可复制。若未检测到局域网地址则回落至 `localhost`。

RTSP 流可通过 VLC、PotPlayer、ffplay 等播放器打开：

```bash
ffplay rtsp://localhost:18554/video
```

---

## Web 监控页面使用教程

### 布局

页面固定每行最多两列：
- **第一行左**：摄像头预览 + 摄像头控制
- **第一行右**：视频文件预览 + 播放控件 + 效果控制
- **第二行左**（仅 `rtsp_proxy.enabled: true` 时显示）：真实 RTSP 代理预览 + 重连控制 + 效果控制

### 视频播放控制

| 控件 | 说明 |
|------|------|
| ▶ / ⏸ | 播放 / 暂停 |
| ⏮ / ⏭ | 后退 / 前进 3 秒（可修改） |
| 进度条 | 拖动跳转到任意位置 |
| 速度 `−` / `+` | 每次调整 0.1×，范围 0.1× ~ 4.0× |
| 视频下拉列表 | 切换 `videos/` 目录中的视频文件 |
| 循环模式 | 无循环 / 单文件循环 / 播放列表 |

### RTSP 地址复制

点击每路预览下方的地址按钮可一键复制 RTSP 地址。

### 图像干扰效果

每路画面（摄像头 / 视频）有独立的效果面板：

1. **主开关**（Enable Effects）：关闭时所有效果暂停，再次开启时恢复之前的参数设置
2. **预览开关**（Preview in page）：控制 Web 页面预览中是否显示效果（RTSP 流始终包含效果）
3. **效果子项**（均需主开关开启才生效）：

| 效果 | 关键参数 |
|------|---------|
| 全黑画面 | — 优先级最高 |
| 噪点 | 高斯噪声强度（sigma）、椒盐噪声概率（%） |
| 模糊 | 类型（高斯 / 运动）、强度（kernel）、运动角度/长度 |
| 遮挡块 | 色块数量、最大尺寸、颜色（黑/白/灰）、刷新间隔 |
| 亮度/对比度 | 亮度偏移（-100 ~ +100）、对比度倍率（0.1 ~ 5.0）；合并为一个开关 |
| 马赛克 | 块大小（2 ~ 64 px）、模糊程度（0 ~ 15） |
| 颜色干扰 | 色相（±180°）、饱和度倍率、色温（冷暖）、明度偏置、反相 |
| 纯色蒙版 | 颜色（色相滑条）、明度、透明度 |

---

## 配置文件参考

文件路径：`config.yaml`

```yaml
server:
  rtsp_port: 18554         # MediaMTX RTSP 监听端口
  web_port: 8080           # Web 监控页面端口
  host: "0.0.0.0"          # Web 服务绑定地址（保持 0.0.0.0 以允许局域网访问）
  # IP 白名单：空列表 = 允许所有来源访问
  # 非空时只允许列表内的 IP + 127.0.0.1/::1
  allowed_ips: []
  # allowed_ips: ["192.168.1.100", "192.168.1.200"]

webcam:
  enabled: true            # true = 启用摄像头推流；false = 跳过（适用于无摄像头环境）
  device_id: 0             # 摄像头设备编号（Windows: 0, 1, 2...）
  width: 1024              # 请求摄像头分辨率宽（摄像头会使用最接近支持的分辨率）
  height: 576              # 请求摄像头分辨率高
  fps: 25                  # 目标帧率
  rtsp_path: "/webcam"     # RTSP 路径

video:
  enabled: true            # true = 启用视频文件推流
  default_file: ""         # 默认加载的视频文件名（空 = 自动加载目录第一个）
  videos_dir: "videos"     # 视频文件目录（相对于项目根目录）
  loop: true               # true = 默认单文件循环；false = 播完停止
  width: 1024              # RTSP 输出分辨率宽（源视频会被缩放至此尺寸）
  height: 576              # RTSP 输出分辨率高
  fps: 25                  # 输出帧率
  rtsp_path: "/video"      # RTSP 路径

rtsp_proxy:
  enabled: false           # true = 启用真实 RTSP 代理；false = 不拉流、页面不显示该列
  source_url: "rtsp://admin:password@192.168.1.100:554"  # 源摄像头 RTSP 地址
  width: 1024              # 输出分辨率宽（源流会被缩放）
  height: 576              # 输出分辨率高
  fps: 25                  # 输出帧率
  rtsp_path: "/proxy"      # MediaMTX 发布路径
  reconnect_delay: 3       # 断线后等待重连的秒数
  open_timeout: 10         # 等待 RTSP 源打开的超时秒数

mediamtx:
  bin_dir: "bin"           # MediaMTX 二进制文件存放目录
  version: "v1.9.1"        # 自动下载的 MediaMTX 版本
  download_timeout: 60     # 下载超时（秒）

encoding:
  encoder: "auto"          # 编码器：auto（自动） / libx264 / h264_nvenc
  bitrate: "1M"            # 视频码率（如 "1M", "2M", "500k"）
  preset: "ultrafast"      # libx264 编码预设（ultrafast/fast/medium 等）
```

### 启用真实 RTSP 代理

1. 先用探针脚本验证网络可达性：
   ```bash
   uv run python tools/test_rtsp_probe.py rtsp://camera.example:554/stream
   ```
2. 测试通过后将 `rtsp_proxy.enabled` 改为 `true` 并填写正确的 `source_url`，重启服务即可。

### 性能调优建议

- **降低延迟/卡顿**：将 `width` / `height` 减小（如 `640×360`）可显著降低 CV 效果的计算量
- **降低网络带宽**：减小 `bitrate`（如 `"500k"`）
- **NVIDIA GPU 加速编码**：`encoder: auto` 在 Linux 上通过 `nvidia-smi` 判断是否选择 NVENC。硬件和 FFmpeg 支持时可显式设为 `"h264_nvenc"`。
- **效果 GPU 加速**：安装 `cupy-cuda12x` 或在含 PyTorch CUDA 的环境运行，效果处理自动走 GPU 路径（见 [GPU 加速](#gpu-加速可选)）

---

## REST API

路由、请求字段、响应及访问控制见 [HTTP API 与 RTSP 访问](project-docs/04-api.md)。

## 关键技术与架构

模块职责、推流和预览链路见[架构](project-docs/02-architecture.md)。贡献指南见 [AGENTS.md](AGENTS.md)，开发与运行文档见[项目文档](project-docs/)。

---

## 视频文件格式

将视频放入 `videos/` 目录，支持格式：

`mp4` `mkv` `avi` `mov` `webm` `ts` `flv`

Web 页面下拉列表自动扫描该目录。

## 日志

运行日志保存在 `logs/mock_rtsp_YYYYMMDD_HHMMSS.log`，同时输出到控制台。

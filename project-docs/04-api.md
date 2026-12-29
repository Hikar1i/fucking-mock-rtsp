# HTTP API 与 RTSP 访问

路由定义于 [src/web_server.py](../src/web_server.py)，端口和 RTSP 路径见[环境与启动](08-environments.md)。

## 监控与预览

`GET /` 返回监控页。`GET /stream/webcam` 和 `GET /stream/video` 返回 MJPEG，相应的 `web_preview` 关闭时返回 HTTP 503。启用代理后注册 `GET /stream/proxy` 及代理控制接口。

## 访问控制

`server.allowed_ips` 非空时，FastAPI 允许列表中的来源和本机回环地址，其他来源收到 HTTP 403。生成的 MediaMTX 配置将发布端限制为本机回环地址，并在列表非空时限制读取端。列表为空时，Web 和 RTSP 读取允许来自任意地址的连接。

## 摄像头

| 方法 | 路径 | 说明 |
|------|------|------|
| `POST` | `/api/webcam/enable` | 启用摄像头 RTSP 推流 |
| `POST` | `/api/webcam/disable` | 禁用摄像头 RTSP 推流 |
| `GET` | `/api/webcam/effects` | 获取摄像头效果配置 |
| `POST` | `/api/webcam/effects` | 更新摄像头效果配置（body: 效果字段 JSON） |

## 视频文件

| 方法 | 路径 | 说明 |
|------|------|------|
| `POST` | `/api/video/play` | 播放 |
| `POST` | `/api/video/pause` | 暂停 |
| `POST` | `/api/video/seek?seconds=N` | 跳转到第 N 秒 |
| `POST` | `/api/video/forward?seconds=3` | 前进 N 秒（默认 3） |
| `POST` | `/api/video/backward?seconds=3` | 后退 N 秒（默认 3） |
| `POST` | `/api/video/load` | 切换视频，body: `{"path": "filename.mp4"}` |
| `POST` | `/api/video/speed` | 设置速度，body: `{"value": 1.5}` 或 `{"delta": 0.1}` |
| `POST` | `/api/video/loop` | 传入 `{"mode": "single"}`，可选值为 `none`、`single`、`playlist` |
| `POST` | `/api/video/streaming/enable` | 开启视频 RTSP 推流 |
| `POST` | `/api/video/streaming/disable` | 关闭视频 RTSP 推流（保留 Web 预览） |
| `GET` | `/api/video/effects` | 获取视频效果配置 |
| `POST` | `/api/video/effects` | 更新视频效果配置 |

## 真实 RTSP 代理（`rtsp_proxy.enabled: true` 时可用）

| 方法 | 路径 | 说明 |
|------|------|------|
| `POST` | `/api/proxy/streaming/enable` | 开启代理 RTSP 推流 |
| `POST` | `/api/proxy/streaming/disable` | 关闭代理 RTSP 推流 |
| `POST` | `/api/proxy/reconnect` | 立即触发重连源摄像头 |
| `GET` | `/api/proxy/effects` | 获取代理效果配置 |
| `POST` | `/api/proxy/effects` | 更新代理效果配置 |

## 状态与列表

| 方法 | 路径 | 说明 |
|------|------|------|
| `GET` | `/api/status` | 返回 `webcam`、`video`、`videos_list`，启用代理时额外返回 `proxy` |
| `GET` | `/api/videos` | 返回 `{"videos": [...]}` |

## 效果配置字段

三路视频源共用以下效果字段。GET 返回当前配置，POST 接收 JSON 并返回更新后的配置。摄像头启动时会开启 `flip_h`。

```json
{
  "all_enabled": false,
  "preview_enabled": false,
  "black_screen": false,
  "noise_enabled": false,
  "noise_gaussian_sigma": 20.0,
  "noise_sp_prob": 0.03,
  "blur_enabled": false,
  "blur_type": "gaussian",
  "blur_kernel": 7,
  "blur_motion_angle": 0.0,
  "blur_motion_length": 15,
  "occlusion_enabled": false,
  "occlusion_count": 3,
  "occlusion_max_size": 80,
  "occlusion_colors": ["black"],
  "occlusion_refresh_sec": 2.0,
  "brightness_enabled": false,
  "brightness_value": 0,
  "contrast_enabled": false,
  "contrast_value": 1.0,
  "color_enabled": false,
  "color_hue_shift": 0.0,
  "color_saturation": 1.0,
  "color_temperature": 0.0,
  "color_brightness_bias": 0.5,
  "color_invert": false,
  "mosaic_enabled": false,
  "mosaic_block_size": 16,
  "mosaic_blur_radius": 0,
  "overlay_enabled": false,
  "overlay_r": 0,
  "overlay_g": 0,
  "overlay_b": 0,
  "overlay_opacity": 0.5,
  "flip_h": false
}
```

> **说明**：亮度（`brightness_enabled`）和对比度（`contrast_enabled`）在 Web UI 中合并为一个开关（两个字段同时切换）；API 仍可独立控制。
> `flip_h` 独立于干扰总开关，始终影响预览和 RTSP 画面；摄像头默认开启。

# 代码风格

Python 使用四空格缩进。模块、函数和方法使用 `snake_case`，类使用 `PascalCase`，私有辅助函数可用下划线开头，如 `_resolve_encoder`。类型标注沿用同模块的写法。仓库尚未配置格式化或 lint 工具。

效果处理、视频流和 HTTP 路由的职责见[架构](02-architecture.md)。依赖声明位于 `pyproject.toml`，`uv.lock` 记录解析后的版本。变更依赖时同时核对锁文件。

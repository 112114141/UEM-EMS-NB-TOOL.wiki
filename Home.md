## Repository Wiki


本 Wiki 包含两种正交知识维度，共 `12` 篇文档，不包含索引文件。

### Codebase（`3` 篇）

按模块树组织，目录层级表示模块父子关系，主要用于了解模块职责、功能边界、模块关系及相关代码文件。

| 模块 | 路径 | 说明 |
|------|------|------|
| &nbsp;&nbsp;抢课核心引擎 | `抢课核心引擎` | 教务系统选课接口探测、时间校准、课程解析与秒抢提交全流程 |
| &nbsp;&nbsp;图形界面 | `图形界面` | 基于 tkinter 的抢课工具图形界面，提供 Cookie 输入验证、课程拉取勾选、时间设置与彩色日志展示 |
| &nbsp;&nbsp;程序入口 | `程序入口` | 抢课项目的程序入口文件，负责引导启动图形用户界面 |

### Repo Knowledge（`9` 篇）

按横切主题组织，主要用于了解全仓的架构设计、工程规范和公共机制。

| Category | 标题 | 路径 |
|----------|------|------|
| build_system | 构建系统 | `构建系统` |
| configuration_system | 配置体系 | `配置体系` |
| logging_system | 日志系统 | `日志系统` |
| error_handling | 异常处理 | `异常处理` |
| dependency_management | 依赖管理 | `依赖管理` |
| business_term | 业务术语表 | `业务术语` |
| external_dependency | requests | `外部依赖-requests` |
| external_dependency | tkinter | `外部依赖-tkinter` |
| external_dependency | PyInstaller | `外部依赖-pyinstaller` |

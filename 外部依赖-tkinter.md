# tkinter

本项目使用 Python 标准库 tkinter 构建抢课工具的桌面图形界面，在 `ui.py` 中通过 `import tkinter as tk` 与 `from tkinter import ttk, scrolledtext, messagebox` 引入，作为零额外依赖的 GUI 方案，负责承载 Cookie 输入、课程列表展示、抢课控制与日志输出等全部交互。

## 集成方式

界面入口为 `GrabUI` 类，构造函数中创建 `tk.Tk()` 作为主窗口并设置标题、尺寸与最小尺寸（ui.py:26），随后调用 `_build_ui` 完成布局、`_center_window` 实现居中显示。布局以 `ttk` 控件为主：`ttk.LabelFrame` 划分「选课信息」「课程列表」等功能区块，`ttk.Entry` 接收日期与时间输入，`ttk.Button` 触发验证、拉取、刷新余量、开始抢课等动作，`ttk.Treeview` 承载课程表格（ui.py:121）；日志区使用 `scrolledtext.ScrolledText` 提供一个带滚动条的只读文本框（ui.py:197）；提示与确认统一通过 `messagebox` 的 `showwarning`、`showerror`、`askyesno` 弹窗完成。因网络请求等耗时操作在后台线程执行，线程不能直接操作控件，故所有 UI 更新均通过 `root.after(0, ...)` 回调切回主线程执行（ui.py:324），保证 tkinter 的单线程安全约束。

## 配置要点

字体通过工具函数集中管理：`_font` 依据 `platform.system()` 判断平台，Windows 使用「微软雅黑」、macOS 使用「PingFang SC」，并支持粗体、下划线样式（ui.py:10）；`_mono_font` 为日志区选择等宽字体，Windows 用「Consolas」、macOS 用「Menlo」（ui.py:20）。日志着色通过 `ScrolledText.tag_config` 定义语义标签：`success` 绿色、`error` 红色、`warning` 橙色、`info` 蓝色（ui.py:203），追加日志时按级别套用对应 tag 实现分色显示。窗口尺寸在 `_center_window` 中根据屏幕分辨率自适应计算（约屏宽 72%、屏高 88%，并夹在 760×620 至 920×880 之间）后居中。`Treeview` 通过 `columns` 定义勾选、课序号、教学班、余量、容量等列并逐一 `column` 配置宽度与对齐；同时用 `tag_configure('sel_row', ...)` 为已勾选行设置浅绿背景高亮（ui.py:139），提升可读性。

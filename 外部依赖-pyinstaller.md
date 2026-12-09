# PyInstaller

PyInstaller 是本项目的打包工具，负责将 Python 源码（入口 `main.py`）连同依赖打包为免安装的单文件 Windows 可执行程序 `NB-TOOL.exe`，用户双击即可运行，无需预装 Python 或任何依赖。

## 集成方式

通过命令行 `pyinstaller --onefile --windowed --name "NB-TOOL" main.py` 完成打包。本地打包脚本 `build.bat` 与 CI 工作流 `.github/workflows/build.yml` 均使用完全相同的参数，先执行 `pip install requests pyinstaller` 安装依赖，再调用上述命令生成产物。

## 配置要点

- `--onefile`：将全部代码与依赖打包为单个 exe 文件；
- `--windowed`：以无控制台窗口的 GUI 模式运行；
- `--name "NB-TOOL"`：指定产物名称为 `NB-TOOL`；
- `main.py`：打包入口脚本；
- 产物路径为 `dist/NB-TOOL.exe`，本地脚本检查该文件判断是否打包成功，CI 则将其上传至 GitHub Release。

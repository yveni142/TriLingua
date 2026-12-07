# TriLingua 同传翻译

适用于 Windows 10/11 x64 的中、俄、英实时同传工具。可使用本地模型离线识别和翻译，也可在模型设置中接入阿里云百炼。

## 下载与启动

从 [GitHub Releases](https://github.com/yveni142/TriLingua/releases/latest) 下载 `TriLingua-Windows-x64.zip`。解压完整文件夹，双击 `TriLingua-Deploy.exe`。包内附带 Whisper Small 与 Hy-MT2 1.8B Q4，可以直接开始离线同传。

可选的 Whisper Large V3 Turbo、Qwen3-ASR 1.7B、Hy-MT3 7B Q4 与 NVIDIA CUDA 运行库可通过包内的「安装可选模型.cmd」安装。详细用法和许可证随程序提供。

## 使用

- 在主界面选择字幕语言并开始同传。自动音频输入跟随 Windows 默认录音设备。
- 在「模型设置」中选择本地模型，或填入自己的百炼 API Key 并切换到在线模式。
- 字幕窗口可全屏、置顶浮窗和调整字号。开启会议纪要后，可以查看和导出保存的会议记录。

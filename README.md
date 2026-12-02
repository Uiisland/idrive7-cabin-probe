# Cabin Probe · BMW iDrive 7

Cabin Probe 是用于 BMW iDrive 7 的只读座舱信号采集工具，显示并记录门窗、座椅和氛围灯反馈。

## 用 MGU Store 安装

1. 在 MGU Store 中打开 **Settings → Add source**，输入 `Uiisland/idrive7-cabin-probe`。
2. 选择 **Releases**，然后安装 **Cabin Probe**。
3. 从 iDrive 应用列表打开 Cabin Probe。

停车后点 **Start capture**，逐项操作原车门窗、座椅加热和氛围灯，再点 **Stop capture**。报告页会显示 `cabin-probe-report.json` 的保存位置。可通过车机上的 Phone Terminal 或已有 SSH 连接下载。

此版本需要已安装 MGU Store 的 iDrive 7 车机。软件在本地通过模拟测试，实车信号兼容性待验证。

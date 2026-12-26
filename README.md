# TXT小说下载器 · 发布仓

本仓只放成品：exe、分片与自动更新清单；源码与版本历史在私有仓 Limiluna/novel-downloader。

- `releases/NovelDownloader_v2.1.exe` — 程序本体（单文件，无控制台）
- `releases/chunks/v2.1/NN.bin` — 程序本体的 512KB 分片（更新时逐片下载、重试、拼接后整包 sha256 校验）
- `latest.json` — 自动更新清单（version / path / file / size / sha256 / notes / chunk_size / chunks）

## 自动更新

程序启动约 1.5 秒后静默读本仓 `latest.json`，发现更高版本时弹窗提示；确认后分片下载 exe、校验 sha256，写 PowerShell 脚本等进程退出后替换原 exe 并重启。顶栏「检查更新」可手动触发。

# TXT小说下载器 · 发布仓

本仓只放成品：分片与自动更新清单；源码与版本历史在私有仓 Limiluna/novel-downloader。

- `releases/chunks/v2.2/NN.bin` — 当前版 v2.2 程序本体的 23 个 512KB 分片（更新时逐片下载、重试、拼接后整包 sha256 校验）
- `releases/NovelDownloader_v2.1.exe` — 旧版 v2.1 整包 exe（保留）
- `latest.json` — 自动更新清单（version / path / file / size / sha256 / notes / chunk_size / chunks）

## 自动更新

程序启动约 1.5 秒后静默读本仓 `latest.json`，发现更高版本时弹窗提示；确认后分片下载 exe、校验 sha256，写 PowerShell 脚本等进程退出后替换原 exe 并重启。顶栏「检查更新」可手动触发。

## 更新日志

- v2.2（2026-12-27）：新增 夸克小说网 / 顶点书屋 / 新龙小说网 三个耽美书源；多 IP 自动重试。
- v2.1（2026-12-26）：自动更新 + 稳健保存目录。

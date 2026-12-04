# flowfile-updates

Flowfile 自动更新清单仓库。配合帽子云静态托管，软件端定时拉取：

    https://<应用名>.maozi.io/update-manifest.json

## 发版流程
1. 改 `update-manifest.json` 的 `latestVersion` / `releaseNotes` / 下载地址；
2. `git push`——帽子云自动重新部署，软件端 24 小时内感知。

字段约定：
- `latestVersion`：语义化版本，与 `package.json` 一致
- `releaseNotes`：Markdown 文本，软件内直接渲染
- `downloadUrls.windows`：MS Store 安装页链接（ms-windows-store://pdp/?ProductId=...）或直链
- `minSupportedVersion`：低于此版本软件提示「必须更新」（强更开关）

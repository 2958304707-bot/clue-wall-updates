# clue-wall-updates

《线索墙》的程序更新包仓库。每次发布包含两个文件：

- `clue-wall-update-<版本>.zip`：程序文件（`app/`、`shared/`、`native/` 下的脚本），不含语音模型和 Python 运行时。
- `latest.json`：版本号、更新包的大小和 sha256、说明，以及主电脑的签名。

线索墙程序从这里的最新 Release 检查更新，核对签名和校验值后安装。
请不要在这个仓库里上传其他内容。

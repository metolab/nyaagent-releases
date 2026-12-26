# NyaAgent 发布文件

NyaAgent 的程序：节点（`nyaagent-agent`）、面板（`nyaagent-server`）与命令行（`nyaagent-ctl`）。由源码仓库的 GitHub Actions 构建并上传，这里不接受改动。

面板与节点自己从这里下载，不需要手动取。两处内容相同，互为备份：

- GitHub：<https://github.com/metolab/nyaagent-releases/releases>
- cnb.cool：<https://cnb.cool/lynmoe/nyaagent-release/-/releases>

每个版本带清单 `release.json`（各文件的大小与 sha256）和它的 Ed25519 签名 `release.json.sig`；面板只认签过名的清单。

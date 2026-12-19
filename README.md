# 片到家 · qq-mediary-stack

**在 QQ 发个片名，影片自动转存到夸克网盘，打开极空间的极影视就能看。**

https://github.com/user-attachments/assets/c3ece044-92ac-456a-b86e-96e9d7492fd2

原片留在夸克，NAS 只保存 `.strm` 播放链接。发剧名也能追更、补齐缺集。

## 第一次部署

准备一台能运行 Docker 的极空间 NAS、一个夸克网盘账号和一个支持工具调用的 OpenAI 兼容模型 API Key。打包镜像的电脑需要 Git 和带 Buildx 的 Docker。

1. [申请 QQ 机器人](docs/QQ机器人申请与配置指南.md) · 确认能接收单聊消息，拿到 AppID 和 AppSecret，把自己的 QQ 加为沙箱体验者。
2. [部署到极空间并建库](docs/极空间部署与极影视建库教程.md) · 从打包镜像开始，接入夸克、设置白名单，再用一部影片验证播放。可用极空间面板或命令行。

## 怎么用

私聊机器人，发一句 `星际穿越 2014`。如果有多个候选，10 分钟内回复序号即可。

| 发给机器人 | 作用 |
| --- | --- |
| `/帮助` | 查看用法，首次配置时也用它测试收发 |
| `/状态` | 查看机器人正在跟踪的任务 |
| `/刷新` | 请求同步播放链接。同步后可在极影视手动扫描媒体库 |

## 项目组成

本仓库提供 QQ 机器人、同步服务和 Docker Compose 配置。

- **点片**　`qqbot` 通过 [botpy](https://github.com/tencent-connect/botpy) 收发消息，处理白名单、选片和完成通知。
- **转存**　[Mediary Scout](https://github.com/fancydirty/mediary-scout) 调用 [PanSou](https://github.com/fish2018/pansou-web) 搜索资源，将选中的影片转存到夸克。
- **入库**　`strm-sync` 触发 [OpenList](https://github.com/OpenListTeam/OpenList) 生成播放链接，供极影视扫描。

本仓库代码采用 [MIT 许可](LICENSE)。请仅处理你有权使用的内容。

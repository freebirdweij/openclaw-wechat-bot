# 微信 OpenClaw 智能助手

这是一个把 Windows 微信和 OpenClaw agent 连接起来的软件。配置完成后，可以让微信私聊或群聊消息转给 OpenClaw agent，由 agent 自动生成回复。

## 推荐版本

当前推荐发布组合：

微信测安装在一电脑的windows系统，openclaw安装在另一电脑的Linux中可用：
- `packages/wechat-bot-split-windows-bridge.zip`
- `packages/wechat-bot-split-openclaw-linux.tar.gz`

微信测与openclaw均安装在同一电脑的windows系统中可用：
- `packages/wechat-bot-all-in-one-windows-native`

微信测与openclaw均安装在同一电脑的，openclaw安装在WSL中可用：
- `packages/wechat-bot-all-in-one-windows-wsl`

微信测安装在一电脑的windows系统，openclaw安装在另一电脑的WSL中可用：
- `packages/wechat-bot-split-windows-bridge.zip`
- `packages/wechat-bot-split-openclaw-windows-wsl.zip`

微信测安装在一电脑的windows系统，openclaw安装在另一电脑的windows中可用：
- `packages/wechat-bot-split-windows-bridge.zip`
- `packages/wechat-bot-split-openclaw-windows-native.zip`

推荐部署方式：

- Windows 电脑运行微信侧桥接程序。
- Linux 服务器、虚拟机、Docker 或 WSL 运行 OpenClaw 对接侧。
- 两侧通过 `WINDOWS_WECHAT_API_URL` 连接。

## 安装使用
- 本软件安装使用非常简单，拿windows一体包作为例子`packages/wechat-bot-all-in-one-windows-native.zip`，
- 只需要解压一体包，然后双击安装脚本 `Install-All-In-One.bat`安装项目依赖`即完成安装，
- 然后双击一体运行脚本 `Start-All-In-One.bat`启动软件就可以使用了。

## 当前版本状态

- 版本标记：`important-2026-04-26-linux-verified`
- Git 提交：`39b7698`
- 所有版本已实测：Windows 微信侧 + Linux OpenClaw 侧分离部署。


## 适合谁

- 已经在使用 OpenClaw，希望接入微信的人。
- 想让微信群或私聊自动转给 agent 回答的人。
- 需要一个可私有部署、可定制的微信智能助手的人。

## 联系

请联系作者邮箱：

```text
30257002@qq.com
```

免费使用

## 重要提醒

- 本软件不包含 Python、Node.js、OpenClaw 的安装包，用户需要提前安装好基础环境。
- 微信自动化能力依赖本机微信客户端状态，使用前请确认微信已登录。
- OpenClaw 模型、API key、agent 配置由用户自行准备；也可以购买远程协助服务。
- 群聊默认建议设置为“仅 @ 机器人时回复”，避免误回复和刷屏。


# 常见问题

## 需要安装 Python 和 Node.js 吗？

需要。本软件会安装项目依赖，但不负责安装 Python 和 Node.js 本体。

## 推荐使用哪个包？

当前推荐：

- Windows 微信侧：`wechat-bot-split-windows-bridge.zip`
- Linux OpenClaw 侧：`wechat-bot-split-openclaw-linux.tar.gz`

## 为什么不推荐一开始用一体包？

一体包更方便，但 Windows、WSL、OpenClaw 环境差异比较大。当前优先推荐已实测通过的分离部署方式。

## 群聊会不会乱回复？

默认建议设置为“仅 @ 机器人时回复”。这样可以避免群聊里普通消息触发机器人。

## 出现 OpenClaw is temporarily unavailable 怎么办？

先在 OpenClaw 侧运行：

```bash
openclaw agent --agent main --message "请只回复 OK" --json
```

如果 OpenClaw 自己也不能返回文本，需要先修 OpenClaw 或模型配置。

如果 OpenClaw 能返回文本，请检查 `.env`：

```env
DEFAULT_AGENT="main"
OPENCLAW_EXECUTION_MODE="gateway"
MESSAGE_TIMEOUT_MS=300000
```

## 为什么回复慢？

首次调用 OpenClaw agent 可能加载上下文、初始化会话、调用大模型，所以可能较慢。当前默认超时是 5 分钟。

## 能否定制？

可以。请联系作者邮箱：

```text
30257002@qq.com
```


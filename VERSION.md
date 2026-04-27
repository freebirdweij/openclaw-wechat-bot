# 版本信息

## 当前重要版本

- 版本标签：`important-2026-04-26-linux-verified`
- Git 提交：`39b7698`
- 定版日期：2026-04-26

## 验证状态

- `wechat-bot-split-openclaw-linux.tar.gz`：已在 Docker Linux 环境中实测通过。
- `wechat-bot-split-windows-bridge.zip`：作为推荐 Windows 微信侧包发布。

## 包体检查项目

所有 OpenClaw 侧包已确认：

- `DEFAULT_AGENT="main"`
- `MESSAGE_TIMEOUT_MS=300000`
- `OPENCLAW_EXECUTION_MODE="gateway"`
- OpenClaw CLI 调用包含 `--agent`
- 支持解析 stderr/stdout 混合输出中的 JSON
- 用户包内不包含 `LICENSE-ACTIVATION.md`


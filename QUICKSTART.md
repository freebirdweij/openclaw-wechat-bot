# 快速安装说明

## 推荐部署方式

推荐使用分离部署：

- Windows 微信侧：`packages/wechat-bot-split-windows-bridge.zip`
- Linux OpenClaw 侧：`packages/wechat-bot-split-openclaw-linux.tar.gz`

## 1. Windows 微信侧

1. 解压 `wechat-bot-split-windows-bridge.zip`。
2. 双击 `Install-Windows-Bridge.bat` 安装依赖。
3. 双击 `Start-WeChat-Bridge.bat` 启动微信桥接服务。
4. 浏览器打开配置页，确认微信侧服务正常。
5. 记录 Windows 微信侧地址，例如：

```text
http://192.168.2.109:5000
```

## 2. Linux OpenClaw 侧

1. 把 `wechat-bot-split-openclaw-linux.tar.gz` 上传到 Linux。
2. 解压：

```bash
tar -xzf wechat-bot-split-openclaw-linux.tar.gz
cd wechat-bot-split-openclaw-linux
```

3. 安装依赖：

```bash
bash Install-OpenClaw-Side.sh
```

4. 修改配置：

```bash
nano openclaw-side/.env
```

重点修改：

```env
WINDOWS_WECHAT_API_URL="http://你的Windows微信侧IP:5000"
DEFAULT_AGENT="main"
OPENCLAW_EXECUTION_MODE="gateway"
MESSAGE_TIMEOUT_MS=300000
```

5. 启动：

```bash
bash Start-OpenClaw-Side.sh
```

## 3. 测试

1. Windows 微信侧配置页面选择要监听的会话。
2. 私聊发送一条消息测试。
3. 群聊建议先测试 @ 机器人触发。

如果回复 `OpenClaw is temporarily unavailable`，请先确认：

- OpenClaw gateway 是否启动。
- `openclaw agent --agent main --message "请只回复 OK" --json` 是否能返回文本。
- `.env` 中 `DEFAULT_AGENT` 是否是实际存在的 agent。


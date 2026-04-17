# OpenCode Config Dotfiles

我的 OpenCode 配置同步仓库。

## 包含内容

- `opencode.json` - OpenCode 主配置
- `oh-my-openagent.json` - Agent 模型配置
- `skills/` - 自定义 Skills
- `command/` - 命令定义

##⚠️ 重要：API Key

`opencode.json` 中的 API Key 已替换为占位符 `YOUR_API_KEY_HERE`。

在新电脑上使用时，请手动替换为你的实际 API Key。

##在新电脑上使用

```bash
# 1. 克隆仓库
git clone https://github.com/pxt622/dotfiles.git ~/.opencode

# 2. 恢复 API Key
# 编辑 ~/.opencode/opencode.json，替换 YOUR_API_KEY_HERE 为你的实际 API Key

# 3. 安装依赖
cd ~/.opencode
npm install
```

## 手动创建 auth.json（可选）

如果你使用需要认证的 provider，在 `~/.opencode/` 目录下创建 `auth.json`：

```json
{
  "bailian": "your-api-key-here"
}
```

# Feishu Image Bot Skill

这是一个面向 Codex 的可分享 skill 仓库，用来构建和排查飞书机器人处理图片消息的完整链路，尤其适合“飞书收图没问题，但 Claude CLI 吃图不稳定”的场景。

## 这个 skill 能做什么

- 处理飞书 `text`、`image`、`post` 三类消息
- 从群聊 `@机器人 + 图片` 的富文本消息里提取 `image_key`
- 使用 `message_id + image_key` 下载飞书图片资源
- 把图片落到本地临时文件，再交给 Claude Code CLI 按文件路径读取
- 使用 `--add-dir` 给 Claude 开放最小必要目录权限
- 用 `message_id` 去重、启动时间过滤、单实例锁来减少重复回复
- 提供这一整条链路最常用的日志点和排障顺序

## 仓库结构

- `feishu-image-bot/SKILL.md`：skill 主说明
- `feishu-image-bot/references/feishu-image-bot-notes.md`：消息样例、日志建议、排查清单
- `feishu-image-bot/agents/openai.yaml`：可选 agent 元数据

## 安装方法

把内部的 `feishu-image-bot` 目录复制到你的 Codex skills 目录中。

常见位置：

```text
%USERPROFILE%\.codex\skills\feishu-image-bot
```

如果你是通过 git clone 这个仓库来使用，请只把内部的 `feishu-image-bot` 目录复制或软链接到 `%USERPROFILE%\.codex\skills` 下。

## 适合的使用场景

当你遇到下面这些问题时，这个 skill 很合适：

- 飞书机器人能回文本，但不会处理图片
- 群里 `@机器人 + 图片` 实际收到的是 `post`，不是 `image`
- Claude Code CLI 无法读取本地图片文件
- 一张图片被机器人回复多次
- 机器人重启后把旧图片又重新回复了一遍
- 你想避免继续依赖不稳定的 `stream-json` 图片输入方式

## 推荐实现方式

这个 skill 假设你按下面这条链路实现机器人：

1. 接收 `im.message.receive_v1`
2. 解析 `text`、`image`、`post`
3. 从飞书下载图片
4. 把图片写入专用临时目录
5. 调用 `claude --add-dir <temp-dir> --print ...`
6. 回复原消息
7. 记录 `message_id`，并跳过重复或历史事件

## 注意事项

- 这是 skill 仓库，不是一个独立应用项目
- 对 Claude CLI 的推荐做法是“本地文件路径 + `--add-dir`”，不是把 API 风格的图片 block 硬塞进 `claude --print`
- 如果你的环境在公司内网、已经能正常使用 Claude Code CLI，但没有现成的多模态 HTTP API，这个 skill 会特别实用

# Feishu Image Bot Skill

A shareable Codex skill repository for building and debugging Feishu/Lark bots that receive `@` mentions, download image messages, and analyze them through Claude Code CLI.

## What this skill does

- handles Feishu `text`, `image`, and rich-text `post` messages
- extracts `image_key` values from group image mentions
- downloads image resources with `message_id + image_key`
- passes local image files to Claude Code CLI using file paths instead of unsupported image JSON stdin tricks
- grants Claude access to the temp image directory with `--add-dir`
- helps prevent duplicate replies with message-id dedupe, startup-time filtering, and single-instance locking
- documents the most useful logging and debugging checkpoints for this workflow

## Repository layout

- `feishu-image-bot/SKILL.md`: main skill instructions
- `feishu-image-bot/references/feishu-image-bot-notes.md`: concrete message shapes, logging points, and debugging checklist
- `feishu-image-bot/agents/openai.yaml`: optional agent metadata for UI discovery

## Install

Copy the inner `feishu-image-bot` folder into your Codex skills directory.

Typical location:

```text
%USERPROFILE%\.codex\skills\feishu-image-bot
```

If you clone this repository for local use, copy or symlink only the inner `feishu-image-bot` folder into `%USERPROFILE%\.codex\skills`.

For Chinese instructions, see [`README_zh.md`](./README_zh.md).

## When to use this skill

Use this skill when you need Codex to help with any of the following:

- a Feishu bot can reply to text but not to image messages
- `@机器人 + 图片` arrives as `post` and is not parsed correctly
- Claude Code CLI cannot read the downloaded image file
- the bot replies multiple times to one image
- the bot replays old messages after reconnect or restart
- you need a stable image-analysis flow without relying on unsupported `stream-json` image input

## Expected implementation pattern

The skill assumes this bot flow:

1. receive `im.message.receive_v1`
2. parse `text`, `image`, and `post`
3. download the image from Feishu
4. write the image into a dedicated temp directory
5. call `claude --add-dir <temp-dir> --print ...`
6. reply to the original message
7. record `message_id` and skip stale or duplicate events

## Notes

- this repository is intended to be shared as a skill library, not as an application package
- the recommended Claude path is file-based image reading with `--add-dir`, not API-style image blocks piped into `claude --print`
- the skill is especially useful on internal-network setups where Claude Code CLI already works but direct multimodal HTTP APIs are not yet available

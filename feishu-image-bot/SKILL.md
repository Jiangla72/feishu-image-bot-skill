---
name: feishu-image-bot
description: Build, debug, or review Feishu/Lark bots that receive `@` mentions, process `text`, `image`, or `post` messages, download image resources from Feishu, and pass local image files to Claude Code CLI for analysis. Use when Codex needs to implement or troubleshoot Feishu event subscription, message parsing, duplicate replies, stale-message replay after reconnect, Claude CLI file permissions, or image-to-reply workflows in Python bots.
---

# Feishu Image Bot

Implement the bot flow in this order:

1. Receive `im.message.receive_v1` events.
2. Filter to user messages and bot-relevant chats.
3. Parse `text`, `image`, and `post` message bodies.
4. Download images from Feishu with `message_id + image_key`.
5. Write image bytes to a temporary local file.
6. Call Claude Code CLI with file-path access to that temp directory.
7. Reply to the original Feishu message.
8. Record processed message IDs to avoid duplicate replies.

## Core workflow

### 1. Parse the incoming message correctly

- Treat plain text messages as `msg_type=text`.
- Treat image-rich mentions in group chats as `msg_type=post` first. Feishu often sends `@机器人 + 图片` as a rich-text `post`, not a standalone `image`.
- For `post` content, extract both:
  - text fragments from `tag=text`
  - image keys from `tag=img`
- Keep only the first image unless the product explicitly needs multi-image support.

### 2. Download the image from Feishu

- Use Feishu message resource download with:
  - `message_id`
  - `file_key=image_key`
  - `type=image`
- Log `message_id`, `image_key`, and byte size after download.
- If download fails, return a user-facing retry message instead of crashing the handler.

### 3. Pass the image to Claude Code CLI by local path

- Do not send API-style `base64` image blocks to `claude --print`.
- Save image bytes to a temporary file such as `data/tmp_images/*.jpg`.
- Detect the file type from bytes before choosing the suffix.
- Build a plain-text prompt that includes:
  - a short instruction to analyze the image
  - the relative file path
  - the absolute file path
  - optional recent conversation history
  - the user caption if one exists
- Tell Claude to say explicitly if it cannot read the file.

### 4. Grant Claude permission to read the temp directory

- When calling Claude CLI for images, add `--add-dir <temp-image-dir>`.
- Prefer `--add-dir` over `--dangerously-skip-permissions`.
- Keep the allowed directory narrow, for example `data/tmp_images`.

### 5. Clean up temp files

- Delete the temporary image file after the Claude call returns.
- Warn in logs if cleanup fails, but do not fail the user reply just because deletion failed.

## Stability guards

### Deduplicate messages

- Persist `message_id` locally, for example in SQLite.
- Claim the message before doing expensive work.
- If the same `message_id` appears again, log and skip it.

### Ignore stale messages after startup

- Feishu long-connection reconnects may replay older events.
- Compare message `create_time` with the current process startup time.
- Ignore startup-earlier messages unless the product explicitly wants backlog replay.

### Prevent multi-instance duplicates

- Use a single-instance process lock, for example `data/bot.lock`.
- Log the current PID on startup.
- Exit immediately if another bot instance already holds the lock.

## Common failure modes

- Bot replies multiple times to one image:
  - multiple Python processes are running
  - `message_id` is not persisted or not claimed early enough
- Bot reprocesses old images on restart:
  - startup-time filtering is missing
- Claude says it cannot read the image:
  - temp file exists but `--add-dir` is missing
  - wrong path was placed in the prompt
- Claude CLI exits with image-related errors:
  - code is trying to use unsupported `stream-json` image input
- Group `@机器人 + 图片` never triggers image handling:
  - code only handles `msg_type=image` and forgets `msg_type=post`

## Implementation checklist

- Check `chat_type`, `msg_type`, `mentions`, and sender type before replying.
- Support both `post` and `image` message parsing.
- Download images with Feishu message resources API.
- Save images under a dedicated temp directory.
- Detect JPEG/PNG/GIF/WebP from magic bytes.
- Call Claude CLI with `--add-dir`.
- Store processed `message_id` values.
- Filter stale messages by `create_time`.
- Use a single-instance lock.
- Log enough detail to trace download, Claude call, and reply status.

## References

- Load [references/feishu-image-bot-notes.md](references/feishu-image-bot-notes.md) when you need concrete implementation patterns, log signatures, or debugging checklists.

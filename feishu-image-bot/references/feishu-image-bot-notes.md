# Feishu Image Bot Notes

## Feishu message patterns

### Text mention

```json
{"text":"@_user_1 你在吗"}
```

### Rich-text image mention

```json
{
  "title": "",
  "content": [
    [
      {"tag":"at","user_id":"@_user_1","user_name":"机器人","style":[]},
      {"tag":"text","text":" ","style":[]}
    ],
    [
      {"tag":"img","image_key":"img_v3_xxx","width":485,"height":572}
    ]
  ]
}
```

## Recommended logging points

- incoming `message_id`
- message `create_time`
- process startup timestamp
- `msg_type`, `chat_type`, `mentions`
- image download start and success
- temp file path
- Claude image reply preview
- reply API success or failure

## Debugging order

1. Confirm the bot process started once and printed one PID.
2. Confirm the incoming event is `post` or `image`.
3. Confirm image download succeeded and returned non-zero bytes.
4. Confirm a temp file was created.
5. Confirm the Claude invocation included `--add-dir`.
6. Confirm the reply call succeeded.

## Practical rules

- Prefer SQLite for `message_id` dedupe because process restarts are common.
- Keep image history textual; do not try to replay old image binaries into history.
- Keep temp files in one dedicated directory so CLI permissions stay narrow.
- Default to skipping startup-earlier messages for long-connection bots.

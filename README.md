# Chat Log Render

[中文说明](README.zh-CN.md)

Render chat logs into chat-bubble cards inside your Obsidian notes. Paste a raw chat export (WeChat, QQ, or any `name + time + message` text) into a ` ```chat ` code block and it becomes a clean chat UI in reading view.

| Paste raw export → rendered card | Media, system lines & right-side bubbles |
|---|---|
| ![Chat Log Render demo 1](screenshots/shot1.png) | ![Chat Log Render demo 2](screenshots/shot2.png) |

Each screenshot shows the source code block above and the rendered result below (all data in the screenshots is fictional).

## Features

- **Paste and go** — no rigid schema. Paste chat text straight from WeChat mobile multi-select, PC exports, or handwritten notes.
- **Three header formats** auto-detected:
  - Name line followed by a time line (WeChat mobile export):

    ```
    Alice
    2026/11/19 9:31
    Good morning!
    ```
  - Name and datetime on one line (PC export):

    ```
    Alice 2026/11/19 9:31:02
    Good morning!
    ```
  - Bracket style:

    ```
    [2026/11/19 9:31:02] Alice: Good morning!
    ```
- **Smart parsing** — data timestamps inside message bodies (e.g. `2026-10-17 13:34:02` pasted as part of a debug log) are kept as body text, not misread as new messages.
- **Images inside bubbles** — standard Markdown `![alt](path)`, relative paths (`../../../附件/img.png`), and Obsidian embeds `![[img.png]]` all render as real images inside the bubble. Path resolution tries vault-relative → note-relative → filename lookup.
- **Media lines** — `[image]`, `[file]`, `[voice]`, `[video]` and similar lines render as media cards with icons.
- **System lines** — a line starting with `>` renders as a centered grey system notice (e.g. "Merged forwarded messages").
- **Date dividers** — inserted automatically when the date changes.
- **Avatars** — deterministic colors from the sender name hash; first character as the avatar letter.
- **Title** — a `# heading` on the first line becomes the chat window title (group name).

## Usage

````markdown
```chat
# Project Team

Alice
2026/11/19 9:31
Which API was it?

Bob
2026/11/19 9:46
Project ID: bf5ad9cf
API: POST /project/update
- When was it changed
2026-10-17 13:34:02
```
````

Accepted code block languages: `chat`, `chatlog`, `wechat`.

## Settings

| Setting | Description |
|---------|-------------|
| Right-side name | Your own nickname in the chat. Messages from this sender render as green bubbles on the right (like WeChat). Empty = all left. |
| Show avatars | Toggle avatar blocks on/off. |

## Manual install

1. Download `main.js`, `manifest.json`, `styles.css` from the latest release.
2. Put them in `<vault>/.obsidian/plugins/obsidian-chat-log-render/`.
3. Enable "Chat Log Render" in Settings → Community plugins.

## How parsing works

The parser scans the block twice: first it classifies every line (time header / nick line / body / system / media), then it groups lines into messages. A standalone time line right after body text is treated as data inside the message (common when pasting debug logs); only time lines preceded by a blank line or another message start a new message.

## Compatibility

- Requires Obsidian 1.0.0 or later.
- Works on desktop and mobile (pure JS, no build step).

## License

[MIT](LICENSE)

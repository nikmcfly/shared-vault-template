# Telegram inbox bot

A blueprint for a Telegram bot that captures anything you send it — text, voice, photo, link — and drops it as a markdown file into your vault's `00-inbox/`.

This is the missing piece of mobile capture. Obsidian Mobile is fine for reading but slow to open for a one-line idea. Telegram is already in your pocket and already open.

This document is a **spec, not code**. Every team writes their own implementation. Pick the stack you already know.

## What it does

- Accepts: text, voice notes, photos, documents, forwarded messages, links
- Writes: one markdown file per message into `00-inbox/<sender>/`
- Filename: `YYYY-MM-DD-HHMM-<short-slug>.md`
- Frontmatter: timestamp, sender, message type, chat ID, original message ID
- Voice: transcribed via Whisper (or any ASR you prefer) — transcript stored as the body, original audio attached
- Photos: stored as attachments, optionally OCR'd
- Links: fetched for title + a snippet alongside the URL

## Architecture

```
Telegram (mobile) ──→ Telegram Bot API ──→ Bot service on VPS
                                                  │
                                                  ├── transcription (Whisper)
                                                  ├── OCR (optional)
                                                  └── markdown writer
                                                          │
                                                          ▼
                                              vault/00-inbox/<sender>/
                                                          │
                                                          ▼ (via LiveSync)
                                                Obsidian on all devices
```

The bot runs on the same VPS as CouchDB. It writes markdown files to the vault folder on disk; LiveSync picks them up and replicates them to every connected client within seconds.

## Setup

1. Create a bot with [@BotFather](https://t.me/BotFather), get a token.
2. Find your Telegram user ID (send `/start` to [@userinfobot](https://t.me/userinfobot)).
3. Find your partner's user ID the same way.
4. Configure the bot service with both IDs and the path to the vault folder.
5. Run as a systemd service or in a Docker container on the VPS.

## Authorization

The bot must reject messages from anyone except the configured user IDs. Without this, anyone who guesses your bot username can write into your vault.

```python
ALLOWED_USERS = {
    111111111: "mine",  # your Telegram user ID
    222222222: "hers",  # your partner's
}

if message.from_user.id not in ALLOWED_USERS:
    return  # silently drop
sender = ALLOWED_USERS[message.from_user.id]
```

## Filename convention

```
00-inbox/mine/2026-05-11-1432-quick-thought-about-pricing.md
00-inbox/hers/2026-05-11-1605-photo-of-receipt.md
```

The slug is derived from the first line of the text (or a generic fallback for voice/photos: `voice-note`, `photo`, etc.). Keep slugs short — full context lives inside the file.

## Frontmatter shape

```yaml
---
source: telegram
sender: mine | hers
type: text | voice | photo | link | doc
timestamp: 2026-05-11T14:32:00Z
chat_id: 1234567890
message_id: 42
---
```

The frontmatter is what makes the inbox compile pass possible. Claude can read these tags and figure out who sent what, when, and in what form, without guessing.

## Handling each message type

**Text:** save body as-is.

**Voice:**
1. Download the `.ogg` file from Telegram.
2. Convert to `.wav` or `.mp3` if your ASR needs it.
3. Run transcription (Whisper API, `faster-whisper` local, etc.).
4. Save transcript as the body; save the audio file alongside in `00-inbox/<sender>/attachments/` or as an Obsidian-style `![[]]` embed.

**Photo:**
1. Download the largest size from Telegram.
2. Save into `00-inbox/<sender>/attachments/`.
3. (Optional) Run OCR — store extracted text in the body.
4. Reference the image with `![[]]` embed in the markdown body.

**Link:**
1. Detect URLs in the body.
2. Fetch the page (just enough for title + meta description; don't crawl).
3. Save URL + title + 2-3 lines of description in the body.

**Forwarded:** treat as text or media depending on what was forwarded, but preserve original sender info in the frontmatter.

## The compile pass

Capture is half the loop. The other half is making sure things get filed properly. Once a week (Sunday works well), run a Claude pass over `00-inbox/`:

```
Read everything in 00-inbox/.
For each note:
  1. Determine what it's about.
  2. Tag it (#idea, #task, #reference, etc.).
  3. Find related notes via wikilinks.
  4. Move it into the right zone (01-business / 02-mine / 03-hers / 04-us / 05-resources).
  5. If it contains a task, tag the owner (@a or @b).
Anything ambiguous: leave it in 00-inbox/ with a question for the sender.
```

The split-by-sender structure (`00-inbox/mine/` vs `00-inbox/hers/`) means Claude already knows whose half-formed thought it's reading before it even asks.

## Stack suggestions

**If you write Python:** `python-telegram-bot` or `aiogram` + the OpenAI Whisper API + `pathlib` for file writes. ~150 lines of code total.

**If you don't want to code:** [n8n](https://n8n.io) (self-hosted, free) — Telegram trigger node, conditional branches per message type, write-to-disk node. Slower to develop but easier to maintain visually. A workflow you can swap pieces in and out of without rewriting.

**If you want it managed:** Pipedream, Make.com — same shape, hosted.

## What we use

A small Python service on the same VPS as CouchDB. Whisper API for transcription. Plain `pathlib` writes to the vault folder. ~200 lines, runs under systemd, restarts if it crashes. Not in this template because every team's needs differ — but the spec above is everything you need to build your own.

## Security notes

- Use long, random bot tokens. Rotate if exposed.
- Restrict by Telegram user ID (allow-list, not block-list).
- Don't log message contents in plain text — they're private.
- Keep the bot's working directory inside the vault folder, not somewhere it can wander off to.
- If you store attachments in the vault, watch the size — `04-us/health/` with a year of photos can balloon past LiveSync's comfort zone.

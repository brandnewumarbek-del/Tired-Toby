# Toby

A Telegram bot with a dry personality, built on Telethon and the OpenAI API.

## What it does

- **Chat:** replies in private chats, and in groups when mentioned or replied to. It remembers small facts people share about themselves.
  - It sees the message being replied to and up to two above it, so a reply to an older message or to a video it posted makes sense.
  - In groups, replies to the videos and photos it posted are left alone unless they name the bot.
- **Downloads:** Instagram (reels, posts, stories), TikTok, YouTube (Shorts directly; long videos after a confirmation button), Pinterest and X/Twitter. Media is posted to the chat, and repeat links are sent instantly from cache. In groups where Toby is admin, link-only messages are cleaned up.
- **Cutting:**
  - Reply to any video with times (`0:30, 1:00`, `0:30-1:00`, `1:20` for 1:20 to the end, `0:30 dan 1:00 gacha`), or put the times after a link. You get just that piece.
  - Add `gif` to get a silent, looping GIF instead.
  - Cuts are instant stream copies that start on the exact frame.
  - For long YouTube videos, only the needed section is downloaded.
- **mp3:** reply `mp3` to a video to get its audio.
- **Web search:** uses Tavily when a question needs current info, with daily and monthly limits.
- **Bio stats:** the bot's profile shows total chats, users, videos sent and searches, updated as soon as they change.
- **Owner tools:** `.stats` for statistics, and `.reset` to set the bio stats back to zero. Download failures and expired logins are reported to the owner.
- **Upkeep:** a daily state backup and yt-dlp update.

## Setup

```bash
python3 -m venv venv && venv/bin/pip install -r requirements.txt
cp .env.example .env   # then fill it in
venv/bin/python tgai.py
```

`ffmpeg` and `ffprobe` need to be installed. For a server, there's a systemd unit in `tgai.service`: replace `__USER__` and `__DIR__` in it.

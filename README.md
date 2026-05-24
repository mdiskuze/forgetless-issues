# Forgetless

**Personal AI-powered inbox for everything you don't want to forget.**

Capture anything — text, links, photos, share from any app — and Forgetless automatically
categorises, enriches, and surfaces it at the right time using AI.

---

## Download

See [Releases](https://github.com/mdiskuze/forgetless-issues/releases) for the latest APK.

> This is a personal / single-tenant build. Requires Android 10+ (Pixel 8 Pro recommended).

---

## Setup

After installing, open **Settings** and configure:

1. **Claude API key** — get yours at [console.anthropic.com](https://console.anthropic.com/settings/keys)  
   Paste the `sk-ant-…` key. Stored encrypted, never leaves the device.

2. **Google sign-in** (optional) — for Calendar and Tasks integration:
   - You need a Google OAuth Web client ID from Google Cloud Console
   - Go to Settings → API keys → Google OAuth Web client ID
   - Then sign in with Google

---

## Features

- **Capture** — text, URLs, images (OCR), share intent from any app, paste from clipboard
- **AI triage** — Claude classifies tasks, events, follow-ups, and info automatically
- **Categories** — work, private, family, ... with custom colors, retention, quiet hours
- **Calendar** — monthly view with items, filter by type
- **Contacts map** — define people with nicknames, auto-assign categories
- **Reminders** — set once, snooze, urgent channel for time-sensitive items
- **Privacy** — encrypted database (SQLCipher), biometric lock, all keys stay on device
- **Import/Export** — JSON backup, ZIP with attachments, Google Keep Takeout import

---

## Reporting issues

Use [Issues](https://github.com/mdiskuze/forgetless-issues/issues) in this repository.

Please include:
- Android version and device
- What you expected vs. what happened
- Steps to reproduce

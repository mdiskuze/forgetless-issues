# Forgetless

**Personal AI-powered inbox for everything you don't want to forget.**

Capture anything — text, links, photos, share from any app — and Forgetless automatically
categorises, enriches, and surfaces it at the right time using AI.

---

## Download

See [Releases](https://github.com/mdiskuze/forgetless-issues/releases) for the latest APK.

> Requires Android 10+ (API 29). Pixel 8 Pro recommended for on-device AI (Gemini Nano).

---

## Setup

The app stores all credentials encrypted on your device. Nothing is hard-coded — you configure
everything in **Settings → API keys** after installing.

---

### 1. Claude API key (required for AI features)

Claude is the AI model used to classify and enrich captures.

1. Go to **[console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys)**
2. Click **Create Key**, give it a name (e.g. "Forgetless"), copy the `sk-ant-api03-…` value
3. In the app: **Settings → API keys → Claude API key** → paste the key → Save

The key is stored in Android `EncryptedSharedPreferences` (Keystore-backed). Only the last
4 characters are shown in Settings to confirm it is set.

> **Cost:** Forgetless uses Claude Haiku by default (~$0.25 / 1M input tokens). A typical capture
> costs a fraction of a cent. Set a daily/monthly budget in Settings to cap spending.

---

### 2. Google account + OAuth (required for Calendar, Tasks, Contacts sync)

Google integration requires you to create your own Google Cloud project because the app is a
personal sideload — it is not verified through Google's Play Store flow.

#### 2a. Create a Google Cloud project

1. Go to **[console.cloud.google.com](https://console.cloud.google.com)**
2. Click the project picker at the top → **New Project**
3. Name it (e.g. "Forgetless"), click **Create**

#### 2b. Enable the required APIs

In your new project, go to **APIs & Services → Library** and enable all three:

- **Google Calendar API**
- **Google Tasks API**
- **People API**

#### 2c. Configure the OAuth consent screen

1. Go to **APIs & Services → OAuth consent screen**
2. User type: **External** → Create
3. Fill in:
   - App name: `Forgetless`
   - User support email: your Google account
   - Developer contact email: your Google account
4. Click **Save and Continue** through Scopes and Test users
5. On the **Test users** step: click **Add users** → add your Google account email → Save
6. Finish the wizard

> The app stays in "Testing" mode — only the accounts you add as test users can sign in.
> This is fine for personal use and does not require Google verification.

#### 2d. Get the SHA-1 fingerprint of the APK

Android OAuth requires the signing certificate's SHA-1 to be registered. The pre-built APK
from Releases is signed with the standard Android debug keystore (generated on your machine
when you first run Android Studio or the Android SDK).

Run this in a terminal to get the SHA-1 of your debug keystore:

```bash
keytool -list -v \
  -keystore ~/.android/debug.keystore \
  -alias androiddebugkey \
  -storepass android \
  -keypass android \
  | grep "SHA1:"
```

Copy the `SHA1: XX:XX:XX:…` value (40 hex pairs separated by colons).

> If you built the APK from source on the same machine, this is the correct fingerprint.
> If you downloaded a pre-built APK from someone else, ask them for the SHA-1 of their
> debug keystore, or build from source yourself.

#### 2e. Create the Android OAuth client

1. Go to **APIs & Services → Credentials → Create credentials → OAuth client ID**
2. Application type: **Android**
3. Name: `Forgetless Android`
4. Package name: `cz.tvrz.forgetless.debug`  
   *(use `cz.tvrz.forgetless` if you installed a release-signed build)*
5. SHA-1: paste the fingerprint from step 2d
6. Click **Create** — you do not need the client ID that appears here

#### 2f. Create the Web OAuth client

1. **Create credentials → OAuth client ID** again
2. Application type: **Web application**
3. Name: `Forgetless Web`
4. Leave Authorized redirect URIs empty
5. Click **Create**
6. Copy the **Client ID** that ends in `.apps.googleusercontent.com`

7. In the app: **Settings → API keys → Google OAuth Web client ID** → paste the Client ID → Save

#### 2g. Sign in

**Settings → Google account → Sign in** — a Google account picker appears.
Select the account you added as a test user in step 2c.

On first use of Calendar or Tasks, the app will ask for incremental OAuth scopes.

---

### 3. Google Places API key (optional — for location enrichment)

Without this key the app detects location hints in text but cannot resolve them to coordinates.

1. Go to **[console.cloud.google.com](https://console.cloud.google.com)** → your project
2. **APIs & Services → Library** → enable **Places API (New)**
3. **APIs & Services → Credentials → Create credentials → API key**
4. Click **Restrict key**:
   - Application restrictions: **Android apps**
   - Add your package name + SHA-1 (same as step 2d/2e)
   - API restrictions: **Places API (New)**
5. Copy the `AIza…` key
6. In the app: **Settings → API keys → Google Places API key** → paste → Save

---

### 4. Anthropic base URL (optional — for custom proxy or self-hosted endpoint)

Leave blank to use the default `https://api.anthropic.com`.

Set this only if you route Claude traffic through a proxy or an Anthropic-compatible endpoint:

**Settings → API keys → Anthropic base URL** → enter the full URL including scheme → Save

---

## Features

- **Capture** — text, URLs, images (OCR), share intent from any app, paste from clipboard
- **AI triage** — Claude classifies tasks, events, follow-ups, and info automatically
- **Categories** — work, private, family, … with custom colors, retention, quiet hours
- **Calendar** — monthly view with items, filter by type
- **Contacts map** — define people with nicknames, auto-assign categories when they appear in a capture
- **Reminders** — set once, snooze, urgent channel for time-sensitive items
- **Auto-update** — notifies you when a new release is available, downloads and installs in one tap
- **Privacy** — encrypted database (SQLCipher), biometric lock, all keys stay on device
- **Import/Export** — JSON backup, ZIP with attachments, Google Keep Takeout import

---

## Reporting issues

Use [Issues](https://github.com/mdiskuze/forgetless-issues/issues) in this repository.

Please include:
- Android version and device model
- What you expected vs. what happened
- Steps to reproduce

<div align="center">

# Whispr

**The messenger that never asks for your phone number.**

Chats, groups, status and calls, all end-to-end encrypted.<br>
You are a key, not a number, and nobody gets in until you say yes.

[![Release](https://img.shields.io/github/v/release/Siddhesh-source/whispr?label=release&color=2C6E49)](https://github.com/Siddhesh-source/whispr/releases/latest)
[![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-2C6E49?logo=android&logoColor=white)](#get-whispr)
[![Encryption: libsignal](https://img.shields.io/badge/encryption-libsignal-2C6E49)](https://github.com/signalapp/libsignal)
[![Licence: AGPL-3.0](https://img.shields.io/badge/licence-AGPL--3.0-2C6E49)](LICENSE)

[![android](https://github.com/Siddhesh-source/whispr/actions/workflows/android.yml/badge.svg?branch=main)](https://github.com/Siddhesh-source/whispr/actions/workflows/android.yml)
[![server](https://github.com/Siddhesh-source/whispr/actions/workflows/server.yml/badge.svg?branch=main)](https://github.com/Siddhesh-source/whispr/actions/workflows/server.yml)
[![e2e](https://github.com/Siddhesh-source/whispr/actions/workflows/e2e.yml/badge.svg?branch=main)](https://github.com/Siddhesh-source/whispr/actions/workflows/e2e.yml)

[**Download**](https://github.com/Siddhesh-source/whispr/releases/latest) ·
[How it works](#how-it-works) ·
[Run your own](#run-your-own) ·
[Documentation](#documentation)

<br>

<img src="android/app/screenshots/home_light.png" width="24%" alt="Chat list with verified contacts, unread counts and a safety-number warning">
<img src="android/app/screenshots/chat_light.png" width="24%" alt="A conversation with replies, reactions and read ticks">
<img src="android/app/screenshots/status_viewer.png" width="24%" alt="A full-screen text status update">
<img src="android/app/screenshots/call_ringing.png" width="24%" alt="An incoming end-to-end encrypted voice call">

</div>

## Whispr in one minute

Your phone number is in hundreds of address books, and on most messengers
everyone holding it can find you, message you and add you to groups. Whispr
removes the number and turns that around:

1. **You are a key.** Your phone creates a key pair, and that is your whole
   account. No phone number, e-mail, password or contact upload.
2. **You share a code.** People reach you through your QR code, a link, or a
   username if you choose to claim one.
3. **You decide.** A code only lets someone *ask*. Until you accept, their
   messages, calls and status never reach you.
4. **Only your people can read it.** Everything is encrypted on your phone
   with [libsignal](https://github.com/signalapp/libsignal), the cryptography
   behind Signal. The server carries sealed envelopes it cannot open.

That is the whole idea: **the messenger you already know how to use, rebuilt
so that being reachable is your choice.**

## Everything you love in a messenger

| | |
|---|---|
| 💬 **Chats** | Replies, reactions, forwarding, voice messages, photos, GIFs, files, search and disappearing messages |
| 👥 **Groups** | Up to 101 people, with admins, invites, and encrypted names and pictures |
| 📞 **Calls** | One-to-one voice and video, with an option to hide your IP address |
| ⭕ **Status** | 24-hour photo and text updates, with views and likes, for your contacts only |
| 🔐 **Verification** | Compare safety numbers in person; sending pauses if a contact's key ever changes |
| 💾 **Backups** | Optional daily encrypted copy, saved on your phone, that only your recovery key can open |
| 🛡️ **On your phone** | Encrypted database, screenshot blocking, private notifications, full account deletion |
| ✨ **Updates** | Checked and installed from inside the app |

No ads. No trackers. No analytics. No feed.

<div align="center">
<br>

<img src="android/app/screenshots/my_code_light.png" width="24%" alt="Your QR code, the way people add you">
<img src="android/app/screenshots/verify_light.png" width="24%" alt="Comparing safety numbers to verify a contact">
<img src="android/app/screenshots/home_dark.png" width="24%" alt="Chat list in the dark theme">
<img src="android/app/screenshots/chat_dark.png" width="24%" alt="A conversation in the dark theme">

<sub>Rendered from the app's own screens with sample data.</sub>

</div>

## How it works

```mermaid
flowchart LR
    A["<b>Your phone</b><br/>keys, chats, contacts<br/>encrypts everything"]
    S["<b>Whispr server</b><br/>relays sealed envelopes<br/>deletes messages on delivery"]
    B["<b>Their phone</b><br/>keys, chats, contacts<br/>decrypts everything"]
    A -- "ciphertext" --> S -- "ciphertext" --> B
    A <-. "calls: encrypted media, direct or relayed" .-> B
```

| Building block | What it gives you |
|---|---|
| **PQXDH** | A secure first message, even to someone offline, designed to resist future quantum computers |
| **Double Ratchet** | Fresh keys for every message, so one stolen key does not unlock your past |
| **Sender keys** | Fast group messages, with keys replaced whenever someone leaves |
| **AES-256-GCM** | A new key for every photo and file; storage only ever holds ciphertext |
| **WebRTC** | Call media encrypted between the phones, bound to your contacts' keys |

**What the server knows.** It cannot read your messages, photos, calls, or
group names. To deliver messages it does see which accounts talk to each other, when, and
how much, and it stores your display name and any username you claim. The
[threat model](docs/THREAT_MODEL.md) spells out all of it, known gaps included.

## Get Whispr

1. Download the APK from the
   [latest release](https://github.com/Siddhesh-source/whispr/releases/latest)
   on a phone with Android 8.0 or newer.
2. Open it, pick a name, and you're in. There is nothing to sign up for.
3. Show a friend your QR code and start talking.

<details>
<summary>Verify the download first (recommended)</summary>

Download `SHA256SUMS` and `SIGNING-CERT.txt` from the same release, then:

```sh
sha256sum --ignore-missing -c SHA256SUMS
apksigner verify --print-certs whispr-v<version>.apk   # compare with SIGNING-CERT.txt
```

</details>

> [!NOTE]
> Whispr is in **public beta**. It has had an
> [internal security review](docs/SECURITY_REVIEW.md) but no independent audit
> yet, so please don't rely on it where a failure could put someone at risk.

## Run your own

The whole stack is open source, server included. Start it locally with Docker:

```sh
git clone https://github.com/Siddhesh-source/whispr.git && cd whispr
docker compose up --build              # server on 127.0.0.1:8080
```

Then, in a second terminal, install the app on a connected phone or emulator:

```sh
adb reverse tcp:8080 tcp:8080
cd android && ./gradlew installDebug
```

[Development setup](docs/SETUP.md) covers the tools you need, and the
[deployment guide](docs/DEPLOYMENT.md) takes you to a public server.

| Folder | What's inside | Built with |
|---|---|---|
| [`android/`](android/) | The app, in `app`, `domain`, `data` and `core/designsystem` modules | Kotlin, Jetpack Compose, Room + SQLCipher, libsignal |
| [`server/`](server/) | The relay: a REST API and one WebSocket | Go, PostgreSQL, S3-compatible storage |
| [`docs/`](docs/) | Architecture, security and guides | Markdown |

## Documentation

| I want to… | Read |
|---|---|
| Understand the design | [Architecture](docs/ARCHITECTURE.md) · [API](docs/API.md) · [Feature designs](docs/designs/) · [Design system](DESIGN.md) |
| Check the privacy claims | [Threat model](docs/THREAT_MODEL.md) · [Security review](docs/SECURITY_REVIEW.md) · [Data retention](docs/DATA_RETENTION.md) |
| Build or host it | [Development setup](docs/SETUP.md) · [Deployment](docs/DEPLOYMENT.md) |
| Contribute | [Contributing](CONTRIBUTING.md) · [Roadmap](ROADMAP.md) · [Failure log](docs/failures/) |
| Report a vulnerability | [Security policy](SECURITY.md) (privately, please) |

## Licence

[AGPL-3.0](LICENSE): free to use, study, change and share. If you run a
modified server for others, offer them its source too.

# Botpy – Discord Bot

Botpy is a Python Discord bot that provides moderation tools, role pickers, stream/video notifications, join/leave logs, a honeypot channel, and a member counter. It is configured through a `config.yaml` file and stores its data in a SQLite database (`bot.db`).

## Features

- **Moderation**: `/clear`, `/kick`, `/timeout`, `/ban`, `/warn`, `/warns`, `/baninfo`
- **Automatic ban**: a member is banned automatically when they reach the warning threshold (`moderation.seuil_avertissements`, 3 by default)
- **Role picker**: buttons with live counters (`/roles`)
- **Twitch and YouTube notifications**: live, video, and Short announcements
- **Honeypot channel** (`botban`): a trap channel for unwanted accounts, with logging
- **Member counter**: a voice channel renamed to show the member count
- **Join/leave logs**: shows which invite a new member used and tells a voluntary leave from a kick or ban
- **Utility commands**: `/ping`, `/say`, `/status`, `/reseaux`, `/reload`
- **Debug commands**: simulate notifications and logs without a real event

## Quick Start

### Run with Docker (Docker / Unraid)

```bash
docker run -d --name botpy \
  --restart unless-stopped \
  --env-file .env \
  -v /path/to/botpy-data:/data \
  landerf/botpy:latest
```

- On Unraid, map the container path `/data` to `/mnt/user/appdata/botpy/`.
- On first start, the bot creates `/data/config.yaml` from `config.example.yaml`.
- Edit that file, then run `/reload` in Discord (no restart needed).
- The SQLite database (`bot.db`) is stored in the same folder.

### Run locally

```bash
python -m venv .venv
pip install -r requirements.txt
cp .env.example .env   # then fill it in
python bot.py
```

Python 3.12 is recommended (same version as the Dockerfile).

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `DISCORD_TOKEN` | Yes | Bot token |
| `GUILD_ID` | No | Server ID: slash commands sync instantly (dev) |
| `DATA_DIR` | No | Data folder (`/data` in Docker) |
| `TWITCH_CLIENT_ID` / `TWITCH_CLIENT_SECRET` | No | Twitch live notifications |
| `YOUTUBE_API_KEY` | No | YouTube notifications |
| `BOT_VERSION` / `BOT_COMMIT` | No | Set by the CI, shown by `/status` |

## Discord Setup

### 1. Developer Portal

- In the **Bot** tab, enable the three privileged intents: **Presence**, **Server Members**, and **Message Content** (the bot currently starts with `Intents.all()`).
- In **OAuth2 → URL Generator**, generate an invite link with the scopes `bot` and `applications.commands`.

### 2. Permissions

| Permission | Used for |
|------------|----------|
| View Channels, Send Messages, Embed Links | Every embed and announcement |
| Read Message History | `/clear` and updating embeds already sent |
| Manage Messages | `/clear`, honeypot channel fallback |
| Manage Roles | Role picker buttons |
| Manage Channels | Member counter (renames the voice channel) |
| Kick Members, Ban Members | `/kick`, `/ban`, `/warn` auto-ban, honeypot channel |
| Moderate Members | `/timeout` |
| Manage Server | Reading invites to show which one a new member used (join log) |
| View Audit Log | Telling a voluntary leave from a kick or a ban (leave log) |
| Mention Everyone, Here and All Roles | Role pings in notifications (not needed if the roles are mentionable) |

- Without **Manage Server**, join logs still work but show a "missing permission" notice instead of the invite.
- Without **View Audit Log**, every departure is logged as a plain "Departure".

### 3. Role Hierarchy

The bot's role must be placed **above**:

- The roles offered by the role picker (otherwise the bot reports "I don't have permission to manage this role").
- The members you want to moderate (the bot cannot sanction someone whose top role is higher than its own).

Nobody can sanction the server owner, and Discord does not allow timeouts on administrators.

### 4. Channels

| Channel | Setup |
|---------|-------|
| Log channels (`salons.logs`, `journal.salon_id`, `moderation.salon_logs`, `botban.salon_logs`) | Staff only. The bot needs View Channel, Send Messages, and Embed Links |
| Honeypot channel (`botban.salon_id`) | Visible and writable by `@everyone`, otherwise it traps nobody |
| Member counter (`salons.compteur_vocal`) | Voice channel. Deny **Connect** to `@everyone`, and give the bot **Manage Channels** on it |
| Announcement channels (Twitch / YouTube) | The bot needs Send Messages and Embed Links, plus the right to mention the notification roles |

### 5. Command Visibility

- Admin-only commands are hidden from other members by Discord.
- Moderation commands (`/clear`, `/kick`, `/timeout`, `/ban`, `/warn`, `/warns`, `/baninfo`) stay visible but are refused to anyone outside `moderation.roles`.
- To hide them too, restrict them in **Server Settings → Integrations → your bot**.

## Commands

### General

| Command | Description | Access |
|---------|-------------|--------|
| `/ping` | Check that the bot responds | Everyone |
| `/say` | Send a message as the bot (form) | Admins |
| `/reload` | Reload `config.yaml` and refresh the embeds already sent | Admins |
| `/status` | Version, latency, Twitch/YouTube status | Admins |
| `/reseaux` | Send the social networks embed | Admins |
| `/roles <group>` | Send a role picker (buttons with live counters) | Admins |
| `/botban` | Send the honeypot channel warning | Admins |

### Moderation

Available to administrators and to the roles listed in `moderation.roles` (`config.yaml`). Every action is logged, with its reason, in the `moderation.salon_logs` channel.

| Command | Description |
|---------|-------------|
| `/clear <number> [reason]` | Delete up to 100 recent messages in the current channel (pinned messages and messages older than 13 days are skipped) |
| `/kick <member> <reason>` | Kick a member (they can come back) |
| `/timeout <member> <duration> <reason>` | Mute a member from 5 minutes up to 7 days |
| `/ban <member> <reason> [purge_hours]` | Ban a member, bypassing the warning system |
| `/warn <member> <reason>` | Give a warning. At `moderation.seuil_avertissements` warnings (3 by default), the member is banned automatically |
| `/warns <user>` | List a user's warnings (none if the user is not in the database) |
| `/baninfo <user>` | Explain why someone was banned: manual `/ban` + reason, or automatic ban + the list of warnings |

- Ban reasons are also written in Discord's own ban list.
- The bot keeps one small row per banned user in its database.
- Warnings are moved into that row when the ban happens, so they never pile up.

### Debug (Admins)

These commands send test messages without waiting for a real event and without banning anyone.

| Command | Description |
|---------|-------------|
| `/debug_twitch` | Simulate a Twitch live announcement |
| `/debug_youtube` | Simulate a YouTube video, Short, or live announcement |
| `/debug_botban` | Send a fake honeypot log |
| `/debug_journal` | Send a fake join/leave log |

## Contributing

- Always work on a copy branch of `release`.
- Give your pull request an explicit name (for example `release.My_awesomeNewFeature`).
- Include a detailed changelog of your changes, using emojis.
- Every pull request **must** be tested before it is opened.
- Follow the existing versioning syntax, which uses [gitmoji](https://gitmoji.dev).

## License

This project is released under the [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/) license.
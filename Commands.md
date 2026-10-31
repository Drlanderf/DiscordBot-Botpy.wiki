# 🕹️ Commands

This page provides an overview of all available slash commands in **DiscordBot-Botpy**, including their parameters, descriptions and access permissions.

All commands use Discord's native slash command interface.

Commands are divided into three categories:

- **General** — General bot functionality and server management.
- **Moderation** — Server moderation and member management.
- **Debug** — Testing and troubleshooting bot features.

---

## 🔑 Access Permissions

Commands are protected by different authorization levels.

| Access Level | Description |
| :--- | :--- |
| Everyone | Available to all server members. |
| Administrators | Available to members with Discord Administrator permissions. |
| Moderators | Available to administrators and members with roles configured in `moderation.roles`. |

> **Note:** Administrator-only commands are hidden from unauthorized members by Discord. Moderation commands remain visible but are protected by internal authorization checks.

---

## ⚙️ General Commands

General commands provide access to the bot's main functionality.

| Command | Parameters | Access | Description |
| :--- | :--- | :--- | :--- |
| `/ping` | None | Everyone | Checks whether the bot is responding. |
| `/say` | Form | Administrators | Sends a custom message as the bot. |
| `/reload` | None | Administrators | Reloads `config.yaml` and refreshes existing embeds. |
| `/status` | None | Administrators | Displays the bot version, latency and Twitch/YouTube integration status. |
| `/reseaux` | None | Administrators | Publishes the configured social networks embed. |
| `/roles` | `group` | Administrators | Publishes an interactive role selection embed. |
| `/botban` | None | Administrators | Publishes the honeypot channel warning. |

### `/ping`

Checks whether the bot is responding to commands.

Useful for quickly verifying that the bot is online and responsive.

### `/say`

Allows administrators to send a custom message using the bot's identity.

The command uses a form to collect the message content.

### `/reload`

Reloads the bot configuration without requiring a restart.

**Actions performed:**

- Reloads `config.yaml`.
- Applies the updated configuration.
- Refreshes embeds previously published by the bot.

Useful when modifying channels, role groups, notification messages or other configuration settings.

### `/status`

Displays information about the current bot instance.

The status includes:

- Bot version.
- Discord connection latency.
- Twitch integration status.
- YouTube integration status.

The version and commit information are provided through the `BOT_VERSION` and `BOT_COMMIT` environment variables when available.

### `/reseaux`

Publishes the social networks embed defined in the `reseaux` section of `config.yaml`.

The embed contains the configured title, description, color, images and social network links.

### `/roles`

Publishes an interactive role selection embed.

**Parameter:**

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `group` | String | Name of the role group defined in `groupes_roles`. |

Example:

```text
/roles group:jeux
```

Members can use the buttons to assign or remove their selected roles.

The buttons also display dynamic selection counters.

### `/botban`

Publishes the configured honeypot warning embed in the channel defined by `botban.salon_id`.

This command is intended to initialize or republish the honeypot warning.

---

## 🛡️ Moderation Commands

Moderation commands allow authorized members to manage server activity and enforce community rules.

These commands are available to:

- Server administrators.
- Members with roles configured under `moderation.roles`.

All moderation actions are recorded, including their associated reasons, in the configured moderation logging channel.

### Command Overview

| Command | Parameters | Description |
| :--- | :--- | :--- |
| `/clear` | `number`, `[reason]` | Deletes recent messages in the current channel. |
| `/kick` | `member`, `reason` | Removes a member from the server. |
| `/timeout` | `member`, `duration`, `reason` | Temporarily prevents a member from interacting. |
| `/ban` | `member`, `reason`, `[purge_hours]` | Permanently bans a member. |
| `/warn` | `member`, `reason` | Issues a warning to a member. |
| `/warns` | `user` | Displays a user's warnings. |
| `/baninfo` | `user` | Displays information about a user's ban. |

### `/clear`

Deletes a specified number of recent messages in the current channel.

**Parameters:**

| Parameter | Required | Description |
| :--- | :---: | :--- |
| `number` | Yes | Number of messages to delete. |
| `reason` | No | Reason for the cleanup. |

**Limitations:**

- Maximum of 100 messages per execution.
- Pinned messages are skipped.
- Messages older than 13 days are skipped.

Example:

```text
/clear number:25 reason:Spam cleanup
```

### `/kick`

Removes a member from the Discord server.

The member can rejoin the server using a valid invitation.

**Parameters:**

| Parameter | Required | Description |
| :--- | :---: | :--- |
| `member` | Yes | Member to remove. |
| `reason` | Yes | Reason for the kick. |

Example:

```text
/kick member:@User reason:Repeated rule violations
```

### `/timeout`

Temporarily restricts a member from interacting with the server.

**Parameters:**

| Parameter | Required | Description |
| :--- | :---: | :--- |
| `member` | Yes | Member to restrict. |
| `duration` | Yes | Duration of the timeout. |
| `reason` | Yes | Reason for the restriction. |

**Duration limits:**

- Minimum: 5 minutes.
- Maximum: 7 days.

Example:

```text
/timeout member:@User duration:1h reason:Spam
```

### `/ban`

Permanently bans a member from the server.

Unlike `/warn`, this command bypasses the warning threshold.

**Parameters:**

| Parameter | Required | Description |
| :--- | :---: | :--- |
| `member` | Yes | Member to ban. |
| `reason` | Yes | Reason for the ban. |
| `purge_hours` | No | Number of previous hours of messages to delete. |

Example:

```text
/ban member:@User reason:Severe rule violation purge_hours:24
```

The ban reason is also recorded in Discord's native ban list.

The bot stores a record of the ban in its SQLite database.

### `/warn`

Issues a warning to a member.

**Parameters:**

| Parameter | Required | Description |
| :--- | :---: | :--- |
| `member` | Yes | Member receiving the warning. |
| `reason` | Yes | Reason for the warning. |

Example:

```text
/warn member:@User reason:Repeated spam
```

#### Automatic Ban System

The bot automatically bans members when they reach the configured warning threshold.

The threshold is defined in `config.yaml`:

```yaml
moderation:
  seuil_avertissements: 3
```

By default, a member is automatically banned after receiving three warnings.

When the threshold is reached:

1. The member is automatically banned.
2. The accumulated warnings are included in the ban information.
3. The ban is recorded in the moderation logs.
4. The warning records are transferred to the user's ban record.

### `/warns`

Displays the warning history associated with a user.

**Parameter:**

| Parameter | Required | Description |
| :--- | :---: | :--- |
| `user` | Yes | User whose warnings should be displayed. |

Example:

```text
/warns user:@User
```

If the user has no recorded warnings in the database, the command returns an empty warning history.

### `/baninfo`

Displays information explaining why a user was banned.

**Parameter:**

| Parameter | Required | Description |
| :--- | :---: | :--- |
| `user` | Yes | User whose ban information should be retrieved. |

Example:

```text
/baninfo user:@User
```

The command can display:

- The reason associated with a manual `/ban`.
- The warnings that triggered an automatic ban.

---

## 🧪 Debug Commands

Debug commands are intended for administrators who need to test the bot's features.

They allow you to simulate events without waiting for an actual event to occur.

**Important:** These commands send test messages. They do not perform real moderation actions or ban members.

### Command Overview

| Command | Description |
| :--- | :--- |
| `/debug_twitch` | Simulates a Twitch live stream announcement. |
| `/debug_youtube` | Simulates a YouTube video, Short or live announcement. |
| `/debug_botban` | Sends a simulated honeypot log. |
| `/debug_journal` | Sends a simulated member join/leave log. |

### `/debug_twitch`

Simulates a Twitch live notification.

Useful for checking:

- Notification channel configuration.
- Role mentions.
- Custom notification messages.
- Embed appearance.

No actual Twitch live stream is required.

### `/debug_youtube`

Simulates a YouTube notification.

Can be used to test announcements for:

- New videos.
- YouTube Shorts.
- Live streams.

Useful for checking notification formatting and channel configuration.

### `/debug_botban`

Sends a simulated honeypot log.

Useful for checking whether the configured logging channel and embed formatting work correctly.

This command does not ban anyone.

### `/debug_journal`

Sends a simulated member join/leave log.

Useful for checking the appearance and configuration of server activity logs.

No actual member needs to join or leave the server.

---

## 🔒 Command Security

DiscordBot-Botpy uses two levels of command protection:

### Discord Application Permissions

Administrator-only commands are hidden from members who do not have the required Discord permissions.

### Internal Authorization

Moderation commands use an internal authorization system.

Members must either:

- Have the Discord Administrator permission.
- Possess one of the roles configured under `moderation.roles`.

This prevents unauthorized members from executing moderation actions even if the commands are visible to them.

For more information about permissions and application configuration, see [[Discord Setup]].

---

## 📚 Related Documentation

- [[Home]] — Project overview.
- [[Installation]] — Install and deploy the bot.
- [[Configuration]] — Configure bot features and settings.
- [[Discord Setup]] — Configure permissions, roles and application settings.
- [[Moderation]] — Detailed moderation system documentation.
- [[Notifications]] — Twitch and YouTube notifications.

---

<sub>DiscordBot-Botpy · Commands Reference</sub>
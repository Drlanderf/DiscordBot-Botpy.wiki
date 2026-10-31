# 🛡️ Moderation

DiscordBot-Botpy includes a moderation system designed to help server administrators and moderators manage their community.

The system provides several moderation actions, a persistent warning system, automatic bans and moderation logs.

All moderation commands are protected by an internal authorization system and all moderation actions are recorded.

---

## 🔑 Access & Permissions

Moderation commands are available to:

- Server administrators.
- Members with moderation roles configured in `config.yaml`.

The authorized roles are defined under `moderation.roles`:

```yaml
moderation:
  roles:
    - 123456789012345678
    - 123456789012345679
```

Members with one of these roles can execute moderation commands without requiring the Discord Administrator permission.

### Required Discord Permissions

The bot requires the following permissions to perform moderation actions:

| Permission | Purpose |
| :--- | :--- |
| `Kick Members` | Remove members from the server. |
| `Ban Members` | Ban members and perform automatic bans. |
| `Moderate Members` | Apply Discord timeouts. |
| `Manage Messages` | Delete messages using `/clear`. |
| `View Channels` | Access moderation channels. |
| `Send Messages` | Send moderation responses and logs. |
| `Embed Links` | Publish moderation embeds. |
| `Read Message History` | Access message history when clearing messages. |

**Role hierarchy is also important.** The bot's highest role must be above the roles of the members it needs to moderate.

Discord does not allow the bot to moderate the server owner, and administrators cannot be timed out.

For more information, see [[Discord Setup]].

---

## ⚖️ Moderation Commands

The moderation system provides seven commands.

| Command | Description |
| :--- | :--- |
| `/clear` | Delete recent messages from a channel. |
| `/kick` | Remove a member from the server. |
| `/timeout` | Temporarily restrict a member's interactions. |
| `/ban` | Permanently ban a member. |
| `/warn` | Issue a warning to a member. |
| `/warns` | Display a member's warning history. |
| `/baninfo` | Display information about a member's ban. |

---

## 🧹 Message Management — `/clear`

The `/clear` command allows moderators to delete recent messages from the current channel.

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

This command is useful for removing spam, unwanted content or cleaning up a channel.

---

## 👢 Kick Members — `/kick`

The `/kick` command removes a member from the Discord server.

**Parameters:**

| Parameter | Required | Description |
| :--- | :---: | :--- |
| `member` | Yes | Member to remove. |
| `reason` | Yes | Reason for the kick. |

Example:

```text
/kick member:@User reason:Repeated rule violations
```

A kicked member can rejoin the server using a valid invitation link.

The action and its reason are recorded in the moderation logs.

---

## ⏱️ Temporary Restrictions — `/timeout`

The `/timeout` command applies a temporary restriction to a member using Discord's native timeout functionality.

While the timeout is active, the member cannot send messages, react or participate in voice conversations where Discord enforces timeout restrictions.

**Parameters:**

| Parameter | Required | Description |
| :--- | :---: | :--- |
| `member` | Yes | Member to restrict. |
| `duration` | Yes | Duration of the timeout. |
| `reason` | Yes | Reason for the restriction. |

**Duration limits:**

| Limit | Duration |
| :--- | :--- |
| Minimum | 5 minutes |
| Maximum | 7 days |

Example:

```text
/timeout member:@User duration:1h reason:Repeated spam
```

The timeout is managed directly by Discord, meaning its expiration does not depend on the bot remaining online.

The action and its reason are recorded in the moderation logs.

---

## 🔨 Permanent Bans — `/ban`

The `/ban` command permanently bans a member from the server.

Unlike the automatic warning system, manual bans do not depend on the warning threshold.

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

### Ban Records

When a member is banned:

1. Discord registers the ban in its native ban list.
2. The bot stores the ban information in its SQLite database.
3. The reason is recorded.
4. Existing warning records are transferred to the ban record.

This allows moderators to retrieve the reason for a ban later using `/baninfo`.

---

## ⚠️ Warning System — `/warn`

The warning system allows moderators to issue formal warnings to members who violate server rules.

**Parameters:**

| Parameter | Required | Description |
| :--- | :---: | :--- |
| `member` | Yes | Member receiving the warning. |
| `reason` | Yes | Reason for the warning. |

Example:

```text
/warn member:@User reason:Repeated spam
```

Each warning is stored in the bot's SQLite database.

Warnings are persistent and remain available after restarting the bot.

### Automatic Ban System

One of the main features of the moderation system is its automatic ban mechanism.

When a member reaches the configured warning threshold, the bot automatically bans them from the server.

The threshold is configurable through `config.yaml`:

```yaml
moderation:
  seuil_avertissements: 3
```

<badge color="warning">Default threshold: 3 warnings</badge>

For example, with the default configuration:

| Warning | Result |
| :---: | :--- |
| 1 | First warning recorded. |
| 2 | Second warning recorded. |
| 3 | Automatic permanent ban. |

The threshold can be changed according to the server's moderation policy.

### Automatic Ban Process

When the warning threshold is reached:

1. The bot detects that the member has reached the configured threshold.
2. The member is automatically banned.
3. The accumulated warnings are included in the ban information.
4. The ban is recorded in the moderation logs.
5. The warning records are transferred to the user's ban record.

This ensures that the moderation history remains available even after the automatic ban.

---

## 📋 Warning History — `/warns`

The `/warns` command allows moderators to retrieve a member's warning history.

**Parameters:**

| Parameter | Required | Description |
| :--- | :---: | :--- |
| `user` | Yes | User whose warning history should be displayed. |

Example:

```text
/warns user:@User
```

The command retrieves the warning records stored in the SQLite database.

If the user has no recorded warnings, the command returns an empty warning history.

This is particularly useful when reviewing repeated violations before issuing another sanction.

---

## 🔍 Ban Information — `/baninfo`

The `/baninfo` command retrieves information explaining why a user was banned.

**Parameters:**

| Parameter | Required | Description |
| :--- | :---: | :--- |
| `user` | Yes | User whose ban information should be retrieved. |

Example:

```text
/baninfo user:@User
```

The command supports two types of ban records:

### Manual Ban

When a member is manually banned using `/ban`, the command retrieves the associated reason.

### Automatic Ban

When a member is automatically banned after reaching the warning threshold, the command displays the warnings that triggered the ban.

This makes it possible to understand the circumstances behind a ban without having to manually search through previous moderation logs.

---

## 🗄️ Database & Persistence

The moderation system uses SQLite to store warning and ban information.

The database file is named:

```text
bot.db
```

It is stored inside the bot's persistent data directory:

```text
data/
└── bot.db
```

For Docker deployments, the database is located inside `/data` and should be stored in a persistent volume.

### Stored Information

The database maintains:

- Member warning records.
- Ban information.
- Associated moderation reasons.
- Warning history transferred to ban records.

### Warning Lifecycle

Warnings are stored independently until a member is banned.

When a ban occurs, the bot transfers the accumulated warnings into the corresponding ban record.

This prevents warning records from accumulating indefinitely for members who have already been banned while preserving their moderation history.

> **Important:** Do not delete `bot.db` unless you intentionally want to reset the stored moderation information. Always make a backup before modifying or replacing the database.

---

## 📝 Moderation Logs

All moderation actions are recorded with their associated reasons.

The moderation logging channel is configured through:

```yaml
moderation:
  salon_logs: 123456789012345678
```

The bot uses this channel to publish moderation-related information.

The logs help administrators and moderators:

- Track moderation actions.
- Identify the reasons behind sanctions.
- Review moderation activity.
- Maintain transparency within the moderation team.

Make sure the bot has the following permissions in the configured channel:

- View Channel
- Send Messages
- Embed Links

For general server activity logs, see [[Logging]].

---

## 🧪 Testing Moderation Features

The bot provides several debug commands to test its logging and notification systems.

| Command | Purpose |
| :--- | :--- |
| `/debug_botban` | Simulates a honeypot log. |
| `/debug_journal` | Simulates a member join/leave log. |

These commands send simulated messages without performing real moderation actions or banning members.

For the complete list of commands, see [[Commands]].

---

## 🆘 Troubleshooting

| Issue | Possible solution |
| :--- | :--- |
| Moderation commands are unavailable | Check your Administrator permissions or `moderation.roles`. |
| The bot cannot kick a member | Check `Kick Members` and the role hierarchy. |
| The bot cannot ban a member | Check `Ban Members` and the role hierarchy. |
| The bot cannot apply a timeout | Check `Moderate Members` and the target's permissions. |
| `/clear` cannot delete messages | Check `Manage Messages`, `Read Message History` and Discord's message age limitations. |
| Automatic bans are not triggered | Check `moderation.seuil_avertissements` and the warning history. |
| `/warns` returns no warnings | Check whether the user has warning records in the database. |
| Moderation logs are missing | Check `moderation.salon_logs` and the bot's channel permissions. |
| Ban information is unavailable | Check the stored ban record in `bot.db`. |

---

## 📚 Related Documentation

- [[Home]] — Project overview.
- [[Configuration]] — Configure moderation roles, thresholds and logging channels.
- [[Discord Setup]] — Configure Discord permissions and role hierarchy.
- [[Commands]] — Complete list of available commands.
- [[Logging]] — Server activity and moderation logs.

---

<sub>DiscordBot-Botpy · Moderation Guide</sub>
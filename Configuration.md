# ⚙️ Configuration

This page explains how to configure **DiscordBot-Botpy** and customize its features to match your Discord server.

The bot uses a YAML configuration file (`config.yaml`) to manage channels, role groups, notifications, moderation settings and other features.

Most settings can be modified without restarting the bot.

---

## 📁 Configuration File

The configuration file is automatically generated on the first startup.

The bot copies `config.example.yaml` into its data directory and creates a working configuration file named `config.yaml`.

Depending on your deployment method, the file is located at:

| Deployment | Configuration path |
| :--- | :--- |
| Docker | `/data/config.yaml` |
| Local | `./data/config.yaml` |

> **Important:** Always modify `config.yaml`, not `config.example.yaml`. The example file is only used as a template when the configuration is first generated.

### Applying Changes

Once you have modified and saved your configuration file, execute the following command in Discord:

```text
/reload
```

This command reloads the configuration and refreshes the embeds already sent by the bot, without requiring a restart.

---

## 📝 YAML Syntax

The configuration uses YAML syntax.

A few rules should be followed when editing the file:

- Use spaces for indentation (never tabs).
- Preserve the existing hierarchy and indentation.
- Use quotes around text values when necessary.
- Use `true` and `false` for boolean values.
- Use `0` to disable certain settings or use their default fallback, as indicated in the relevant sections.
- Discord IDs should generally be written as integers, except where explicitly shown as strings.

Example:

```yaml
salons:
  compteur_vocal: 123456789012345678
  logs: 123456789012345679
```

---

## 🌍 Environment Variables

Some settings are managed through environment variables rather than `config.yaml`.

These variables are defined in your `.env` file.

| Variable | Required | Description |
| :--- | :---: | :--- |
| `DISCORD_TOKEN` | ✅ | Discord bot authentication token. |
| `GUILD_ID` | ❌ | Discord server ID used for instant slash command synchronization. |
| `DATA_DIR` | ❌ | Custom directory for configuration and database storage. |
| `TWITCH_CLIENT_ID` | ❌ | Twitch API client ID. |
| `TWITCH_CLIENT_SECRET` | ❌ | Twitch API client secret. |
| `YOUTUBE_API_KEY` | ❌ | YouTube Data API key. |

`DATA_DIR` defaults to `./data` for local installations and `/data` for Docker deployments.

The Twitch and YouTube credentials are required only if you intend to use their respective integrations.

> **Security:** Never publish your `.env` file or expose your API credentials and Discord bot token.

---

## 🏠 Server Channels — `salons`

This section defines the main Discord channels used by the bot.

```yaml
salons:
  compteur_vocal: 123456789012345678
  logs: 123456789012345679
```

| Parameter | Description |
| :--- | :--- |
| `compteur_vocal` | Voice channel used for the dynamic member counter. |
| `logs` | Default staff channel used for bot logs. |

Both values accept a Discord channel ID.

Setting a channel ID to `0` disables the corresponding channel assignment or allows the relevant feature to use its documented fallback.

---

## 🌐 Social Networks — `reseaux`

This section configures the social networks embed sent using `/reseaux`.

```yaml
reseaux:
  titre: "MY SOCIAL NETWORKS"
  description: "Don't forget to follow me!"
  couleur: "#9146FF"
  miniature: "https://example.com/avatar.png"
  image: "https://example.com/banner.png"
  champs:
    - nom: "🟣 Twitch"
      valeur: "[My Twitch](https://twitch.tv/MyUsername)"
    - nom: "🔴 YouTube"
      valeur: "[My YouTube](https://youtube.com/@MyUsername)"
    - nom: "⚫ TikTok"
      valeur: "[@MyUsername](https://tiktok.com/@MyUsername)"
```

| Parameter | Description |
| :--- | :--- |
| `titre` | Embed title. |
| `description` | Text displayed below the title. |
| `couleur` | Embed color in hexadecimal format. |
| `miniature` | Optional thumbnail displayed in the upper-right corner. |
| `image` | Optional large image displayed at the bottom of the embed. |
| `champs` | List of social networks and their associated links. |

### Social Network Fields

Each entry inside `champs` contains:

| Parameter | Description |
| :--- | :--- |
| `nom` | Name displayed for the social network. |
| `valeur` | Content displayed below the name. |

The `valeur` field supports Discord Markdown, including clickable links.

You can add, remove or reorder entries as needed.

---

## 🎭 Role Groups — `groupes_roles`

This section defines the role selection menus sent using `/roles`.

Each group creates a separate embed with interactive buttons.

```yaml
groupes_roles:
  jeux:
    titre: "🎮 YOUR GAMES"
    description: "Select your favorite games."
    footer: "You can change your selection at any time."
    couleur: "#5865F2"
    roles:
      - nom: "Minecraft"
        role_id: 123456789012345678
        emoji: "⛏️"

      - nom: "Warframe"
        role_id: 123456789012345679
        emoji: "🥷"
```

### Group Parameters

| Parameter | Description |
| :--- | :--- |
| `titre` | Embed title. |
| `description` | Description displayed inside the embed. |
| `footer` | Optional footer text. |
| `footer_icone` | Optional footer icon URL. |
| `couleur` | Embed color in hexadecimal format. |
| `roles` | List of selectable roles. |

### Role Parameters

Each role entry contains:

| Parameter | Description |
| :--- | :--- |
| `nom` | Name displayed on the button. |
| `role_id` | Discord role ID assigned to the member. |
| `emoji` | Emoji displayed on the button. |

### Multiple Groups

You can create as many role groups as necessary.

For example:

```yaml
groupes_roles:
  jeux:
    titre: "🎮 GAMES"
    description: "Choose your games."
    couleur: "#5865F2"
    roles:
      - nom: "Minecraft"
        role_id: 123456789012345678
        emoji: "⛏️"

  centres_interet:
    titre: "📌 INTERESTS"
    description: "Choose your interests."
    couleur: "#57F287"
    roles:
      - nom: "Gaming"
        role_id: 123456789012345679
        emoji: "🎮"
```

The group name (`jeux`, `centres_interet`, etc.) is used to identify the group when executing `/roles`.

> **Note:** The bot must have the `Manage Roles` permission, and its highest role must be above all roles managed through these buttons.

---

## 🟣 Twitch Notifications — `twitch`

This section configures Twitch live stream notifications.

```yaml
twitch:
  chaine: "MyUsername"
  salon_id: 123456789012345678
  role_id: 123456789012345679
  ping: true
  message: "{role}, **{nom}** is live on: **{jeu}**!\n <{lien}>"
```

| Parameter | Description |
| :--- | :--- |
| `chaine` | Twitch username of the channel to monitor. |
| `salon_id` | Discord channel where live notifications are published. |
| `role_id` | Discord role mentioned in notifications. |
| `ping` | Enables or disables role mentions. |
| `message` | Custom notification message. |

### Message Placeholders

The `message` field supports the following placeholders:

| Placeholder | Description |
| :--- | :--- |
| `{role}` | Role mention. |
| `{nom}` | Twitch channel name. |
| `{jeu}` | Game currently being played. |
| `{lien}` | Twitch live stream URL. |

Example:

```yaml
message: "{role}, **{nom}** is now streaming **{jeu}**!\n<{lien}>"
```

---

## 🔴 YouTube Notifications — `youtube`

This section manages YouTube notifications, including new videos, Shorts and live streams.

```yaml
youtube:
  salon_id: 123456789012345678
  ping: true
  ping_live: false
  annonces_live: false
  short_duree_max: 60
  message_video: "{role}, **{nom}** just uploaded a new video!\n<{lien}>"
  message_live: "{role}, **{nom}** is live on YouTube!\n<{lien}>"

  chaines:
    - nom: "Tech"
      channel_id: "UCxxxxxxxxxxxxxxxxxxxxxx"
      role_id: 123456789012345679

    - nom: "Gaming"
      channel_id: "UCyyyyyyyyyyyyyyyyyyyyyy"
      role_id: 123456789012345680
```

### General Parameters

| Parameter | Description |
| :--- | :--- |
| `salon_id` | Default Discord announcement channel. |
| `ping` | Enables or disables role mentions for video announcements. |
| `ping_live` | Enables or disables role mentions for live announcements. |
| `annonces_live` | Enables or disables YouTube live stream announcements. |
| `short_duree_max` | Maximum video duration in seconds to classify a video as a Short. |
| `message_video` | Custom message for new video announcements. |
| `message_live` | Custom message for live stream announcements. |
| `chaines` | List of YouTube channels to monitor. |

Setting `short_duree_max` to `0` disables Short classification.

### YouTube Channel Parameters

Each entry inside `chaines` represents a YouTube channel.

| Parameter | Description |
| :--- | :--- |
| `nom` | Display name used in notifications. |
| `channel_id` | YouTube channel ID. |
| `role_id` | Discord role associated with the channel. |

### Per-Channel Overrides

You can override certain settings for individual channels.

Available optional parameters:

| Parameter | Description |
| :--- | :--- |
| `salon_id` | Overrides the default announcement channel. |
| `ping` | Overrides the default video notification mention setting. |
| `message_video` | Overrides the default video announcement message. |

Example:

```yaml
chaines:
  - nom: "Tech"
    channel_id: "UCxxxxxxxxxxxxxxxxxxxxxx"
    role_id: 123456789012345679
    salon_id: 123456789012345681
    ping: false
    message_video: "A new Tech video is available!\n<{lien}>"
```

If an optional parameter is omitted, the default YouTube configuration is used.

---

## 🚫 Anti-Spam Honeypot — `botban`

This section configures the honeypot channel used to detect and automatically ban spam bots.

```yaml
botban:
  salon_id: 123456789012345678
  salon_logs: 0
  purge_heures: 24
  titre: "🚫 Posting in this channel will result in an automatic permanent ban"
  description: |-
    This channel is exclusively used to detect spam bots.
    Any message sent here will be deleted and its author banned.
  couleur: "#ED4245"
```

| Parameter | Description |
| :--- | :--- |
| `salon_id` | Honeypot channel ID. |
| `salon_logs` | Optional dedicated logging channel. |
| `purge_heures` | Number of previous hours of messages to delete from the banned user. |
| `titre` | Warning embed title. |
| `description` | Warning embed description. |
| `couleur` | Embed color in hexadecimal format. |

### Message Purging

`purge_heures` accepts values between `0` and `168`.

- `0` — No previous messages are purged.
- `24` — Purges messages from the previous 24 hours.
- `168` — Purges messages from the previous 7 days.

If `salon_logs` is set to `0`, the bot uses the default logging channel defined in `salons.logs`.

> **Warning:** This channel must be accessible and writable by `@everyone` to function as a honeypot. Members should be explicitly warned not to send messages in it.

---

## 📋 Member Join / Leave Logs — `journal`

This section configures member arrival and departure logs.

```yaml
journal:
  salon_id: 123456789012345678
  compte_recent_jours: 7
```

| Parameter | Description |
| :--- | :--- |
| `salon_id` | Discord channel used for join/leave notifications. |
| `compte_recent_jours` | Account age threshold, in days, used to display a warning for recently created accounts. |

Setting `salon_id` to `0` or leaving it undefined makes the bot use `salons.logs`.

Setting `compte_recent_jours` to `0` disables the recent account warning.

---

## 🛡️ Moderation — `moderation`

This section configures the moderation system.

```yaml
moderation:
  roles:
    - 123456789012345678
    - 123456789012345679

  salon_logs: 123456789012345680
  seuil_avertissements: 3
```

| Parameter | Description |
| :--- | :--- |
| `roles` | List of Discord roles authorized to use moderation commands, in addition to administrators. |
| `salon_logs` | Channel used for moderation action logs. |
| `seuil_avertissements` | Number of warnings required to trigger an automatic ban. |

### Authorized Moderators

Add the Discord role IDs of your moderation team to `roles`.

Members with these roles can use moderation commands even if they are not server administrators.

### Automatic Ban Threshold

`seuil_avertissements` determines how many warnings a member can receive before being automatically banned.

For example:

```yaml
seuil_avertissements: 3
```

The third warning triggers an automatic ban.

### Moderation Logs

If `salon_logs` is set to `0` or left undefined, the bot uses the default logging channel defined in `salons.logs`.

Moderation actions are recorded with their associated reasons.

---

## 🎨 Embed Colors

Several configuration sections use hexadecimal color values.

The expected format is:

```yaml
couleur: "#5865F2"
```

You can use any valid hexadecimal RGB color.

Examples:

| Color | Hexadecimal |
| :--- | :--- |
| Discord Blurple | `#5865F2` |
| Purple | `#9146FF` |
| Green | `#57F287` |
| Red | `#ED4245` |
| White | `#FFFFFF` |
| Black | `#000000` |

---

## 🔄 Reloading the Configuration

After changing your configuration file, you do not need to restart the bot.

Simply execute:

```text
/reload
```

The bot will:

1. Reload `config.yaml`.
2. Apply the updated settings.
3. Refresh the embeds already sent by the bot.

> **Note:** Environment variables stored in `.env` are not reloaded by `/reload`. Restart the bot container or process when changing environment variables.

---

## 🆘 Troubleshooting

| Issue | Possible solution |
| :--- | :--- |
| Configuration file is missing | Start the bot once to generate `config.yaml` automatically. |
| Configuration cannot be loaded | Check YAML indentation, syntax and quotation marks. |
| `/reload` does not apply changes | Check the bot logs for configuration errors. |
| Role buttons do not work | Verify the bot's `Manage Roles` permission and role hierarchy. |
| Notifications are not sent | Check API credentials, channel IDs and notification settings. |
| Embed images are not displayed | Verify that the configured image URLs are publicly accessible. |
| Moderation commands are unavailable | Check administrator permissions and `moderation.roles`. |

---

## 📚 Related Documentation

- [[Home]] — Project overview.
- [[Installation]] — Install and deploy the bot.
- [[Discord Setup]] — Configure Discord permissions, roles and privileged intents.
- [[Commands]] — Discover available bot commands.

---

<sub>DiscordBot-Botpy · Configuration Guide</sub>
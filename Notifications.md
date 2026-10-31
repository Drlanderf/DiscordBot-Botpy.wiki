# Notifications

The bot can automatically publish notifications when a configured Twitch channel goes live or when a configured YouTube channel publishes new content.

Members can choose which notifications they want to receive through role picker buttons. This avoids notifying everyone for every announcement.

## Overview

| Platform | Notification type | Configuration |
|---|---|---|
| Twitch | Live streams | One configured channel |
| YouTube | New videos and Shorts | Multiple configured channels |
| YouTube | Live streams | Optional, disabled by default |

Notifications are sent to the channels configured in `config.yaml`. Depending on the settings, the bot can also mention the corresponding notification role.

## Notification roles

Notification roles are configured under `groupes_roles.notifications`.

Example:

```yaml
groupes_roles:
  notifications:
    titre: "🔔 NOTIFICATIONS"
    description: "Choose which notifications you want to receive."
    footer: "Click once to subscribe, click again to unsubscribe."
    couleur: "#ED4245"
    roles:
      - nom: "YouTube Tech"
        role_id: 123456789012345684
        emoji: "💻"
      - nom: "YouTube Gaming"
        role_id: 123456789012345685
        emoji: "🎮"
      - nom: "Twitch"
        role_id: 123456789012345686
        emoji: "🟣"
```

Each entry represents a selectable Discord role.

| Field | Description |
|---|---|
| `titre` | Title displayed in the role picker embed. |
| `description` | Description displayed below the title. |
| `footer` | Footer text. |
| `footer_icone` | Optional footer icon URL. |
| `couleur` | Embed color in hexadecimal format. |
| `roles` | List of available notification roles. |
| `nom` | Role name displayed on the button. |
| `role_id` | Discord ID of the role to assign. |
| `emoji` | Emoji displayed on the button. |

Use `/roles notifications` to publish the notification role picker.

Members can subscribe by clicking a button and unsubscribe by clicking it again.

Make sure the bot's role is positioned above the notification roles in the Discord role hierarchy.

## Twitch notifications

The Twitch integration announces when the configured channel goes live.

### Configuration

```yaml
twitch:
  chaine: "yourusername"
  salon_id: 123456789012345678
  role_id: 123456789012345679
  ping: true
  message: "{role}, **{nom}** is now live on **{jeu}**!\n<{lien}>"
```

| Field | Description |
|---|---|
| `chaine` | Twitch username, as shown in the channel URL. |
| `salon_id` | Discord channel where live announcements are published. |
| `role_id` | Notification role to mention. |
| `ping` | Whether the notification role should be mentioned. |
| `message` | Custom announcement message. |

### Message placeholders

| Placeholder | Description |
|---|---|
| `{role}` | Notification role mention. |
| `{nom}` | Twitch channel name. |
| `{jeu}` | Game being streamed. |
| `{lien}` | Twitch live stream URL. |

You can customize the announcement while keeping the placeholders you want to display.

For example, to publish announcements without mentioning anyone:

```yaml
ping: false
```

The announcement is still sent, but the notification role is not mentioned.

## YouTube notifications

The YouTube integration supports multiple channels, each associated with its own notification role.

It can announce new videos and Shorts. Live stream announcements are optional.

### Global configuration

```yaml
youtube:
  salon_id: 123456789012345678
  ping: true
  ping_live: false
  annonces_live: false
  short_duree_max: 60
  message_video: "{role}, **{nom}** just uploaded a new video!\n<{lien}>"
  message_live: "{role}, **{nom}** is live on YouTube!\n<{lien}>"
```

| Field | Description |
|---|---|
| `salon_id` | Default Discord channel for YouTube announcements. |
| `ping` | Whether the notification role should be mentioned for video announcements. |
| `ping_live` | Whether the notification role should be mentioned for live announcements. |
| `annonces_live` | Enables or disables YouTube live announcements. |
| `short_duree_max` | Maximum duration, in seconds, for a video to be treated as a Short. Set to `0` to disable Short classification. |
| `message_video` | Custom message for new videos and Shorts. |
| `message_live` | Custom message for live streams. |

### Configuring YouTube channels

Add each YouTube channel under `chaines`:

```yaml
youtube:
  chaines:
    - nom: "Tech"
      channel_id: "UCxxxxxxxxxxxxxxxxxxxxxx"
      role_id: 123456789012345684

    - nom: "Gaming"
      channel_id: "UCyyyyyyyyyyyyyyyyyyyyyy"
      role_id: 123456789012345685
```

| Field | Description |
|---|---|
| `nom` | Channel name used in announcements. |
| `channel_id` | YouTube channel ID. |
| `role_id` | Discord notification role associated with this channel. |

Each YouTube channel can have its own notification role.

### Per-channel overrides

You can override some global settings for an individual channel.

```yaml
youtube:
  chaines:
    - nom: "Gaming"
      channel_id: "UCyyyyyyyyyyyyyyyyyyyyyy"
      role_id: 123456789012345685
      salon_id: 123456789012345681
      ping: false
      message_video: "**{nom}** published a new video!\n<{lien}>"
```

The following settings can be overridden:

- `salon_id`: Send announcements to a different Discord channel.
- `ping`: Disable or enable role mentions for this channel's video announcements.
- `message_video`: Use a custom announcement message.

When an override is not specified, the global YouTube setting is used.

### Message placeholders

The YouTube announcement messages support the following placeholders:

| Placeholder | Description |
|---|---|
| `{role}` | Notification role mention. |
| `{nom}` | Configured YouTube channel name. |
| `{lien}` | URL of the published content or live stream. |

The `message_video` template is used for new video announcements, while `message_live` is used for live announcements.

### YouTube live announcements

YouTube live notifications are disabled by default.

To enable them:

```yaml
annonces_live: true
```

To mention the corresponding notification role when a live announcement is published:

```yaml
ping_live: true
```

These are independent settings: enabling live announcements does not automatically enable role mentions.

## Required permissions

The bot needs the following permissions in the relevant announcement channels:

| Permission | Purpose |
|---|---|
| View Channel | Access the announcement channel. |
| Send Messages | Publish notifications. |
| Embed Links | Display announcement embeds. |
| Mention Everyone, Here and All Roles | Mention notification roles when required. |

If notification roles are not mentionable by default, the bot needs the appropriate permission to mention them.

The bot must also have **Manage Roles** and a role positioned above the notification roles to manage subscriptions through the role picker.

## Troubleshooting

### Notifications are not being published

Check that:

- The relevant integration is configured correctly.
- The configured Discord channel ID is correct.
- The bot can view and send messages in the announcement channel.
- The required API credentials are configured in `.env`.

Twitch notifications require `TWITCH_CLIENT_ID` and `TWITCH_CLIENT_SECRET`.

YouTube notifications require `YOUTUBE_API_KEY`.

### Notifications are published without a role mention

Check the relevant `ping` setting:

- Twitch: `twitch.ping`
- YouTube videos: `youtube.ping`, or the channel-specific `ping` override.
- YouTube lives: `youtube.ping_live`.

Also verify that the configured `role_id` matches the intended Discord notification role.

### YouTube live notifications are missing

Check that:

```yaml
annonces_live: true
```

YouTube live announcements are disabled by default.

### Role picker buttons do not assign roles

Check that:

- The configured `role_id` values correspond to existing Discord roles.
- The bot has the **Manage Roles** permission.
- The bot's highest role is above the roles it needs to assign.

## Applying configuration changes

After editing `config.yaml`, use `/reload` in Discord to reload the configuration without restarting the bot.

See also:

- [Configuration](Configuration)
- [Discord Setup](Discord-Setup)
- [Commands](Commands)
- [Installation](Installation)
# 🔧 Discord Setup

This guide explains how to create and configure your Discord application, invite the bot to your server and grant the permissions required by **DiscordBot-Botpy**.

Follow the steps below to ensure that all bot features work correctly.

---

## 1. Create a Discord Application

Before installing the bot, you need to create a Discord application through the Discord Developer Portal.

1. Open the [Discord Developer Portal](https://discord.com/developers/applications).
2. Click **New Application**.
3. Choose a name for your application.
4. Accept the Developer Terms of Service and Developer Policy.
5. Click **Create**.

Once created, you will be redirected to your application's configuration page.

### Create the Bot Account

1. Navigate to the **Bot** section in the left sidebar.
2. Click **Reset Token** or **View Token** to generate your bot token.
3. Copy the token and store it securely.

> **Important:** Your bot token is a secret credential. Never share it, publish it on GitHub or include it directly in your source code.

Add the token to your `.env` file:

```env
DISCORD_TOKEN=your_discord_bot_token
```

---

## 2. Configure Gateway Intents

Gateway Intents determine which Discord events and information your bot can receive.

Navigate to **Bot → Privileged Gateway Intents** in the Developer Portal.

Enable all three privileged intents:

| Intent | Required | Purpose |
| :--- | :---: | :--- |
| Presence Intent | ✅ | Allows access to member presence and activity information. |
| Server Members Intent | ✅ | Required for member join/leave events and member-related information. |
| Message Content Intent | ✅ | Allows the bot to access message content where required. |

**All three intents must be enabled.**

DiscordBot-Botpy currently initializes its Discord client using `discord.Intents.all()`, meaning it requests all available Gateway Intents, including the three privileged ones.

After enabling them, click **Save Changes**.

> **Note:** Enabling privileged intents in the Developer Portal is not sufficient on its own. The bot must also request them in its code. DiscordBot-Botpy already does this.

---

## 3. Generate the Invitation Link

To add the bot to your Discord server, you need to generate an OAuth2 invitation link.

1. Navigate to **OAuth2 → URL Generator**.
2. Under **Scopes**, select:

| Scope | Purpose |
| :--- | :--- |
| `bot` | Adds the bot account to your Discord server. |
| `applications.commands` | Allows the bot to register and use slash commands. |

3. Under **Bot Permissions**, select the permissions listed in the next section.
4. Copy the generated URL at the bottom of the page.
5. Open the URL in your browser.
6. Select the Discord server where you want to install the bot.
7. Click **Authorize** and complete the authorization process.

> **Important:** You must have the appropriate server permissions to authorize a new application.

---

## 4. Bot Permissions

DiscordBot-Botpy requires several permissions to operate correctly.

The following table describes the permissions used by the current implementation and the features that depend on them.

### Required Permissions

| Permission | Used for |
| :--- | :--- |
| **View Channels** | Accessing configured channels. |
| **Send Messages** | Sending announcements, logs and command responses. |
| **Embed Links** | Sending embeds and formatted announcements. |
| **Read Message History** | `/clear` and updating previously sent embeds. |
| **Manage Messages** | `/clear` and honeypot fallback handling. |
| **Manage Roles** | Assigning and removing roles through interactive role buttons. |
| **Manage Channels** | Updating the member counter voice channel name. |
| **Kick Members** | `/kick`. |
| **Ban Members** | `/ban`, automatic bans from `/warn` and the honeypot system. |
| **Moderate Members** | `/timeout`. |
| **Manage Server** | Reading invitation information for member join logs. |
| **View Audit Log** | Distinguishing voluntary departures from kicks and bans. |
| **Mention Everyone, Here and All Roles** | Mentioning notification roles when they are not configured as mentionable. |

### Optional Permission Behavior

Some permissions enable additional functionality rather than being strictly necessary for the bot to operate.

| Missing Permission | Consequence |
| :--- | :--- |
| Manage Server | Join logs continue working, but invitation tracking displays a missing-permission notice. |
| View Audit Log | Departures are recorded as generic departures without identifying whether they resulted from a kick or ban. |
| Mention Everyone, Here and All Roles | Role notifications can still work if the relevant roles are configured as mentionable. |

> **Recommendation:** Grant the permissions required by your intended features. Avoid granting Administrator simply to bypass permission configuration.

---

## 5. Configure the Role Hierarchy

Discord uses a role hierarchy to determine which roles a bot can manage and which members it can moderate.

Navigate to **Server Settings → Roles**.

Find the bot's role and move it above:

- All roles managed by the interactive role picker (`/roles`).
- The roles of members you intend to moderate.

For example:

```text
SERVER OWNER
    │
ADMINISTRATORS
    │
BOTPY                 ← Bot role
    │
MODERATION TEAM
    │
MEMBER ROLES
    │
@everyone
```

The bot must have a higher role than the roles it needs to manage or the members it needs to moderate.

### Important Limitations

Discord enforces certain restrictions that cannot be bypassed by the bot:

- The bot cannot moderate the server owner.
- The bot cannot moderate members whose highest role is equal to or higher than its own.
- Administrators cannot be timed out.

> **Tip:** If `/roles` reports that the bot does not have permission to manage a role, check the role hierarchy before troubleshooting anything else.

---

## 6. Configure Discord Channels

Some bot features require dedicated channels with specific permissions.

The following sections explain how to configure them.

### Logging Channels

Logging channels are used to publish server activity and moderation information.

The following configuration parameters determine which channels are used:

| Configuration | Purpose |
| :--- | :--- |
| `salons.logs` | Default bot logging channel. |
| `journal.salon_id` | Member join/leave logs. |
| `moderation.salon_logs` | Moderation action logs. |
| `botban.salon_logs` | Optional dedicated honeypot logs. |

**Recommended permissions:**

- View Channel
- Send Messages
- Embed Links

These channels should generally be restricted to staff members.

If an optional logging channel is set to `0` or left undefined, the bot uses the default channel configured in `salons.logs`, where supported.

### Honeypot Channel

The honeypot channel is used to detect and automatically ban spam bots.

Configure the channel using:

```yaml
botban:
  salon_id: 123456789012345678
```

**Required channel configuration:**

- Allow `@everyone` to view the channel.
- Allow `@everyone` to send messages.
- Ensure the bot can view the channel, read messages and delete messages.
- Ensure the bot has the `Ban Members` permission.

> **Warning:** The honeypot must remain visible and writable by `@everyone`. Otherwise, it cannot detect messages sent by regular members or spam bots.

Make sure the channel's purpose is clearly explained to your community.

### Member Counter Channel

The member counter uses a voice channel whose name is dynamically updated with the current server member count.

Configure it using:

```yaml
salons:
  compteur_vocal: 123456789012345678
```

**Recommended channel configuration:**

- Deny the `Connect` permission to `@everyone`.
- Allow the bot to view the channel.
- Ensure the bot has `Manage Channels` permission.

The bot needs to be able to edit the voice channel name.

### Announcement Channels

Twitch and YouTube notifications are published in the channels configured in the `config.yaml` file.

The bot requires:

- View Channel
- Send Messages
- Embed Links
- Permission to mention the associated notification roles, when applicable.

Make sure the configured notification roles exist and that their IDs match the values in your configuration.

For more information, see [[Configuration]].

---

## 7. Slash Command Synchronization

DiscordBot-Botpy uses Discord slash commands.

Commands are automatically synchronized when the bot starts.

There are two synchronization modes, depending on whether `GUILD_ID` is configured in your `.env` file.

### Guild Synchronization (Development)

For development or testing, you can specify your Discord server ID:

```env
GUILD_ID=123456789012345678
```

When this variable is configured, the bot synchronizes its commands directly to the specified server.

**Advantages:**

- Commands become available almost immediately.
- Changes can be tested without waiting for global propagation.
- Synchronization is limited to the specified server.

### Global Synchronization (Production)

If `GUILD_ID` is omitted or left empty:

```env
GUILD_ID=
```

The bot synchronizes its commands globally.

**Advantages:**

- Commands are available across all servers where the bot is installed.
- No server ID needs to be configured.

> **Note:** Global command updates can take some time to propagate across Discord.

---

## 8. Command Permissions and Visibility

DiscordBot-Botpy uses both Discord's application command permissions and internal authorization checks.

There are two main categories of commands.

### Administrator Commands

Administrator-only commands are hidden from members who do not have the required permissions.

Examples include:

- `/reload`
- `/status`
- `/reseaux`
- `/roles`
- `/botban`
- `/say`
- Debug commands.

### Moderation Commands

Moderation commands remain visible to members but are protected by internal authorization checks.

The following commands are restricted to administrators and the roles configured under `moderation.roles`:

- `/clear`
- `/kick`
- `/timeout`
- `/ban`
- `/warn`
- `/warns`
- `/baninfo`

Example:

```yaml
moderation:
  roles:
    - 123456789012345678
    - 123456789012345679
```

These roles are authorized to use moderation commands in addition to server administrators.

### Additional Command Restrictions

If you also want moderation commands to be hidden from unauthorized members, you can configure their visibility through:

**Server Settings → Integrations → Your Bot**

Discord allows server administrators to customize which members and roles can access individual application commands.

---

## 9. Final Checklist

Before considering the Discord configuration complete, verify the following:

- [ ] Discord application created.
- [ ] Bot account created and token stored securely.
- [ ] Presence Intent enabled.
- [ ] Server Members Intent enabled.
- [ ] Message Content Intent enabled.
- [ ] `bot` OAuth2 scope selected.
- [ ] `applications.commands` OAuth2 scope selected.
- [ ] Required bot permissions granted.
- [ ] Bot role positioned above managed roles and moderated members.
- [ ] Logging channels configured.
- [ ] Honeypot channel configured and accessible to `@everyone`.
- [ ] Member counter voice channel configured.
- [ ] Notification channels and roles configured.
- [ ] `GUILD_ID` configured if using development synchronization.

Once everything is configured, start the bot and verify that it successfully connects to Discord and synchronizes its slash commands.

---

## 🆘 Troubleshooting

| Issue | Possible solution |
| :--- | :--- |
| Bot does not connect | Verify `DISCORD_TOKEN` and the bot's application configuration. |
| Privileged intent error | Enable all three privileged intents in the Developer Portal. |
| Slash commands are missing | Verify the OAuth2 scopes and check command synchronization logs. |
| Slash commands take time to appear | Check whether global synchronization is being used instead of guild synchronization. |
| Bot cannot assign roles | Verify `Manage Roles` and the bot's role hierarchy. |
| Bot cannot ban or kick members | Verify `Ban Members`, `Kick Members` and role hierarchy. |
| Member counter does not update | Verify `Manage Channels` and the configured voice channel ID. |
| Join logs cannot identify invitations | Grant `Manage Server` to the bot. |
| Leave logs do not identify kicks or bans | Grant `View Audit Log` to the bot. |
| Notification roles are not mentioned | Check role mention permissions or make the relevant roles mentionable. |

---

## 📚 Related Documentation

- [[Home]] — Project overview.
- [[Installation]] — Install and deploy the bot.
- [[Configuration]] — Configure channels, roles and integrations.
- [[Commands]] — Discover available commands.

---

<sub>DiscordBot-Botpy · Discord Setup Guide</sub>
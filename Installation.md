<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>📦 Installation</span></h1><p><span>This guide explains how to install and run </span><strong><span>DiscordBot-Botpy</span></strong><span>.</span></p><p><span>There are two supported deployment methods:</span></p><ul><li><p><strong><span>Docker (Recommended)</span></strong><span> — Run the bot inside a container with persistent data storage.</span></p></li><li><p><strong><span>Local Installation</span></strong><span> — Run the bot directly using Python.</span></p></li></ul><p><span>Choose the method that best suits your environment.</span></p><div><hr></div><h2><span>📋 Prerequisites</span></h2><p><span>Before installing the bot, make sure you have the following:</span></p>
Requirement | Description
-- | --
Discord Application | A Discord application with a configured bot account.
Discord Bot Token | Required to authenticate the bot with Discord.
Python 3.12+ | Required only for local installation.
Docker | Required only for Docker deployment.
Git | Required to clone the repository (optional if downloaded manually).

<div><hr></div><h2><span>📚 Related Documentation</span></h2><ul><li><p><span>[[Home]] — Project overview.</span></p></li><li><p><span>[[Configuration]] — Configure the bot and its features.</span></p></li><li><p><span>[[Discord Setup]] — Configure your Discord application, permissions and intents.</span></p></li></ul><div><hr></div><p><span>&lt;sub&gt;</span><span>DiscordBot-Botpy · Installation Guide</span><span>&lt;/sub&gt;</span></p></body></html><!--EndFragment-->
</body>
</html># 📦 Installation

This guide explains how to install and run **DiscordBot-Botpy**.

There are two supported deployment methods:

- **Docker (Recommended)** — Run the bot inside a container with persistent data storage.
- **Local Installation** — Run the bot directly using Python.

Choose the method that best suits your environment.

---

## 📋 Prerequisites

Before installing the bot, make sure you have the following:

| Requirement | Description |
| :--- | :--- |
| Discord Application | A Discord application with a configured bot account. |
| Discord Bot Token | Required to authenticate the bot with Discord. |
| Python 3.12+ | Required only for local installation. |
| Docker | Required only for Docker deployment. |
| Git | Required to clone the repository (optional if downloaded manually). |

> **Note:** Discord application configuration, bot permissions and privileged intents are covered in [[Discord Setup]].

## 🐳 Docker Installation (Recommended)

Docker is the recommended deployment method. It provides an isolated environment and makes it easier to manage and update the bot.

The official Docker image is available on Docker Hub:

**[`[landerf/botpy](https://hub.docker.com/r/landerf/botpy)`](https://hub.docker.com/r/landerf/botpy)**

### 1. Create the environment file

Create a `.env` file on your host machine.

This file contains the environment variables required by the bot.

```env
DISCORD_TOKEN=your_discord_bot_token

# Optional: Discord server ID for instant slash command synchronization
GUILD_ID=

# Optional: Twitch API credentials
TWITCH_CLIENT_ID=
TWITCH_CLIENT_SECRET=

# Optional: YouTube API key
YOUTUBE_API_KEY=
```

**Important:** Replace `your_discord_bot_token` with your actual Discord bot token. Never share this file or publish it in a public repository.

### 2. Create a persistent data directory

The bot stores its configuration and SQLite database inside the `/data` directory.

Create a directory on your host machine to persist this data.

For example:

```text
/path/to/botpy-data/
```

The directory will contain:

```text
botpy-data/
├── config.yaml
└── bot.db
```

Both files are automatically created when the bot starts for the first time.

### 3. Run the Docker container

Use the following command to create and start the container:

```bash
docker run -d \
  --name botpy \
  --restart unless-stopped \
  --env-file .env \
  -v /path/to/botpy-data:/data \
  landerf/botpy:latest
```

Replace `/path/to/botpy-data` with the actual path to your persistent data directory.

**Docker parameters:**

| Parameter | Description |
| :--- | :--- |
| `-d` | Run the container in the background. |
| `--name botpy` | Assign a name to the container. |
| `--restart unless-stopped` | Automatically restart the container unless manually stopped. |
| `--env-file .env` | Load environment variables from the `.env` file. |
| `-v ...:/data` | Mount a persistent host directory inside the container. |
| `landerf/botpy:latest` | Official Docker image. |

### 4. First startup

On the first startup, the bot automatically:

1. Creates the `/data` directory if necessary.
2. Generates `config.yaml` from `config.example.yaml`.
3. Initializes the SQLite database (`bot.db`).
4. Connects to Discord and synchronizes slash commands.

Once the container is running, you can check its logs:

```bash
docker logs -f botpy
```

If everything is configured correctly, the bot should connect to Discord successfully.

### 5. Configure the bot

Open the generated `config.yaml` file in your persistent data directory and adjust the settings according to your server.

The configuration file is not generated inside the repository. It is stored in the mounted `/data` directory.

After modifying the configuration, use the `/reload` command in Discord to apply the changes without restarting the container.

For more information, see [[Configuration]].

---

## 🖥️ Local Installation

If you prefer to run the bot directly on your machine, you can install it using Python.

### 1. Clone the repository

Clone the project from GitHub:

```bash
git clone https://github.com/Drlanderf/DiscordBot-Botpy.git
```

Navigate to the project directory:

```bash
cd DiscordBot-Botpy
```

### 2. Create a virtual environment

Create an isolated Python environment:

```bash
python -m venv .venv
```

Activate the virtual environment.

**Windows (PowerShell):**

```powershell
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### 3. Install dependencies

Install the required Python packages:

```bash
pip install -r requirements.txt
```

The dependencies are managed through `requirements.txt`.

### 4. Configure environment variables

Copy the example environment file:

**Windows (PowerShell):**

```powershell
Copy-Item .env.example .env
```

**Linux / macOS:**

```bash
cp .env.example .env
```

Open `.env` and configure the required variables.

At minimum, you must provide your Discord bot token:

```env
DISCORD_TOKEN=your_discord_bot_token
```

Additional variables can be configured for optional integrations.

### 5. Start the bot

Once everything is configured, start the bot:

```bash
python bot.py
```

On its first startup, the bot automatically creates a `data` directory containing:

```text
data/
├── config.yaml
└── bot.db
```

The location can be customized using the `DATA_DIR` environment variable.

---

## 🔧 Environment Variables

The bot uses environment variables to manage authentication, integrations and storage paths.

| Variable | Required | Description |
| :--- | :---: | :--- |
| `DISCORD_TOKEN` | ✅ | Discord bot authentication token. |
| `GUILD_ID` | ❌ | Discord server ID for instant slash command synchronization. |
| `DATA_DIR` | ❌ | Directory used to store configuration and database files. |
| `TWITCH_CLIENT_ID` | ❌ | Twitch API client ID. |
| `TWITCH_CLIENT_SECRET` | ❌ | Twitch API client secret. |
| `YOUTUBE_API_KEY` | ❌ | YouTube Data API key. |
| `BOT_VERSION` | ❌ | Bot version, automatically provided by the Docker build. |
| `BOT_COMMIT` | ❌ | Git commit identifier, automatically provided by the Docker build. |

For Docker deployments, `DATA_DIR` defaults to `/data`.

For local installations, it defaults to `./data`.

---

## 🔄 Updating the Bot

### Docker

Pull the latest image:

```bash
docker pull landerf/botpy:latest
```

Recreate the container using the same environment file and persistent data directory:

```bash
docker stop botpy
docker rm botpy

docker run -d \
  --name botpy \
  --restart unless-stopped \
  --env-file .env \
  -v /path/to/botpy-data:/data \
  landerf/botpy:latest
```

**Important:** Keep your existing persistent data directory. It contains your configuration and database.

### Local Installation

Navigate to the project directory and pull the latest changes:

```bash
git pull
```

Activate your virtual environment if necessary, update dependencies and restart the bot:

```bash
pip install -r requirements.txt
python bot.py
```

---

## 🆘 Troubleshooting

| Issue | Possible solution |
| :--- | :--- |
| `DISCORD_TOKEN introuvable` | Check that your `.env` file exists and contains a valid `DISCORD_TOKEN`. |
| Bot does not connect to Discord | Verify your bot token and Discord application configuration. |
| Slash commands are not appearing | Check your application scopes and command synchronization. |
| Configuration changes are not applied | Execute `/reload` or check your `config.yaml` file. |
| Docker container keeps restarting | Check the container logs using `docker logs botpy`. |
| Configuration or database disappears | Make sure `/data` is correctly mapped to a persistent host directory. |

---

## 📚 Related Documentation

- [[Home]] — Project overview.
- [[Configuration]] — Configure the bot and its features.
- [[Discord Setup]] — Configure your Discord application, permissions and intents.

---

<sub>DiscordBot-Botpy · Installation Guide</sub>
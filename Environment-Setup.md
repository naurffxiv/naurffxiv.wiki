## Environment Setup

This guide details the environment variables required to run the `naurffxiv` application. These variables handle authentication, Discord integration, logging, and access control.

## Overview

The application uses standard `.env` files for configuration.

- `.env`: Default public variables (committed to git).
- `.env.local`: Local overrides and secrets (**do not commit**).
- `.env.example`: A template for creating your `.env.local`.

To get started, copy the example file:

```bash
cp .env.example .env.local
```

---

## Variable Reference

### 1. Discord OAuth

These variables are required for NextAuth.js to authenticate users via Discord. You must create an application in the [Discord Developer Portal](https://discord.com/developers/applications).

| Variable | Description |
| :--- | :--- |
| `DISCORD_CLIENT_ID` | The **Application ID** from your Discord App's "OAuth2" settings. |
| `DISCORD_CLIENT_SECRET` | The **Client Secret** from your Discord App's "OAuth2" settings. |
| `BOT_TOKEN` | The **Token** for the associated Bot User. Used to fetch roles, member data, and ban status. <br> **Note:** The bot requires the **Server Members Intent** enabled. |
| `GUILD_ID` | The ID of the Discord Server (Guild) where roles and membership are checked. |

### 2. Discord Webhooks

The application uses Discord webhooks to stream logs to a channel. This is useful for monitoring production deployments.

| Variable | Description |
| :--- | :--- |
| `DISCORD_INFO_WEBHOOK` | Webhook URL for general information logs (Cyan). |
| `DISCORD_WARN_WEBHOOK` | Webhook URL for warnings (Yellow). |
| `DISCORD_ERROR_WEBHOOK` | Webhook URL for errors (Red). |
| `DISCORD_DEBUG_WEBHOOK` | Webhook URL for debug logs (Green). |

> **Tip:** You can use the same Webhook URL for all variables if you want all logs in one channel, or separate them for better noise control.

### 3. NextAuth Configuration

Configuration for the authentication handling.

| Variable | Description |
| :--- | :--- |
| `NEXTAUTH_URL` | The canonical URL of the site.<br>Dev: `http://localhost:3000`<br>Prod: `https://naurffxiv.com` |
| `NEXTAUTH_SECRET` | A random string used to hash tokens and sign cookies.<br>Generate one with: `openssl rand -base64 32` |

### 4. Custom Role Access

The application restricts certain features based on Discord roles. These variables map the internal role names to your specific Discord Role IDs.

| Variable | Description |
| :--- | :--- |
| `NEXT_PUBLIC_ADMIN_ROLE_ID` | Discord Admin role ID. |
| `NEXT_PUBLIC_MOD_ROLE_ID` | Discord Mod role ID. |
| `NEXT_PUBLIC_DEV_ROLE_ID` | Discord Dev role ID. |
| `NEXT_PUBLIC_EVENT_ROLE_ID` | Discord Event role ID. |

> **Note:** These are prefixed with `NEXT_PUBLIC_`, meaning they are exposed to the client browser. This is intentional and safe, as they are only IDs used for UI rendering and client-side checks. Server-side validation always verifies the user actually *has* the role.

### 5. Developer Debugging

Flags to enable verbose logging during development.

| Variable | Default | Description |
| :--- | :--- | :--- |
| `DEBUG_NEXT_AUTH_ROUTE` | `false` | If `true`, enables detailed logging for the `[...nextauth]` API route. |
| `DEBUG_DISCORD` | `false` | If `true`, enables extra logging for Discord API interactions. |
| `DEBUG_WEBHOOK` | `false` | If `true`, actively sends logs to the configured Webhooks. |

---

### 6. Discord Bot Setup

To get your `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET`, and `BOT_TOKEN`, follow these steps (based on the [DiscordJS Guide](https://discordjs.guide/legacy/preparations/app-setup)):

1. **Create an Application**:
   - Go to the [Discord Developer Portal](https://discord.com/developers/applications).
   - Click "New Application", enter a name, and click "Create".
   - The "Application ID" found here is your `DISCORD_CLIENT_ID`.

2. **Create a Bot User**:
   - In the sidebar, click on **Bot**.
   - Click "Add Bot" (confirm "Yes, do it!").
   - Under the "Build-A-Bot" section, you will see a "Token" area.
   - Click "Reset Token" to reveal your `BOT_TOKEN`. **Copy this immediately**, you won't see it again!

3. **Configure OAuth2**:
   - In the sidebar, click on **OAuth2**.
   - The "Client Secret" found here is your `DISCORD_CLIENT_SECRET`.
   - Add your Redirect URIs as noted in the "Important Notes" below.

4. **Enable Intents**:
   - Go back to the **Bot** tab.
   - Scroll down to "Privileged Gateway Intents".
   - Enable **Server Members Intent** (required for `GUILD_ID` member lookups).
   - Save Changes.

5. **Get Guild ID**:
   - In your Discord client, go to User Settings > Advanced and enable **Developer Mode**.
   - Right-click your server icon and select "Copy Server ID". This is your `GUILD_ID`.

6. **Invite Bot**:
   - In the Developer Portal, go to **OAuth2 > URL Generator**.
   - Under **Scopes**, select `bot`.
   - Under **Bot Permissions**, select **Ban Members** (required for `isUserBanned` check) and **View Channels**.
   - Copy the generated URL and open it in your browser to invite the bot to your server.

---

## Important Notes

- **Redirect URIs**: In your Discord Developer Portal, ensure you add the correct callback URL under OAuth2 > Redirects:
  - Local: `http://localhost:3000/api/auth/callback/discord`
  - Prod: `https://naurffxiv.com/api/auth/callback/discord`

- **OAuth Scopes**: The application automatically requests `identify` and `email` scopes. No manual configuration is needed in the portal for these, but the application relies on them.

- **Bot Permissions**: The bot must be in the guild specified by `GUILD_ID`. It relies on the **Ban Members** permission to check if a user is banned, and **Server Members Intent** to fetch roles.



###  Developer Setup Notes

For instructions on running a local HTTPS server to test secure cookies and OAuth redirects in production mode, see the wiki guide:
[Local HTTPS Setup for Production Build](https://github.com/naurffxiv/naurffxiv/wiki/Local-HTTPS-Setup-for-Production-Build)

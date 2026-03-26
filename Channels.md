# Chat Channels Configuration

PicoClaw can connect to various chat applications. This allows you to interact with your AI assistant using platforms you already use every day. To activate a channel, you generally need to retrieve a "token" or "secret" from the chat platform and place it in your `config.json` file under the `"channels"` section.

Below are the basic installation guides for the most common chat platforms.

---

## Telegram (Recommended)

Telegram is incredibly easy to set up and requires no complex networking (it uses long pulling, so you don't need a public IP or webhook).

1. **Create a bot**:
   - Open Telegram and search for `@BotFather`.
   - Send `/newbot` and follow the prompts to name your bot.
   - Copy the HTTP API **Token**.
2. **Find your User ID**:
   - Talk to `@userinfobot` on Telegram to get your numeric User ID. 
3. **Update config.json**:
   ```json
   {
     "channels": {
       "telegram": {
         "enabled": true,
         "token": "YOUR_BOT_TOKEN",
         "allow_from": ["YOUR_USER_ID"]
       }
     }
   }
   ```
4. **Run**: Start the gateway via your WebUI or by running `picoclaw gateway` in your terminal.

---

## Discord

Connect PicoClaw to your Discord server or talk to it via Direct Messages.

1. **Create an Application**:
   - Go to the [Discord Developer Portal](https://discord.com/developers/applications).
   - Click "New Application", name it, then navigate to the "Bot" tab and click "Add Bot".
   - Under "Token", click "Reset Token" and copy the new token.
2. **Enable Intents**:
   - On the same "Bot" page, scroll down and toggle on **MESSAGE CONTENT INTENT**.
3. **Invite the bot**:
   - Go to "OAuth2" -> "URL Generator". Select the `bot` scope and give it `Send Messages` and `Read Message History` permissions. Copy and visit the URL to invite it to your server.
4. **Update config.json**:
   ```json
   {
     "channels": {
       "discord": {
         "enabled": true,
         "token": "YOUR_BOT_TOKEN",
         "allow_from": [] 
       }
     }
   }
   ```
   *(Add your Discord User ID to `allow_from` if you want to restrict who can talk to it)*.

---

## WhatsApp (Native)

PicoClaw includes a built-in WhatsApp client that simply requires formatting a QR code with your phone.

1. **Update config.json**:
   ```json
   {
     "channels": {
       "whatsapp": {
         "enabled": true,
         "use_native": true,
         "session_store_path": "",
         "allow_from": []
       }
     }
   }
   ```
2. **Run and Scan**: Start the gateway (`picoclaw gateway`). A QR code will appear in your terminal. Open WhatsApp on your phone, go to **Linked Devices**, and scan the QR code to link PicoClaw.

---

## WeChat (Weixin Personal)

Connect your personal WeChat account using Tencent's iLink API.

1. **Trigger Login Flow**: Run the following command in your terminal:
   ```bash
   picoclaw auth weixin
   ```
2. **Scan the QR**: Scan the code generated in the terminal using your WeChat mobile app. Your session token will be saved automatically in your configuration.
3. **Run**: Start the system with `picoclaw gateway`.

---

## QQ

1. **Quick Setup**:
   - Open the [QQ Bot Quick Start page](https://q.qq.com/qqbot/openclaw/index.html) and scan the QR code to log in.
   - It will generate an **App ID** and an **App Secret**. *(Save the Secret immediately; it only shows once!)*
2. **Update config.json**:
   ```json
   {
     "channels": {
       "qq": {
         "enabled": true,
         "app_id": "YOUR_APP_ID",
         "app_secret": "YOUR_APP_SECRET",
         "allow_from": []
       }
     }
   }
   ```

---

## DingTalk

1. **Create an internal app**: Go to the [DingTalk Open Platform](https://open.dingtalk.com/) and create a bot. Copy your Client ID and Client Secret.
2. **Update config.json**:
   ```json
   {
     "channels": {
       "dingtalk": {
         "enabled": true,
         "client_id": "YOUR_CLIENT_ID",
         "client_secret": "YOUR_CLIENT_SECRET",
         "allow_from": []
       }
     }
   }
   ```

---

*For more advanced platforms like Slack, Matrix, WeCom, LINE, and Feishu—which may require webhook routing or specific infrastructure—please view the [Advanced Channels Guide](../../docs/chat-apps.md).*
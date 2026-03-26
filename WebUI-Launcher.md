# WebUI Launcher Guide

The **WebUI Launcher** provides a friendly, browser-based dashboard for PicoClaw. It is the easiest way to configure your AI assistant, manage your credentials, and start chatting—all without ever needing to touch code or manually edit configuration files. 

## 🚀 Starting the WebUI

Depending on how you installed PicoClaw, launching the WebUI is very straightforward:

**For Standard Desktop Users (Windows, macOS, Linux GUI):**
1. Locate the downloaded file (e.g., `picoclaw-launcher.exe` on Windows or `picoclaw-launcher` on macOS/Linux).
2. Double-click the file to run it.
3. Your default web browser should automatically open to `http://localhost:18800`.

**For Terminal/Command Line Users:**
1. Open your terminal.
2. Run the command:
   ```bash
   picoclaw-launcher
   ```
3. Open your web browser and navigate to `http://localhost:18800`.

---

## 🛠️ First-Time Setup (The 4 Steps)

Once you have the WebUI open in your browser, setting up your bot takes just a few clicks:

### 1. Configure a Provider (The Brain)
PicoClaw needs an AI model to think. 
- Go to the **Providers/Models** section.
- Select your preferred backend (like OpenAI, Google Gemini, Anthropic, or a Local Model).
- Paste your designated **API Key** into the text field and save. 

### 2. Configure a Channel (The Mouth/Ears)
PicoClaw needs a place to talk to you.
- Go to the **Channels** section.
- If you just want to test it locally, you can use the built-in **Pico Client** (a chat window directly in the browser).
- Or, you can enable external platforms like **Telegram** or **Discord** by pasting your Bot Token. *(See the [Channels](Channels) guide for obtaining tokens!)*

### 3. Start the Gateway
Now that the bot has a brain and a mouth, it's time to turn it on!
- Look for the **Gateway Core** section on the main dashboard.
- Click **Start Gateway**. This spins up the actual PicoClaw background engine.

### 4. Chat!
- If you configured a native channel (like Telegram), open that app on your phone or PC and say "Hello"! 
- If you are using the built-in WebUI chat, simply navigate to the **Chat Console** tab and start talking.

---

## 🌐 Remote Access (Using on a Server)

By default, the WebUI is restricted to `localhost` for security. This means only the computer actively running the launcher can view the dashboard.

If you are running PicoClaw on a separate machine (like a Raspberry Pi or a home server) and want to access the WebUI dashboard from your personal laptop or phone on the same network, you must tell the launcher to broadcast publicly:

1. Stop the current launcher if it's running.
2. Start it using the `-public` flag:
   ```bash
   ./picoclaw-launcher -public
   ```
3. You can now access it by typing the server's IP address into your web browser, followed by the port (e.g., `http://192.168.1.50:18800`).
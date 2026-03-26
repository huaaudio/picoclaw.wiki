# Installation Guide

Setting up PicoClaw is designed to be straightforward. Choose the approach that matches your hardware and workflow.

## 1. WebUI Launcher (Desktop / Standard)

If you have a computer with a graphical interface (Windows, Mac, or Desktop Linux), the WebUI Launcher is the simplest option.

1. **Download**: Go to [picoclaw.io](https://picoclaw.io) to download the auto-detected package for your operating system.
2. **Execute**: Double-click the `picoclaw-launcher` application (`picoclaw-launcher.exe` on Windows).
3. **Configure**: Your primary web browser will open automatically at `http://localhost:18800`. From here, you can easily configure your LLM provider and chat channel.

## 2. Docker Deployment

Using Docker provides a clean, isolated environment to run PicoClaw.

1. **Initialize Setup**:
   ```bash
   git clone https://github.com/sipeed/picoclaw.git
   cd picoclaw
   docker compose -f docker/docker-compose.yml --profile launcher up
   ```
2. **Set Configuration**: Open newly created `docker/data/config.json` with a text editor to set up credentials/API keys.
3. **Start**:
   ```bash
   docker compose -f docker/docker-compose.yml --profile launcher up -d
   ```
   *Dashboard available at `http://localhost:18800`*

## 3. TUI (Terminal User Interface) Launcher

If deploying onto headless servers, virtual private servers (VPS), or a Raspberry Pi via SSH, the TUI is perfect.

1. Download the correct binary for your platform from [GitHub Releases](https://github.com/sipeed/picoclaw/releases).
2. Extract the file and run:
   ```bash
   ./picoclaw-launcher-tui
   ```
3. Use the arrow keys and Enter to navigate the configuration menus.

## 4. Mobile / Experimental (Android Termux)

Repurpose old Android devices by deploying PicoClaw over Termux:

1. Install [Termux](https://github.com/termux/termux-app).
2. Within Termux:
   ```bash
   wget https://github.com/sipeed/picoclaw/releases/latest/download/picoclaw_Linux_arm64.tar.gz
   tar xzf picoclaw_Linux_arm64.tar.gz
   pkg install proot
   termux-chroot ./picoclaw onboard
   ```
3. Proceed with standard configuration in `.picoclaw/config.json`.
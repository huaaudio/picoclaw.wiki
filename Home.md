# Welcome to the PicoClaw Wiki

This wiki serves as the central knowledge base for setting up, configuring, and using PicoClaw. Whether you are deploying on a standard desktop, a home server, or a constrained device like a Raspberry Pi or an old Android phone, this guide will help you get started.

## 🏁 Getting Started

If you are new to PicoClaw, start here to get your assistant running.

* **[Installation Guide](Installation)**: Learn how to download and install PicoClaw across different platforms.
* **[WebUI Launcher Overview](WebUI-Launcher)**: How to use the graphical browser interface (recommended for beginners).
* **[TUI Launcher Overview](TUI-Launcher)**: Managing PicoClaw via the terminal interface (for headless servers and SSH environments).

## ⚙️ Core Configuration

PicoClaw requires a connection to a Large Language Model (LLM) provider and can be hooked up to various chat applications.

* **[Configuration File](Configuration)**: Overall configuration of PicoClaw.
* **[Providers and Models](Providers)**: How to configure API keys for OpenAI, Anthropic, Gemini, local models (Ollama/vLLM), and others.
* **[Chat Channels](Channels)**: Step-by-step guides to connect PicoClaw to Telegram, Discord, WhatsApp, WeChat, Slack, and more.
* **[Security Configuration](Security-configuration)**: Best practices for storing your API keys and sensitive data securely.

## 🛠️ Extending Capabilities

Enhance your assistant by enabling tools, connecting external services, and adding custom scripts.

* **[Tools Configuration](Tools)**: Enabling web search, file operations, and executing commands safely.
* **[MCP (Model Context Protocol)](Tools#mcp-tool)**: Connecting external MCP servers to give your assistant access to external data and workflows.
* **[Scheduled Tasks (Cron)](Cron-Tasks.md)**: Setting up recurring tasks, reminders, and scheduled executions.
* **[Skills System](Tools#skills-tool)**: Installing modular capabilities from ClawHub.

## 📖 Reference & Troubleshooting

* **[Hardware Compatibility List](Hardware-compatibility)**: See which boards and devices have been tested.
* **[Troubleshooting Guide](Troubleshooting)**: Solutions to common issues.
* **[Advanced Architecture](Architecture)**: Understand Hooks, Steering, and SubTurns (for developers).

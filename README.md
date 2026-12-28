# wear-agent-port ⌚

A Claude Code skill that puts **your own AI agent on a Wear OS smartwatch** (Pixel Watch, Galaxy Watch and others).

It reads how your agent is called and builds a native Kotlin watch app for it. The app has tap-to-talk voice, a reply view made for round screens, tap-able action buttons, crown scrolling, haptics and read-aloud. It then tests the app on the emulator and sideloads it to your watch over Wireless debugging.

It works with OpenAI-compatible servers (OpenAI, OpenRouter, Ollama, LM Studio, vLLM, LiteLLM), simple JSON APIs, and custom or streaming backends.

## Install

1. Download `wear-agent-port.zip` from this repo and unzip it.
2. Move the `wear-agent-port` folder into `~/.claude/skills/`.
3. Open Claude Code in your agent's project and say:

> use the wear-agent-port skill to put my agent on my watch

## You need

- Claude Code
- Android Studio, or the Android SDK plus a JDK, to build the app
- A Wear OS watch with Developer options and Wireless debugging turned on, or the Wear OS emulator

Not for Apple Watch: watchOS doesn't allow sideloaded apps like this.

Your API key goes in `agent.json`, which is gitignored. Never commit it.

---
Made by [@slorks](https://instagram.com/slorks)

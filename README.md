# Casualties: Unknown · Companion Mod (CUCompanion) v2.2.1

A BepInEx / Harmony mod for *Casualties: Unknown* that adds a companion system, custom HUD controls, and configurable LLM dialogue support.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Release](https://img.shields.io/badge/Release-v2.2.1-brightgreen.svg)](https://github.com/Hchime-AI/CasualtiesUnknown-Companion/releases)

---

## Notice (v2.2+)

During early testing, an experimental survival/recovery mechanism left behind uneditable internal prompt text in the first releases. Since v2.2, those explicit prompt leftovers have been removed, leaving only neutral in-universe recovery mechanics. The mod itself ships without explicit or NSFW content; if you want custom behavior from your LLM, configure your own prompts in the in-game settings. The default UI language is English.

---

## What Changed in v2.2.1

- **Fixed `T` key conflict while typing**: Pressing `T` while typing in the chat input box (especially on English keyboard layouts) no longer closes the input window or gets blocked by `InputGuard` passthrough, and opening the input box with `T` no longer inserts a stray `t` character on the opening frame. Use `Esc` to close the chat box without sending, or `Enter` to send.
- **Project maintenance**: Added MIT `LICENSE`, configurable `GameDir` MSBuild fallback, `CONTRIBUTING.md`, `SECURITY.md`, and issue templates.

---

## Overview

- **Nexus Mods**: [https://www.nexusmods.com/scavprototype/mods/1069](https://www.nexusmods.com/scavprototype/mods/1069)
- **GitHub Releases**: [https://github.com/Hchime-AI/CasualtiesUnknown-Companion/releases](https://github.com/Hchime-AI/CasualtiesUnknown-Companion/releases)

### Features

- **LLM Companion Dialogue**: Connect any OpenAI-compatible LLM endpoint (OpenAI, DeepSeek, Claude proxies, local models, etc.) with real-time typewriter bubbles and conversation history.
- **8-Language UI**: English (default), Simplified Chinese, Traditional Chinese, Japanese, Russian, Korean, German, and Vietnamese.
- **Editable Prompt Settings**: System prompts, rules, and formatting templates can all be adjusted from the settings panel.
- **Companion Behaviors**: Companion following, sensory awareness, and carry/rescue mechanics.

---

## Installation

1. Install **BepInEx 5** in your *Casualties: Unknown* game folder.
2. Download the latest release zip from [Releases](https://github.com/Hchime-AI/CasualtiesUnknown-Companion/releases) (or `release/`).
3. Extract and copy **`CUCompanion.dll`** into `Casualties Unknown/BepInEx/plugins/CUCompanion/`.
4. Launch the game:
   - Press **`T`** to open the chat input (`Enter` to send, `Esc` to cancel).
   - Press **`F4`** to open settings and configure your LLM API endpoint and persona.

---

## Building from Source

Requires the .NET SDK (targeting `net48`) and assemblies from a local *Casualties: Unknown* + BepInEx 5 installation:

```powershell
dotnet build CUCompanion.csproj -c Release -p:GameDir="D:\STEAM\steamapps\common\Casualties Unknown"
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

---

## Credits & Links

This project is open for community contributions and forks under the MIT License.

- **Creators**: Hchime-ai, meowgreen, 小褐XHchime-ai
- **Patreon**: [https://www.patreon.com/cw/MeowgreenXiaoLu67](https://www.patreon.com/cw/MeowgreenXiaoLu67)
- **GitHub**: [https://github.com/Hchime-AI](https://github.com/Hchime-AI)
- **X (Twitter)**: [https://x.com/Lgreen_mie67](https://x.com/Lgreen_mie67)
- **YouTube**: [https://www.youtube.com/@Hchime-ai](https://www.youtube.com/@Hchime-ai)
- **Discord**: [https://discord.gg/4F7cYhKpex](https://discord.gg/4F7cYhKpex)

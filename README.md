# Rift Launcher

A desktop launcher for **Minecraft: Java Edition**, written in Rust. Personal project, in development, Windows.

## Features

- Game instances for vanilla Minecraft and Fabric, each with its own mods, worlds and settings.
- Mods, resource packs and shaders installed from Modrinth; instances imported from other launchers.
- Sign-in with a Microsoft account, then launch of the official game client.
- Skin and cape changes for the signed-in player, through the official Minecraft profile API.
- An optional companion mod, **Rift Client**: HUD modules (FPS, ping, coordinates, keystrokes, armor, potion effects, clock…), zoom, toggle sprint and a settings menu. Only display and quality-of-life features.

## Microsoft sign-in

- Azure application **Rift Launcher**, client ID `d4fb60e0-db94-40a3-a2a9-01b4ef3027d7`: personal Microsoft accounts only, public client, no secret.
- Flow: OAuth 2.0 device code (`XboxLive.signin offline_access`) → Xbox Live → XSTS → `login_with_xbox` → `/minecraft/profile`.
- Accounts that do not own Java Edition are refused.
- Offline accounts (solo and LAN) can only be added and launched once the player has signed in with a Microsoft account that owns the game.
- Tokens stay on the player's computer. Rift has no server of its own; it only talks to the official Microsoft, Xbox and Minecraft services.

## Contact

Open an issue on this repository.

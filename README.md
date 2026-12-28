# Poke Sim

Tests a Pokémon Champions doubles team by playing thousands of AI games with it, suggests improvements, and lets you play against the AI yourself.

**[Download the newest version](https://github.com/FilipAltDelete/gary-release/releases/latest)**

| System | File |
|---|---|
| Windows | `…-win-x64-setup.exe`: installs the app |
| Windows, without installing | `…-win-x64-portable.exe`: one file, just open it |
| Windows, without installing, starts faster | `…-win-x64.zip`: choose Extract all, then open `Poke Sim.exe` |
| Linux | `…-linux-x86_64.AppImage`: make it executable, then open it |
| Steam Deck | `…-steamdeck.AppImage`: see below |
| Android 10 or newer (experimental) | `…-android.apk`: open it on the phone, and allow installing from that source |
| Mac with an Apple chip (experimental) | `…-mac-arm64.dmg` |
| Mac with an Intel chip (experimental) | `…-mac-x64.dmg` |

Windows may warn about an unknown publisher, because the app is not signed. Choose **More info**, then **Run anyway**. macOS blocks it the first time for the same reason: open **System Settings**, **Privacy & Security**, and choose **Open Anyway**.

On a Steam Deck, in Desktop Mode: download the file and allow it to run as a program under Properties, Permissions. In Steam, choose Games, Add a Non-Steam Game, Browse, and select it. Back in Gaming Mode, choose the **Gamepad** template in its controller settings.

The app installs new versions itself: open **Updates** in the menu and press **Update and restart**. This works from version 1.2.0 on Linux and Steam Deck, and from 1.2.1 on Windows. On Android and Mac, download the new version here.

Your account, teams and results stay on your computer. A new version keeps them:

- Windows: `%APPDATA%\Poke Sim\data`
- Linux and Steam Deck: `~/.config/Poke Sim/data`
- Mac: `~/Library/Application Support/Poke Sim/data`
- Android: inside the app, so uninstalling it deletes them

The AI coach downloads its language model, about 790 MB, the first time you use it. Pokémon pictures and cries need an internet connection.

This is an unofficial fan project, not connected to Nintendo, Game Freak or The Pokémon Company. Battles run on [Pokémon Showdown](https://github.com/smogon/pokemon-showdown) (MIT license), and usage data comes from PokéBase.

# Kentang Launcher

A lightweight Roblox launcher for Windows and low-end PCs. It opens your games, lets you pick how heavy the graphics are, and shows how good your connection is while you play.

"Kentang" is Indonesian for "potato", as in potato PC. The launcher itself is in Indonesian.

**[Download the latest version](https://github.com/kotarokane/kentang-launcher/releases/latest/download/KentangLauncher-Setup.exe)**

![The page to browse and search Roblox games](images/games.jpg)

## Install

You need Windows and [Roblox](https://www.roblox.com/download) already installed. No admin rights needed.

### With the terminal

Open **PowerShell**, paste these two lines, and press Enter:

```powershell
curl.exe -fL --retry 5 -o "$env:TEMP\KentangLauncher-Setup.exe" https://github.com/kotarokane/kentang-launcher/releases/latest/download/KentangLauncher-Setup.exe
& "$env:TEMP\KentangLauncher-Setup.exe"
```

The first line downloads the installer and the second one opens it. Click **Pasang** (Install) to finish.

### Without the terminal

1. Download `KentangLauncher-Setup.exe` from the link above.
2. Open it and click **Pasang** (Install).

Windows may show a warning because the program is not digitally signed. You can compare the file with the SHA-256 code on the [release page](https://github.com/kotarokane/kentang-launcher/releases/latest):

```powershell
Get-FileHash "$env:TEMP\KentangLauncher-Setup.exe"
```

If you downloaded it with your browser, use the path of that file instead.

## Features

**Games**
- Your favorite games on the home page, plus a separate page to browse and search
- Brings you back to the launcher when you leave a game

**Graphics modes**

| Mode | For |
|---|---|
| Kentang | Weak PCs and games that stutter. Lowest quality |
| Seimbang (Balanced) | Average PCs. Simpler textures, no grass |
| Tinggi Adem (High, cool) | Laptops that get hot. High quality, limited to 60 FPS |
| Grafis Tinggi (High) | Strong graphics cards. Highest quality |

![The page to choose a graphics mode](images/graphics.png)

**Flags**
- 11 extra settings, such as textures, grass, sky, and graphics engine
- Only uses flags that Roblox allows

![The page with the flags](images/flags.png)

**While you play**
- Shows your connection in milliseconds and the country of the server
- `Ctrl+Alt+A` keeps another program's window on top of the game

**Updates**
- Checks for a new version each time it starts and installs it. The new version is used the next time you open the launcher.

## Uninstall

Open Windows **Settings → Apps**, find **Kentang Launcher**, and uninstall it. Your Roblox graphics settings go back to how they were before.

## Good to know

- This is not a cheat or a script executor.
- This page only holds the downloads. The source code is not published.
- Kentang Launcher is not made by or affiliated with Roblox Corporation.

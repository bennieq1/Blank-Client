<div align="center">

<img src="banner.svg" alt="Blank Client" width="100%">

**English** · [Polski](README.pl.md)

### Your Minecraft. Your rules. One launcher.

[![Download](https://img.shields.io/badge/DOWNLOAD-.exe-22c55e?style=for-the-badge&logo=windows&logoColor=white)](https://blmedia.netlify.app)
[![Discord](https://img.shields.io/badge/Discord-JOIN-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/H6A9edEw4r)
[![Support](https://img.shields.io/badge/SUPPORT-%E2%99%A5-ef4565?style=for-the-badge)](https://tipply.pl/@BendeQStudio)

![Version](https://img.shields.io/badge/version-1.0.5-6f78e8?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6?style=flat-square)
![Loaders](https://img.shields.io/badge/Fabric%20%7C%20Forge%20%7C%20NeoForge%20%7C%20Quilt-8b5cf6?style=flat-square)

</div>

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">
<h3>🎮 Game</h3>
<ul>
<li><b>Instances</b> with separate mods, resource packs, shaders and worlds</li>
<li><b>Loaders:</b> Vanilla, Fabric, Forge, NeoForge and Quilt</li>
<li><b>Automatic Java download</b></li>
<li><b>Offline accounts</b></li>
<li>Desktop shortcuts for selected instances</li>
<li>Resume your last world</li>
</ul>
</td>
<td width="50%" valign="top">
<h3>📦 Mods and content</h3>
<ul>
<li><b>Modrinth</b> browser: mods, resource packs, shaders and modpacks</li>
<li>Installation of required dependencies</li>
<li><code>.mrpack</code> support and mod updates</li>
<li>One-click add-ons, including Sodium, Iris, Zoom, Fullbright and a minimap</li>
<li>Dependency checks and a bisecting tool to find a broken mod</li>
<li>Instance sharing via code</li>
</ul>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>🛠️ Tools</h3>
<ul>
<li>Game logs with <b>diagnosis of common errors</b></li>
<li>World backups</li>
<li>Settings backup to a <code>.blank</code> file (no accounts or passwords)</li>
<li>Performance templates and an FPS counter (PresentMon)</li>
<li>Server status and a friends list</li>
<li>3D skin preview and a skin wardrobe</li>
<li>Playtime limit and notes</li>
</ul>
</td>
<td width="50%" valign="top">
<h3>🎨 Look and extras</h3>
<ul>
<li>Color themes and styles, including Mica, Aero, Acrylic, Neon and Minecraft</li>
<li>Polish and English interface</li>
<li>Runs in the background with a system tray icon</li>
<li>Playtime achievements, seasonal events and Discord status</li>
<li>Built-in <b>BlankWeb</b> browser</li>
</ul>
</td>
</tr>
</table>

---

## 🚀 Installation

1. Download `BlankLauncher.exe` from the [website](https://blmedia.netlify.app).
2. Run the file. You don't need to install Python.

> [!NOTE]
> The launcher is designed for Windows. If Windows SmartScreen shows a warning, make sure the file comes from the official website, then click **More info → Run anyway**.

---

## 🕹️ Getting started

1. Run the launcher and complete the setup wizard.
2. Add an offline account.
3. Create an instance and pick the game version and loader.
4. Add mods if you like.
5. Click **Play**.

Launch a specific instance from the command line:

```bat
BlankLauncher.exe --play "Instance name"
```

---

<details>
<summary><b>📁 Where are the files?</b> (click to expand)</summary>

Data is stored in `%APPDATA%\.blanklauncher` (without the `APPDATA` variable: in your home directory).

| Path | Contents |
|---|---|
| `instances/` | instance folders |
| `backups/` | backups |
| `launcher.json` | settings and accounts |
| `errors.log` | error log |

</details>

---

<details>
<summary><b>❓ Troubleshooting</b> (click to expand)</summary>

| Problem | Solution |
|---|---|
| Out of memory | Increase RAM (4–6 GB for heavily modded games) |
| Wrong Java version | Leave the Java field empty |
| Mixin error | Disable recently added mods |
| Missing dependency | Install the missing mod, e.g. Fabric API |
| Graphics error (OpenGL) | Update your graphics drivers |

</details>

---

<div align="center">

⭐ **Like it? Leave a star!**

Made with 💜 by **BendeQ Studio**

*This project is not affiliated with Mojang or Microsoft.*

</div>

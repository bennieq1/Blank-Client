<div align="center">

# 🟦 Blank Client

**A Minecraft launcher written in Python**

![Version](https://img.shields.io/badge/version-1.0.5-6f78e8)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6)

[Website](https://blmedia.netlify.app) · [Discord](https://discord.gg/H6A9edEw4r) · [Support the author](https://tipply.pl/@BendeQStudio)

</div>

---

## ✨ Features

### 🎮 Game
- **Instances** with separate mods, resource packs, shaders and worlds
- **Loaders:** Vanilla, Fabric, Forge, NeoForge and Quilt
- **Automatic Java download**
- **Offline accounts**
- Desktop shortcuts for selected instances
- Resume your last world

### 📦 Mods and content
- **Modrinth** browser: mods, resource packs, shaders and modpacks
- Installation of required dependencies
- `.mrpack` support and mod updates
- One-click add-ons, including Sodium, Iris, Zoom, Fullbright and a minimap
- Dependency checks and a bisecting tool to find a broken mod
- Instance sharing via code

### 🛠️ Tools
- Game logs with **diagnosis of common errors**
- World backups
- Settings backup to a `.blank` file (no accounts or passwords)
- Performance templates and an FPS counter (PresentMon)
- Server status and a friends list
- 3D skin preview and a skin wardrobe
- Playtime limit and notes

### 🎨 Look and extras
- Color themes and styles, including Mica, Aero, Acrylic, Neon and Minecraft
- Polish and English interface
- Runs in the background with a system tray icon
- Playtime achievements, seasonal events and Discord status
- Built-in **BlankWeb** browser

---

## 🚀 Installation

You need Python 3 with Tkinter.

```bash
pip install --user minecraft-launcher-lib customtkinter pillow
python blank_client.py
```

Optional, to open web pages inside the launcher window:

```bash
pip install --user pywebview tkwebview2
```

> [!NOTE]
> The launcher is designed for Windows. Some features (such as the FPS counter, shortcuts and window effects) may not work on other systems.

---

## 🕹️ Getting started

1. Run the launcher and complete the setup wizard.
2. Add an offline account.
3. Create an instance and pick the game version and loader.
4. Add mods if you like.
5. Click **Play**.

Launch a specific instance from the command line:

```bash
python blank_client.py --play "Instance name"
```

---

## 📁 Where are the files?

Data is stored in `%APPDATA%\.blanklauncher` (without the `APPDATA` variable: in your home directory).

| Path | Contents |
|---|---|
| `instances/` | instance folders |
| `backups/` | backups |
| `launcher.json` | settings and accounts |
| `errors.log` | error log |

---

## ❓ Troubleshooting

| Problem | Solution |
|---|---|
| Out of memory | Increase RAM (4–6 GB for heavily modded games) |
| Wrong Java version | Leave the Java field empty |
| Mixin error | Disable recently added mods |
| Missing dependency | Install the missing mod, e.g. Fabric API |
| Graphics error (OpenGL) | Update your graphics drivers |

---

<div align="center">

**BendeQ Studio**

*This project is not affiliated with Mojang or Microsoft.*

</div>

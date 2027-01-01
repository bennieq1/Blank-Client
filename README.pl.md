<div align="center">

<img src="banner.svg" alt="Blank Client" width="100%">

[English](README.md) · **Polski**

### Twój Minecraft. Twoje zasady. Jeden launcher.

[![Pobierz](https://img.shields.io/badge/POBIERZ-.exe-22c55e?style=for-the-badge&logo=windows&logoColor=white)](https://blmedia.netlify.app)
[![Discord](https://img.shields.io/badge/Discord-DOŁĄCZ-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/H6A9edEw4r)
[![Wesprzyj](https://img.shields.io/badge/WESPRZYJ-%E2%99%A5-ef4565?style=for-the-badge)](https://tipply.pl/@BendeQStudio)

![Wersja](https://img.shields.io/badge/wersja-1.0.5-6f78e8?style=flat-square)
![System](https://img.shields.io/badge/system-Windows-0078D6?style=flat-square)
![Loaders](https://img.shields.io/badge/Fabric%20%7C%20Forge%20%7C%20NeoForge%20%7C%20Quilt-8b5cf6?style=flat-square)

</div>

---

## ✨ Funkcje

<table>
<tr>
<td width="50%" valign="top">
<h3>🎮 Gra</h3>
<ul>
<li><b>Instancje</b> z osobnymi modami, paczkami zasobów, shaderami i światami</li>
<li><b>Loadery:</b> Vanilla, Fabric, Forge, NeoForge i Quilt</li>
<li><b>Automatyczne pobieranie Javy</b></li>
<li><b>Konta offline</b></li>
<li>Skróty na pulpicie do wybranych instancji</li>
<li>Wznawianie ostatniego świata</li>
</ul>
</td>
<td width="50%" valign="top">
<h3>📦 Mody i zawartość</h3>
<ul>
<li>Przeglądarka <b>Modrinth</b>: mody, paczki zasobów, shadery i paczki modów</li>
<li>Instalacja wymaganych zależności</li>
<li>Obsługa paczek <code>.mrpack</code> i aktualizacje modów</li>
<li>Dodatki włączane jednym kliknięciem, m.in. Sodium, Iris, Zoom, Fullbright i minimapa</li>
<li>Kontrola zależności i szukanie zepsutego moda metodą połowienia</li>
<li>Udostępnianie instancji kodem</li>
</ul>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>🛠️ Narzędzia</h3>
<ul>
<li>Logi gry z <b>diagnozą typowych błędów</b></li>
<li>Kopie zapasowe światów</li>
<li>Kopia ustawień w pliku <code>.blank</code> (bez kont i haseł)</li>
<li>Szablony wydajności i licznik FPS (PresentMon)</li>
<li>Status serwerów i lista znajomych</li>
<li>Podgląd skina w 3D i szafa skinów</li>
<li>Limit czasu grania i notatki</li>
</ul>
</td>
<td width="50%" valign="top">
<h3>🎨 Wygląd i dodatki</h3>
<ul>
<li>Motywy kolorów oraz style m.in. Mica, Aero, Acrylic, Neon i Minecraftowy</li>
<li>Interfejs po polsku i angielsku</li>
<li>Działanie w tle z ikoną przy zegarze</li>
<li>Osiągnięcia za czas gry, wydarzenia sezonowe i status na Discordzie</li>
<li>Wbudowana przeglądarka <b>BlankWeb</b></li>
</ul>
</td>
</tr>
</table>

---

## 🚀 Instalacja

1. Pobierz `BlankLauncher.exe` ze [strony projektu](https://blmedia.netlify.app).
2. Uruchom plik. Nie musisz instalować Pythona.

> [!NOTE]
> Launcher jest przeznaczony dla Windows. Jeśli Windows SmartScreen pokaże ostrzeżenie, upewnij się, że plik pochodzi z oficjalnej strony, i kliknij **Więcej informacji → Uruchom mimo to**.

---

## 🕹️ Pierwsze kroki

1. Uruchom launcher i przejdź przez kreator.
2. Dodaj konto offline.
3. Utwórz instancję i wybierz wersję gry oraz loader.
4. Dodaj mody, jeśli chcesz.
5. Kliknij **Graj**.

Start wybranej instancji z linii poleceń:

```bat
BlankLauncher.exe --play "Nazwa instancji"
```

---

<details>
<summary><b>📁 Gdzie są pliki?</b> (kliknij, aby rozwinąć)</summary>

Dane trafiają do `%APPDATA%\.blanklauncher` (bez zmiennej `APPDATA`: do katalogu domowego).

| Ścieżka | Zawartość |
|---|---|
| `instances/` | foldery instancji |
| `backups/` | kopie zapasowe |
| `launcher.json` | ustawienia i konta |
| `errors.log` | dziennik błędów |

</details>

---

<details>
<summary><b>❓ Problemy z grą</b> (kliknij, aby rozwinąć)</summary>

| Objaw | Co zrobić |
|---|---|
| Brak pamięci | Zwiększ RAM (przy wielu modach 4–6 GB) |
| Zła wersja Javy | Zostaw pole Java puste |
| Błąd Mixin | Wyłącz ostatnio dodane mody |
| Brak zależności | Doinstaluj brakujący mod, np. Fabric API |
| Błąd grafiki (OpenGL) | Zaktualizuj sterowniki karty graficznej |

</details>

---

<div align="center">

⭐ **Podoba się? Zostaw gwiazdkę!**

Made with 💜 by **BendeQ Studio**

*Projekt nie jest powiązany z Mojang ani Microsoft.*

</div>

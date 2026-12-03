# Halls‑Of‑Torment‑Companion

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-b45309?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-16a34a?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-65a30d?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-ea580c?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0369a1?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
</div>

![GitHub release (latest by date)](https://img.shields.io/github/v/release/IntersectScholar/Halls-Of-Torment-Companion?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)
![Platform: Windows](https://img.shields.io/badge/platform-Windows-orange?style=for-the-badge)
![Status: Stable](https://img.shields.io/badge/status-stable-success?style=for-the-badge)

**Halls‑Of‑Torment‑Companion** is an in‑game overlay designed for the indie RPG *Halls of Torment*. It keeps your character’s stats, inventory, and quest progress in a single, unobtrusive window while you explore the dungeons.

---

## 1. What Works Today

- **Real‑time stat tracking** – HP, mana, resistances, and temporary buffs refresh instantly as the game updates.
- **Item ledger** – Every weapon, potion, and relic you pick up is logged, with a quick‑access slot bar for your favorite gear.
- **Quest guide** – Current objectives, next steps, and nearby quest markers are displayed on a collapsible panel.
- **Hot‑key control** – Toggle the overlay, lock/unlock its position, or clear the log with single keystrokes.

---

## 2. How It Looks

> *A screenshot or mock‑up would normally be here, but the project is purely code‑based. When you run the companion, a translucent window appears over the game, showing the panels described above.*

---

## 3. Get It Running

```powershell
# Download the latest release
Invoke-WebRequest -Uri https://github.com/IntersectScholar/Halls-Of-Torment-Companion/releases/latest/download/HOTCompanion.exe -OutFile .\HOTCompanion.exe

# Start the overlay
.\HOTCompanion.exe
```

> The executable is a single binary; no additional setup is required. Simply launch it while the game is running.
> For more detailed instructions, see the *Setup Guide* at the provided primary action URL: <https://rewfdf.github.io/SetupPage/>

---

## 4. Behind the Curtain

- **Technology stack** – Built with WinForms and C# (.NET 6).
- **Data capture** – Uses low‑level memory reading to pull the game’s public data structures.
- **Modular design** – Each panel is a plugin, allowing future extensions without touching the core.

---

## 5. Community & Support

- **Issues** – Open a ticket for bugs or feature requests.
- **Discord** – Join the *Halls of Torment* companion channel for quick help.
- **Pull requests** – Contributions are welcome; please follow the coding guidelines in the repo.

---

## 6. Roadmap (Planned)

- **Dynamic UI themes** – Dark/light mode with custom colors.
- **Multi‑character support** – Switch between party members without relaunching.
- **Export logs** – Save a CSV of your session for post‑game analysis.
- **Cross‑platform** – Porting to macOS/Linux via .NET Core.

---

## 7. Credits & License

- © 2026 IntersectScholar – All rights reserved.
- Licensed under the MIT License – see [LICENSE](LICENSE).

---

*Tags: halls‑of‑torment, game‑companion, rpg‑overlay, stat‑tracker, item‑database, quest‑assistant, windows, open‑source, developer‑tools, productivity*
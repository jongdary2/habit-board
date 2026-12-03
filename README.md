# Habit Board · 나만의 습관 대시보드

A single-file, dependency-free habit dashboard for a tablet or PC browser.
Open `index.html` (or the GitHub Pages URL) and everything works offline — no
build step, no server, no external fonts or scripts.

## Features

- **Character evolution & XP** — 🌱 새싹 탐험가 → 🐣 병아리 루티너 → 🦊 척척 여우 → 🦁 습관 라이온 → 🐉 전설의 드래곤
- **Daily progress donut** with a 🔥 streak counter
- **This week's bars** (Mon–Sun)
- **Today's quests** — tap to complete (confetti), add one-off tasks for today
- **Mood check**, **bookshelf** (each book +10 XP), **weekly goal & reward**
- **⚙️ Settings** — edit missions (icon / name / XP), weekday schedule badges,
  back up and restore all data as JSON, reset
- Records are kept in `localStorage`; nothing is sent anywhere

## Notes

- Light and dark mode follow the system setting.
- Responsive: 3-column KPI row and 2-column body on wide screens, single column
  on phones.
- No personal information is stored in the page; all content is editable from
  the settings screen.

## Backups

`⚙️ → 백업 · 복원 → 내보내기` downloads a JSON file. Import it on another
device with `파일에서 불러오기` (or paste the JSON text).

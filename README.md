# waqty وقتي (v0.1)

A family planner: calendar, tasks, habits with streaks, course planning with spaced revision, shopping list, notes and journal. English and Arabic (RTL), light and dark.

مخطط للعيلة: تقويم، مهام، عادات، خطط كورسات بمراجعة متباعدة، مشتريات، ملاحظات ويوميات. عربي وإنجليزي.

## Run
Open `index.html` in a browser. No build step. Fonts load from Google Fonts.

## Publish with GitHub Pages
Settings → Pages → Deploy from a branch → `main` / root.

## Limitations of this version
- Outside Claude, data is saved in this browser only (`localStorage`). No accounts, no sync, no family sharing. Use Settings → Save a backup.
- Private items, cloud sync and Google Calendar work only inside the Claude artifact version.
- No notifications while the app is closed.
- Installable and works offline once opened over HTTPS (e.g. GitHub Pages).
- Single-file app, no automated test suite in the repo.

## Roadmap
Real backend (auth, sync, roles) · own Google Calendar OAuth · goals and projects · split into modules · tests.

# ⚔️ WikiQuest RPG

Das endlose Wikipedia Roguelite-RPG – komplett clientseitig in einer einzigen HTML-Datei (`wiki_rpg.html`), kostenlos und ohne Tracking.

## Features
- **4 Live-Fragetypen** aus der Wikipedia-API (DE & EN): Fakten-Check, Lückentext, Wahr oder Falsch, Wer bin ich?
- **3 Helden-Klassen**: Gelehrter, Klingenmeister, Wächter
- **Aktive Kampf-Skills (MP)**: Späher (`Q`), Overdrive (`W`), Aegis-Schild (`E`)
- **Roguelite-Relikte** & **Elite-Boss-Modifikatoren** (Nebel, Wissenssturm, Panzer)
- **Tages-Challenge** mit rotierender Tagesregel & Streak-Counter
- **Run-Auswertung** mit Rang (`S`–`C`), Fehler-Rückblick, Wissenspfad & teilbarem Deep-Link (`?topic=...&lang=...&diff=...`)
- **Zero-Latency-Prefetch**, Live-Autocomplete, Timeout/Retry-Schutz & Mobile-First-Layout
- **PWA-fähig** (Favicon, Manifest, `theme-color`, OpenGraph-Vorschau)

## Deployment (Vercel)
Dieses Repository enthält eine `vercel.json`-Weiterleitung von `/` auf `/wiki_rpg.html`, sodass sowohl die Root-Domain als auch `/wiki_rpg.html` direkt funktionieren.

© 2026 Selim Inal · MIT-Lizenz · Inhalte live aus Wikipedia (CC BY-SA 4.0)

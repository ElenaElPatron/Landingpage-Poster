# Paléo Festival Nyon 2026 — Landingpage

Single-Page-Website für das Paléo Festival Nyon 2026 (22.–25. Juli 2026). Die Seite bildet Hero, Line-up und Ticketverkauf auf einer Seite ab und orientiert sich stilistisch stark am offiziellen Festivalplakat.

> **Disclaimer:** Dies ist ein **Schulprojekt im Rahmen von Modul 275** (Gestaltungsentwürfe entwickeln und präsentieren, Frühlingssemester 2026). Die Seite ist **nicht offiziell** und steht in keiner Verbindung zum Paléo Festival Nyon. Logo, Marke und Line-up-Angaben werden rein zu Ausbildungszwecken verwendet.

---

## Live Demo

Nach Aktivierung von GitHub Pages unter:
`https://<dein-username>.github.io/<repo-name>/`

Lokal öffnen: einfach `index.html` im Browser doppelklicken. Keine Build-Tools nötig.

---

## Features

- **Single-Page-Aufbau** mit drei klar getrennten Bereichen (Hero / Line-up / Tickets)
- **Live-Countdown** bis zum Festivalstart (22.07.2026, 16:00)
- **Tab-gesteuertes Line-up** für die vier Festivaltage
- **Kassenbon als Key Visual** (komplett in CSS nachgebaut, inkl. gezackter Ränder und Highlighter-Effekt)
- **Hover-Effekte** auf allen interaktiven Elementen (Acts, Tickets, Social-Links, Navigation)
- **Frosted-Glass-Navigation** mit `backdrop-filter` und Scroll-Zustand
- **Animierte Marquee-Leiste** mit allen Acts
- **Responsive** bis hinunter auf 380 px
- **Keine externen Frameworks** — pure HTML, CSS, JavaScript

---

## Tech-Stack

| Bereich    | Eingesetzt                                       |
|------------|--------------------------------------------------|
| Markup     | HTML5, semantisch strukturiert                   |
| Styling    | Vanilla CSS mit Custom Properties                |
| Scripting  | Vanilla JavaScript (keine Libraries)             |
| Typografie | Archivo Black, Archivo, JetBrains Mono (Google Fonts) |
| Grafiken   | Inline-SVG (Logo, Social-Icons, Hintergrund-Pattern) |

---

## Design-Regeln

Die Umsetzung folgt den offiziellen Gestaltungsvorgaben des Paléo Festivals:

| Token          | Wert                                      |
|----------------|-------------------------------------------|
| Karmesinrot    | `#be3639` (CMYK 24 / 90 / 77 / 3)        |
| Schwarz        | `#000000`                                 |
| Weiss          | `#ffffff`                                 |
| Hausschrift    | Area (ersetzt durch Archivo / Archivo Black, da Area nur über Adobe Fonts verfügbar) |
| Logo-Winkel    | −6° (Rotation), Schutzzone = Breite des Accent aigu |

---

## Projektstruktur

```
paleo-festival/
├── index.html          # Die gesamte Seite (HTML, CSS, JS inline)
├── favicon.svg         # Favicon als gedrehtes Paléo-P
├── paleo-logo.png      # Referenz-Logo (nicht im HTML verwendet, Logo ist SVG inline)
├── .gitignore
├── LICENSE
└── README.md
```

Alles liegt flach im Root, damit GitHub Pages ohne Konfiguration funktioniert.

---

## Setup auf GitHub

### 1. Repository erstellen und pushen

```bash
cd paleo-festival
git init
git add .
git commit -m "Initial commit: Paléo Festival landing page"
git branch -M main
git remote add origin https://github.com/<dein-username>/<repo-name>.git
git push -u origin main
```

### 2. GitHub Pages aktivieren

1. Im Repo: **Settings → Pages**
2. **Source** → `Deploy from a branch`
3. **Branch** → `main` / `/ (root)` → **Save**
4. Nach ~1 Minute ist die Seite live unter `https://<dein-username>.github.io/<repo-name>/`

---

## Lokale Entwicklung

Keine Abhängigkeiten, kein Build-Step. Für Live-Reload beim Entwickeln reicht ein beliebiger statischer Server:

```bash
# Python 3
python3 -m http.server 8000

# Node.js (npx)
npx serve .

# VS Code Live Server Extension
# → Rechtsklick auf index.html → "Open with Live Server"
```

Dann im Browser öffnen: `http://localhost:8000`

---

## Browser-Support

Getestet in aktuellen Versionen von:

- Chrome / Edge (Chromium)
- Safari
- Firefox

Die `backdrop-filter`-Effekte funktionieren in allen modernen Browsern. Für ältere Browser degradiert die Navigation elegant auf einen halbtransparenten Hintergrund.

---

## Credits

- **Design & Umsetzung:** James Pocher
- **Vorlage:** Paléo Festival Nyon (offizielles Plakat und Branding-Guide)
- **Schriften:** [Archivo](https://fonts.google.com/specimen/Archivo), [Archivo Black](https://fonts.google.com/specimen/Archivo+Black), [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) via Google Fonts
- **Modul:** 275 — Gestaltungsentwürfe entwickeln und präsentieren, Frühlingssemester 2026

---

## Lizenz

Der **Code** dieses Projekts steht unter der MIT-Lizenz (siehe [`LICENSE`](./LICENSE)).

**Nicht** unter dieser Lizenz stehen:

- Das Paléo-Logo und der Name "Paléo Festival Nyon" — Markenrechte liegen bei der Paléo Arts et Spectacles SA
- Die im Line-up genannten Künstler:innen-Namen — gehören den jeweiligen Rechteinhabern
- Die Social-Media-Icons (Instagram, TikTok, Spotify) — Markenrechte der jeweiligen Plattformen

Bei Fragen oder wenn das Paléo-Team etwas entfernt haben möchte: einfach melden.

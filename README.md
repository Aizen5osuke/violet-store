# Violet Store

Kostenloser Open-Source Store für Apps. Entdecken, veröffentlichen und teilen – ohne Gebühren, ohne Backend, alles läuft lokal im Browser.

**Live:** Nach dem Aktivieren von GitHub Pages unter  
`https://Aizen5osuke.github.io/violet-store/`

---

## Features

- **Nur Apps** – fokussierter Katalog ohne Games
- **Veröffentlichen** – als Gast oder mit lokalem E-Mail-Konto
- **Kategorien & Suche** – Produktivität, Tools, Design, Entwicklung und mehr
- **Favoriten** – Apps merken und später wiederfinden
- **Trending** – beliebte Apps nach Downloads und Aufrufen
- **Teilen & Melden** – Link teilen oder verdächtige Einträge melden
- **Screenshots** – optionale Bild-URLs pro App
- **GitHub Stars** – Live-Anzeige, wenn ein Repo-Link hinterlegt ist
- **Light / Dark Mode** – inkl. Akzentfarben
- **PWA** – zum Homescreen hinzufügen
- **Import / Export** – Backup als JSON
- **Splash-Animation** beim Öffnen

Alle Daten liegen in `localStorage` dieses Browsers. Es gibt keinen zentralen Server.

---

## Schnellstart

1. `index.html` herunterladen oder dieses Repo klonen
2. Datei im Browser öffnen **oder** über GitHub Pages hosten
3. Optional in der Datei die Config anpassen:

```js
const CONFIG = {
  name: 'Violet Store',
  repo: 'https://github.com/Aizen5osuke/violet-store',
  version: '1.0.0'
};
```

---

## Auf GitHub Pages hosten

1. Dieses Repository forken oder neu anlegen und `index.html` hochladen
2. **Settings → Pages**
3. Source: **Deploy from a branch** → Branch `main`, Ordner `/ (root)`
4. Speichern – nach kurzer Zeit ist die Seite unter  
   `https://DEIN-NAME.github.io/REPO-NAME/` erreichbar

---

## Nutzung

| Aktion | Beschreibung |
|--------|--------------|
| **Entdecken** | Apps browsen, filtern, suchen |
| **Favoriten** | Herz-Icon an einer Karte antippen |
| **Hochladen** | Anmelden (Gast oder E-Mail), Formular ausfüllen |
| **Einstellungen** | Profil, Theme, Backup, Standardwerte |

Beim Veröffentlichen brauchst du mindestens Name, Kurzbeschreibung, Version und einen gültigen Download-Link (`https://…`). Quellcode-Link und Changelog können in den Einstellungen verpflichtend gemacht werden.

---

## Tech

- Eine einzige Datei: `index.html` (HTML, CSS, JS)
- Kein Build, keine Dependencies
- Speicherung: `localStorage` (Schlüssel `vs:*`)
- Lizenzen-Auswahl u. a. MIT, Apache-2.0, GPL-3.0, …

Für einen **gemeinsamen** Store (mehrere Nutzer, eine Datenbasis) müsste `LS.get` / `LS.set` durch ein Backend ersetzt werden (z. B. Supabase oder Firebase).

---

## Lizenz

MIT – frei nutzbar, veränderbar und weitergebbar.

---

## Hinweis

Das ist eine Beta. Konten und Apps existieren nur im jeweiligen Browser. Für Produktion solltest du Hosting, Authentifizierung und Moderation ernsthaft planen.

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
- **Mehrsprachig** – 50 Sprachen wählbar, die gesamte Oberfläche wechselt
- **RTL-Unterstützung** – Arabisch, Hebräisch, Persisch, Urdu
- **PWA** – zum Homescreen hinzufügen
- **Import / Export** – Backup als JSON
- **Splash-Animation** beim Öffnen

Alle Daten liegen in `localStorage` dieses Browsers. Es gibt keinen zentralen Server.

---

## Sprachen

In den **Einstellungen → Sprache** kannst du aus 50 Sprachen wählen. Die komplette Oberfläche (Navigation, Buttons, Formulare, Toasts, Dialoge) wechselt sofort.

| Code | Sprache          | Code | Sprache            |
|------|------------------|------|--------------------|
| de   | Deutsch          | en   | English            |
| fr   | Français         | es   | Español            |
| it   | Italiano         | pt   | Português          |
| nl   | Nederlands       | pl   | Polski             |
| ru   | Русский          | zh   | 中文               |
| ja   | 日本語           | ko   | 한국어             |
| ar   | العربية          | hi   | हिन्दी             |
| tr   | Türkçe           | sv   | Svenska            |
| no   | Norsk            | da   | Dansk              |
| fi   | Suomi            | el   | Ελληνικά           |
| cs   | Čeština          | hu   | Magyar             |
| ro   | Română           | uk   | Українська         |
| vi   | Tiếng Việt       | th   | ไทย                |
| id   | Bahasa Indonesia | ms   | Bahasa Melayu      |
| he   | עברית            | fa   | فارسی              |
| bn   | বাংলা            | ta   | தமிழ்              |
| te   | తెలుగు           | mr   | मराठी              |
| gu   | ગુજરાતી          | kn   | ಕನ್ನಡ              |
| ml   | മലയാളം           | pa   | ਪੰਜਾਬੀ             |
| ur   | اردو             | sw   | Kiswahili          |
| af   | Afrikaans        | ca   | Català             |
| eu   | Euskara          | gl   | Galego             |
| sk   | Slovenčina       | sl   | Slovenščina        |
| hr   | Hrvatski         | sr   | Српски             |
| bg   | Български        | lt   | Lietuvių           |

Vollständige Übersetzungen sind für **Deutsch** und **Englisch** hinterlegt. Bei den übrigen Sprachen greift die App auf Englisch zurück. Die Struktur ist vorbereitet, sodass weitere Übersetzungen leicht ergänzt werden können.

---

## Schnellstart

1. `index.html` (bzw. `violet-store.html`) herunterladen oder dieses Repo klonen
2. Datei im Browser öffnen **oder** über GitHub Pages hosten
3. Optional in der Datei die Config anpassen:

```js
const CONFIG = {
  name: 'Violet Store',
  repo: 'https://github.com/Aizen5osuke/violet-store/',
  version: '1.1.0'
};
```

---

## Auf GitHub Pages hosten

1. Dieses Repository forken oder neu anlegen und `index.html` hochladen
2. **Settings → Pages**
3. Source: **Deploy from a branch** → Branch `main`, Ordner `/ (root)`
4. Speichern – nach kurzer Zeit ist die Seite unter  
   `https://github.com/aizen5osuke/violet-store` erreichbar

---

## Nutzung

| Aktion          | Beschreibung                                              |
|-----------------|-----------------------------------------------------------|
| **Entdecken**   | Apps browsen, filtern, suchen                             |
| **Favoriten**   | Herz-Icon an einer Karte antippen                         |
| **Hochladen**   | Anmelden (Gast oder E-Mail), Formular ausfüllen           |
| **Einstellungen** | Profil, Theme, **Sprache**, Backup, Standardwerte      |

Beim Veröffentlichen brauchst du mindestens Name, Kurzbeschreibung, Version und einen gültigen Download-Link (`https://github.com/Aizen5osuke/violet-store`). Quellcode-Link und Changelog können in den Einstellungen verpflichtend gemacht werden.

---

## Tech

- Eine einzige Datei: `index.html` (HTML, CSS, JS)
- Kein Build, keine Dependencies
- Speicherung: `localStorage` (Schlüssel `vs:*`)
- i18n: eigenes Übersetzungssystem mit Fallback (DE → EN → Key)
- Lizenzen-Auswahl u. a. MIT, Apache-2.0, GPL-3.0, …

Für einen **gemeinsamen** Store (mehrere Nutzer, eine Datenbasis) müsste `LS.get` / `LS.set` durch ein Backend ersetzt werden (z. B. Supabase oder Firebase).

---

## Lizenz

MIT – frei nutzbar, veränderbar und weitergebbar.

---

## Hinweis

Das ist eine Beta. Konten und Apps existieren nur im jeweiligen Browser. Für Produktion solltest du Hosting, Authentifizierung und Moderation ernsthaft planen.

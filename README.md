# Violet Store

Kostenloser Open-Source Store für Apps. Entdecken, veröffentlichen und teilen – mit optionaler Online-Synchronisation über Supabase.

**Live:** Nach dem Aktivieren von GitHub Pages unter  
`https://Aizen5osuke.github.io/violet-store/`

---

## Features

- **Nur Apps** – fokussierter Katalog ohne Games
- **Veröffentlichen** – als Gast oder mit E-Mail-Konto (Supabase Auth)
- **APK-Upload** – APKs direkt aus dem Formular hochladen (Supabase Storage)
- **Download-Animation** – cleane Overlay-Animation beim Herunterladen
- **Hintergrund-Downloads** – Download startet im Hintergrund, Store bleibt nutzbar
- **Kategorien & Suche** – Produktivität, Tools, Design, Entwicklung und mehr
- **Favoriten** – Apps merken und später wiederfinden
- **Trending** – beliebte Apps nach Downloads und Aufrufen
- **Teilen & Melden** – Link teilen oder verdächtige Einträge melden
- **Screenshots & Icons** – direkt aus der Galerie auswählen
- **GitHub Stars** – Live-Anzeige, wenn ein Repo-Link hinterlegt ist
- **Light / Dark Mode** – inkl. Akzentfarben
- **Mehrsprachig** – 50 Sprachen wählbar, die gesamte Oberfläche wechselt
- **RTL-Unterstützung** – Arabisch, Hebräisch, Persisch, Urdu
- **PWA** – zum Homescreen hinzufügen
- **Import / Export** – Backup als JSON
- **Splash-Animation** beim Öffnen

Daten können lokal (`localStorage`) oder online (Supabase) gespeichert werden.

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

1. `index.html` herunterladen oder dieses Repo klonen
2. Datei im Browser öffnen **oder** über GitHub Pages hosten
3. Optional in der Datei die Config anpassen:

```js
const CONFIG = {
  name: 'Violet Store',
  repo: 'https://github.com/Aizen5osuke/violet-store/',
  version: '1.1.0'
};
```

Für Online-Funktionen (Auth, APK-Upload, Sync) Supabase-URL und Anon-Key in der Datei eintragen und die Buckets/Policies einrichten (siehe unten).

---

## Supabase einrichten (optional, für Online-Sync & APK-Upload)

1. Projekt auf [supabase.com](https://supabase.com) anlegen
2. In `index.html` die Werte setzen:
   - `SUPABASE_URL`
   - `SUPABASE_ANON_KEY`
3. Tabelle `apps` anlegen (Felder passend zu den im Code verwendeten Spalten)
4. Storage-Bucket **`apks`** erstellen und auf **Public** setzen
5. Policy für `authenticated` Nutzer auf dem Bucket `apks` anlegen (INSERT erlaubt)

Ohne Supabase läuft der Store komplett lokal über `localStorage`.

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
| **Hochladen**   | Anmelden (Gast oder E-Mail), Formular ausfüllen, optional APK hochladen |
| **Herunterladen** | Cleane Animation + Hintergrund-Download                 |
| **Einstellungen** | Profil, Theme, **Sprache**, Backup, Standardwerte      |

Beim Veröffentlichen brauchst du mindestens Name, Kurzbeschreibung und Version. Ein Download-Link ist Pflicht, außer du lädst eine APK hoch (dann wird der Link automatisch gesetzt). Quellcode-Link und Changelog können in den Einstellungen verpflichtend gemacht werden.

---

## Tech

- Eine einzige Datei: `index.html` (HTML, CSS, JS)
- Optional: Supabase (Auth, Database, Storage)
- Speicherung: `localStorage` + optionale Online-Sync
- i18n: eigenes Übersetzungssystem mit Fallback (DE → EN → Key)
- Lizenzen-Auswahl u. a. MIT, Apache-2.0, GPL-3.0, …

---

## Lizenz

MIT – frei nutzbar, veränderbar und weitergebbar.

---

## Hinweis

Das ist eine Beta. Mit Supabase können Apps und Konten online synchronisiert werden. Für Produktion solltest du Hosting, Authentifizierung und Moderation ernsthaft planen.
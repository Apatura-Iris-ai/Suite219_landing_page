# Suite 219 – Angebots-Landingpage 2027

Statische, passwortgeschützte Landingpage für Kunden von **www.suite219.de** mit der Preisliste 2027.

Das Repo ist **öffentlich** (nötig für kostenloses GitHub Pages), enthält aber **keine Preise im Klartext**:
der Inhalt liegt verschlüsselt vor, die Klartext-Quelle wird lokal gehalten und ist via `.gitignore` aus dem Repo ausgeschlossen.

## Funktionsweise

- `index.html` ist die öffentlich erreichbare Seite. Sie enthält **keine** Preise im Klartext.
- Der eigentliche Inhalt liegt **AES-256-GCM-verschlüsselt** in `assets/content.enc.js`
  (Schlüssel per PBKDF2-SHA-256 mit 250.000 Iterationen aus dem Passwort abgeleitet).
- Erst nach Eingabe des korrekten Passworts wird der Inhalt im Browser entschlüsselt und angezeigt
  (`assets/app.js`, Web Crypto API). Ein falsches Passwort schlägt durch die GCM-Authentifizierung fehl.
- Die Seite trägt `<meta name="robots" content="noindex, nofollow">`.
- Buchungsformular (im verschlüsselten Inhalt): sendet die Anfrage als fertige E-Mail an `info@suite219.de`
  (`mailto:` im E-Mail-Programm des Kunden – keine Dritt-Server, Daten bleiben in der Firma; DSGVO-Hinweis mit Pflicht-Checkbox im Formular).
- Fotogalerie („Einblicke in unsere Feiern") mit Lightbox: Fotos werden als Base64 **im verschlüsselten Inhalt** eingebettet
  (nie als öffentliche Dateien im Repo – relevant bei Fotos von Gästen, da das Repo public ist).
- Angebots-Version 2027 (live unter `https://messe.suite219.de`, Passwort wird nur per E-Mail an anfragende Paare verschickt und steht nicht im Repo).
  Druckfähiges DIN-A4-PDF mit Logo, QR-Code und Passwort: `print/suite219-angebot-2027-a4.pdf`; QR-PNG: `assets/qr-angebot.png`.
- Design: festlich-glanzvoll (dunkler Hintergrund, Gold-Akzente, animierte Lichtpunkte/Bokeh,
  Konfetti-Effekt beim Entsperren) mit dem Suite-219-Logo.

## Dateien

| Pfad | Zweck |
|---|---|
| `index.html` | Öffentliche Seite mit Passwort-Gate |
| `assets/content.enc.js` | Verschlüsselter Inhalt (generiert) |
| `assets/app.js` | Entschlüsselung + Animationen |
| `assets/style.css` | Gestaltung |
| `assets/logo.png` | Suite-219-Logo (weiß, transparent) |
| `tools/encrypt-content.mjs` | Inhalt neu verschlüsseln |
| `tools/verify-decrypt.mjs` | Entschlüsselung testen |
| `tools/ci-check.mjs` | CI-Check (Payload-Struktur, keine Klartext-Preise) |
| `.github/workflows/validate.yml` | CI bei PR/Push |
| `src/protected.html` | **Klartext-Quelle – nur lokal, nie committen** (per `.gitignore` ausgeschlossen) |

## Passwort oder Inhalt ändern

Voraussetzung: Node.js (>= 18), keine Abhängigkeiten.

1. `src/protected.html` **lokal** bearbeiten (die Datei ist git-ignored und darf nie ins Repo gelangen).
2. Neu verschlüsseln und testen:

```bash
node tools/encrypt-content.mjs --password "NEUES-PASSWORT"
node tools/verify-decrypt.mjs --password "NEUES-PASSWORT"
```

3. Nur `assets/content.enc.js` committen und pushen (`src/protected.html` ist ignoriert).

Das Passwort wird nirgends im Klartext gespeichert; zum Ändern einfach neu verschlüsseln.

## Deployment (GitHub Pages, kostenlos – Repo ist public)

1. Repository → *Settings → Pages → Source: Deploy from a branch* → Branch `main`, Folder `/ (root)` → Save.
2. Nach 1–2 Minuten ist die Seite unter `https://<owner>.github.io/<repo>/` live.
3. Custom Domain (aktuell **messe.suite219.de**): Pages → *Custom domain* → `messe.suite219.de` eintragen, *Enforce HTTPS* aktivieren.
   Beim Domain-Anbieter (Strato) CNAME `messe` → `<owner>.github.io.` (klein, mit Punkt am Ende) setzen.
   Die bestehende Hauptseite `www.suite219.de` bleibt dabei unberührt.
4. Druck-PDF mit QR-Code: `print/suite219-angebot-2027-a4.pdf`.

- **Link-Generator** für die Antwort-Mail: `tools/link-generator.html` – lokal per Doppelklick nutzbar (keine Datenübertragung) oder online unter `https://messe.suite219.de/tools/link-generator.html`.
- Buchungsformular mit **Vorausfüllung per Link**: Die Antwort-Mail kann einen personalisierten Link enthalten,
  z. B. `https://messe.suite219.de/#name1=Max&name2=Lisa&email=max%40beispiel.de&phone=0163...&street=...&plz=...&ort=...&date=2027-06-12`.
  Die Parameter sitzen im URL-Hash (#…), werden nie an einen Server übertragen, füllen nach dem Entsperren das Formular aus
  und werden danach aus der Adresszeile entfernt. Das Paar prüft nur noch, bestätigt die DSGVO-Checkbox und sendet.

## Sicherheitshinweis

Bei statischem Hosting (GitHub Pages) erfolgt der Schutz clientseitig: der verschlüsselte
Inhalt ist öffentlich abrufbar, aber ohne Passwort nicht lesbar. Das Passwort nur an berechtigte
Kunden weitergeben. Für serverseitigen Schutz (z. B. HTTP-Basic-Auth) kann zusätzlich der Hosting-
Anbieter konfiguriert werden.

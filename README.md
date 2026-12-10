# Coco – ein 3D-Teddy für deine Selbstfürsorge

Coco ist eine Progressive Web App, in der ein animierter 3D-Teddybär dich durch kleine Selfcare-Momente begleitet. Du kannst mit Coco sprechen, er antwortet mit eigener Stimme und leitet dich zum Beispiel durch eine Atemübung.

Entstanden ist Coco im Rahmen meiner Masterarbeit **„LLM-gestützte Avatare als Schnittstelle für Selfcare“** im Studiengang Medieninformatik (M.Sc.) an der Hochschule Düsseldorf, 2026.

<!-- Screenshot: Bild unter docs/screenshot.png ablegen und die nächste Zeile einkommentieren -->
<!-- ![Coco Screenshot](docs/screenshot.png) -->

## Funktionen

- **Gespräch mit Coco:** Antworten über ein Sprachmodell (OpenAI GPT-4o mini), abgestimmt auf einen ruhigen, unterstützenden Ton
- **Gesprächsstile:** z. B. formell, locker, humorvoll oder verspielt
- **Sprachausgabe:** natürliche Stimme über ElevenLabs, mit der Sprachausgabe des Browsers als Fallback
- **Animierter 3D-Avatar:** Coco winkt, blinzelt und bewegt beim Sprechen den Mund (React Three Fiber, glTF-Modelle)
- **Onboarding:** ein kurzes Kennenlernen, aus dem ein persönliches Komfortprofil entsteht
- **Atemübung:** geführte 60-Sekunden-Übung (4 s einatmen, 2 s halten, 4 s ausatmen)
- **Atmosphäre:** auswählbare Hintergründe und Hintergrundmusik
- **Benutzerkonto:** Registrierung, Login und „Passwort vergessen“ per E-Mail
- **Sitzungsprotokoll:** Interaktionen lassen sich als CSV exportieren, zum Beispiel für die Auswertung einer Nutzerstudie
- **PWA:** auf Handy und Desktop installierbar, responsive Oberfläche

## Wie Coco antwortet

Coco nutzt ein großes Sprachmodell (LLM): **GPT-4o mini** von OpenAI.
Die Anfrage läuft immer über das eigene Backend. So bleibt der API-Schlüssel
auf dem Server und ist im Browser nicht sichtbar.

1. **Sicherheits-Check:** Jede Nachricht wird zuerst auf Krisen-Hinweise
   geprüft. Gibt es einen Treffer, antwortet Coco mit einer festen Nachricht
   mit Hilfsangeboten. Die Nachricht geht dann nicht an die KI.
2. **KI-Antwort:** Sonst schickt der Server die letzten Nachrichten an OpenAI,
   zusammen mit einer Anweisung (System-Prompt) für den gewählten Gesprächsstil.
   Die Antworten sind bewusst kurz gehalten.
3. **Ersatzantwort:** Ohne API-Schlüssel, bei einem Fehler oder bei einer zu
   langen Antwort nimmt Coco eine vorbereitete Antwort. Die App funktioniert
   dadurch auch ohne KI.

Für die Stimme wird die Antwort an **ElevenLabs** geschickt (Modell
`eleven_flash_v2_5`). ElevenLabs ist kein Sprachmodell, sondern wandelt Text in
gesprochene Sprache um.

## Tech-Stack

| Bereich | Technologien |
|---|---|
| Sprache | JavaScript |
| Frontend | React 18, Vite, React Three Fiber, drei, three.js, vite-plugin-pwa |
| Backend | Node.js, Express, REST API |
| Datenbank | PostgreSQL (pg) |
| KI und Sprache | OpenAI API (GPT-4o mini), ElevenLabs Text-to-Speech, Web Speech API |
| Sicherheit | Passwort-Hashing mit scrypt, HMAC-signierte Tokens, CORS |
| E-Mail | Nodemailer (Passwort zurücksetzen) |
| Deployment | Vercel (Frontend) |

## Architektur

```
Browser (React-PWA mit 3D-Avatar)
        │  REST (/api/...)
        ▼
Node.js / Express-Server ──► OpenAI API      (Antworten)
        │                ──► ElevenLabs API  (Stimme)
        ▼
   PostgreSQL (Benutzerkonten)
```

## Projektstruktur

```
frontend/   React-App (Vite, PWA, 3D-Modelle unter public/models)
server/     Express-API (Chat, Sprachausgabe, Authentifizierung)
```

## Lokal starten

Voraussetzung: Node.js 18 oder neuer

**Server**

```bash
cd server
cp .env.example .env   # eigene API-Schlüssel und Datenbank-URL eintragen
npm install
npm run dev            # läuft auf http://localhost:8787
```

**Frontend** (in einem zweiten Terminal)

```bash
cd frontend
npm install
npm run dev            # läuft auf http://localhost:5173
```

Das Frontend leitet Anfragen an `/api` im Entwicklungsmodus automatisch an den Server weiter.

## Umgebungsvariablen

Diese Werte stehen in `server/.env`. Die Datei wird **nicht** zu GitHub hochgeladen.

| Variable | Wofür |
|---|---|
| `OPENAI_API_KEY` | Chat-Antworten |
| `ELEVENLABS_API_KEY` | Sprachausgabe |
| `ELEVENLABS_VOICE_ID` | Stimme des Teddys |
| `DATABASE_URL` | PostgreSQL-Datenbank |
| `AUTH_SECRET` | Login-Tokens |
| `SMTP_*` | E-Mails zum Passwort-Reset |

Läuft das Frontend auf einem anderen Server als das Backend, wird die Adresse
des Backends mit `VITE_API_BASE` angegeben.

## Hinweis

Coco ersetzt keine professionelle Hilfe. Wenn es dir nicht gut geht, wende dich
bitte an eine Vertrauensperson oder an die Telefonseelsorge (0800 111 0 111).

## Autorin

Saba Jabbari · [LinkedIn](https://www.linkedin.com/in/saba-jabbari-66888892)

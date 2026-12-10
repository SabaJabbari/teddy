# Coco – Self-Care-Avatar 🧸

Coco ist eine Self-Care-Web-App mit einem animierten 3D-Teddy als Begleiter.
Man kann mit Coco chatten, sich die Antworten vorlesen lassen, Atemübungen
machen und beruhigende Hintergrundmusik hören.

## Funktionen

- 3D-Teddy: animierter Avatar (React Three Fiber)
- Chat mit Coco:** Antworten von einem KI-Sprachmodell (OpenAI GPT-4o mini)
- Gesprächsstile: z. B. formell, locker, humorvoll oder verspielt
- Sprachausgabe: Coco liest Antworten laut vor (ElevenLabs)
- Atemübung: geführte Übung zum Runterkommen
- Musik und Hintergründe: beruhigende Klänge zur Auswahl
- Konto: Registrierung, Login und Passwort zurücksetzen per E-Mail
- Installierbar: läuft als App auf dem Handy (PWA)

## Wie Coco antwortet

Coco nutzt ein großes Sprachmodell (LLM): GPT-4o mini von OpenAI.
Die Anfrage läuft immer über das eigene Backend. So bleibt der API-Schlüssel
auf dem Server und ist im Browser nicht sichtbar.

1. Sicherheits-Check: Jede Nachricht wird zuerst auf Krisen-Hinweise
   geprüft. Gibt es einen Treffer, antwortet Coco mit einer festen Nachricht
   mit Hilfsangeboten. Die Nachricht geht dann nicht an die KI.
2. KI-Antwort: Sonst schickt der Server die letzten Nachrichten an OpenAI,
   zusammen mit einer Anweisung (System-Prompt) für den gewählten Gesprächsstil.
   Die Antworten sind bewusst kurz gehalten.
3. Ersatzantwort: Ohne API-Schlüssel, bei einem Fehler oder bei einer zu
   langen Antwort nimmt Coco eine vorbereitete Antwort. Die App funktioniert
   dadurch auch ohne KI.

Für die Stimme wird die Antwort an ElevenLabs geschickt (Modell
`eleven_flash_v2_5`). ElevenLabs ist kein Sprachmodell, sondern wandelt Text in
gesprochene Sprache um.

## Technik

Technologien                                         

Frontend: JavaScript, React, Vite, Three.js, React Three Fiber  
Backend: JavaScript, Node.js, Express, PostgreSQL, Nodemailer 
KI: OpenAI API (GPT-4o mini), ElevenLabs API              |

## Projektstruktur

frontend/   React-App (Vite)
server/     Express-API (Chat, Sprachausgabe, Login)


## Lokal starten

Voraussetzung: Node.js 18 oder neuer

1. Backend

```bash
cd server
npm install
cp .env.example .env   # danach eigene Werte in .env eintragen
npm run dev            # läuft auf http://localhost:8787
```

2. Frontend (in einem zweiten Terminal)

```bash
cd frontend
npm install
npm run dev            # läuft auf http://localhost:5173
```

## Umgebungsvariablen

Diese Werte stehen in `server/.env`. Die Datei wird **nicht** zu GitHub hochgeladen.

| Variable              | Wofür                          |
|-----------------------|--------------------------------|
| `OPENAI_API_KEY`      | Chat-Antworten                 |
| `ELEVENLABS_API_KEY`  | Sprachausgabe                  |
| `ELEVENLABS_VOICE_ID` | Stimme des Teddys              |
| `DATABASE_URL`        | PostgreSQL-Datenbank           |
| `AUTH_SECRET`         | Login-Tokens                   |
| `SMTP_*`              | E-Mails zum Passwort-Reset     |

Läuft das Frontend auf einem anderen Server als das Backend, wird die Adresse
des Backends mit `VITE_API_BASE` angegeben.

## Hinweis

Coco ersetzt keine professionelle Hilfe. Wenn es dir nicht gut geht, wende dich
bitte an eine Vertrauensperson oder an die Telefonseelsorge (0800 111 0 111).

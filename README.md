# ToDo MCP Server – PostgreSQL + Claude Desktop (SSE)

Ein erweiterter MCP-Server (Model Context Protocol), der Claude Desktop und claude.ai ermöglicht,
eine PostgreSQL-Datenbank als persönliche ToDo-Verwaltung über SSE (Server-Sent Events) zu nutzen.
Dieses Projekt baut auf dem [stdio-Beispiel](https://github.com/havefuntocode/mcp_local_todo) auf
und zeigt, wie ein MCP-Server über das Internet erreichbar gemacht werden kann.

---

## 1. Unterschied zum stdio-Beispiel

| | stdio | SSE |
|---|---|---|
| Transport | Lokaler Prozess | HTTPS/Internet |
| Konfiguration | `claude_desktop_config.json` | `.env` Datei |
| Zugangsdaten | In `claude_desktop_config.json` | In `.env` Datei |
| Erreichbarkeit | Nur lokal | Über Internet |
| Startvorgang | Claude Desktop startet Server automatisch | Manueller Start erforderlich |

---

## 2. Voraussetzungen

- Python 3.11 oder höher
- PostgreSQL 14 oder höher
- Claude Desktop (Windows, macOS)
- Folgende Python-Pakete:

```bash
pip install psycopg2-binary mcp fastmcp python-dotenv
```

---

## 3. Datenbankeinrichtung

### Datenbank erstellen (UTF-8)

```sql
CREATE DATABASE todo_db
    WITH
    ENCODING     = 'UTF8'
    LC_COLLATE   = 'de_DE.UTF-8'
    LC_CTYPE     = 'de_DE.UTF-8'
    TEMPLATE     = template0;
```

### Tabelle erstellen

```sql
CREATE TABLE todo (
    id         SERIAL PRIMARY KEY,
    todo       VARCHAR(255) NOT NULL,
    prioritaet VARCHAR(20)  NOT NULL DEFAULT 'Mittel',
    startdatum DATE,
    enddatum   DATE,
    status     VARCHAR(20)  NOT NULL DEFAULT 'Offen'
);
```

### Beispieldaten einfügen

```sql
INSERT INTO todo (todo, prioritaet, startdatum, enddatum, status) VALUES
    ('MCP Server aufsetzen',        'Hoch',   '2026-04-02', '2026-04-05', 'In Bearbeitung'),
    ('LinkedIn Artikel schreiben',  'Hoch',   '2026-04-05', '2026-04-10', 'Offen'),
    ('PostgreSQL Backup einrichten','Mittel', '2026-04-07', '2026-04-09', 'Offen');
```

---

## 4. Installation & Setup

```bash
# Repository klonen
git clone https://github.com/havefuntocode/mcp_sse_todo.git
cd mcp_sse_todo

# Abhängigkeiten installieren
pip install psycopg2-binary mcp fastmcp python-dotenv
```

---

## 5. Projektstruktur

```
mcp_sse_todo/
├── to_do_mcp_server.py   # MCP-Server mit allen Tools
├── .env                  # Zugangsdaten (nicht im Repository!)
├── README.md             # Diese Datei
└── .gitignore            # Schützt sensible Dateien
```

---

## 6. .env Datei einrichten

Im Gegensatz zum stdio-Beispiel werden die Zugangsdaten nicht in der `claude_desktop_config.json`
gespeichert, sondern in einer `.env` Datei im Projektverzeichnis. Diese Datei wird **nicht** in
das Repository eingecheckt.

```
DB_HOST=localhost
DB_PORT=5432
DB_NAME=todo_db
DB_USER=dein_user
DB_PASSWORD=*****
MCP_ALLOWED_HOSTS=ihre-domain.de,localhost,127.0.0.1
MCP_ALLOWED_ORIGINS=https://ihre-domain.de
```

---

## 7. Claude Desktop Konfiguration

Im Gegensatz zum stdio-Beispiel wird hier nur die URL des MCP-Servers angegeben —
keine `command`/`args`/`env` Einträge mehr.

Pfad der Konfigurationsdatei:
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "todo-mcp-sse": {
      "url": "https://ihre-domain.de/sse"
    }
  }
}
```

Nach dem Speichern Claude Desktop neu starten.

---

## 8. Die MCP-Tools im Überblick

| Tool          | Beschreibung                   | Parameter                                                |
|---------------|--------------------------------|----------------------------------------------------------|
| `get_todos`   | Alle ToDos abrufen             | `status` *(optional)*: z.B. `'Offen'`                   |
| `add_todo`    | Neues ToDo anlegen             | `todo`, `prioritaet`, `startdatum`, `enddatum`, `status` |
| `update_todo` | Vorhandenes ToDo aktualisieren | `todo_id` *(Pflicht)*, alle weiteren optional            |
| `delete_todo` | ToDo anhand der ID löschen     | `todo_id`                                                |

---

## 9. Startvorgang

Im Gegensatz zum stdio-Beispiel muss der MCP-Server manuell gestartet werden.
Dazu sind zwei PowerShell-Fenster erforderlich:

**Fenster 1 — MCP-Server starten:**
```bash
python to_do_mcp_server.py
```

**Fenster 2 — ngrok starten (für lokalen Entwicklungsbetrieb):**
```bash
ngrok start mcp-todo --config ngrok.yml
```

> **Hinweis:** Die Einrichtung von ngrok wird in diesem Beispiel nicht beschrieben.
> Eine ausführliche Anleitung findest du auf [ngrok.com](https://ngrok.com/docs).
> ngrok wird hier als Hilfsmittel verwendet, um eine echte Server/Client Umgebung
> zu simulieren. In einer produktiven Umgebung würde der MCP-Server auf einem
> dedizierten Server im Internet betrieben werden — ohne ngrok.

---

## 10. Sicherheitshinweis

Der DNS-Rebinding-Schutz ist in diesem Beispiel aktiv (`enable_dns_rebinding_protection=True`).
Die erlaubten Hosts und Origins werden aus der `.env` Datei gelesen:

```python
mcp = FastMCP(
    "Todo MCP Server",
    transport_security=TransportSecuritySettings(
        enable_dns_rebinding_protection=True,
        allowed_hosts=os.environ["MCP_ALLOWED_HOSTS"].split(","),
        allowed_origins=os.environ["MCP_ALLOWED_ORIGINS"].split(","),
    )
)
```

> **Wichtig:** Dieses Beispiel ist für den Entwicklungsbetrieb gedacht. Für eine
> produktive Umgebung sind weitere Sicherheitsmaßnahmen wie HTTPS, Authentifizierung
> und ein Reverse Proxy empfehlenswert.

---

## 11. .gitignore

```
# Sensible Dateien
.env
*.env
claude_desktop_config.json

# Python
__pycache__/
*.pyc
*.pyo
.venv/
venv/

# Editor
.vscode/
.idea/
```

---

## 12. Lizenz

Dieses Projekt steht unter der [MIT License](https://opensource.org/licenses/MIT).
Du darfst es frei verwenden, anpassen und weitergeben.

---

## 13. Hinweis zur Erstellung

Diese README wurde in Zusammenarbeit mit **Claude (Anthropic)** erstellt. Claude hat mich
bei der Entwicklung dieses Projekts unterstützt — von der Implementierung des MCP-Servers
über die Lösung technischer Herausforderungen (DNS-Rebinding-Schutz, SSE-Transport) bis
hin zur Dokumentation. Die Zusammenarbeit mit Claude ist auch Thema meiner
[LinkedIn-Erfahrungsberichte](https://www.linkedin.com/in/michael-laube-602562127/).

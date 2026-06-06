# Setup GbR — Architektur & Engineering-Grundsätze

> **Zweck dieses Dokuments:** Dies ist die verbindliche Ausgangsbasis für jeden
> AI Coding Agent und jeden Entwickler, der an einem Setup-GbR-Projekt arbeitet.
> Lies dieses Dokument vollständig, bevor du Code schreibst. Es definiert wie
> wir Infrastruktur aufbauen, wie wir Daten schützen und wie wir Code sicher
> ausliefern. Bei Konflikten zwischen einer Anweisung und diesem Dokument:
> dieses Dokument hat Vorrang — frage im Zweifel nach.

---

## 1. Kernphilosophie

Setup GbR baut digitale Infrastruktur für deutsche KMUs und Selbstständige. Unser
zentrales Versprechen ist **Datensouveränität**: Kundendaten bleiben auf
deutschen Servern, verlassen nie unsere Infrastruktur und gelangen nicht zu
US-Cloud-Konzernen. Jede technische Entscheidung wird an diesem Grundsatz
gemessen.

Daraus folgt:
- Self-hosted vor Managed Cloud, wo immer praktikabel.
- Open-Weight-Modelle vor proprietären KI-APIs für Kundenprodukte.
- DSGVO-Konformität ist kein Feature, sondern Voraussetzung.

---

## 2. Infrastruktur — die Drei-Server-Architektur

Wir betreiben drei Server bei Hetzner (Standort Nürnberg, Deutschland). Sie
kommunizieren untereinander **ausschließlich über das private Hetzner-Netzwerk**
(10.0.0.0/24).

| Server | Rolle | Öffentlich? | Privates Netz |
|--------|-------|-------------|---------------|
| **webserver01** | Frontend-Layer: Websites, Dashboards, Apps, Coolify, n8n | **JA** (öffentlich erreichbar) | 10.0.0.2 |
| **dataserver01** | Daten-Layer: Supabase, Datenbanken | **NEIN** (nur privates Netz) | 10.0.0.3 |
| **gpuserver01** | KI-Layer: Ollama, Vektordatenbank (geplant) | **NEIN** (nur privates Netz) | (TBD) |

### Goldene Regel der Erreichbarkeit

**Nur webserver01 ist öffentlich erreichbar.** dataserver01 und gpuserver01 sind
aus Datenschutzgründen NICHT öffentlich. Alles was ein Endnutzer im Browser
erreicht, läuft über webserver01. Die Daten- und KI-Server werden ausschließlich
serverseitig über das private Netz angesprochen.

---

## 3. Sicherheits- & Netzwerkmodell

- Server-zu-Server-Kommunikation läuft über private IPs (10.0.0.x), niemals über
  öffentliche IPs.
- Datenbank-Zugriff erfolgt serverseitig. Der Service-Role-Key und andere
  Secrets liegen ausschließlich in serverseitigen Umgebungsvariablen, nie im
  Browser-Bundle.
- Secrets niemals mit `NEXT_PUBLIC_`-Präfix versehen, außer der Wert ist
  bewusst öffentlich (z. B. Anon-Key bei explizit öffentlichem Supabase).
- Entwickler-Zugriff auf dataserver01 erfolgt per SSH-Tunnel, nicht durch
  Öffnen von Ports.

---

## 4. Tech-Stack-Standards

| Bereich | Technologie |
|---------|-------------|
| Kunden-Websites | Astro + Tailwind CSS + Framer Motion |
| Dashboards & Apps | Next.js (App Router) + Tailwind |
| Datenbank & Auth | Supabase (self-hosted) |
| Deployment | Coolify auf webserver01 |
| Automatisierung | n8n |
| KI-Inferenz | Ollama + Open-Weight-Modelle (z. B. Gemma) |
| Vektor-Datenbank | Qdrant (geplant) |

---

## 5. KRITISCHE ENTSCHEIDUNG: SSR vs. Browser Client

Dies ist die häufigste Quelle von Architektur-Inkonsistenzen. Lies sie genau.

Supabase bietet zwei Client-Typen. **Beide können Auth, CRUD und RLS.** Der
Unterschied ist NICHT der Funktionsumfang, sondern WO der Code läuft:

### `createServerClient` (SSR) — UNSER STANDARD

- Läuft auf dem Server (Server Components, Route Handlers, Server Actions, Middleware).
- Session wird in HTTP-Cookies gespeichert.
- Nutzt die **private** Supabase-URL (`http://10.0.0.3:8000`).
- Der Browser spricht nie direkt mit Supabase → **Supabase bleibt privat.**
- Kann KEINE browser-seitigen Realtime-WebSockets.

### `createBrowserClient` — NUR MIT BEGRÜNDUNG

- Läuft im Browser (Client Components).
- Braucht eine **öffentliche** Supabase-URL (`NEXT_PUBLIC_SUPABASE_URL`).
- Erfordert, dass Kong/Supabase öffentlich erreichbar ist.
- Einziger zwingender Grund für diesen Client: **Supabase Realtime**
  (WebSocket-Subscriptions im Browser, z. B. Live-Updates im Sekundentakt,
  kollaboratives Editieren).

### Die verbindliche Regel

> **Standardmäßig wird `createServerClient` (SSR) verwendet, damit der Daten-Server
> privat bleibt.** `createBrowserClient` wird NUR eingesetzt, wenn echtes
> Realtime zwingend benötigt wird — und diese Entscheidung muss explizit
> begründet und dokumentiert werden.

**Wichtige Klarstellung:** "Ein Nutzer erstellt einen Datensatz, ein anderer
sieht ihn nach dem Neuladen" ist KEIN Realtime — das ist normales SSR.
Realtime bedeutet sofortige Aktualisierung ohne Nutzeraktion (Millisekunden).

---

## 6. Supabase-Architektur: Schemas vs. eigene Instanz vs. eigener Server

Wir betreiben Self-hosted Supabase = **eine PostgreSQL-Instanz pro Stack** (keine
Multi-Projekt-Verwaltung wie in der Cloud). Mandantentrennung erfolgt nach
folgendem Entscheidungsmodell:

### Stufe 1 — Geteilter Stack + Schema + RLS (Standard für kleine Projekte)

**Wann:** Interne Dashboards und Tools, bei denen sich nur der Betreiber selbst
einloggt (z. B. Immobilienmakler-Dashboard). Wenige Logins,
keine Endkunden-Nutzer.

**Wie:** Jedes Projekt bekommt ein eigenes Schema (z. B. `kunde_mueller`).
Trennung über Row Level Security. Zugriff serverseitig über den Service-Role-Key,
der Code spricht gezielt nur das jeweilige Schema an.

**Pricing:** kleineres Paket.

### Stufe 2 — Eigene Supabase-Instanz, ggf. eigener Server

**Wann:** Plattformen mit vielen Endkunden-Logins ODER wenn ein Kunde physische
Datentrennung verlangt. Beispiel: unsere Self-Service-KI-Bot-Plattform, bei der
sich viele Endkunden mit eigenem Login einloggen.

**Wie:** Eigener Supabase-Stack mit eigenem `auth.users`, eigenen Keys, eigener DB.
Bei großem Volumen eigener Server.

**Pricing:** größeres Paket.

### Die harte Grenze: RAM

Ein Supabase-Stack belegt ca. **2 GB RAM** (permanent, unabhängig von der
Datenmenge — die Container laufen durchgehend). Die SSD ist selten der Engpass,
der **RAM** ist es.

> dataserver01 (3,7 GB RAM) trägt aktuell **genau einen** Stack. Eine zweite
> Instanz erfordert ein RAM-Upgrade (z. B. CPX31, 8 GB) oder einen separaten Server.

**Merksatz für Agents:** Lege NICHT für jedes kleine Projekt eine neue Supabase-
Instanz an. Standard ist Schema + RLS im geteilten Stack. Eine eigene Instanz
ist die begründete Ausnahme.

---

## 7. Datenbank-Konventionen

- **Schemas:** Fachlich getrennt (z. B. `internal` für interne Ops, `saas` für
  Produktdaten, `kunde_<name>` pro kleinem Mandanten).
- **Schema-Freischaltung:** Neue Schemas müssen in `PGRST_DB_SCHEMAS` (in der
  docker-compose.yml des Supabase-Stacks, ggf. hardgecoded) eingetragen UND mit
  `GRANT USAGE` für `service_role`, `authenticator` und `anon` versehen werden,
  sonst antwortet die API mit `PGRST106 Invalid schema`.
- **RLS:** Auf allen Tabellen aktivieren (`ENABLE ROW LEVEL SECURITY`).
- **Berechnete Werte nicht redundant speichern:** z. B. MRR wird dynamisch aus
  der `leistungen`-Tabelle summiert, nicht als Spalte am Kunden gepflegt.

### Migrationen — WICHTIG für AI Agents

> AI Coding Agents haben **keinen** Zugriff auf die Datenbank (sie liegt im
> privaten Netz, nur per SSH erreichbar). Daher gilt:
>
> - Für jede DB-Änderung eine Migrationsdatei anlegen unter `/supabase/migrations/`
> - Namensformat: `YYYYMMDDHHMMSS_beschreibung_auf_englisch.sql`
> - Migrationen NIE selbst ausführen — nur erstellen.
> - In der PR-Beschreibung dokumentieren, welche Migrationen manuell auszuführen
>   sind und in welcher Reihenfolge. Ein Mensch führt sie aus.

---

## 8. Git-Workflow

- **GitHub-Organisation:** `setup-digital`
- **Repo-Namenskonvention:** `template-<name>` für Vorlagen, `kunde-<kundenname>`
  für Kundenprojekte.
- **Branch-Strategie:**
  - Feature-Branches zweigen immer von `dev` ab: `feat/issue-<nr>-<slug>`
  - Pull Requests gehen **ausschließlich** gegen `dev`.
  - **`main` wird NIEMALS direkt bearbeitet oder gemergt** — `main` ist
    geschützt und nur für Produktions-Releases aus `dev`.
- **Commits:** Aussagekräftig, Issue referenzieren: `feat: ... (closes #42)`

---

## 9. Deployment

- Deployment läuft über **Coolify** auf webserver01.
- Umgebungsvariablen werden in Coolify pro Resource gesetzt (nicht im Code).
- Lokale Entwicklung nutzt `.env.local` (in `.gitignore`), mit der privaten
  Supabase-URL via SSH-Tunnel (`http://localhost:8000`).
- Production nutzt die private Netz-URL (`http://10.0.0.3:8000`).

---

## 10. KI-Chatbot-Infrastruktur (Produktlinie)

- Inferenz läuft self-hosted auf gpuserver01 (Hetzner GEX44, RTX 4000 Ada, 20 GB VRAM).
- Standardmodell: **Gemma 4 12B** (Apache 2.0, multimodal, ~16 GB VRAM, läuft via Ollama).
- Concurrency über `OLLAMA_NUM_PARALLEL=2-3` (ein Modell, mehrere parallele Requests).
- RAG-Wissen wird in Qdrant (Vektordatenbank) gespeichert.
- Skalierung: erst vertikal/Tuning, ab ~30 Kunden zweiter GPU-Server + Traefik
  Load Balancer, ab ~80 Kunden vLLM oder größere GPU.

---

## 11. Harte Regeln für AI Coding Agents (DO NOT)

1. **NIEMALS** `main` direkt bearbeiten oder dorthin mergen. Nur `dev`.
2. **NIEMALS** Secrets (Service-Role-Key etc.) mit `NEXT_PUBLIC_`-Präfix oder in
   Client Components verwenden.
3. **NIEMALS** dataserver01 oder gpuserver01 öffentlich erreichbar machen.
4. **NIEMALS** `createBrowserClient` ohne dokumentierte Realtime-Begründung —
   Standard ist `createServerClient` (SSR).
5. **NIEMALS** Migrationen ausführen — nur anlegen und in der PR dokumentieren.
6. **NIEMALS** für jedes kleine Projekt eine neue Supabase-Instanz — Standard ist
   Schema + RLS im geteilten Stack.
7. Im Zweifel: nachfragen statt annehmen.

# Architektur / Architecture

🇩🇪 [Deutsch](#deutsch) · 🇬🇧 [English](#english)

---

<a id="deutsch"></a>

## Deutsch

### Stack-Überblick

| Schicht | Wahl | Begründung |
|---|---|---|
| Frontend-Framework | **SvelteKit 5** (TypeScript) | Eine Mental-Model-Schicht: Datei = Route + Server-Endpoint. Kleine Bundles dank Compiler. |
| SQL-Sandbox (Browser) | **PGlite** (Postgres WASM, geplant) | Echtes Postgres im Browser: Window Functions, CTEs, JSONB. Aktuell läuft noch eine Mock-Engine in `src/lib/data.ts`. |
| Editor | **CodeMirror 6** (geplant) | Mobile-tauglich, schlankes Bundle (~200 KB), gepflegtes SQL-Plugin mit Postgres-Dialekt. |
| Backend | **SvelteKit-Server-Endpoints** | Gleicher Repo, gleiche Sprache. Kein zusätzlicher Microservice. |
| DB + Auth | **Supabase** (EU-Region, Free Tier, geplant) | Managed Postgres + Magic-Link-Auth + Row-Level-Security. |
| Styling | **Tailwind v4** + eigene Design-Tokens | Copy-Paste-fähige Klassen, moderne Defaults. |
| Lektions-Inhalte | **Markdown + Frontmatter** (geplant) | Lektionen liegen versioniert im Repo, PR-fähig, ohne CMS. |
| Hosting | **Vercel Free** + Domain via IONOS | Kostenlos, Preview-Deploys, CNAME `sbsqltt.jmestudio.de`. |
| Lizenz | **AGPL-3.0** | Schutz gegen SaaS-Hijack. Frei nutzbar für Schulen. |

### Datenfluss (Zielzustand)

```
+-------------------- Browser (SvelteKit hydrated) --------------------+
|                                                                      |
|  [CodeMirror 6 Editor] --Query--> [PGlite WASM in Web Worker]        |
|         ^                              |                             |
|         |                              v                             |
|  [Lektion UI / Ergebnis-Tabelle] <-- Result Rows                     |
|         |                                                            |
|         | Progress-Event (debounced)                                 |
+---------|------------------------------------------------------------+
          | HTTPS / JSON
          v
+--------- SvelteKit-Server-Endpoints (/api/*) auf Vercel ---------+
|  Auth-Middleware (Supabase-Session-Cookie)                       |
|  Routen: /api/progress  /api/classes  /api/contact  /api/schemas |
+---------|--------------------------------------------------------+
          | postgres-js + Supabase-JS-Client
          v
+-------------------- Supabase (managed, EU-Region) ---------------+
|  Postgres  |  Auth (E-Mail-Magic-Link)  |  RLS-Policies          |
+------------------------------------------------------------------+
```

**Wichtige Eigenschaft:** SQL-Abfragen der Schüler verlassen niemals den Browser. Das Backend sieht nur Fortschrittsdaten, nie die rohen Queries. Privacy-Win für deutsche Schulen.

### Aktueller Stand (v0.4.0-alpha, live unter https://sbsqltt.jmestudio.de)

- ✅ SvelteKit + Tailwind Setup, gehostet auf Vercel (Region Frankfurt)
- ✅ Design-Tokens, Light/Dark-Theme (Light als Default)
- ✅ Routen: Landing, Catalog, Lesson, Docs-Stub, Impressum, Datenschutz, Hinweise für Lehrkräfte, 404
- ✅ Mock-SQL-Engine mit Books-Tabelle
- ✅ Login-Modal mit Rollen-Switch (Schüler:in / Lehrkraft)
- ✅ Lehrer-Dashboard komplett: Klassen-Übersicht, Schüler-Matrix, „hängt fest"-Anzeige, Schüler-Drawer, Aufgaben-Freischaltung, E-Mail- und QR-Code-Modal, Klassen-Einstellungen, globale Lehrer-Settings (alles noch mit Demo-Daten)
- ✅ Consent-Banner, selbst gehostete Fonts (Inter, JetBrains Mono)
- ⏳ **Mobile-Optimierung** (Lektion + Lehrer-Bereich auf Smartphone und Tablet bedienbar) — aktuelles Top-Ziel
- ⏳ PGlite-Integration (ersetzt die Mock-Engine)
- ⏳ Supabase-Anbindung (echte Magic-Link-Auth, Fortschritts-Sync, Lehrer-Daten persistent)
- ⏳ Vollständige Lektions-Bibliothek (aktuell eine ausgearbeitete Lektion)
- ⏳ DB-Design-Modus („eigenes Schema mitbringen")

### Verzeichnis-Struktur

```
src/
├── app.css               # Tailwind v4 + Design-Tokens
├── app.html              # HTML-Shell, Theme-Pre-Paint-Script
├── lib/
│   ├── data.ts           # Mock-SQL-Engine + Tracks + aktuelle Lektion
│   ├── assets/           # Favicon und Bilder
│   └── components/       # Logo, Button, Editor, Navbar, Footer, etc.
└── routes/
    ├── +layout.svelte    # Globaler Shell mit Navbar + LoginModal + ConsentBanner
    ├── +page.svelte      # Landingpage
    ├── +error.svelte     # 404
    ├── docs/             # SQL-Referenz (Stub)
    ├── impressum/        # Impressum
    ├── datenschutz/      # Datenschutz
    └── learn/
        ├── +page.svelte                       # Katalog
        └── [track]/[lesson]/+page.svelte      # Lektion
```

---

<a id="english"></a>

## English

### Stack overview

| Layer | Pick | Why |
|---|---|---|
| Frontend framework | **SvelteKit 5** (TypeScript) | Single mental model: file = route + server endpoint. Small bundles thanks to the compiler. |
| SQL sandbox (browser) | **PGlite** (Postgres WASM, planned) | Real Postgres in the browser: window functions, CTEs, JSONB. A mock engine in `src/lib/data.ts` is in place for now. |
| Editor | **CodeMirror 6** (planned) | Mobile-friendly, small bundle (~200 KB), maintained SQL plugin with Postgres dialect. |
| Backend | **SvelteKit server endpoints** | Same repo, same language. No extra microservice. |
| DB + Auth | **Supabase** (EU region, free tier, planned) | Managed Postgres + magic-link auth + row-level security. |
| Styling | **Tailwind v4** + custom design tokens | Copy-paste-friendly classes, modern defaults. |
| Lesson content | **Markdown + frontmatter** (planned) | Lessons live versioned in the repo, PR-able, no CMS. |
| Hosting | **Vercel Free** + IONOS domain | Free, preview deploys, CNAME `sbsqltt.jmestudio.de`. |
| License | **AGPL-3.0** | Protection against SaaS hijack. Free for schools. |

### Data flow (target state)

```
+-------------------- Browser (SvelteKit hydrated) --------------------+
|                                                                      |
|  [CodeMirror 6 editor] --query--> [PGlite WASM in Web Worker]        |
|         ^                              |                             |
|         |                              v                             |
|  [Lesson UI / result table] <-- result rows                          |
|         |                                                            |
|         | progress event (debounced)                                 |
+---------|------------------------------------------------------------+
          | HTTPS / JSON
          v
+--------- SvelteKit server endpoints (/api/*) on Vercel ---------+
|  auth middleware (Supabase session cookie)                      |
|  routes: /api/progress  /api/classes  /api/contact  /api/schemas|
+---------|-------------------------------------------------------+
          | postgres-js + Supabase JS client
          v
+-------------------- Supabase (managed, EU region) --------------+
|  Postgres  |  Auth (email magic link)  |  RLS policies          |
+-----------------------------------------------------------------+
```

**Key property:** student SQL queries never leave the browser. The backend only sees progress metadata, never the raw queries. Privacy win for German school context.

### Current state (v0.4.0-alpha, live at https://sbsqltt.jmestudio.de)

- ✅ SvelteKit + Tailwind setup, hosted on Vercel (Frankfurt region)
- ✅ Design tokens, light/dark theme (light by default)
- ✅ Routes: landing, catalog, lesson, docs stub, Impressum, Datenschutz, Hinweise für Lehrkräfte, 404
- ✅ Mock SQL engine with Books table
- ✅ Login modal with role switch (Student / Teacher)
- ✅ Teacher dashboard fully built: class overview, student matrix, "stuck now" strip, student drawer, assignment unlocking, email + QR share modals, per-class settings, global teacher settings (all currently demo data)
- ✅ Consent banner, self-hosted fonts (Inter, JetBrains Mono)
- ⏳ **Mobile optimization** (lesson runner + teacher area must feel right on phone and tablet) — current top goal
- ⏳ PGlite integration (replaces the mock engine)
- ⏳ Supabase wiring (real magic-link auth, progress sync, persisted teacher data)
- ⏳ Full lesson library (currently one fleshed-out lesson)
- ⏳ DB-design mode ("bring your own schema")

### Directory layout

```
src/
├── app.css               # Tailwind v4 + design tokens
├── app.html              # HTML shell, theme pre-paint script
├── lib/
│   ├── data.ts           # mock SQL engine + tracks + current lesson
│   ├── assets/           # favicon and images
│   └── components/       # Logo, Button, Editor, Navbar, Footer, etc.
└── routes/
    ├── +layout.svelte    # global shell with Navbar + LoginModal + ConsentBanner
    ├── +page.svelte      # landing page
    ├── +error.svelte     # 404
    ├── docs/             # SQL reference (stub)
    ├── impressum/        # Impressum
    ├── datenschutz/      # privacy policy
    └── learn/
        ├── +page.svelte                       # catalog
        └── [track]/[lesson]/+page.svelte      # lesson
```

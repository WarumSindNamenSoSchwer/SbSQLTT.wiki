# Erste Schritte / Getting Started

🇩🇪 [Deutsch](#deutsch) · 🇬🇧 [English](#english)

---

<a id="deutsch"></a>

## Deutsch

### Voraussetzungen

- **Node.js** ≥ 20 (`node -v` zum Prüfen)
- **npm** ≥ 10 (kommt mit Node)
- Ein moderner Browser (Chrome, Firefox, Safari, Edge)

### Repository klonen

```bash
git clone https://github.com/WarumSindNamenSoSchwer/SbSQLTT.git
cd SbSQLTT
```

### Abhängigkeiten installieren

```bash
npm install
```

Erstinstallation dauert etwa 30 Sekunden. Tailwind, SvelteKit und die selbst gehosteten Schriftarten werden lokal abgelegt.

### Dev-Server starten

```bash
npm run dev
```

Standardmäßig läuft die App unter [http://localhost:5173](http://localhost:5173). HMR ist aktiv, Änderungen erscheinen sofort.

### Produktionsbuild prüfen

```bash
npm run build
npm run preview
```

`preview` liefert die optimierte Version unter [http://localhost:4173](http://localhost:4173) aus.

### Typ- und Lint-Checks

```bash
npm run check
```

### Nützliche Routen

| Route | Beschreibung |
|---|---|
| `/` | Landingpage |
| `/learn` | Lektions-Katalog |
| `/learn/beginner/where-filters` | Beispiel-Lektion |
| `/docs` | SQL-Referenz-Stub |
| `/impressum` | Impressum |
| `/datenschutz` | Datenschutz |

---

<a id="english"></a>

## English

### Prerequisites

- **Node.js** ≥ 20 (check with `node -v`)
- **npm** ≥ 10 (ships with Node)
- A modern browser (Chrome, Firefox, Safari, Edge)

### Clone the repository

```bash
git clone https://github.com/WarumSindNamenSoSchwer/SbSQLTT.git
cd SbSQLTT
```

### Install dependencies

```bash
npm install
```

First-time install takes about 30 seconds. Tailwind, SvelteKit, and the self-hosted fonts are placed locally.

### Start the dev server

```bash
npm run dev
```

By default the app runs at [http://localhost:5173](http://localhost:5173). HMR is on, edits show up instantly.

### Verify a production build

```bash
npm run build
npm run preview
```

`preview` serves the optimized build at [http://localhost:4173](http://localhost:4173).

### Type and lint checks

```bash
npm run check
```

### Useful routes

| Route | Description |
|---|---|
| `/` | Landing page |
| `/learn` | Lesson catalog |
| `/learn/beginner/where-filters` | Sample lesson |
| `/docs` | SQL reference stub |
| `/impressum` | Impressum |
| `/datenschutz` | Privacy policy |

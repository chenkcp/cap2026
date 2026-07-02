# NextCap

**NextCap** is a desktop manufacturing quality-tracking application for ink-jet pen production lines. It provides real-time inspection recording, defect classification, lot management, and offline-first data synchronization to a remote SQL Server database.

---

## Architecture Overview

```
next-cap/
├── frontend/          # Electron + React desktop application
├── backend/           # Koa.js REST API server (Node.js)
├── config.ini         # Machine-level configuration (line type, lot/pen format rules, etc.)
├── new.json           # Pending records to INSERT to the remote database
├── update.json        # Pending records to UPDATE in the remote database
├── delete.json        # Pending records to DELETE from the remote database
└── action.log         # Audit log of all data operations (INSERT / UPDATE / DELETE)
```

The application is split into two independent sub-projects:

| Sub-project | Tech Stack | Purpose |
|---|---|---|
| **frontend** | Electron 28 · React 18 · Vite 5 · Zustand | Desktop GUI — user interaction, offline storage, chart display |
| **backend** | Koa 3 · Sequelize 6 · SQL Server (tedious) | REST API — reads from / writes to the central SQL Server database; the latest at https://github.azc.ext.hp.com/EOLAudit/Nextcap_backend_api |

---

## How It Works

1. **Startup** – The Electron app reads `config.ini` to determine which production line it belongs to, then calls the backend API (`GET /home/getData`) to pull the last 15 lots and all related data (pens, defects, products, look-up tables, etc.).
2. **Offline storage** – All fetched data is persisted locally via Zustand's `localStorage` persist middleware so child windows and app restarts work without another network round-trip.
3. **Inspection workflow** – Operators scan or type Pen IDs to log *Good Pen* or *Bad Pen* events. Bad pens trigger the Defect Editor where one or more defect codes (Cosmetic / Functional / Risk) can be recorded. Every save is reflected immediately in the on-screen bar charts.
4. **Lot management** – Lots can be created, opened, closed, or suspended from the Lot Manager window. Quality status (Green / Yellow / Red) is computed automatically by Quality Monitor rules defined in `config.ini`.
5. **Data sync** – Every INSERT, UPDATE, or DELETE to the tracked tables (`lots`, `pens`, `penDefects`, `lotDefectCounts`, `lotComments`) is written to `new.json`, `update.json`, and `delete.json` in the project root and also logged to `action.log`. A separate sync process can read these files and replay the changes against the remote database.

## Quick Start

### Prerequisites

- Node.js ≥ 18
- Access to the SQL Server database (see `backend/.env`)

### 1. Start the Backend (use the latest at https://github.azc.ext.hp.com/EOLAudit/Nextcap_backend_api)

```bash
cd backend
npm install
define the backend database
npm run dev
# Starts on http://localhost:3000
```

### 2. Start the Frontend (Development)

```bash
cd frontend
npm install
npm run dev
# Opens the Electron window with Vite HMR
```

### 3. Build the Frontend (Production)

```bash
cd frontend
npm run build
# Outputs to frontend/release/win-unpacked/NextCap.exe
```

---

## Configuration

Edit `config.ini` in the project root before first run:

```ini
[MACHINE]
LineNumber=1
LineType=MAGMA
Source=Z3B-LPQ
Hostname=PC-NAME

[LotId]
Format=Option1
CountStartValue=01

[PenId]
maxLen=16
minLen=16

[QualityMonitor]
nCriticalCount=("FIT", "%") , ("FWT", "%"),("FPQ", "FDL"),...
```

The backend database connection is configured via environment variables in `backend/.env`

---

## Data Sync Files

| File | Description |
|---|---|
| `new.json` | Records added locally that have not yet been sent to the remote DB |
| `update.json` | Records modified locally that need to be updated in the remote DB |
| `delete.json` | Records deleted locally that need to be removed from the remote DB |
| `action.log` | Plain-text audit trail: `[timestamp] [client] [operation] [table] key= fields=` |

> **Smart deduplication**: if a record is added then modified, only `new.json` is updated (no separate `update.json` entry needed). If a record is added then deleted, it is removed from `new.json` entirely and nothing is written to `delete.json` — because the record never existed in the remote database.

## Context 
On the main FrmNextCap screen, the bottom Context button opens the All Context drawer. Tthe Context drawer is currently tied to global context. The global context object has the following format and store in the application's root.
{
  "operator": "operator1",
  "shift": "C",
  "runType": "Production",
  "experimentId": "33",
  "partNumber": "3YP17-60006",
  "thinFilmLot": "44",
  "accumulator": "",
  "productionDate": "",
  "activeTab": "material",
  "partName": "Hestia (Wet)",
  "clientName": "RCSCLOUDTST01",
  "lineType": "MAGMA",
  "lineNumber": 1,
  "source": "Z3-LPQ"
}

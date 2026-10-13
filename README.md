# ⚡ VoltFlow

**Brand-Agnostic Substation Grid Interoperability Space**

VoltFlow is an IEC 61850 GOOSE configuration validator. It reads substation configuration files (SCL: `.scd`, `.cid`, `.icd`, …) from any vendor's tool, rebuilds the
GOOSE publisher → subscriber topology, and checks every link against IEC 61850-6, 7-1 and 8-1. Load a Wireshark capture
from the station bus and it also compares what the IEDs *actually send* with what they were configured to send.

![VoltFlow workbench](docs/screenshots/workbench.png)

---

## Why

GOOSE problems are expensive to find on site: a stale `confRev`, a data set that gained one member, an APPID typo, or a
subscriber on the wrong subnetwork. The relay simply drops the message, and the trip that should have happened doesn't.

Most tools compare the publisher against itself. VoltFlow compares it against **what the subscriber declares it expects**,
and is explicit when the subscriber declares nothing:

| Status | Meaning |
|---|---|
| 🟢 **VALID** | confRev, APPID, MAC, GoID and data set were each compared with an independent subscriber-side expectation and all match. |
| 🟢 **UNVERIFIED** | Nothing wrong was found, but at least one required parameter isn't declared by the subscriber, so it could not be checked. |
| 🟡 **Warning** | The link works but something is off (e.g. `CONFREV_DESYNC`, `IEDNAME_NOT_LISTED`). |
| 🔴 **Error** | The subscriber will drop the messages (routing, data set, type or subnetwork mismatch). |
| 🟠 **Orphaned stream** | A control block publishes, but no loaded IED listens. |
| 🟡 ┄ **Unresolved source** | A subscriber expects data from a control block that is missing or deleted. |

> Standard SCL `ExtRef` elements only point at the source; they carry no expected confRev, APPID or MAC. VoltFlow
> gets subscriber expectations from the subscriber's own copy of the publisher (in another file) or from vendor
> records (SEL `esel:GooseSubscription`, Schneider `Private` records next to each ExtRef). It never fills the
> "expected" column by copying the publisher's values.

---

## Features

### Configuration checks (≈50 rules, each with its IEC clause)
- **Subscription resolution:** `srcCBName` / `srcLDInst` lookup with the IEC 61850-6 defaulting rules, fallback
  matching by data set content, Edition 1 inputs without `srcCBName`, ambiguous and missing sources.
- **Publisher vs subscriber:** confRev, APPID, MAC, GoID, VLAN, data set composition and order, and per-signal
  attribute types resolved through `DataTypeTemplates`.
- **Addresses:** APPID format and range, multicast bit and recommended MAC range, duplicate APPIDs, MACs and GoIDs,
  VLAN format, MinTime/MaxTime.
- **Engineering hygiene:** a data set changed without a confRev increment (across every uploaded copy),
  `GSEControl/IEDName` lists, `pServT` service types, subscribers on another subnetwork.

### Network capture analysis (pcap / pcapng)
- A built-in GOOSE decoder: no Wireshark or tshark needed on the server.
- Per stream: gocbRef, MAC, APPID, GoID, data set, confRev, entry count and payload types vs the configuration.
- What each subscriber would make of the frames it actually receives.
- Timing: steady-state interval vs MaxTime, first retransmission vs MinTime, timeAllowedToLive violations,
  lost frames (sqNum gaps), stNum resets, simulation and ndsCom flags.
- IED clock offset from state changes seen live, and the last decoded values, named by data set member.
- Configured but not seen, and seen but not configured.

### Workspace
- Upload many files at once. The latest file containing an IED is authoritative, or you pin one (e.g. the IED's own
  CID rather than the copy inside a subscriber's project).
- **Version compare:** diff two versions of a project. It flags data set changes without a confRev bump, and confRev
  going down. Nothing is stored.
- **Reports:** printable HTML (print to PDF), plus links and findings CSVs with per-parameter results and standard
  references.

| Link inspector | Compliance findings |
|---|---|
| <img src="docs/screenshots/link-inspector.png" alt="Link inspector: every parameter compared against the SEL GooseSubscription record" width="380"> | <img src="docs/screenshots/findings.png" alt="Compliance findings with their IEC 61850 reference" width="380"> |

The inspector shows each parameter next to what the subscriber expects and where that expectation came from. Every
finding carries the IEC 61850 clause it rests on.

### Report export

**⬇ Export report** produces a self-contained HTML report (print it to PDF from the browser) with the summary, workspace
files, IEDs, a per-parameter table for every GOOSE link and the full findings list. The same data is available as CSV.

![Validation report](docs/screenshots/report.png)

---

## How it works

```mermaid
flowchart LR
    subgraph Inputs
        SCL["SCL files<br/>.scd .cid .icd .iid …"]
        PCAP["Captures<br/>.pcap .pcapng"]
    end

    SCL --> P["parser.py<br/>IEDs, GSEControl + GSE address,<br/>data sets + leaf types, ExtRefs,<br/>vendor subscription records"]
    PCAP --> G["goose.py<br/>pcap reader + GOOSE/BER decoder,<br/>per-stream summary"]

    P --> DB[(SQLite<br/>per-file rows)]
    G --> DB

    DB --> A["analysis.py<br/>authoritative copies, resolve ExtRefs,<br/>expectations, rules"]
    A --> W["wire.py<br/>capture vs configuration"]

    A --> API{{FastAPI}}
    W --> API
    API --> UI["React UI<br/>graph + inspector"]
    API --> R["report.py<br/>HTML / CSV"]
    SCL -. before / after .-> C["compare.py<br/>version diff"] --> API
```

How a link gets its status:

```mermaid
flowchart TD
    E[Subscriber ExtRef] --> R{Publisher control block<br/>found?}
    R -- no --> U[🟡 UNRESOLVED_SOURCE stub]
    R -- yes --> X["Collect subscriber expectations<br/>(own copy of publisher · vendor record)"]
    X --> F{Any finding on<br/>the link or its block?}
    F -- error --> RED[🔴 most severe rule]
    F -- warning --> YEL[🟡 most severe rule]
    F -- none --> D{confRev, APPID, MAC,<br/>GoID, data set all declared?}
    D -- yes --> V[🟢 VALID]
    D -- no --> UV[🟢 UNVERIFIED<br/>lists what was not declared]
```

Analysis is a pure read of the database. The same uploads always give the same links, findings and IDs.

---

## Getting started

**Requirements:** Python 3.10+, Node 22+.

```bash
# Backend (from the repository root)
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000

# Frontend
cd voltflow-ui
npm install
npm run dev
```

Open the URL Vite prints and upload SCL files and/or captures with **📂 Upload SCL / Captures**.

The frontend calls `http://localhost:8000` by default. To change that, copy `voltflow-ui/.env.example` to
`voltflow-ui/.env.local` and set `VITE_API_URL`.

The local database (`voltflow.db`) is rebuilt automatically when its schema changes; re-upload your files afterwards.

> **Capturing GOOSE:** capture on a wired port connected to the station bus, for example with the capture filter
> `ether proto 0x88b8`. Many laptop NIC drivers strip VLAN tags; VoltFlow notices and skips the VLAN check.

---

## API

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/v1/upload` | Upload an SCL file (form field `file`) |
| `GET` | `/api/v1/files` | Uploaded files in order, with their IEDs |
| `DELETE` | `/api/v1/files/{name}` | Remove a file and everything parsed from it |
| `PUT` | `/api/v1/ieds/{ied}/source` | Pin the authoritative file for an IED (`{"source_file": null}` to unpin) |
| `POST` | `/api/v1/captures` | Upload a pcap/pcapng; only the stream summary is kept |
| `GET` / `DELETE` | `/api/v1/captures[/{name}]` | List or remove captures |
| `GET` | `/api/v1/graph-data` | Nodes and links with per-parameter details |
| `GET` | `/api/v1/errors` | All findings with their IEC reference |
| `GET` | `/api/v1/report.html` | Printable validation report |
| `GET` | `/api/v1/report/links.csv` | Every link with per-parameter results |
| `GET` | `/api/v1/report/findings.csv` | Every finding with its standard reference |
| `POST` | `/api/v1/compare` | Compare two versions (`before`, `after`; `?format=html` for a page) |
| `DELETE` | `/api/v1/reset` | Clear the workspace |

Interactive docs at `http://localhost:8000/docs`.

---

## Project layout

```
app/
  main.py        FastAPI endpoints
  parser.py      SCL parsing, type resolution, vendor subscription records
  database.py    SQLite schema (rebuilt on version change)
  analysis.py    topology, subscriber expectations and validation rules
  rules.py       IEC 61850 clause for every rule
  goose.py       pcap/pcapng reader and GOOSE decoder
  wire.py        capture vs configuration
  compare.py     version diff
  report.py      HTML / CSV reports
tests/           pytest suite with an SCL builder and a GOOSE frame builder
voltflow-ui/     React 19 + Vite + React Flow + ELK layout + Zustand + Tailwind
```

## Testing

```bash
python -m pytest              # backend

cd voltflow-ui
npm run lint                  # oxlint
npm run build                 # type-check and build
```

CI (`.github/workflows/ci.yml`) runs both on every push and pull request.

## Standards

Rules are written against **IEC 61850-6 Ed2.1** (SCL), **IEC 61850-7-1 Ed2.1 Annex H** (subscription engineering) and
**IEC 61850-8-1 Ed2 AMD1** (GOOSE mapping). Every finding carries the clause it rests on, in the UI and in exported reports.

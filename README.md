# Cardix — Karten-Projekt: Card-Based Services and Offline-First Systems

> **A monorepo for card-based catalogs and offline-first services. One card = one stable position number. Print it, display it, encode it in QR, simulate it.**

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Core Concept](#core-concept)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Installation](#installation)
- [Usage](#usage)
  - [Server Setup](#server-setup)
  - [Interactive Web Interface](#interactive-web-interface)
  - [Digital Twin Simulator](#digital-twin-simulator)
  - [Card Catalog Format](#card-catalog-format)
- [Architecture](#architecture)
- [Monorepo Rules](#monorepo-rules)
- [Contributing](#contributing)
- [FAQ](#faq)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [Support & Community](#support--community)
- [License](#license)

---

## 🎯 Project Overview

**Cardix** is an innovative approach to building accessible, privacy-respecting service interfaces that work offline and online. The core insight: **a card is a stable position number**. That same catalog entry is printed on paper, displayed in HTML, encoded in QR codes, and used by simulators.

This project bridges the gap between analog and digital services, particularly designed for elderly care services (Senioren-Dienste), food delivery automation (Essen-Vending), games, documentation systems, and travel communication cards.

**Key Features:**
- 🏥 Privacy-first by default: cards contain only position codes, never personal data
- 🔄 Unified single source of truth: print, screen, QR, and simulation all use the same catalog
- 📱 Offline-first architecture: paper workflows remain functional without internet
- 🎁 Zero external dependencies: Python standard library only, no npm bloat
- 🔐 Retiree-safe design: deleted positions are marked retired, their ID is never reused
- ♿ Accessibility built-in: Leichte Sprache (easy German), screen readers, voice synthesis

---

## 🧠 Core Concept

The fundamental principle of Cardix is elegantly simple: **a card represents a stable, unchanging position in a catalog**. This position has multiple representations:

| Representation | Medium | Use Case |
|---|---|---|
| **Paper Card** | Print | Offline selection, tangible interface |
| **HTML Card** | Web Browser | Touchscreen interaction, voice feedback |
| **QR Code** | Machine-readable | Link to position, verification |
| **JSON Data** | Simulator/API | Workflow modeling and testing |

### Design Principles

1. **Single Source of Truth**: One JSON catalog file (`karten-katalog` format v0.1) powers all outputs
2. **Privacy by Default**: Cards store only position codes (e.g., `sen-0001`), never names, addresses, or health data
3. **Stable Identifiers**: Once assigned, a position ID never changes and is never reused
4. **Offline Resilience**: Paper scenarios remain fully functional without network connectivity
5. **Minimal Dependencies**: Pure Python 3 (stdlib only), vanilla HTML/CSS/JS—no build step required
6. **Leichte Sprache**: All text written in simplified German for accessibility (one word + one sentence per card)

### Why This Matters

Traditional service interfaces often struggle with:
- Paper forms are disconnected from digital systems
- Digital interfaces exclude users without devices or connectivity
- Personal data sprawl across systems creates privacy risks
- Rigid systems can't accommodate diverse user needs

Cardix solves these by treating the **card** as the atomic unit that bridges all these worlds.

---

## 📂 Project Structure

This is a **monorepo** with a shared core (`00-kern`) and independent clusters for different service domains:

```
cardix/
├── karten-projekt/                           # Main monorepo
│   ├── 00-kern/                              # Core specification
│   │   ├── SPEC-katalog.md                   # Catalog format v0.1
│   │   └── DECISIONS.md                      # Design decisions log
│   │
│   ├── 10-senioren-dienste/                  # Elderly care services [PROTOTYPE]
│   │   ├── server.py                         # Order management server (Python 3.12)
│   │   ├── katalog-sen.json                  # Service catalog (6 cards)
│   │   ├── karten-senioren.html              # Interactive web UI
│   │   ├── Dockerfile                        # Cloud Run deployment
│   │   ├── karten-senioren-prototyp.md       # Card designs & testing plan
│   │   └── README.md                         # Cluster-specific docs
│   │
│   ├── 20-essen-vending/                     # Food vending concept [IDEA]
│   │   ├── README.md                         # Concept & findings
│   │   └── (cell storage, courier routing model)
│   │
│   ├── 30-spiele-comics/                     # Card games & comics [IDEA]
│   │   ├── README.md                         # Concept
│   │   └── (multilayer paper models)
│   │
│   ├── 40-projekt-karten/                    # Task & project management [IDEA]
│   │   ├── README.md                         # Concept
│   │   └── (task cards, Zettelkasten, pipelines)
│   │
│   ├── 50-digitaler-zwilling/                # Digital twin simulator [MODEL v0.2]
│   │   ├── sim.py                            # Delivery simulation engine
│   │   ├── README.md                         # Model documentation
│   │   └── (order queues, courier logistics, weather modeling)
│   │
│   ├── 60-reise-sprachkarten/                # Travel phrase cards [IDEA]
│   │   └── README.md                         # Concept
│   │
│   └── README.md                             # Monorepo overview
│
├── LICENSE                                   # AGPL-3.0 (main) + Apache-2.0 (karten-projekt)
└── README.md                                 # This repository-level guide
```

### Cluster Status Overview

| Cluster | Purpose | Status | Implementation |
|---------|---------|--------|---|
| **00-kern** | Core format, common rules | ✅ Spec v0.1 | JSON schema + validation |
| **10-senioren-dienste** | Elderly care (6 services) | 🔧 Prototype | Python server + HTML UI |
| **20-essen-vending** | Food delivery & automation | 💡 Concept | Modeling, waiting for core |
| **30-spiele-comics** | Card games, paper arts | 💡 Concept | Layered paper interaction |
| **40-projekt-karten** | Task & project tracking | 💡 Concept | Card-based workflow |
| **50-digitaler-zwilling** | Logistics simulator | 🔧 Model v0.2 | Delivery queue simulation |
| **60-reise-sprachkarten** | Offline travel phrasebook | 💡 Concept | Picture + phrase cards |

---

## ⚡ Quick Start

### For the Impatient

```bash
# 1. Clone the repository
git clone https://github.com/svend4/cardix.git
cd cardix

# 2. Switch to the main development branch
git checkout karten-projekt

# 3. Run the elderly care service server locally
cd karten-projekt/10-senioren-dienste
python3 server.py

# Server is now live at http://localhost:8080
# Open in browser: http://localhost:8080/katalog

# 4. In another terminal, run the digital twin simulator
cd karten-projekt/50-digitaler-zwilling
python3 sim.py

# 5. Access the interactive UI
# Open karten-projekt/10-senioren-dienste/karten-senioren.html in a browser
```

**That's it!** No dependencies to install, no npm, no Docker required for local development.

---

## 📦 Installation

### Requirements

- **Python 3.7+** (3.12+ recommended)
- **Git**
- **A modern web browser** (for HTML interfaces)
- **Optional: Docker** (for containerized deployment)

### Setup Options

#### Option 1: Local Development (Recommended for Exploration)

```bash
# Clone with full history
git clone https://github.com/svend4/cardix.git
cd cardix

# Check out the development branch with full code
git checkout karten-projekt

# Verify Python version
python3 --version  # Should be 3.7 or higher

# No additional dependencies needed!
```

#### Option 2: Docker Deployment (For Production)

```bash
cd cardix
git checkout karten-projekt
cd karten-projekt/10-senioren-dienste

# Build the image
docker build -t cardix-senioren-server .

# Run the container
docker run -p 8080:8080 \
  -e "ALLOWED_ORIGIN=https://your-domain.com" \
  cardix-senioren-server
```

#### Option 3: Cloud Run Deployment

```bash
cd cardix/karten-projekt/10-senioren-dienste

# Deploy directly to Google Cloud Run
gcloud run deploy cardix-server \
  --source . \
  --region europe-west3 \
  --allow-unauthenticated \
  --set-env-vars="ALLOWED_ORIGIN=https://your-domain.com"

# Service is now live at: https://cardix-server-{random-id}.run.app
```

> ⚠️ **Note on Cloud Run**: The ephemeral filesystem means order data (`bestellungen.jsonl`) is lost on restart. For production, integrate Firestore or Cloud Storage via the environment variable `STORE`.

---

## 💡 Usage

### Server Setup

The order management server (`10-senioren-dienste/server.py`) is a lightweight HTTP service with three endpoints:

#### 1. Health Check

```bash
curl http://localhost:8080/health
```

**Response:**
```json
{"ok": true}
```

#### 2. Fetch Catalog

```bash
curl http://localhost:8080/katalog
```

**Response:** Returns the full catalog with all active and draft cards:
```json
{
  "format": "karten-katalog",
  "version": "0.1",
  "namespace": "sen",
  "lang": "de-LS",
  "cards": [
    {
      "id": "sen-0001",
      "n": 1,
      "status": "active",
      "pic": { "emoji": "🛍️", "alt": "Shopping bag" },
      "word": "Einkaufen",
      "text": "Ich brauche Einkäufe.",
      "tags": ["haushalt", "einkauf"],
      "flags": [],
      "io": { "in": [], "out": ["ware"] },
      "relations": { "next": [], "alt": [], "excludes": [], "requires": [] },
      "ext": {}
    }
    // ... more cards
  ],
  "decks": { "start": ["sen-0001", "sen-0002", "sen-0003", "sen-0004", "sen-0005", "sen-0006"] }
}
```

#### 3. Submit Order

```bash
curl -X POST http://localhost:8080/bestellung \
  -H "Content-Type: application/json" \
  -d '{
    "kunde": "K-1234",
    "karten": ["sen-0001", "sen-0003"]
  }'
```

**Response (201 Created):**
```json
{
  "ok": true,
  "bestellung": "abc123def456",
  "nummern": [1, 3],
  "nummern": [1, 3]
}
```

**Client Format:**
- `kunde`: Pseudonymous customer code (K-0000 to K-9999, no PII stored server-side)
- `karten`: Array of active card IDs from the catalog

**Validation Rules:**
- Customer code must match pattern `K-\d{4}`
- Card IDs must exist and not be `retired`
- Maximum 10 cards per order
- Rate limiting: 10 orders per customer per 60 seconds
- Card relationship constraints are enforced (excludes/requires)

#### Server Configuration

Control behavior via environment variables:

```bash
# Port (default: 8080, Cloud Run overrides this)
export PORT=3000

# Path to catalog JSON (default: katalog-sen.json)
export KATALOG=/path/to/custom/katalog.json

# Path to order storage (default: bestellungen.jsonl)
export STORE=/var/data/bestellungen.jsonl

# CORS origin (default: *)
export ALLOWED_ORIGIN=https://app.example.com

# Start server with custom config
PORT=3000 ALLOWED_ORIGIN="https://example.com" python3 server.py
```

### Interactive Web Interface

**File:** `10-senioren-dienste/karten-senioren.html`

This is a fully self-contained, offline-capable HTML5 interface that:
- ✅ Loads the JSON catalog
- ✅ Displays large, touch-friendly cards
- ✅ Reads card text aloud (German speech synthesis)
- ✅ Works completely offline
- ✅ Communicates with the server when available

#### Opening the Interface

```bash
# Option 1: Open directly in browser (file://)
# Just double-click karten-senioren.html in your file manager

# Option 2: Serve via local HTTP (recommended for CORS)
cd karten-projekt/10-senioren-dienste
python3 -m http.server 8000
# Open browser to http://localhost:8000/karten-senioren.html

# Option 3: Configure it to load from a remote server
# Edit the script to point to your server's /katalog endpoint
```

#### How to Use

1. **Load Catalog** (if file doesn't auto-load):
   - Click "📂 Katalog öffnen" (Open Catalog)
   - Select `katalog-sen.json` from your device

2. **Select Cards**:
   - Tap/click any card to select it (turns green ✔)
   - Tap again to deselect
   - Selected cards appear at the bottom

3. **Listen & Confirm**:
   - Card text is read aloud automatically
   - Scroll down to see your selections

4. **Submit Order**:
   - Click "Fertig" (Done) to submit your order
   - You'll need a customer code (K-0000 format)

5. **Reset**:
   - Click "Alles weg" (Clear All) to deselect everything

#### Accessibility Features

- **Large fonts** (30-40px minimum)
- **High contrast** (black text on light yellow/white)
- **Audio feedback** (German speech synthesis)
- **Keyboard navigation** (Tab through cards, Enter/Space to select)
- **Touch-friendly** (large clickable areas, no hover-only controls)

### Digital Twin Simulator

**File:** `50-digitaler-zwilling/sim.py`

This is a **discrete-event simulation** for modeling food delivery logistics. It answers questions like:
- "How long do customers wait on average?"
- "How many courier trips are needed?"
- "When should we call a second courier?"

#### Running Scenarios

```bash
cd karten-projekt/50-digitaler-zwilling

# Run standard scenarios (40 runs each, averaged)
python3 sim.py

# Example output:
# --- normal, all 12 min, rain ---
# Scenario: Wait time Ø 23 min, max 56 min, Trips 15 for 42 orders, 2nd called 0x
```

#### Custom Scenarios

```bash
# Scenario: orders every 6 minutes, 2 couriers, rain
python3 sim.py --rate 6 --base 1 --extra 1 --rain

# Parameters explained:
# --rate N          Minutes between orders (default 12)
# --base N          Base couriers (always working, default 1)
# --extra N         Extra couriers (called on demand, default 1)
# --trigger N       Queue size to call extra courier (default 3)
# --hold N          Minutes to wait for batch (default 5)
# --rain            Apply 1.4x speed penalty (default: no rain)
```

#### Understanding the Model

The simulator models:

1. **Order Stream**: Poisson distribution (exponential inter-arrival times)
2. **Robot Packing**: Uniform 0.5–1.5 minutes per order
3. **Courier Scheduling**: 
   - Base couriers always available
   - Extra courier called when queue ≥ trigger
   - Orders batched up to 3 items or max hold time
4. **Delivery Time**: Uniform 8–15 minutes (×1.4 if rain)
5. **Failures**:
   - Empty cell: 3% (order lost)
   - Late courier: 10% (+5–12 min delay)
   - Forgotten code: 5% (+3 min delay)

**Output Metrics:**
- `orders`: Total successful orders
- `wait_mean`: Average time from order to delivery
- `wait_max`: Maximum wait time (95th percentile)
- `trips`: Total courier trips needed
- `called`: Times extra courier was summoned

#### Important Caveat

> ⚠️ **All numbers are ASSUMPTIONS.** The model is useful for comparing scenarios (e.g., "2 couriers vs. 1 courier + on-demand"), NOT for absolute forecasting. Calibrate with real pilot data before making business decisions.

### Card Catalog Format

**Specification:** `00-kern/SPEC-katalog.md` (v0.1)

The catalog is a single JSON file that stores all card metadata. Here's the anatomy of a card:

```json
{
  "id": "sen-0001",                    // Global unique ID: <namespace>-<4 digits>
  "n": 1,                               // Short number for printing (unique within namespace)
  "status": "active",                   // active | draft | retired
  "pic": {
    "emoji": "🛍️",                      // Fallback emoji
    "file": "img/einkaufen.svg",        // Primary image (SVG)
    "alt": "Tasche mit Lebensmitteln"   // Alt text for accessibility
  },
  "word": "Einkaufen",                  // Single word, 28pt+ on print
  "text": "Ich brauche Einkäufe.",       // One sentence in Leichte Sprache
  "tags": ["haushalt", "einkauf"],      // Keywords for Zettelkasten, search
  "flags": [],                          // Warnings (allergies, specialist needed, pairs only)
  "io": {                               // Input/output types (for pipeline building)
    "in": [],
    "out": ["ware"]
  },
  "relations": {                        // Card relationships (from BPMN)
    "next": [],                         // Sequence
    "alt": ["sen-0002"],                // Interchangeable (mutually exclusive)
    "excludes": [],                     // Cannot be used together
    "requires": []                      // Must be used with
  },
  "ext": {}                             // Cluster-specific extensions (ext.<cluster>.<field>)
}
```

#### Catalog File Format

```json
{
  "format": "karten-katalog",           // Always this value
  "version": "0.1",                     // Semantic versioning
  "namespace": "sen",                   // Domain ID (sen, vending, etc.)
  "lang": "de-LS",                      // Language + variant (de-LS = easy German)
  "cards": [ /* array of card objects */ ],
  "decks": {                            // Named card collections
    "start": ["sen-0001", "sen-0002", ...],  // Default deck
    "advanced": ["sen-0001", "sen-0003", ...]  // Optional other decks
  }
}
```

#### Rules for Writing Cards

**Leichte Sprache (Easy German):**
- One word + one sentence per card
- Verb in active voice
- No negations, no abbreviations, no numbers in text
- Picture supports the text, not decoration
- Tested with ≥3 real users (target audience, no hints)

**Safety Rules:**
- Never store personal data, health info, or names on the card or in QR
- Retired cards: mark with `status: "retired"`, never reuse the ID
- Submitting card: print `n` and `word` large, app shows full card for confirmation

---

## 🏗️ Architecture

### System Design

Cardix follows a **card-centric, middleware-free architecture**:

```
User (Paper/Screen/Mobile)
       ↓
       ├─→ Paper Card [Offline, no tech] ←─────────────┐
       ├─→ Browser UI (HTML) [Client-side only] ←────┐ │
       └─→ QR Code [Link to catalog position] ←────┐ │ │
            ↓                                        │ │ │
       Catalog Server (Python/HTTP)                │ │ │
            │                                        │ │ │
            ├─→ /katalog [JSON export]              │ │ │
            ├─→ /health [Liveness check]            │ │ │
            └─→ /bestellung [Order intake]          │ │ │
                 ↓                                   │ │ │
            Order Storage (JSONL or Firestore)      │ │ │
                                                     │ │ │
       ←────────── All paths use same catalog ───────┴─┴─┘
```

### Component Overview

| Component | Technology | Purpose | Deployment |
|-----------|-----------|---------|-----------|
| **Catalog** | JSON (v0.1 schema) | Single source of truth | Static file or Git |
| **Server** | Python 3.12 (stdlib) | REST API, order processing | Local, Docker, Cloud Run |
| **UI (Web)** | HTML5 + vanilla JS | Interactive card selection | Static hosting or file:// |
| **Simulator** | Python 3 (stdlib) | Logistics modeling | CLI tool |
| **QR Linking** | Standard QR + URL | Machine-readable card ID | Static printed code |

### Key Design Decisions

1. **No External Dependencies**: Python uses only `http.server`, `json`, `time`, `uuid` from stdlib. No pip packages needed. This reduces attack surface, ensures longevity, and allows running in constrained environments (Termux, old systems).

2. **Stateless Server**: Orders are written to append-only JSONL, not a database. Each line is a complete, verifiable order. This simplifies deployment and backup.

3. **Client-Side First**: The HTML UI loads the catalog from the server and renders locally. This means:
   - Instant interaction (no server round-trip per click)
   - Works offline if catalog is pre-cached
   - Minimal server load

4. **Monorepo with Shared Core**: Core format (`00-kern`) is imported by all clusters. Changes to format are gated by a `DECISIONS.md` process to avoid fragmentation.

5. **Offline Fallback**: Every feature has a paper path:
   - No internet? Use printed cards.
   - No browser? Staff enters selections manually.
   - No app? Read QR code with phone camera.

### Data Flow Example: Placing an Order

```
1. User selects cards on HTML UI
   └─> Browser-side only, no server call yet

2. User clicks "Fertig" (Done)
   └─> Browser collects selected card IDs + customer code

3. Browser POSTs to /bestellung
   {
     "kunde": "K-5678",
     "karten": ["sen-0001", "sen-0003"]
   }

4. Server validates order
   ├─> Check customer code format
   ├─> Check card IDs exist and aren't retired
   ├─> Check card relations (excludes/requires)
   └─> Check rate limit (max 10 per minute per customer)

5. Server writes order to JSONL
   {
     "bestellung": "abc123def456",
     "zeit": "2024-01-15T10:30:45Z",
     "kunde": "K-5678",
     "karten": ["sen-0001", "sen-0003"],
     "nummern": [1, 3],
     "woerter": ["Einkaufen", "Putzen"]
   }

6. Server returns 201 Created
   {
     "ok": true,
     "bestellung": "abc123def456",
     "nummern": [1, 3]
   }

7. Browser displays confirmation
   └─> Can now print order slip if needed
```

---

## 🔀 Monorepo Rules

To keep the monorepo coherent and prevent drift, the project follows strict architectural rules:

### Rule 1: Core Doesn't Know Clusters

The core format (`00-kern/SPEC-katalog.md`) makes no assumptions about how cards are used. Clusters import the core, not vice versa.

**Anti-pattern ❌:**
```python
if namespace == "vending":
    # Vending-specific logic in core
    calculate_price()
```

**Correct pattern ✅:**
```python
# Core just validates format
if "ext.vending" in card:
    # Cluster handles its own extensions
    ext_vending = card["ext.vending"]
```

### Rule 2: Clusters Don't Modify Core

Need a new field? Don't patch the core format. First propose a decision, then increment the minor version.

**Process:**
1. Document the need in `00-kern/DECISIONS.md`
2. Consensus with other clusters
3. Add optional field to format spec
4. Increment version: 0.1 → 0.2 (minor bump)
5. Clusters migrate at their own pace

### Rule 3: Extensions via Namespace

Cluster-specific data goes into `ext.<cluster>.<field>`:

```json
{
  "id": "sen-0001",
  "word": "Einkaufen",
  "ext": {
    "vending": {
      "price": 5.99,
      "stock": 12
    },
    "spiele": {
      "points": 10
    }
  }
}
```

**Benefit:** Different clusters can extend cards independently without stepping on each other.

### Rule 4: One Catalog, Many Views

If you need different outputs (print, HTML, QR, simulation), they all read the same source file. Divergence = bug.

```
katalog-sen.json
    ├─→ server.py /katalog endpoint
    ├─→ print.py (PDF generation)
    ├─→ qr.py (URL encoding)
    └─→ sim.py (simulation data)
```

### Rule 5: IDs Are Forever

Once a card is assigned an ID and printed, that ID is immutable:

- ❌ Don't rename `sen-0001` to `sen-0002`
- ✅ Retire old card, create new card with new ID
- ❌ Don't reuse deleted IDs
- ✅ Set status to `"retired"`, mark in catalog

This ensures that old, printed cards don't suddenly mean something different.

### Rule 6: No PII on Cards

Personal data (names, addresses, medical history) must never be stored in:
- Card objects (JSON)
- QR codes
- Printed material

**Why:** A printed card can be found by anyone. It must be safe.

**Where PII lives:** In the care provider's separate system, keyed by customer code (K-1234).

### Rule 7: Offline First

Every service must have a paper path:

```
✅ Ordering via card selection? YES → Print a form, staff enters manually.
✅ QR scanning works? NO → Read the number off the card instead.
✅ HTML UI unavailable? YES → Use paper + phone call.
```

No feature is complete until it has a non-tech fallback.

### Rule 8: Zero Unnecessary Dependencies

- Python: Only stdlib
- HTML: No build tools, no npm, no frameworks
- Format: JSON (not YAML, not XML)
- Hosting: Can run on Termux, old laptops, Raspberry Pi

This isn't dogmatism—it's durability. Code without dependencies outlives code that depends on 500 npm packages.

---

## 🤝 Contributing

Cardix welcomes contributions, but follows a structured process to maintain coherence across clusters.

### Before You Start

1. **Read the monorepo rules** (above) and core spec (`00-kern/SPEC-katalog.md`)
2. **Identify your cluster**: Which service domain does your work belong to?
3. **Check for existing issues**: Someone may be working on the same thing
4. **Open a discussion** (GitHub Discussions) for large changes

### Contribution Types

#### A. Adding Cards to an Existing Cluster

```bash
# 1. Edit the catalog JSON
vim karten-projekt/10-senioren-dienste/katalog-sen.json

# 2. Add a new card object with:
#    - Unique ID: sen-0007 (next sequential)
#    - Number n: 7
#    - Status: draft (for testing)
#    - Picture, word, text in Leichte Sprache
#    - Appropriate tags and flags

# 3. Test the UI
#    - Open karten-senioren.html
#    - Load the updated katalog-sen.json
#    - Verify card displays correctly
#    - Test interactions (select, listen, relations)

# 4. Test the server
curl http://localhost:8080/katalog | jq '.cards[-1]'

# 5. Commit and push to a feature branch
git checkout -b claude/senioren-add-card-sen-0007-{session-id}
git add karten-projekt/10-senioren-dienste/katalog-sen.json
git commit -m "10-senioren-dienste: Add sen-0007 (Medikamente)"
git push -u origin claude/senioren-add-card-sen-0007-{session-id}
```

#### B. Extending Core Format

```bash
# 1. Document the rationale
vim karten-projekt/00-kern/DECISIONS.md

# Add a new decision entry:
# - What field is needed?
# - Which cluster needs it?
# - Is it optional (minor version bump) or breaking (major)?
# - Cluster feedback?

# 2. Update the spec
vim karten-projekt/00-kern/SPEC-katalog.md

# 3. Create a migration example
# If this is a breaking change, provide a tool or guide for clusters to update their catalogs

# 4. Update all existing catalogs
#    to validate against new spec

# 5. Bump format version
# In all katalog-*.json files:
# "version": "0.1" → "0.2"

git checkout -b claude/core-add-metadata-field-{session-id}
git commit -m "00-kern: Add optional metadata field (spec v0.2)"
git push -u origin claude/core-add-metadata-field-{session-id}
```

#### C. Creating a New Cluster

```bash
# 1. Create folder in karten-projekt
mkdir -p karten-projekt/70-your-service

# 2. Create README.md documenting:
#    - Purpose (what service/domain?)
#    - Card list (how many cards, what do they represent?)
#    - Implementation status (Idea/Prototype/MVP)
#    - Blockers (waiting for core? team testing?)

# 3. Create a minimal katalog.json
#    - Use namespace: abbreviated name (e.g., "tour" for travel)
#    - Start with draft status cards
#    - Follow the core format exactly

# 4. Document monorepo compliance
#    - Which core features do you use?
#    - Any custom extensions?
#    - Any extensions for other clusters?

git checkout -b claude/new-cluster-{cluster-name}-{session-id}
git add karten-projekt/70-your-service/
git commit -m "Add 70-{cluster-name} cluster (idea stage)"
git push -u origin claude/new-cluster-{cluster-name}-{session-id}
```

### Code Style

**Python:**
- PEP 8 (flake8 compliant)
- Type hints where useful (but not obsessive)
- Docstrings for functions, not every line
- Comments explain "why," not "what"

**HTML/JS:**
- Vanilla JS, no frameworks
- Semantic HTML (`<button>`, `<nav>`, not `<div>`)
- Accessibility first (aria-labels, keyboard nav, high contrast)
- Comments explain non-obvious logic

**JSON:**
- 2-space indentation
- Keys in English
- Text content in target language (German for senioren-dienste)

**Markdown:**
- Keep lines ≤100 characters where possible
- Use Leichte Sprache principles in user-facing docs

### Testing Expectations

- **Functionality**: Does the feature work as described?
- **Format compliance**: Does JSON validate against `SPEC-katalog.md` v0.1?
- **Backward compatibility**: Does it break existing cards/catalogs? (Usually should not)
- **Accessibility**: Can someone without a mouse or with low vision use it?
- **Paper path**: Can this feature still work offline?

### Pull Request Process

1. **Title format:** `[cluster] Brief description`
   - Examples: `[10-senioren] Add sen-0007 Medikamente card`, `[00-kern] Document extension pattern`

2. **Description:** Include:
   - What problem does this solve?
   - How was it tested?
   - Any breaking changes?
   - Links to related issues/discussions

3. **Branches:** Must start with `claude/` and end with session ID.
   - Format: `claude/{description}-{session-id}`

4. **Review:** Expect feedback on:
   - Monorepo rules compliance
   - Format adherence
   - Offline fallback
   - Accessibility

5. **Merge:** Squash commits before merging (keep history clean)

### Clusters Looking for Contributors

| Cluster | Needed | Contact |
|---------|--------|---------|
| **10-senioren-dienste** | User testing (3–5 elderly participants), UI refinement | Test lead |
| **20-essen-vending** | Logistics modeling, cell design | Model lead |
| **50-digitaler-zwilling** | Real pilot data for calibration | Data scientist |

---

## ❓ FAQ

### General

**Q: Why not use a traditional database?**
A: Paper cards are the database. JSONL is just a machine-readable record of orders. For small services (6 cards, dozens of orders/day), files are simpler, more durable, and audit-friendly. If you scale to millions of orders, migrate to Firestore—the API stays the same.

**Q: Can I use Cardix for my business?**
A: Absolutely! The code is Apache-2.0 licensed (karten-projekt branch). You'll need to:
1. Create your own catalog (card definitions)
2. Set up the server (locally or Cloud Run)
3. Host the HTML UI
4. Handle order routing and fulfillment
5. Integrate your payment/authorization system

**Q: Is this only for German?**
A: Currently, yes. All examples and tools are in German (Leichte Sprache). The catalog format supports any language via the `lang` field, so internationalization is possible—it just requires translation effort and testing with native speakers.

**Q: Can I use Cardix without the server?**
A: Yes! For small use cases:
- **Paper only**: Print cards, let people arrange them on a table. Manually tally selections.
- **Local HTML**: Open `karten-senioren.html` in a browser (double-click it). Load a JSON catalog, select cards, record selections in a notepad.
- **No internet required**: Both above options work completely offline.

The server (`server.py`) is optional. It's useful when you need to log orders remotely or coordinate with multiple access points.

### Technical

**Q: Does the server require any database setup?**
A: No. By default, orders are appended to `bestellungen.jsonl` on the filesystem. For Cloud Run, change the `STORE` environment variable to point to Firestore or Cloud Storage.

**Q: How do I add new fields to cards without breaking old ones?**
A: Use `ext.<cluster>.<field>`. Example:
```json
{
  "id": "sen-0001",
  "word": "Einkaufen",
  "ext": {
    "myapp": {
      "custom_field": "value"
    }
  }
}
```
Your app reads `ext.myapp`; other clusters ignore it.

**Q: Can I use the simulator for real business planning?**
A: **No.** The simulator is for comparative modeling, not forecasting. All numbers (delivery times, failure rates, order frequency) are assumptions. Use it to answer questions like:
- "Should we hire 1 or 2 couriers?" → Run both scenarios, compare
- "Does weather affect wait time much?" → Run with/without rain

Then validate conclusions with real data.

**Q: How do I deploy to production?**
A: Options:
1. **Cloud Run** (recommended): `gcloud run deploy cardix-server --source karten-projekt/10-senioren-dienste`
2. **Docker on a VPS**: Build image, push to registry, deploy with docker-compose
3. **Local/on-premises**: Run `server.py` on a machine, expose via your firewall/VPN

For orders storage:
- Local (testing): JSONL file on disk
- Production: Migrate `STORE` env var to Firestore/Cloud Storage

**Q: Can I modify the HTML UI for my own service?**
A: Yes! The UI is a single file, fully self-contained. Fork it and customize:
- Colors, fonts, layout
- Language (search/replace German text)
- API endpoint (change where it POSTs orders)
- Card grouping (modify the deck filtering)

---

## 🔧 Troubleshooting

### "Module 'json' not found" or Import Errors

**Problem:** Running `server.py` or `sim.py` fails with import errors.

**Solution:**
```bash
# Check Python version
python3 --version  # Must be 3.7+

# Try explicit Python 3
python3 server.py

# If you have multiple Python installations
which python3
/usr/bin/python3 --version
```

**Why:** `import json`, `import http.server` etc. are stdlib in Python 3.7+. If they fail, your Python version is too old or corrupted.

---

### "Cannot read property 'forEach' of undefined" in Browser Console

**Problem:** The HTML UI shows an error after loading.

**Solution:**
1. **Catalog not loaded**: 
   - Click "📂 Katalog öffnen" (Open Catalog)
   - Select `katalog-sen.json` from your device
   
2. **Wrong file format**:
   - Ensure the file is valid JSON (paste into jsonlint.com to validate)
   - Ensure it has the structure: `{ "format": "karten-katalog", "version": "0.1", "cards": [...] }`

3. **CORS issue** (if loading from remote server):
   - Check browser console (F12 → Console tab)
   - If you see `blocked by CORS policy`, the server's `ALLOWED_ORIGIN` doesn't match your domain
   - Fix: `ALLOWED_ORIGIN=https://your-domain.com python3 server.py`

---

### Server Returns 422 (Unprocessable Entity)

**Problem:** Order submission fails with error message.

**Common causes:**

| Error | Solution |
|-------|----------|
| `"kunde muss K-0000 bis K-9999 sein"` | Customer code must be exactly `K-####` (K + 4 digits). E.g., `K-0001`, `K-5678`, not `K-1`, `K-01234`, or `customer-123`. |
| `"unbekannte oder ausgemusterte Karte"` | Card ID doesn't exist in catalog or is marked `retired`. Reload catalog. |
| `"Karte doppelt"` | Same card ID listed twice in order. Remove duplicates. |
| `"{id} und {id2} schliessen sich aus"` | Two cards have `excludes` relation (can't be ordered together). Choose one. |
| `"{id} braucht {id2}"` | A card requires another card. Add the missing card to your order. |

---

### "zu viele Bestellungen, bitte warten" (429 Too Many Requests)

**Problem:** Server rejects order with rate-limit error.

**Cause:** You've submitted 10 orders in the last 60 seconds for the same customer code.

**Solution:**
- Wait 60 seconds and try again
- Use a different customer code if testing multiple orders
- In production, increase `RATE_MAX` in `server.py` if your use case is legitimately high-volume

---

### Orders Not Saving / "bestellungen.jsonl" Not Created

**Problem:** Server accepts orders (returns 201), but no file appears.

**Causes & solutions:**

| Cause | Solution |
|-------|----------|
| Filesystem read-only | Check permissions: `ls -ld karten-projekt/10-senioren-dienste/`. Should be writable by the user running `server.py`. |
| Wrong STORE path | Check `STORE` env var. If not set, default is `./bestellungen.jsonl` (relative to current directory). Use absolute paths: `STORE=/var/data/orders.jsonl python3 server.py`. |
| Cloud Run | Filesystem is ephemeral. Set `STORE` to a Firestore collection or Cloud Storage bucket. |
| Disk full | Check: `df -h`. Free up space. |

**To debug:**
```bash
# Check permissions
touch /path/to/test.txt
ls -la /path/to/test.txt
rm /path/to/test.txt

# Check where server is writing
STORE=/tmp/test.jsonl python3 server.py
# Make an order
curl -X POST http://localhost:8080/bestellung ...
# Check
ls -la /tmp/test.jsonl
cat /tmp/test.jsonl
```

---

### Browser Back Button Loses Card Selection

**Problem:** User selects cards, navigates away, comes back, selections are gone.

**Why:** Selection is stored in browser memory (`new Set()`), not in localStorage.

**Workaround:** This is by design for privacy. If you need persistent selection:
1. Submit order immediately (server records it)
2. Or add localStorage support to `karten-senioren.html` (optional enhancement)

---

### HTML UI Doesn't Read Cards Aloud

**Problem:** Text-to-speech isn't working.

**Causes:**

| Cause | Solution |
|-------|----------|
| Browser doesn't support Web Speech API | Test in Chrome/Edge (best support). Safari/Firefox have partial support. |
| Language not set to German | The UI sets `u.lang = "de-DE"`. Check browser language settings. |
| Speech synthesis disabled | Some systems disable it. Try a different browser. |
| Offline mode | Web Speech API may not work in offline. Reload page. |
| JavaScript error in console | Press F12, check Console tab for errors. Report if script has bugs. |

**Fallback:** Users can still read text visually (font is large) or use OS text-to-speech (Ctrl+Alt+Z on many systems).

---

### Simulator Output Numbers Look Unrealistic

**Problem:** "Average wait time is 2 minutes?" Doesn't match your experience.

**Why:** The simulator is a **model with assumptions**. All numbers must be calibrated to your real operations.

**To improve accuracy:**
1. Run a real pilot (measure actual times, frequencies, failures)
2. Update simulator parameters:
   ```python
   def run(seed, rate_min=12, rain=True, base=1, extra=1, trigger=3, hold=5,
           batch=3, hours=8, p_late=0.10, p_forgot=0.05, p_empty=0.03):
   ```
   - `rate_min`: Adjust to your actual order frequency
   - `p_late`, `p_forgot`, `p_empty`: Update failure rates from pilot
   - `hold`: Adjust to your batching window
3. Re-run scenarios with real parameters

---

## 🗺️ Roadmap

### Phase 1: Foundation (Current)
- ✅ Core format spec v0.1 (SPEC-katalog.md)
- ✅ Server implementation (10-senioren-dienste/server.py)
- ✅ HTML UI prototype (karten-senioren.html)
- ✅ Simulator v0.2 (50-digitaler-zwilling/sim.py)
- 🔄 Real user testing (senioren-dienste with 3–5 participants)

### Phase 2: Validation (Q2 2024)
- 📋 User testing results & card refinement
- 📋 Format v0.1 ratified based on testing feedback
- 📋 QR code integration (L2 level: short URL)
- 📋 Simulator calibration with pilot data

### Phase 3: Scale (Q3–Q4 2024)
- 📋 20-essen-vending pilot (10 cards, delivery trial)
- 📋 Integration with partner care providers
- 📋 Internationalization (non-German languages, Leichte Sprache equivalents)

### Phase 4: Ecosystem (2025+)
- 📋 30-spiele-comics (card games, paper interactions)
- 📋 40-projekt-karten (task management system)
- 📋  60-reise-sprachkarten (travel phrasebook cards)
- 📋 Mobile app integration (native iOS/Android, QR scanning)
- 📋 Analytics dashboard (order patterns, service utilization)

### Not on the Roadmap (Explicit Non-Goals)
- ❌ Payment processing (integrate separately if needed)
- ❌ Video/real-time communication (cards reference, don't replace)
- ❌ AI/ML recommendations (simplicity > complexity)
- ❌ Multi-language UIs (cards are language-specific, that's intentional)

---

## 💬 Support & Community

### Getting Help

**For Implementation Questions:**
- 📖 Read `SPEC-katalog.md` (00-kern)
- 🔍 Check this README's FAQ and Troubleshooting sections
- 💬 Open an issue: https://github.com/svend4/cardix/issues

**For Design/Architecture Questions:**
- 📋 Check `karten-projekt/*/README.md` (cluster-specific guidance)
- 🤔 Start a discussion: https://github.com/svend4/cardix/discussions

**For Bugs:**
- 🐛 Open an issue with:
  - What you tried to do
  - What happened
  - Expected behavior
  - Your environment (Python version, OS, browser)
  - Relevant logs or screenshots

### Community Guidelines

- **Be respectful**: This project serves real people with accessibility needs. Code and comments should reflect that care.
- **Offline-first mindset**: Propose ideas through the lens of "how would this work on paper?"
- **Simplicity first**: Question every dependency and feature. Zero deps > one dep > many deps.
- **No PII**: Never commit, test, or discuss real personal data.

### Finding Help Within the Project

| Need | Resource |
|------|----------|
| Cluster status & progress | `karten-projekt/*/README.md` |
| Core format rules | `karten-projekt/00-kern/SPEC-katalog.md` |
| Design decisions | `karten-projekt/00-kern/DECISIONS.md` |
| Server API details | `karten-projekt/10-senioren-dienste/server.py` (docstring) |
| Simulator parameters | `karten-projekt/50-digitaler-zwilling/sim.py` (function args) |
| Card design guidelines | `karten-projekt/10-senioren-dienste/karten-senioren-prototyp.md` |

---

## 📄 License

**Multiple licenses apply to different parts of this project:**

### Main Repository (branch `main`)
- **GNU Affero General Public License v3.0 (AGPL-3.0)**
- File: `LICENSE` (top-level)
- Applies to: Repository metadata, structure

### Karten-Projekt (branch `karten-projekt`)
- **Apache License 2.0 (Apache-2.0)**
- Files: `karten-projekt/server.py`, `karten-projekt/*/Dockerfile`, code within clusters
- Applies to: All server code, HTML/JS, simulators, catalogs

### Why Two Licenses?

- **AGPL-3.0** ensures the core project structure and ideas remain open to all.
- **Apache-2.0** on implementation makes it easier for organizations to deploy, modify, and commercialize instances of Cardix (as long as they acknowledge the license).

If you use, modify, or deploy Cardix:
1. Keep copies of both licenses
2. Include NOTICE files in distributed binaries
3. For commercial use, consult an AGPL-3.0 / Apache-2.0 specialist

---

## 📞 Final Notes

**Cardix is not a product—it's a philosophy**: Cards are durable, accessible, and work offline. They scale from paper to tablet to simulation. This README is an invitation to rethink how services can be designed around the user's existing tools (paper, voice, hand) rather than forcing them into digital-only interactions.

**Key Takeaways:**
- 🎯 One card format, multiple interfaces (paper, web, QR, simulator)
- 🔐 Privacy built-in: no PII on cards
- 📄 Offline-first: works without internet
- 🛠️ Zero dependencies: pure Python 3 stdlib
- 🤝 Monorepo pattern: shared core, independent clusters
- ♿ Accessibility first: Leichte Sprache, large fonts, voice

**Start here:**
1. Clone: `git clone https://github.com/svend4/cardix.git && git checkout karten-projekt`
2. Run: `cd karten-projekt/10-senioren-dienste && python3 server.py`
3. Explore: Open `karten-senioren.html` in a browser
4. Contribute: Follow the contributing guide to extend or improve

---

**Last updated:** December 2024  
**Repository:** https://github.com/svend4/cardix  
**Documentation version:** 1.0

# Clearance

### Know if a robot fits before you buy it.

> Walk your room with an ordinary iPhone. Clearance turns the walk into a measured digital twin (1.0 cm median error against a tape measure). It then tests every robot that could do the job against your real aisles, doors and foot traffic, and code gives each robot a verdict. NVIDIA Nemotron investigates every failure and writes a report in which every number is fact-checked.


![NVIDIA Nemotron](https://img.shields.io/badge/NVIDIA-Nemotron-76B900?logo=nvidia&logoColor=white)
![Nebius Token Factory](https://img.shields.io/badge/Nebius-Token_Factory-052B42)
![Tavily](https://img.shields.io/badge/Tavily-Search_%2B_Extract-1A73E8)
![License](https://img.shields.io/badge/license-Apache--2.0-blue)
![Version](https://img.shields.io/badge/version-0.1.0-informational)

| | |
|---|---|
| 📄 **Sample report** | [`docs/onsite_clearance_report.md`](docs/onsite_clearance_report.md): a real café, a real scan, real verdicts |
| 🔬 **Proof of live AI** | [`docs/PROOF.md`](docs/PROOF.md): 90 live Nemotron calls, 0 failed |

## At a glance

| 1.0 cm | 100% / 99% / 95% | 90 / 0 | 2,700+ |
|:-:|:-:|:-:|:-:|
| median scan error in a real room, iPhone 13 with no LiDAR | DINERBOT T8 success in that room at quiet / normal / peak traffic | live Nemotron calls / failed calls | Python tests, plus 83 web and 94 Swift tests, green in CI |

---

## 1. Project overview

Clearance is an AI site survey for service robots. A café owner scans the room with a phone in about 5 minutes. Clearance builds a measured digital twin of the room and runs thousands of simulated robot missions in it, with people walking past. Every robot on the market that could do the job gets one of three verdicts: **Cleared**, **Cleared with changes** or **Not cleared**. Each verdict names the exact pinch point behind it and the furniture move that would fix it.

It is a working product, not a mock-up. It includes an iPhone scanning app, a web console, a FastAPI backend, a navigation simulator, a Nemotron agent that runs its own experiments, and a fact-checked report. It has been tested in a real room against a tape measure.

## 2. Problem and solution

### The problem

Robots are for sale now. Cafés, hotels, offices and small warehouses are offered delivery robots and AMRs that cost as much as a year of staff time. Whether one works depends on *that* room: aisle widths, turning space, door lips, clutter, and people at peak hours.

Today that answer costs a vendor visit or a paid pilot, and the vendor is the one selling the robot. A small business has no independent way to find out before it pays.

### Who it is for

Owners and operators of cafés, restaurants, hotels, offices and small warehouses, and the integrators who advise them. Homes come next.

### The solution

| Step | What happens |
|---|---|
| 1. **Scan** | The iPhone app records ARKit poses and keyframes, anchored to a floor marker shown on a second phone. Faces are blurred **on the phone** before anything leaves it. Android phones can join as fixed observers that count foot traffic. |
| 2. **Twin** | The server fuses depth (LiDAR, or Depth Anything V2 on phones without LiDAR) into a 2.5 cm occupancy grid with furniture, door thresholds and hazards. |
| 3. **Edit** | The operator confirms the twin, marks the dock, pickup and delivery stops, and runs the check with one click. |
| 4. **Clearance check** | Code filters the robot catalog, checks static fit on three geometry bounds, and runs Monte Carlo navigation with simulated pedestrians. A **Nemotron agent investigates every failure** by running real experiments in the simulator. A layout optimizer searches for furniture moves. |
| 5. **Verdict** | A deterministic rule gives each robot exactly one verdict. Nemotron explains verdicts. **It never sets them.** |
| 6. **Report** | Nemotron writes the narrative around tables rendered by code. A fact-checker verifies every number against its source. |
| 7. **AR replay** | Point the iPhone at the marker and watch the chosen robot drive its mission in your real room. |

**Impact:** a decision that used to need a site visit or a paid pilot now takes a 5-minute scan and about 3 minutes of compute, at about **$0.20 of AI inference per check** (≈ $0.58 for 3 full checks, `docs/PROOF.md`). This avoids five-figure mistakes on robots that cannot turn in the room.

## 3. AI implementation

**Design principle: language models never produce measurements or verdicts.** Code produces every number. AI plans, investigates, explains and writes, and each model has one job.

| AI component | What it does in Clearance | Status |
|---|---|---|
| **Nemotron 3.5 Super VL** (agent) | Runs the **investigation loop**. It forms a hypothesis about why a robot fails, chooses an experiment (fewer people in a zone, a chair moved, a different robot), runs it through simulator tools, reads the result, and decides whether to dig further. Up to 6 experiments per robot. It also reads keyframes for hazards. | **Live** |
| **Nemotron 3 Ultra** | Writes the Clearance Report narrative from the facts pack and the investigation trail. | **Live** |
| **Nemotron 3.5 Lightning** | Turns datasheet text into structured robot specs, with one verbatim quote per field. | **Live** |
| **Tavily Search + Extract** | Finds and reads robot datasheets, public pricing, deployment reviews and safety standards. | **Live** |
| **Depth Anything V2 Small** | Monocular depth on phones without LiDAR, aligned to ARKit feature points to get metric scale. | **Live** |
| **On-device face detection** | Blurs faces on the phone before any frame is saved or uploaded. | **Live** |
| **Cosmos Reason 2** (vLLM) | Optional dedicated scene-hazard model (cables, glass, door swings). | One-command deploy (`infra/nebius/`) |
| **Nebius Token Factory** | OpenAI-compatible inference for every Nemotron call. Model IDs are verified from `GET /v1/models`. | **Live** |

**Example of the agent at work:** in the reference café, the Bear Servi robot succeeded in 75% of runs. Nemotron suspected one chair, moved it in the simulator, and re-ran the batch. Success rose to **100%**, and the report now recommends that move, with the before and after numbers.

### Responsible AI

- **AI cannot invent a verdict.** Verdicts come from a fixed rule with thresholds in `config/sim_defaults.yaml`. The model can only explain them.
- **AI cannot invent a number.** Every number in a report carries a fact tag. A fact-checker rejects any number that does not match its source. Published reports have 0 errors.
- **AI cannot invent a spec.** A catalog value is accepted only if its quote appears verbatim on the source page and contains the number. On the live catalog build, 129 fields passed and 60 were rejected and logged with reasons.
- **Honest uncertainty.** Every result ships as a range across scan error, with its sample size and a Wilson interval. A door lip the scan cannot settle goes to a one-minute ruler check.
- **Privacy by design.** Faces are blurred on the device and raw frames never leave the phone. Published sites hold only twins, blurred images and aggregate traffic ([`docs/PRIVACY.md`](docs/PRIVACY.md)).
- **Works offline.** Without API keys, a deterministic policy drives the same tools, so the product never depends on a model being up.

## 4. Run it locally

**Run it yourself in about 2 minutes, with no keys and no scan needed:**

```bash
pip install -r requirements.txt
cd apps/web && npm ci && npm run build && cd ../..
PYTHONPATH=. python -m uvicorn services.api.main:app --port 8000 --ws-max-size 131072
```

Open http://localhost:8000. The console opens on three reference sites (café, storeroom, corridor) with recorded Clearance checks. Open one, then:

1. Look at the **twin** (the editor shows walls, furniture and stops).
2. Press **Run Clearance check** and watch the robots drive with pedestrians.
3. Open the **report**: hover any number to see its fact chip and source.
4. Open **replay** to watch any episode.

For live AI runs, copy `.env.example` to `.env` and set `NEBIUS_API_KEY` and `TAVILY_API_KEY`.

## 5. Source code and setup

- **Web + API:** see [Run it locally](#4-run-it-locally) above. Python 3.11, Node 24.
- **iPhone app:** CI builds an unsigned `.ipa` on every change. Install it with Sideloadly, or build `apps/ios` with XcodeGen and Xcode 16. See [`apps/ios/README.md`](apps/ios/README.md).
- **Scan a real room:** create a site in the console, open `/screen-marker.html` on a second phone and lay it flat (or print the marker), join with the iPhone app through the site QR code, scan, place the stops and press **Run Clearance check**.
- **Reproduce the AI proof:** `python scripts/release_proof.py --require-provider token_factory --fresh-usage` re-runs the reference checks live and rebuilds `docs/PROOF.md`.
- **Tests:** `pytest` (2,700+), `cd apps/web && npm test` (83), Swift tests in CI (94).

| Path | What |
|---|---|
| `apps/ios` | Swift app: capture, upload, AR replay (`ClearanceKit` unit-tested in CI) |
| `apps/web` | React console, twin editor, Clearance Report, replay, observer page, joystick |
| `services/api` | FastAPI service: sites, captures, twins, checks, live sessions, scoped auth tokens |
| `jobs/recon`, `jobs/semantics`, `jobs/traffic`, `jobs/splat` | Twin building, objects and hazards, foot traffic, Gaussian splats |
| `jobs/sim`, `jobs/optimizer` | Navigation simulator and layout optimizer |
| `agents/` | Nemotron client, orchestrator, investigation loop, report writer, fact-checker, catalog builder |
| `clearance_core` | Shared data contracts, grid I/O, code-decided verdicts |
| `catalog/robots` | 12 real robots, every spec with its source quote |
| `sample_sites` | Reference sites with recorded Clearance checks |
| `infra` | Dockerfiles, Nebius job and endpoint definitions |
| `docs` | Architecture, evaluation, proof, privacy and verification notes |

---

## Measured results

| What | Result | Source |
|---|---|---|
| **Real room, iPhone 13 (no LiDAR)**, scan vs tape measure, 8 distances | **median error 1.0 cm**, p90 3.0 cm, max 4.0 cm | `docs/EVAL.md` |
| **Real-room Clearance check** (5 café robots, 100 episodes per batch, 202 s end to end) | DINERBOT T8 **Cleared**: 100% / 99% / 95% at quiet / normal / peak traffic. Bear Servi **Not cleared**: it needs 0.62 m to turn and the gap is 0.52 m. | `docs/EVAL.md`, `docs/onsite_clearance_report.md` |
| **Verdicts checked by hand in the real room** | Servi gap: scan 52.4–58.8 cm, tape **56 cm** (needs 61.9 cm, so Not cleared is confirmed). T8 gap: scan 43.4–50.6 cm, tape **45 cm** (needs 38.4 cm, so Cleared is confirmed). Cardboard footprints at catalog size agreed: the T8 passed and the Servi could not turn. | `docs/EVAL.md` §2a |
| **Live Nemotron**, 3 full reference checks | 90 calls (39 Super, 51 Ultra), 0 failed, median 2.5 s / 6.9 s per call, about 0.58 USD | `docs/PROOF.md` |
| Nemotron investigation, reference café | moved one chair; Bear Servi success went from 75% to 100% | `docs/EVAL.md` |
| Fact-checked reports | 0 errors in published reports | `docs/EVAL.md` |
| Rendered reference rooms, 60 distances per tier | median 1.2 cm with LiDAR, 0.9 cm camera-only | `docs/GATE.md` |
| Robot catalog | 12 real robots, every numeric spec backed by a verbatim quote | `catalog/README.md` |
| Automated tests | 2,700+ Python, 83 web, 94 Swift, all green in CI | CI |

## Architecture

```mermaid
flowchart LR
    subgraph Devices["📱 On site"]
        IOS["iPhone<br/>ARKit scan · AR replay"]
        OBS["Observer phones<br/>on-device face blur"]
        WEB["Web console<br/>twin editor · report"]
    end

    API{{"Clearance API<br/>FastAPI · scoped tokens"}}

    subgraph Nebius["☁️ Nebius"]
        TF["Token Factory<br/>Nemotron Lightning · Super VL · Ultra"]
        COS["AI Cloud GPU<br/>Cosmos Reason 2 (vLLM)"]
        JOBS["Serverless Jobs<br/>recon · simulation shards"]
        OS[("Object Storage<br/>captures · twins · episodes")]
    end

    TAV["🔎 Tavily<br/>robot specs · market data"]

    IOS --> API
    OBS --> API
    WEB <--> API
    API ==>|live| TF
    API -.->|deploy script| COS
    API -.->|job definitions| JOBS
    API -.->|S3 store| OS
    API ==>|live| TAV
```

Thick arrows run live in every Clearance check. Dotted arrows ship with deploy scripts and run locally by default.

```mermaid
flowchart LR
    A["Capture"] --> B["Depth + fusion"] --> C["2.5 cm occupancy twin"] --> D["Twin editor"]
    D --> E["Feasibility<br/>3 geometry bounds"] --> F["Monte Carlo<br/>with pedestrians"]
    F --> G["Nemotron<br/>investigation loop"] --> H["Layout optimizer"]
    H --> I["Code verdicts"] --> J["Facts pack"] --> K["Clearance Report<br/>fact-checked"] --> L["AR replay"]

    classDef model fill:#76b900,stroke:#4a7a00,color:#fff
    classDef code fill:#1f6feb,stroke:#0b3d91,color:#fff
    class G,K model
    class E,F,I,J code
```

Green steps are AI. Blue steps are deterministic code that decides every number and verdict. Details: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md), contracts in [`clearance_core/schemas.py`](clearance_core/schemas.py) and [`schemas/`](schemas/).

## Scope

Clearance is built for the robots cafés, hotels and warehouses buy today: wheeled service and delivery robots (Class A) and indoor AMRs (Class B) on point-to-point missions on one floor.

## What's next

- **Scan with any phone:** ARCore scanning in the browser, so Android phones can scan too. Android already works as the marker, as an observer and as the console.
- **More robot classes:** cleaning robots, more warehouse AMRs, humanoids.
- **Hosted service** so integrators can qualify a site from one scan, with Cosmos Reason 2 and Serverless Jobs switched on at scale.
- **Homes:** know which home robot fits your living room before it ships.

## Built with AI

Clearance was built fully with AI. **OpenAI Codex** wrote the implementation (iOS app, API, simulator, agents and tests). **Claude Code** handled the final stretch (fixes, CI and documentation), and other AI chat assistants helped with ideas and research along the way. The real-room scan, tape-measure and cardboard-footprint checks were done in person, and every result in this README comes from code and real measurements, not from a model.

## License

Apache-2.0 ([`LICENSE`](LICENSE)). Third-party software and models: [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md). Nemotron and Cosmos models are used under their NVIDIA model licenses.

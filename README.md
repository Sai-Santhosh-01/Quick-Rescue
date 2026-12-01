# Quick Rescue — Agentic Disaster Assessment & Response Command (ISRO DMSP)

A production-grade, competition-grade prototype aligned with the **ISRO Disaster Management Support Programme (DMSP)**, featuring **Live Records Mode** (real-time Open-Meteo rainfall/weather + NASA EONET v3 global natural hazard events), **Simulation Drill Mode** (Velachery / Adyar River Basin, Ennore Coastal Surge, and Mudichur–Tambaram Flash Flood), **Live Camera / UAV Edge Video & WebM Recording**, and an in-browser **API Key & Cloud Settings Manager**.

## Architecture Overview

```mermaid
flowchart LR
    EO["Multi-Temporal & Multisource Ingestion\n(UAV RGB, Cartosat Optical, EOS-04 SAR, HySIS)"] --> Vision["Edge UAV Video + MediaPipe Vision\n(2-5 FPS Throttled + WebM Export)"]
    Vision --> Damage["Damage Assessment\n(intact / minor / severe / destroyed_or_flooded)"]
    Damage --> Georef["3D Pinhole Georeferencing & <=10m MPE\n(Ray-Ground ENU + Haversine vs GCPs)"]
    Georef --> Agents["5-Agent Sequential AI Pipeline\n(Vision -> Damage -> Spatial -> Prioritization -> Resource Commander)"]
    Agents --> Map["Interactive Leaflet + OSM Map\n& Google Maps Directions"]
    Agents --> Export["RFC 7946 GeoJSON & Safe CSV\n+ Firestore / Local Snapshot"]
```

## Google Services Integration (Zero-Bloat)

1. **Gemini API (`@google/genai`)**: Defaults to `gemini-3.8-flash` (`VITE_GEMINI_MODEL`), automatically falls back to `gemini-3.5-flash-lite`, and switches seamlessly to deterministic offline Demo Mode when `VITE_GEMINI_API_KEY` is absent. All calls are mission-hash cached and wrapped in safe try/catch handlers.
2. **Google MediaPipe Tasks Vision (`@mediapipe/tasks-vision`)**: On-device browser object detection (`person`, `car`, `truck`, `boat`) with GPU/CPU delegate telemetry and offline edge-simulation fallback.
3. **Firebase Hosting & Optional Cloud Firestore (`firebase.json`, `src/services/firebaseService.ts`)**: Environment-driven Firebase config with graceful fallback to `localStorage` / in-memory persistence.
4. **Leaflet + OpenStreetMap + Google Maps Directions**: Zero-key OSM tile rendering paired with safe Google Maps Directions deep-links for every rescue allocation (and optional `VITE_GOOGLE_MAPS_API_KEY` awareness).
5. **Google Cloud Run Deployment**: Multi-stage `Dockerfile` + `nginx.conf` listening on port `8080`.

## ISRO Earth Observation (DMSP) Linkage

| Platform / Sensor | Spectral & Spatial Spec | Operational Role in System |
| :--- | :--- | :--- |
| **Tactical Quad-UAV** | RGB (400–700 nm), `0.08–0.10 m` | Edge MediaPipe person/vehicle detection & sub-10m pinhole georeferencing |
| **Cartosat-2S / 3 (IRS)** | PAN (`0.25–0.65 m`) + MX | Pre-event vs. post-event building footprint & road washout change detection |
| **EOS-04 (RISAT-1A)** | C-Band SAR (`5.4 GHz`, `1–3 m`) | All-weather, cloud-penetrating standing water & flood extent extraction |
| **HySIS** | 55 VNIR + 256 SWIR (`30 m`) | Floodwater turbidity, sewage/industrial plume contamination & soil saturation |

## 1-to-1 Requirement Traceability Table

| # | Requirement | Implementation Module(s) | Verification |
| :--- | :--- | :--- | :--- |
| 1 | Multi-temporal & Multisource Ingestion | `src/ingestion/multisourceIngestion.ts`, `src/ui/IngestionPanel.tsx` | Split wipe slider + 4 ISRO EO presets + validated upload |
| 2 | Object Detection (`person`, `vehicle`, `building`, `affected_area`) | `src/vision/mediapipeDetector.ts` | Live MediaPipe + deterministic fallback bboxes |
| 3 | Edge-Optimized Onboard UAV Video Pipeline | `src/vision/videoPipeline.ts`, `src/ui/VideoPipelinePanel.tsx` | 2–5 FPS throttle, telemetry HUD, WebM & PNG export |
| 4 | Damage Assessment (`intact`, `minor`, `severe`, `destroyed_or_flooded`) | `src/vision/damageAssessment.ts` | Severity distribution & $m^2$ area estimates |
| 5 | Real-World Pinhole Georeferencing | `src/georeferencing/georeferencer.ts` | ENU ray-ground intersection (`georeferencer.test.ts`) |
| 6 | <= 10m Mean Positional Error (MPE) | `src/georeferencing/accuracyEvaluator.ts`, `sample_data/ground_truth.json` | Haversine MPE/RMSE/Max PASS badge (`georeferencer.test.ts`) |
| 7 | Geospatial Context Layers | `src/data/chennaiGeospatial.ts` | Chennai roads, density zones, hospitals, shelters, NDRF units |
| 8 | 5-Agent Sequential Orchestration | `src/agents/*.ts`, `src/ui/AgentCommandPanel.tsx` | Strict JSON envelopes (`agents.test.ts`) |
| 9 | Explainable Emergency Resource Planning | `src/agents/resourceCommanderAgent.ts` | Priority justification, assigned units, Google Maps links |
| 10 | Post-Mission Interactive Map | `src/ui/MissionMap.tsx` | Leaflet/OSM layers synced to UAV video frame timeline |
| 11 | GeoJSON & CSV Export | `src/export/exporters.ts`, `src/ui/ExportPanel.tsx` | RFC 7946 GeoJSON + CSV injection neutralization (`exporters.test.ts`) |
| 12 | Security, Testing & WCAG AA Accessibility | `src/utils/security.ts`, `tests/*.test.ts(x)` | `security.test.ts`, `accessibility.test.tsx`, zero hardcoded keys |

## Local Setup & Verification

```bash
cp .env.example .env
npm install
npm run typecheck
npm test
npm run build
npm run dev
```

## Deployment

### Firebase Hosting
```bash
npm run build
npx firebase deploy --only hosting
```

### Google Cloud Run
```bash
gcloud builds submit --tag gcr.io/<PROJECT_ID>/isro-dmsp-disaster-ai
gcloud run deploy isro-dmsp-disaster-ai \
  --image gcr.io/<PROJECT_ID>/isro-dmsp-disaster-ai \
  --platform managed \
  --port 8080 \
  --allow-unauthenticated
```

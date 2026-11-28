<div align="center">
  <img width="560" height="400" alt="image" src="https://github.com/user-attachments/assets/5d71e346-9595-4546-950a-ce790e452878" />

  <h1>AMAN</h1>
  <p><strong>Azerbaijan Mine Action Network</strong></p>
  <p><em>Azad torpaqlara əmin addımlarla.</em></p>
  <img src="https://img.shields.io/badge/Status-Hackathon_MVP-B9432B?style=flat-square" alt="MVP status" />
  <img src="https://img.shields.io/badge/Python-FastAPI-482918?style=flat-square" alt="Python and FastAPI" />
  <img src="https://img.shields.io/badge/AI-Gemini-B9432B?style=flat-square" alt="Gemini" />
  <img src="https://img.shields.io/badge/GIS-Leaflet-482918?style=flat-square" alt="Leaflet" />
  <img src="https://img.shields.io/badge/Language-Azerbaijani-B9432B?style=flat-square" alt="Azerbaijani" />
  <br /><br />
  <img src="public/assets/hero.webp" width="100%" alt="Azad Addım conceptual landscape artwork" />
  <br /><br />
  <a href="#overview">Overview</a> · <a href="#core-capabilities">Capabilities</a> · <a href="#architecture">Architecture</a> · <a href="#getting-started">Getting started</a> · <a href="#demo-walkthrough">Demo</a>
</div>

---

## Overview

**AMAN** is an Azerbaijani-language humanitarian technology prototype designed to support mine risk awareness, incident reporting and informed travel planning in post-conflict regions, with a particular focus on Karabakh and Eastern Zangezur.

The platform brings satellite mapping, spatial algorithms, multimodal AI, voice assistance and offline-capable reporting into a single citizen-facing experience. It aims to make safety information more accessible without replacing professional mine action services or official travel guidance.

> **Prevent. Protect. Educate.** One connected platform, built around human safety.

## The problem

In areas affected by explosive remnants of war, access to reliable safety information can be difficult, particularly in remote locations with limited connectivity. Unverified information, uncertain land status and fragmented reporting channels can complicate informed decisions.

AMAN addresses these challenges through three complementary pillars:

| Prevent | Protect | Educate |
| :--- | :--- | :--- |
| Spatial awareness and journey planning demonstrations | Incident reporting, offline queues and emergency contacts | Azerbaijani-language AI assistance and safety education |

**Important:** This is a hackathon prototype, not an operational mine detection, land clearance, navigation or emergency dispatch system.

## Core capabilities

| Module | Current MVP implementation |
| --- | --- |
| Smart Safety Map | Online Esri satellite imagery, OpenStreetMap street view, regional selection, coordinates and GPS accuracy display |
| Smart Journey | Dijkstra routing on an isolated synthetic approved-road graph; rejects unreachable destinations |
| Smart Geofencing | Simulated proximity alerts, audio and device-dependent vibration |
| Smart Report | Optional photo, location, description, Gemini visual observations, warning-text OCR and safety guidance |
| XARI AI | Azerbaijani text chat, push-to-talk transcription, session context, hybrid retrieval and speech synthesis fallback |
| Safety Academy | Illustrated mine risk education, warning signs and emergency contacts |
| Emergency SOS | Direct telephone links and GPS coordinates; no official dispatch integration |
| Offline Intelligence | Cached application shell, local safety messages, IndexedDB report queue and reconnection-based synchronization |
| Operator Dashboard | Token-protected access to submitted demo incidents and their map locations |

### Smart Report — from observation to review

```mermaid
flowchart LR
    A[Optional image and description] --> B[Location information]
    B --> C[Report submission]
    C --> D[Gemini Vision and OCR]
    D --> E[Safety knowledge retrieval]
    E --> F[(SQLite)]
    F --> G[Operator review interface]
    C -->|Offline| H[IndexedDB queue]
    H -->|Reconnect| C
```

AI outputs are preliminary observations, not definitive identification or safety assessments. Reports remain unverified. Image submission is optional; users must never approach suspicious objects to obtain a photograph. A device's GPS position is not necessarily the location of the observed object.

### XARI — AI Safety Companion

XARI combines general conversational assistance with mine risk education. Its Azerbaijani-inspired visual identity draws on the Xarıbülbül flower.

- Context-aware text conversations and intent-based response routing.
- Hybrid keyword and embedding retrieval, with optional search grounding.
- Gemini audio transcription, Gemini text-to-speech and Edge TTS fallback.
- Local emergency guidance for supported phrases and offline safety messages.

## Architecture

```mermaid
flowchart TD
    U[Citizen interface] --> M[Map and journey demo]
    U --> R[Incident reporting]
    U --> X[XARI assistant]
    U --> E[Safety Academy and SOS]
    U <--> O[Service Worker and IndexedDB]
    R --> F[FastAPI]
    X --> F
    F --> G[Gemini API]
    F --> K[Local knowledge bases]
    F --> T[Edge TTS fallback]
    F --> S[(SQLite reports)]
    S --> F
    F --> P[Token-protected operator interface]
    M --> I[Esri and OpenStreetMap imagery]
```

| Layer | Technology |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, FastAPI, Uvicorn, HTTPX |
| AI | Gemini multimodal generation, embeddings, configurable model fallback |
| Speech | Gemini audio and TTS, Edge TTS |
| Geospatial | Leaflet, Esri World Imagery, OpenStreetMap, Dijkstra |
| Persistence | SQLite, IndexedDB |
| Offline | Service Worker, Cache API, Web App Manifest |

## Getting started

**Prerequisites:** Python, internet access for cloud AI and map tiles, and a Gemini API key. Microphone, camera and location features require browser permissions.

From the extracted project root (Windows PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Set these values in `.env` while retaining the remaining defaults from `.env.example`:

```dotenv
GEMINI_API_KEY=your_gemini_api_key
OPERATOR_TOKEN=your_private_random_token
ENABLE_SEMANTIC=true
ENABLE_SEARCH=false
```

Generate a private operator token using `python -c "import secrets; print(secrets.token_urlsafe(32))"`. Model names, TTS voices and fallback order are configurable in `.env`; verify model availability for your own API account. No Azure credentials are required. Search grounding is disabled by default and may incur usage charges when enabled.

```powershell
.\.venv\Scripts\python.exe -m uvicorn main:app --reload
```

Open **http://localhost:8000/**. Do not open the HTML files directly using `file://` when testing integrated features. Remote deployments require HTTPS for secure browser capabilities.

| Interface | Route |
| --- | --- |
| Home | `/` |
| Smart Map | `/map.html` |
| Incident Reporting | `/report.html` |
| XARI | `/xari.html` |
| Safety Academy | `/academy.html` |
| Operator Dashboard | `/operator.html` |
| API documentation | `/docs` |
| Configuration health | `/api/health` |

## Demo walkthrough

1. Open the home page and explore the real satellite imagery of the pilot region.
2. Launch the isolated Smart Journey simulation. Select two connected nodes, then try the blocked destination to demonstrate fail-closed routing.
3. Run the simulated proximity alert and inspect the emergency contact interface.
4. Submit a test incident using an innocuous image or no image, and inspect the preliminary analysis in the operator dashboard.
5. Ask XARI a general question and a safety-related question in Azerbaijani; test voice input and speech output.
6. Disconnect after the application shell has been cached, save a test report locally, then reconnect and inspect synchronization.

Use synthetic scenarios only. Never use this demonstration to plan travel through potentially contaminated land.

## Repository structure

```text
azad-addim/
├── public/
│   ├── assets/            # Brand and conceptual artwork
│   ├── index.html         # Landing page
│   ├── map.html           # Satellite map and journey simulation
│   ├── report.html        # Incident reporting
│   ├── xari.html          # AI assistant
│   ├── academy.html       # Safety education
│   ├── operator.html      # Demo operator interface
│   ├── common.css
│   ├── common.js
│   ├── map.js
│   ├── offline.js
│   ├── sw.js
│   └── manifest.json
├── main.py                # Application and reporting API
├── xari_service.py        # Conversational AI and speech APIs
├── knowledge.json        # Incident safety knowledge
├── xari_knowledge.json   # Assistant knowledge base
├── requirements.txt
├── .env.example
└── README.md
```

## Validation and limitations

The initial MVP checks covered Python and JavaScript syntax, application import, core page responses, local emergency responses, image-free report submission, duplicate report IDs and operator token enforcement. Live Gemini and TTS calls, browser interactions, GPS, offline behavior and map tile availability still require end-to-end testing.

- Real satellite imagery is not evidence of mine clearance. No authoritative hazard polygons or approved real-world road dataset are included.
- Routing and geofencing are synthetic demonstrations; real-world navigation and background tracking are not implemented.
- Offline satellite tiles, real 3D terrain and automated building damage analysis are outside the current MVP.
- SOS does not automatically contact emergency responders. Local or server storage does not mean an authority has received a report.
- AI outputs and the preliminary knowledge base require specialist validation. Cloud AI may receive submitted photos and audio; avoid sensitive test data.
- Keep `.env`, API keys and incident databases out of version control. Production use requires robust authentication, access controls, rate limiting and data governance.

## Roadmap

| Stage | Direction |
| --- | --- |
| MVP | Integrated citizen interface, AI-assisted reporting and synthetic spatial demonstrations |
| Pilot | Authorized hazard and road data, expert-reviewed content, licensed offline map packages and field-independent validation |
| Future | Native geofencing, official incident and emergency integrations, validated spatial analytics and privacy-preserving deployment |

## Team

**Team Laçın** — AMAN

Built as a humanitarian technology hackathon project with a focus on accessible safety information, responsible AI and Azerbaijani identity.

## References

[ANAMA](https://anama.gov.az/) · [International Mine Action Standards](https://www.mineactionstandards.org/) · [Gemini API](https://ai.google.dev/gemini-api/docs) · [Gemini Speech Generation](https://ai.google.dev/gemini-api/docs/speech-generation) · [FastAPI](https://fastapi.tiangolo.com/) · [Leaflet](https://leafletjs.com/) · [OpenStreetMap](https://www.openstreetmap.org/) · [Edge TTS](https://github.com/rany2/edge-tts)

---

<div align="center">
  <strong>AMAN</strong><br />
  <em>Technology for awareness. Intelligence for protection. Safety for people.</em>
</div>

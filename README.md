<div align="center">

# Botanica AI — Intelligent Plant Care & Identification

**A full-stack botanical companion that transforms a single photograph into a structured taxonomic identification, a leaf health diagnostic, an eight-point care matrix, a persistent watering tracker, and a context-aware AI horticulturist consultation.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-botanica--ai--mu.vercel.app-2D6A4F?style=for-the-badge&logo=vercel&logoColor=white)](https://botanica-ai-mu.vercel.app/)
[![GitHub Repo](https://img.shields.io/badge/GitHub-viochris%2Fbotanica--ai-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/viochris/botanica-ai)
[![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript_7-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Express](https://img.shields.io/badge/Express_4-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![Gemini API](https://img.shields.io/badge/Google_Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](./LICENSE)
[![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/viochris/badge.svg)](https://hub.xerj.org/contributors/viochris)

<br />

<img src="img/02-result-page.png" alt="Botanica AI result page: plant photo, names, family, confidence score, summary, and leaf health diagnostic" width="860" />

<br />

<sub>Identification result view displaying the uploaded photograph, binomial Latin taxonomy, botanical family, model-estimated confidence score, the exact Gemini model that produced the response, and the structured leaf health diagnostic card.</sub>

<br /><br />

**[Live Demo](https://botanica-ai-mu.vercel.app/)** · **[Overview](#overview)** · **[Problem and Solution](#problem-and-solution)** · **[Features](#features)** · **[Screenshots](#screenshots)** · **[Architecture & State Flow](#architecture-and-state-flow)** · **[API Reference](#api-reference)** · **[Getting Started](#getting-started)** · **[Roadmap](#roadmap)**

</div>

---

## Important Notice

* **AI-Generated Guidance and Verification Boundaries:** Every plant identification, botanical family classification, leaf health assessment, disease diagnosis, and care schedule returned for an uploaded photograph is generated dynamically by Google Gemini multimodal models. Although the backend enforces a strict JSON schema and uses an authoritative horticulturist system instruction, large language models can still misclassify visually similar species, overlook early-stage pathogens, or produce incomplete cultural advice when photographs are backlit, blurry, or taken from too far away. Treat all generated output as an informed starting point for observation rather than a guaranteed replacement for a licensed botanist, agricultural extension officer, or experienced plant specialist.
* **Toxicity Information and Pet or Human Safety:** Each care sheet includes explicit boolean toxicity flags and explanatory notes covering dogs, cats, and humans so that households with curious pets or children can pause before placing an unfamiliar plant within reach. Because these toxicity details are AI-generated for live scans rather than queried from a curated veterinary registry such as the ASPCA toxic plant database, they must be treated strictly as informational reminders. If you ever suspect that an animal, child, or adult has chewed or ingested part of a potentially harmful plant, contact a licensed veterinarian, physician, or local poison control center immediately instead of relying on an application result.
* **Photo Processing, Transmission, and Local Storage Privacy:** Whenever you upload an image from your gallery or snap a frame through the in-browser or native camera, the client downscales it on an HTML canvas and transmits the base64 JPEG payload to the Express backend, which forwards it directly to the Google Gemini API for inference. Neither the Express server nor the Vercel serverless deployment writes uploaded photos or chat histories to any server-side database or object store. Plants you choose to save in **My Garden** — including any attached custom data URL — persist strictly inside your own browser's `localStorage` under the `botanica_garden_plants` key and can be removed at any time.

---

## Table of Contents

1. [Overview](#overview)
2. [Problem and Solution](#problem-and-solution)
3. [Features](#features)
4. [Screenshots](#screenshots)
5. [Architecture and State Flow](#architecture-and-state-flow)
6. [Tech Stack](#tech-stack)
7. [Project Structure](#project-structure)
8. [Getting Started](#getting-started)
9. [Configuration](#configuration)
10. [Production Build and Deployment](#production-build-and-deployment)
11. [API Reference](#api-reference)
12. [Security and Privacy](#security-and-privacy)
13. [Design Challenges and Solutions](#design-challenges-and-solutions)
14. [Known Limitations](#known-limitations)
15. [Roadmap](#roadmap)
16. [Troubleshooting](#troubleshooting)
17. [Contributing](#contributing)
18. [License](#license)

---

## Overview

**Botanica AI** is a full-stack web application designed to turn a single plant photograph into a cohesive, readable, and actionable horticultural guide. Rather than presenting users with a dense wall of unformatted AI prose, the application pairs a structured React 19 single-page interface with a hardened Express 4 proxy server that communicates with the Google Gemini API via `@google/genai`. On the client side, the application handles drag-and-drop uploads, live rear/front camera streams, automatic canvas-based image compression, interactive watering schedules, persistent multi-turn chat, and offline potting calculations. On the server side, the Express proxy isolates `GEMINI_API_KEY`, validates every incoming field against explicit allowlists and size caps, applies IP-based rate limiting, enforces strict JSON `responseSchema` contracts, and cascades smoothly across three Gemini models when upstream quota or availability issues occur.

The repository is structured so that the exact same Express application in [`server.ts`](./server.ts) operates seamlessly in two environments: as a Vercel serverless function wrapped by [`api/index.ts`](./api/index.ts) (powering the live demo) and as a standalone Node.js server that mounts Vite's middleware during local development or serves the compiled `dist/` bundle in production. Because saved gardens and chat transcripts live entirely on the client, visitors can explore the six sample plant presets, the watering tracker, and every tool inside Care Guides immediately without creating an account or provisioning an API key.

### Project Summary

| Aspect | Specification |
|---|---|
| **Application Type** | Full-stack web application combining a React 19 single-page frontend with an Express 4 API proxy |
| **Core Capabilities** | Multimodal plant identification, leaf health and pathology diagnostics, 8-point care matrix, `localStorage` watering tracker, context-aware AI horticulturist chat (`Dr. Flora`), potting-soil volume calculator, seasonal calendar, and leaf symptom troubleshooter |
| **AI Integration** | Google Gemini via `@google/genai` (`^2.32.0`) using strict JSON `responseSchema`, custom horticultural system instructions, and cascaded fallback across three models |
| **Languages** | TypeScript (`^7.0.2`) across both frontend components and backend Express routes |
| **Data Persistence** | Browser-only persistence via `localStorage` (`botanica_garden_plants`); zero server-side databases, cookies, or user accounts required |
| **Deployment Topology** | Live demo hosted on Vercel (`vercel.json` rewrites `/api/*` to `api/index.ts`); also supports standalone Node.js hosting (`npm run build && npm start`) |
| **Project Status** | Version `1.0.0`, portfolio project maintained by [@viochris](https://github.com/viochris) |

For the engineering rationale behind the proxy architecture, fallback model ordering, canvas compression, validation headroom math, and Markdown XSS sanitization, see [Design Challenges and Solutions](#design-challenges-and-solutions).

---

## Problem and Solution

Looking after indoor foliage, balcony herbs, and patio specimens requires juggling accurate species identification, window orientation, drying intervals, soil aeration, humidity targets, and pet safety. When any single piece of that puzzle is missing or buried across generic care blogs, even attentive beginners end up guessing. Botanica AI was built around the practical gaps below so that every stage—from first photo to ongoing weekly care—lives inside one calm, structured workflow.

| Problem | How Botanica AI Solves It |
|---|---|
| **Unknown species block accurate care.** Many plant owners receive a gift or inherit a houseplant without knowing its botanical name, which makes searching for species-specific light, soil, or watering advice unreliable. | Uploading a photo or capturing one with the camera triggers multimodal analysis that returns the common name, Latin binomial scientific name, botanical family, an engaging habitat summary, and a model-estimated confidence score between `1` and `100`. |
| **Care advice is scattered across dozens of blogs.** Light exposure, watering frequency, soil recipe, pH preference, temperature thresholds, humidity, fertilization, and repotting guidance are rarely unified in one consistent format. | Every identification renders a clean **8-point care matrix** on a single result view—plus common pests, propagation methods, and botanical trivia—formatted into scannable cards with tabular numbers and optional clipboard sharing or print output. |
| **Stress symptoms are caught too late.** Yellowing lower leaves, crispy brown margins, spider mite webbing, or fungal lesions are often dismissed until the root system is already compromised. | A dedicated **Leaf Health Focus** toggle directs the prompt toward pathology, producing a structured diagnostic card containing the overall health status, observable symptoms, likely botanical cause, and an actionable organic-first treatment plan. |
| **Pet and household toxicity risks are easy to miss.** Popular houseplants such as Monstera and Peace Lily contain compounds that irritate cats, dogs, or children if chewed. | Every result prominently displays individual safety flags for **dogs**, **cats**, and **humans**, paired with a concise explanation of the specific risk and an always-visible disclaimer reminding owners to consult professionals in an emergency. |
| **Watering schedules drift out of sync.** Plants in the same room dry out at completely different rates depending on leaf thickness, root volume, and pot material. | **My Garden** persists each saved plant with its recommended watering interval, calculates exact overdue or remaining days dynamically, supports search and filtering, and provides a targeted **Water All Due** button that skips hydrated plants. |
| **Static care sheets cannot answer follow-up questions.** Real-world issues like sudden leaf drop after moving apartments or winter dormancy adjustments require conversational context. | **Dr. Flora**, a multi-turn AI horticulturist chat, lifts conversation state across tabs and automatically receives the full active plant's taxonomy and health assessment so follow-up answers stay directly relevant to your specimen. |
| **Potting soil mixes and seasonal shifts rely on guesswork.** Estimating how many liters of potting mix, orchid bark, perlite, and worm castings to combine for a given pot size is tedious to calculate manually. | **Care Guides** includes an interactive potting-soil volume calculator with real-time amendment breakdowns, a four-season horticultural checklist, and a quick-reference leaf symptom troubleshooter—all functioning instantly without API calls. |

### Design Goals

* **Structured Clarity Over Walls of Text:** Rather than dumping long paragraphs of model output into a single box, Botanica AI parses every identification against a strict schema and maps each field into a predictable visual card hierarchy using `Playfair Display` headings, `Plus Jakarta Sans` body text, and `JetBrains Mono` tabular numerals.
* **Security and Cost Hygiene by Construction:** The browser never receives `GEMINI_API_KEY` and never selects arbitrary model identifiers. Every API endpoint applies explicit payload validation, strict MIME-type and character allowlists, IP-based rate limiting, generic error responses, and DOMPurify sanitization before rendered Markdown enters the DOM.
* **Graceful Resilience Under Free-Tier Limits:** Public portfolio deployments frequently encounter rate limits or temporary model overloads. Cascading across three Gemini models ensures requests recover automatically whenever possible, while exposing the real `modelUsed` keeps the interface completely transparent about which model answered.
* **Comfortable Mobile Ergonomics:** Because plant photos are usually taken while standing next to a windowsill or garden bed, the layout adapts cleanly down to phone screens with a thumb-zone `BottomNav`, a sticky mobile action bar inside `PlantResultView`, `44px+` touch targets, and automatic fallback to native device camera dialogs when live webcam permissions are restricted.

---

## Features

### 1. Multimodal Plant Identification (`PlantScanner.tsx`)

* **Flexible Photo Capture and Upload Pipeline:** Users can drag and drop an image directly onto the dropzone, open the system file picker, launch a live in-browser camera stream via `navigator.mediaDevices.getUserMedia` (preferring `facingMode: 'environment'` on phones and automatically falling back to standard front/laptop webcams), or drop cleanly into the native mobile camera dialog (`capture="environment"`) whenever live stream access is unavailable or denied. All `MediaStream` tracks are explicitly stopped inside a `useEffect` cleanup hook when the scanner unmounts so the camera hardware indicator never lingers after leaving the tab.
* **Analysis Focus Toggle and Context Headroom:** A segmented switch lets users choose between **Full Identification** and **Leaf Health Focus**. When *Leaf Health Focus* is active, the client prepends a 97-character pathology directive telling Gemini to prioritize spotting diseases, pest damage, and corrective treatment. Because the optional notes input enforces `maxLength={380}` in the browser, the combined prompt never exceeds the server's strict `500`-character `userNotes` limit—avoiding unexpected `400` validation errors on longer descriptions.
* **Client-Side Canvas Compression:** Before any upload reaches `/api/identify`, an internal `resizeImage()` helper draws the photograph onto an offscreen HTML canvas, scales the longest edge down to at most `1024 px` while preserving aspect ratio, and re-encodes the output as JPEG at quality `0.8`. This keeps requests snappy on mobile connections, avoids hitting Vercel's ~4.5 MB serverless body limit, and reduces the footprint when users save photographed specimens into `localStorage`.
* **Six One-Click Sample Botanical Presets:** Visitors who want to evaluate the interface without a photo or a configured `GEMINI_API_KEY` can tap any of six curated presets defined in [`src/data/samplePlants.ts`](./src/data/samplePlants.ts): **Monstera Deliciosa**, **Fiddle Leaf Fig**, **Snake Plant (Sansevieria)**, **Peace Lily**, **English Lavender**, and **Cherry Tomato**. Presets populate the exact same `PlantResultView` layout and hand off seamlessly to **My Garden** and **Dr. Flora**, while displaying an explicit `Sample data (not AI-analyzed)` label so they are never confused with live inference.

### 2. Leaf Health Diagnostic & 8-Point Care Matrix (`PlantResultView.tsx`)

* **Dedicated Health & Pathology Assessment Card:** Every result opens with a color-coded health banner categorizing the specimen as `healthy`, `needs_attention`, `diseased`, or `pest_infested`. Beneath the status badge, a three-column layout separates **Observed Symptoms** (bulleted physical indicators such as chlorosis or tip burn), **Botanical Diagnosis** (likely physiological or pathogenic cause), and **Recommended Treatment** (concrete remediation steps emphasizing gentle, organic-first practices before harsher interventions).
* **Complete Eight-Point Care Matrix:** Directly below the health card, eight structured panels translate botanical requirements into practical household instructions:
  1. **Sunlight (`01 · Light Exposure`):** Light classification, recommended daily hours, ideal window placement, and warning signs for improper exposure.
  2. **Watering (`02 · Hydration Schedule`):** Natural-language frequency, numeric `daysInterval` driving **My Garden** reminders, soil moisture testing method, water sensitivity notes, and seasonal adjustments.
  3. **Soil & Substrate (`03 · Substrate & Drainage`):** Texture classification, target pH range, recommended potting blend recipe, and drainage requirements.
  4. **Temperature (`04 · Temperature`):** Comfortable growing range, minimum safe threshold, and a clear boolean indicator for frost hardiness.
  5. **Humidity (`05 · Humidity`):** Qualitative humidity tier, percentage band, and practical misting or humidifier advice.
  6. **Fertilization (`06 · Feeding & Nutrients`):** Application cadence, NPK ratio in monospace numerals, and dormant-season feeding precautions.
  7. **Repotting & Pruning (`07 · Repotting & Pruning`):** Repotting interval, ideal season for root disturbance, and practical pruning instructions.
  8. **Toxicity & Safety (`08 · Toxicity & Safety`):** Explicit safety indicators for **dogs**, **cats**, and **humans**, alongside detailed toxicity notes covering sap irritation or ingestion risks.
* **Botanical Extras, Sharing, and Print Support:** Three closing cards cover **Propagation Methods**, **Pests & Pathogens to Monitor**, and **Botanical Heritage & Trivia**. Top action controls let users copy a formatted summary to the clipboard (**Share**), invoke the browser print dialog (**Print**), save directly to **My Garden** with duplicate-name detection (`isAlreadySaved`), or jump straight into **Dr. Flora** with the current plant locked as active context.

### 3. My Garden — Persistent Watering Tracker (`MyGarden.tsx`)

* **Dynamic Hydration Countdown and Urgency States:** For every saved plant, `getWaterStatus()` compares the current timestamp against `lastWatered` and `waterIntervalDays` using `Math.floor((now - last) / 86400000)`. Plants with `daysRemaining <= 0` receive a prominent amber **Water Due** card showing `Due today` or `<N>d overdue`; plants due in exactly one day show a sky-blue **Tomorrow** status; and recently watered plants display an emerald **Hydrated** state with the remaining countdown.
* **Selective Bulk Watering (`Water All Due`):** Whenever one or more specimens are due or overdue, a **Water All Due** button displays the exact count of thirsty plants. Clicking it updates *only* the specimens whose `waterIntervalDays - daysSinceWatered <= 0`, deliberately leaving already-hydrated plants untouched so watering cycles remain accurate across mixed collections.
* **Instant Search, Filtering, and Persistent Storage:** Users can search live across nicknames, common names, and scientific names, or narrow the grid via three segmented filters (**All Plants**, **Needs Water**, and **Thriving**). All changes persist automatically to `localStorage` (`botanica_garden_plants`). If a browser's storage quota fills up—for instance, after saving many high-resolution custom photos—`App.tsx` catches the exception and surfaces a dismissible rose warning banner instead of silently losing data.
* **Immediate First-Visit Experience:** On a clean browser profile with no saved entry in `localStorage`, the app seeds two demo plants (**Living Room Monstera** and **Hallway Snake Plant** with staggered `lastWatered` dates) so first-time visitors immediately see both a hydrated card and an overdue reminder in action without needing to scan anything first.

### 4. Dr. Flora — AI Botanist Chat (`BotanistChat.tsx`)

* **Lifted Multi-Turn State Across Tabs:** Because `chatMessages` and `chatPlantContext` live in `App.tsx` rather than inside `BotanistChat.tsx`, users can freely switch back to **My Garden**, **Care Guides**, or **Plant Scanner** to double-check a care sheet without wiping their active conversation thread. The chat auto-scrolls smoothly on each new turn, supports `Enter` to send and `Shift+Enter` for line breaks, includes one-click copy buttons on every reply, and provides a trash button to reset history cleanly.
* **Automatic Plant Context Injection:** Whenever a user finishes a scan, selects a sample preset, or clicks **Care Guide** on a plant inside **My Garden**, `App.tsx` sets `chatPlantContext` to that full `PlantIdentificationData` object. A dismissible banner inside **Dr. Flora** confirms which specimen the consultation is focused on, and the backend extracts `commonName`, `scientificName`, `family`, and `healthAssessment` (`status`, `conditionTitle`, `diagnosis`) into the Gemini `systemInstruction` so responses stay anchored to that exact plant.
* **Selectable Model Modes and Payload Windowing:** A three-way selector lets users choose between **Flash Lite (Fast)** (`gemini-3.1-flash-lite`), **3.8 Flash (Standard)** (`gemini-3.8-flash`), and **Argon (Complex)** (`gemini-4-argon`), mapping directly to `taskComplexity` values (`fast`, `general`, `complex`). Before sending a request, the client slices history to the 30 most recent messages and trims each turn to `4000` characters, guaranteeing long sessions always respect the server's validation limits.
* **Sanitized GFM Markdown Rendering:** Assistant replies are parsed into HTML using `marked` (`async: false`, `breaks: true`, `gfm: true`) so bullet lists, bold warnings, numbered steps, code blocks, blockquotes, and links render cleanly with custom `.botanist-markdown` typography defined in [`src/index.css`](./src/index.css). Because `marked` does not sanitize untrusted strings by itself, every output passes through `DOMPurify.sanitize(rawHtml, { USE_PROFILES: { html: true } })` before reaching `dangerouslySetInnerHTML`, neutralizing scripts, inline event handlers, and unsafe `javascript:` URLs.

### 5. Care Guides & Interactive Tools (`CareGuides.tsx`)

* **Potting Soil & Amendment Calculator:** A responsive range slider lets users pick pot diameters from `4"` to `20"` and switch between four horticultural soil profiles: **Aroid / Monstera** (40% organic, 30% bark, 20% perlite, 10% castings), **Succulent & Cactus** (30% organic, 10% bark, 50% perlite, 10% castings), **Tropical Foliage** (55% organic, 15% bark, 20% perlite, 10% castings), and **Edible Herb / Veg** (60% organic, 10% bark, 15% perlite, 15% castings). Pot volume is estimated in liters using a cylindrical approximation assuming standard pot height `h = 0.9 × diameter`, updating proportional progress bars in real time.
* **Seasonal Horticultural Calendar:** Four tabbed cards organize essential recurring maintenance across **Spring** (repotting, fertilizer reintroduction, dust wiping), **Summer** (hydration diligence, midday sun protection, spider mite scouting), **Autumn** (bringing outdoor pots indoors before `12°C`, tapering nitrogen, reducing watering by 30–40%), and **Winter** (guarding against root rot in cold damp soil, avoiding forced-air vents, supplementing humidity and rotating weekly).
* **Rapid Leaf Symptom Troubleshooter:** A curated offline diagnostic table maps five high-frequency indoor plant issues—yellowing lower leaves with mushy stems, drooping foliage in bone-dry soil, crispy brown leaf margins, leggy etiolated stems, and fine silky webbing—directly to their underlying physiological causes and immediate organic-first remedies.

---

## Screenshots

<div align="center">

### Demo Input Photo

<img src="img/01-demo-input-photo.jpg" alt="Aloe vera photo uploaded to the scanner for the demo" width="420" />

<br />

<sub>Source photograph uploaded to the plant scanner to produce the identification and health diagnostic result shown at the top of this README.</sub>

</div>

<br />

### My Garden & Dr. Flora

| My Garden | Dr. Flora Chat |
|:---:|:---:|
| ![My Garden with watering status, search, filters, and the Water All Due button](img/03-my-garden.png) | ![Dr. Flora chat with model selector and plant focus badge](img/04-dr-flora-chat.png) |
| Saved plant collection displaying dynamic watering countdowns, overdue badges, live search, status filters, and the selective **Water All Due** action. | Multi-turn AI horticulturist chat actively focused on the scanned specimen, featuring Fast, Standard, and Complex model modes alongside sanitized Markdown formatting. |

---

## Architecture and State Flow

### System Architecture

```mermaid
flowchart LR
    subgraph Browser["Browser (Client)"]
        UI["React 19 SPA<br/>(Vite + Tailwind v4)"]
        LS[("localStorage<br/>botanica_garden_plants")]
        UI <--> LS
    end

    subgraph Server["Express 4 API Proxy (Node / Vercel)"]
        API["server.ts / api/index.ts<br/>12 MB JSON limit · trust proxy"]
        GUARD["Rate Limiter (20 req / 15m)<br/>& Input Validation"]
        ROUTER["Model Allowlist &<br/>Cascaded Fallback Router"]
        API --> GUARD --> ROUTER
    end

    UI -->|"POST /api/identify · POST /api/chat"| API
    ROUTER -->|"generateContent + JSON Schema"| GEM["Google Gemini API"]
```

Every AI call flows strictly through the Express backend proxy (`server.ts` locally/Node, or re-exported by `api/index.ts` on Vercel). Because the React bundle never calls Google's SDK or reads `GEMINI_API_KEY`, the API key cannot be inspected in DevTools, scraped from JavaScript chunks, or abused directly outside the server's rate-limiting and validation boundary.

### Component & Interactive State Flow

```mermaid
flowchart TB
    App["App.tsx<br/>activeTab · currentResult · chatMessages<br/>chatPlantContext · gardenPlants · storageWarning"]
    Header["Header.tsx<br/>Desktop Nav, Garden Badge & Quick Scan"]
    Bottom["BottomNav.tsx<br/>Mobile Thumb-Zone Tabs"]
    Scanner["PlantScanner.tsx<br/>Upload, Camera, 1024px Resize & 6 Presets"]
    Result["PlantResultView.tsx<br/>Taxonomy, Health Card, 8-Point Matrix"]
    Garden["MyGarden.tsx<br/>Search, Filters & Watering Tracker"]
    Chat["BotanistChat.tsx<br/>Dr. Flora · Model Modes · DOMPurify"]
    Guides["CareGuides.tsx<br/>Soil Calculator, Calendar & Troubleshooter"]
    Illust["PlantIllustration.tsx<br/>SVG Botanical Specimens"]

    App --> Header
    App --> Bottom
    App --> Scanner
    App --> Result
    App --> Garden
    App --> Chat
    App --> Guides

    Scanner -->|"onScanComplete / onSelectSamplePreset"| App
    Result -->|"onAddToGarden / onAskBotanist / onScanAnother"| App
    Garden -->|"onWaterPlant / onWaterAll / onRemovePlant"| App
    Garden -->|"onViewPlantDetails"| App
    Chat -->|"setMessages / onClearPlantContext"| App
    Header -->|"setActiveTab / onQuickScanClick"| App
    Bottom -->|"setActiveTab"| App

    Scanner --> Illust
    Result --> Illust
    Garden --> Illust
```

`App.tsx` acts as the single coordinator for cross-tab state: `activeTab` controls which view mounts, `currentResult` keeps the latest identification or selected preset visible even after checking **My Garden**, `gardenPlants` synchronizes bidirectionally with `localStorage`, and `chatMessages` plus `chatPlantContext` preserve **Dr. Flora** conversations seamlessly across navigation. Whenever a user completes a scan, taps a preset, or opens a saved plant's care sheet, both `currentResult` and `chatPlantContext` update together so the user can transition directly into a contextual consultation in one click.

### Scan & Model Fallback Lifecycle

```mermaid
sequenceDiagram
    actor User
    participant Client as PlantScanner.tsx
    participant Server as server.ts (/api/identify)
    participant Gemini as Google Gemini API
    participant Result as PlantResultView.tsx

    User->>Client: Upload or capture plant photo
    Client->>Client: Resize on canvas (max 1024px JPEG, q=0.8)
    Client->>Server: POST /api/identify (imageBase64, mimeType, userNotes)
    Server->>Server: Rate limit (20/15m) & validate size/MIME/notes
    Server->>Gemini: Try gemini-3.1-flash-lite with responseSchema
    alt Quota or transient error on Flash Lite
        Gemini-->>Server: Error response
        Server->>Gemini: Fallback to gemini-3.8-flash
        alt Still unavailable on 3.8 Flash
            Gemini-->>Server: Error response
            Server->>Gemini: Fallback to gemini-4-argon
        end
    end
    Gemini-->>Server: Structured PlantIdentificationData JSON
    Server-->>Client: 200 OK (success, data, modelUsed)
    Client->>Result: Render taxonomy, health & 8-point care matrix
    User->>Result: Save to My Garden or Ask Dr. Flora
```

### Model Routing & Fallback Rules

Both endpoints iterate through a prioritized list of Gemini models inside a `try / catch` loop, moving to the next candidate only if the previous call throws an error (such as quota exhaustion, temporary overload, or regional unavailability). Every successful response returns the exact `modelUsed` string that produced it so the frontend can display transparent attribution.

| Endpoint | Client Selection | Actual Fallback Order |
|---|---|---|
| `POST /api/identify` | Fixed sequence designed to keep latency low and maximize free-tier quota headroom | `gemini-3.1-flash-lite` → `gemini-3.8-flash` → `gemini-4-argon` |
| `POST /api/chat` | **Flash Lite (Fast)** (`gemini-3.1-flash-lite`), **3.8 Flash (Standard)** (`gemini-3.8-flash`), or **Argon (Complex)** (`gemini-4-argon`) via model selector and `taskComplexity` | `[targetModel, 'gemini-3.1-flash-lite', 'gemini-3.8-flash']` (deduplicated) |

---

## Tech Stack

| Category | Technology | Version | Purpose |
|---|---|---|---|
| **UI Framework** | [React](https://react.dev/) | `^19.0.1` | Component architecture, lifted cross-tab state, camera lifecycle cleanup, and responsive views |
| **Language** | [TypeScript](https://www.typescriptlang.org/) | `^7.0.2` | End-to-end static typing shared across `src/types.ts`, React components, and `server.ts` |
| **Styling** | [Tailwind CSS](https://tailwindcss.com/) | `^4.3.3` | Utility-first layout via `@tailwindcss/vite`, paired with custom typography and `.botanist-markdown` rules |
| **Icons** | [Lucide React](https://lucide.dev/) | `^0.546.0` | Consistent monoline iconography for navigation, health banners, and the 8-point care matrix |
| **Markdown & Safety** | [`marked`](https://marked.js.org/) / [`DOMPurify`](https://github.com/cure53/DOMPurify) | `^18.1.2` / `^3.4.17` | Converts Dr. Flora's GFM replies to HTML and sanitizes output before DOM insertion |
| **Backend Server** | [Express](https://expressjs.com/) | `^4.21.2` | Secure API proxy, request validation, static `dist/` hosting, and Vercel serverless export |
| **AI SDK** | [`@google/genai`](https://www.npmjs.com/package/@google/genai) | `^2.32.0` | Calls Gemini `generateContent` with multimodal `inlineData`, `systemInstruction`, and JSON `responseSchema` |
| **Rate Limiting** | [`express-rate-limit`](https://www.npmjs.com/package/express-rate-limit) | `^8.7.2` | Throttles `/api/identify` and `/api/chat` to `20` requests per `15` minutes per client IP |
| **Build & Dev Tooling** | [Vite](https://vite.dev/) / [esbuild](https://esbuild.github.io/) / [`tsx`](https://github.com/privatenumber/tsx) | `^8.3.0` / `^0.28.0` / `^4.21.0` | Fast HMR dev server, client asset bundling, server ESM bundling, and TypeScript execution |
| **Env & Cross-OS** | [`dotenv`](https://www.npmjs.com/package/dotenv) / [`cross-env`](https://www.npmjs.com/package/cross-env) | `^17.2.3` / `^10.1.0` | Loads `.env.local` with `.env` fallback and sets `NODE_ENV=production` reliably on Windows, macOS, and Linux |

---

## Project Structure

```text
botanica-ai/
├── api/
│   └── index.ts                  # Vercel serverless entry point re-exporting the Express app
├── public/
│   └── assets/                   # Static public assets served at build/runtime
├── src/
│   ├── components/
│   │   ├── Header.tsx            # Sticky desktop navigation bar, garden count badge & quick-scan button
│   │   ├── BottomNav.tsx         # Mobile thumb-zone bottom navigation bar (4 tabs)
│   │   ├── PlantScanner.tsx      # Dropzone, live camera stream, canvas 1024px resizer & 6 sample presets
│   │   ├── PlantResultView.tsx   # Taxonomy hero, health diagnostic card, 8-point care matrix & share/print
│   │   ├── PlantIllustration.tsx # Custom SVG botanical illustrations for presets and placeholders
│   │   ├── MyGarden.tsx          # Watering countdown cards, search, filters & selective Water All Due
│   │   ├── BotanistChat.tsx      # Dr. Flora multi-turn chat, model selector & DOMPurify Markdown rendering
│   │   └── CareGuides.tsx        # Potting-soil calculator, seasonal calendar & symptom troubleshooter
│   ├── data/
│   │   └── samplePlants.ts       # Six curated sample plant presets usable without an API key
│   ├── App.tsx                   # Root state coordinator, tab routing, localStorage sync & warning banner
│   ├── types.ts                  # Shared TypeScript interfaces (PlantIdentificationData, SavedGardenPlant, etc.)
│   ├── main.tsx                  # React 19 entry point
│   └── index.css                 # Tailwind v4 import, Google Font classes & .botanist-markdown styling
├── server.ts                     # Express proxy: /api/identify, /api/chat, /api/health & Vite/static serving
├── vercel.json                   # Vercel rewrite rules mapping /api/(.*) -> /api/index
├── vite.config.ts                # Vite + React + Tailwind v4 plugin configuration
├── tsconfig.json                 # TypeScript compiler configuration
├── package.json                  # Dependencies and npm scripts
├── bun.lock                      # Lockfile (compatible with bun install)
├── metadata.json                 # App metadata and camera permission descriptor
├── .env.example                  # Environment variable template (safe to commit)
├── LICENSE                       # MIT License
└── README.md
```

---

## Getting Started

### Prerequisites

* **[Node.js](https://nodejs.org/) `20.19+` or `22.12+`:** Required for Vite 8 and modern ESM compatibility. Standard `npm` comes bundled with Node.js, and the repository also includes `bun.lock` if you prefer installing dependencies with `bun install`.
* **Google Gemini API Key:** Live photo scans and **Dr. Flora** chat require a valid key obtained from [Google AI Studio](https://ai.google.dev/). Keep this key strictly in your local `.env.local` file or your hosting platform's secret environment manager—never commit it to Git.

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/viochris/botanica-ai.git
cd botanica-ai

# 2. Install dependencies
npm install

# 3. Create your local environment file from the template
cp .env.example .env.local

# 4. Open .env.local and configure your key
#    GEMINI_API_KEY="your_actual_gemini_api_key_here"

# 5. Start the full-stack development server
npm run dev
```

Once the server prints `Botanica AI server running at http://0.0.0.0:3000`, open **http://localhost:3000** in your browser. In development mode, [`server.ts`](./server.ts) dynamically imports Vite and mounts its middleware directly inside Express, so a single terminal command serves both the hot-reloading React frontend and the `/api/*` backend routes on the same origin without CORS headaches.

> **Exploring Without an API Key:** You do not need a `GEMINI_API_KEY` to inspect the interface or test core workflows. All six sample plant presets, the complete **My Garden** watering tracker (including adding/removing/watering plants and persistence across reloads), and every calculator and guide inside **Care Guides** operate purely in the browser. Only `/api/identify` and `/api/chat` require the key; when absent, those routes return a clear `503` response and print a startup warning in the server console.

---

## Configuration

Environment variables are loaded by `dotenv` in [`server.ts`](./server.ts) using explicit precedence: `.env.local` is read first, then `.env` fills in any unset keys, and real environment variables injected by your operating system or hosting provider always take highest priority over local files.

| Variable | Required | Default | Description |
|---|---|---|---|
| `GEMINI_API_KEY` | Yes (for live scan & chat) | none | Server-only Google Gemini API key passed to `new GoogleGenAI({ apiKey })`. When omitted, the server starts normally so offline tabs still work, while `/api/identify` and `/api/chat` return HTTP `503`. |
| `PORT` | No | `3000` | TCP port used when running `server.ts` as a standalone Node.js process (`npm run dev` or `npm start`). Override per session with `PORT=3001 npm run dev`. |
| `NODE_ENV` | No | unset | Determines whether `server.ts` mounts Vite's development middleware or serves prebuilt static files from `dist/`. The `npm start` script sets `NODE_ENV=production` automatically via `cross-env`. |
| `APP_URL` | No | none | Included inside `.env.example` from original AI Studio project scaffolding. The application code does not read or require this variable, so you can safely omit it in `.env.local` and production. |

### Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Launches `server.ts` directly via `tsx`, combining Express API routes with Vite's in-process HMR middleware on port `3000`. |
| `npm run build` | Compiles the React SPA into `dist/` using Vite, then bundles `server.ts` into a standalone ESM server file (`dist/server.js`) using `esbuild --packages=external`. |
| `npm start` | Runs `node dist/server.js` with `NODE_ENV=production` set cross-platform via `cross-env`. Always execute `npm run build` beforehand so `dist/` exists. |
| `npm run lint` | Runs strict TypeScript type-checking (`tsc --noEmit`) across both frontend and backend source files without emitting build output. |
| `npm run clean` | Removes generated `dist` and `server.js` build artifacts so you can test a completely fresh build from scratch. |

---

## Production Build and Deployment

To verify or run the production build locally as a single Node.js server:

```bash
# 1. Build the Vite client bundle and the esbuild server bundle
npm run build

# 2. Launch Express in production mode serving static assets from dist/
npm start
```

### Vercel (Live Demo Architecture)

The live deployment at [botanica-ai-mu.vercel.app](https://botanica-ai-mu.vercel.app/) uses Vercel's static CDN together with a single serverless Express wrapper so no separate backend host is required. Specifically, [`vercel.json`](./vercel.json) rewrites every `/api/(.*)` request to `/api/index`, [`api/index.ts`](./api/index.ts) re-exports the default Express instance from `../server.js`, and [`server.ts`](./server.ts) guards `startServer()` behind `if (!process.env.VERCEL)` so the module exports cleanly without binding a port inside Vercel's runtime.

1. Import `viochris/botanica-ai` in the Vercel dashboard; Vite is detected automatically for static frontend output.
2. Open **Settings → Environment Variables** and add `GEMINI_API_KEY` (exact spelling, no surrounding quotes) for the **Production** environment (and Preview if desired).
3. Trigger a **redeploy** so Vercel injects the newly saved variable into the serverless function environment.
4. When diagnosing live issues, inspect **Logs → Runtime** in Vercel for `Error during plant identification` or `Error in botanical chat`, as raw upstream error details are deliberately kept out of client responses.

### Standalone Node.js Hosting (VPS, Render, Railway, Fly.io, Cloud Run)

Because `server.ts` already includes static file serving and SPA fallback routing (`app.get('*', ...)` returning `dist/index.html`), you can run the entire app inside a single Node.js container or process on any traditional host. Set the build command to `npm run build`, the start command to `npm start`, and inject `GEMINI_API_KEY` through your host's secrets panel.

> **Reverse Proxy Note:** `server.ts` calls `app.set('trust proxy', 1)` so `express-rate-limit` reads each visitor's real IP address from `X-Forwarded-For` behind a single reverse proxy instead of collapsing all traffic under the proxy's IP. If your infrastructure routes traffic through multiple proxy hops (for example Cloudflare in front of a platform load balancer), update that number accordingly.

---

## API Reference

All routes are defined in [`server.ts`](./server.ts). Both AI-backed endpoints (`/api/identify` and `/api/chat`) share a single `express-rate-limit` instance configured for **20 requests per 15 minutes per IP address**, returning standard `RateLimit-*` headers and a JSON error payload when exceeded.

### `GET /api/health`

Lightweight health-check endpoint intended for uptime monitors and quick deployment verification. It does not touch the Gemini API or consume rate-limit quota.

```json
{
  "status": "ok",
  "service": "Botanica AI Backend",
  "timestamp": "2026-11-01T07:06:23.318Z"
}
```

### `POST /api/identify`

Accepts a base64-encoded plant photograph along with optional observation notes, validates the payload, and invokes Gemini with a strict JSON `responseSchema` matching `PlantIdentificationData`.

**Request body**

```json
{
  "imageBase64": "data:image/jpeg;base64,/9j/4AAQSkZJRg...",
  "mimeType": "image/jpeg",
  "userNotes": "Lower leaves are turning yellow after moving away from the window"
}
```

| Field | Type | Required | Validation Rules |
|---|---|---|---|
| `imageBase64` | `string` | Yes | Must be a non-empty base64 string (with or without a `data:image/...;base64,` prefix). Approximate decoded byte size cannot exceed `10 MB`; Express also caps total JSON bodies at `12 MB`. |
| `mimeType` | `string` | No | Allowlisted to `image/jpeg` (default), `image/png`, or `image/webp`. Any other value immediately returns HTTP `400`. |
| `userNotes` | `string` | No | Optional text context capped at `500` characters on the server. The React UI limits input to `380` characters so the 97-character health-focus prefix always fits safely underneath this cap. |

**Success response (abridged)**

```json
{
  "success": true,
  "data": {
    "commonName": "Monstera",
    "scientificName": "Monstera deliciosa",
    "family": "Araceae",
    "confidence": 92,
    "summary": "...",
    "healthAssessment": {
      "status": "healthy",
      "conditionTitle": "...",
      "symptoms": ["..."],
      "diagnosis": "...",
      "treatment": "..."
    },
    "careInstructions": {
      "sunlight": {}, "watering": {}, "soil": {}, "temperature": {},
      "humidity": {}, "fertilizer": {}, "repottingAndPruning": {}, "toxicity": {}
    },
    "funFacts": ["..."],
    "commonPestsAndDiseases": ["..."],
    "propagationMethods": ["..."]
  },
  "modelUsed": "gemini-3.1-flash-lite"
}
```

The complete nested contract is typed as `PlantIdentificationData` inside [`src/types.ts`](./src/types.ts).

### `POST /api/chat`

Drives multi-turn conversations with **Dr. Flora**, optionally injecting context about the plant the user most recently scanned, selected, or opened from **My Garden**.

**Request body**

```json
{
  "messages": [
    { "role": "user", "content": "Why are my leaf tips turning brown and crispy?" }
  ],
  "model": "gemini-3.8-flash",
  "taskComplexity": "general",
  "plantContext": {
    "commonName": "Peace Lily",
    "scientificName": "Spathiphyllum wallisii",
    "family": "Araceae",
    "healthAssessment": {
      "status": "needs_attention",
      "conditionTitle": "Mild tip browning",
      "diagnosis": "Low humidity or tap water mineral buildup"
    }
  }
}
```

| Field | Type | Required | Validation Rules |
|---|---|---|---|
| `messages` | `array` | Yes | Must contain `1` to `30` objects, each with a string `content` no longer than `4000` characters. Roles equal to `model` or `assistant` map to Gemini's `model` role; any other value is normalized to `user`. |
| `model` | `string` | No | Strictly allowlisted to `gemini-4-argon`, `gemini-3.8-flash`, or `gemini-3.1-flash-lite`. Unknown or arbitrary strings are ignored and safely replaced with `gemini-3.8-flash`. |
| `taskComplexity` | `string` | No | Accepts `general`, `fast` (overrides target model to `gemini-3.1-flash-lite`), or `complex` (overrides target model to `gemini-4-argon`). |
| `plantContext` | `object` | No | The frontend sends the full active `PlantIdentificationData` object. On the server, `commonName`, `scientificName`, `family`, and `healthAssessment` (`status`, `conditionTitle`, `diagnosis`) are interpolated into Dr. Flora's `systemInstruction`. |

**Success response**

```json
{
  "success": true,
  "reply": "...",
  "modelUsed": "gemini-3.8-flash"
}
```

### Error Responses

| Status | Meaning | Server Behavior & Example Response |
|---|---|---|
| `400` | Validation failed | Returned before calling Gemini when the image is missing/oversized, MIME type is unsupported, `userNotes` exceeds `500` chars, or `messages` violates the `30 × 4000` constraint. |
| `429` | Rate limit exceeded | Returned by `express-rate-limit` after `20` requests inside a `15`-minute window from the same IP: `Too many requests from this IP, please try again after 15 minutes.` |
| `500` | Upstream AI failure | Full SDK errors are logged exclusively on the server; clients receive a sanitized message (`Failed to analyze plant photo...` or `Chat service encountered an error...`). |
| `503` | Missing API key | Returned immediately when `GEMINI_API_KEY` is empty so users know configuration is incomplete rather than seeing a misleading network failure. |

---

## Security and Privacy

| Security Area | Implementation Details |
|---|---|
| **API Key Isolation** | `GEMINI_API_KEY` is read solely on the server inside `server.ts`. Vite never exposes it to client code via `VITE_*` variables, and `.gitignore` keeps `.env*` files out of version control while leaving `.env.example` as a safe template. |
| **Rate Limiting & Proxy Awareness** | `express-rate-limit` protects both AI endpoints at `20` requests per `15` minutes per IP address, using `app.set('trust proxy', 1)` so limits apply accurately to individual visitors behind a reverse proxy rather than throttling the entire platform together. |
| **Strict Input Validation & Body Caps** | Express restricts JSON and URL-encoded payloads to `12 MB`. Both routes verify required types, MIME allowlists (`jpeg`/`png`/`webp`), ~`10 MB` decoded image ceilings, `500`-character notes caps, and `30`-message / `4000`-character chat caps before constructing Gemini requests. |
| **Model Allowlist & Cost Protection** | Clients cannot specify arbitrary or unapproved Gemini model names to inflate billing or probe endpoints. `/api/chat` checks `ALLOWED_CHAT_MODELS` and defaults any unknown identifier to `gemini-3.8-flash`. |
| **XSS Protection in AI Chat** | Because `marked` parses raw Markdown directly into HTML strings, `BotanistChat.tsx` passes every rendered reply through `DOMPurify.sanitize(rawHtml, { USE_PROFILES: { html: true } })` before assigning `dangerouslySetInnerHTML`, neutralizing embedded `<script>` tags, inline event handlers, and dangerous URL protocols. |
| **Error Hygiene** | Upstream Gemini exceptions—which could otherwise leak account details, quota metadata, or stack traces—are logged strictly server-side while clients receive clean, generic error messages with actionable recovery buttons. |
| **Photo & Garden Data Privacy** | Images uploaded for scanning are transmitted to the Google Gemini API solely for inference and are never persisted on a backend database. Saved plants, watering dates, and any attached photos remain inside the user's own browser `localStorage` and can be deleted individually at any time. |

---

## Design Challenges and Solutions

| # | Engineering Challenge | Implemented Solution |
|---|---|---|
| 1 | **Keeping API credentials secret in a frontend-first SPA** | All Gemini SDK calls live behind an Express proxy (`server.ts`). The browser interacts exclusively with `/api/identify` and `/api/chat`, keeping `GEMINI_API_KEY` completely isolated on the server. |
| 2 | **Mitigating free-tier quota errors and transient model outages** | Both endpoints implement sequential fallback across three Gemini models (`gemini-3.1-flash-lite`, `gemini-3.8-flash`, `gemini-4-argon`) and return the actual `modelUsed` so the UI remains resilient and transparent. |
| 3 | **Preventing brittle, unformatted LLM responses in care UIs** | `/api/identify` sends a comprehensive JSON `responseSchema` aligned directly with `PlantIdentificationData` in [`src/types.ts`](./src/types.ts), enabling every health badge, care card, and watering interval to render reliably without regex parsing. |
| 4 | **Balancing image clarity against upload limits and `localStorage` quotas** | `PlantScanner.tsx` resizes every uploaded or captured image on an offscreen canvas (max `1024 px`, JPEG `q=0.8`) before upload, keeping payloads lightweight for serverless limits and catching `localStorage` quota exceptions with a visible warning banner. |
| 5 | **Running the same backend on Vercel and standalone Node.js** | `server.ts` exports the Express `app` for [`api/index.ts`](./api/index.ts) (mapped by [`vercel.json`](./vercel.json)) and skips `app.listen()` whenever `process.env.VERCEL` is set, eliminating duplicated server entry points across hosting modes. |
| 6 | **Resolving static frontend assets from a bundled server** | When `esbuild` outputs `dist/server.js`, relative `__dirname` paths shift inside `dist/`. Resolving `path.resolve(process.cwd(), 'dist')` ensures static asset serving and SPA fallback routing always point to the correct build directory. |
| 7 | **Handling restricted camera permissions and lingering streams** | `PlantScanner.tsx` prefers the rear camera (`environment`), falls back to default laptop webcams, drops into native `capture="environment"` when `getUserMedia` is denied or unsupported, and stops every `MediaStream` track on unmount. |
| 8 | **Protecting users from XSS when rendering Markdown AI replies** | `BotanistChat.tsx` pairs `marked` with `DOMPurify.sanitize(..., { USE_PROFILES: { html: true } })`, preserving full GFM formatting (lists, code blocks, links, quotes) while stripping executable scripts and unsafe attributes. |
| 9 | **Keeping chat history and plant focus alive across tab navigation** | Lifting `chatMessages` and `chatPlantContext` into `App.tsx` prevents tab switches from resetting active consultations, while client-side slicing (`slice(-30)` and `.slice(0, 4000)`) guarantees long sessions stay compliant with server limits. |
| 10 | **Preventing client health-focus prefixes from triggering server `400` errors** | Because *Leaf Health Focus* prepends a 97-character diagnostic instruction to `userNotes`, the UI enforces `maxLength={380}` so the final combined string never crosses the backend's strict `500`-character validation ceiling. |

---

## Known Limitations

* **Model-Estimated Accuracy:** Species identifications, pathology diagnoses, and confidence percentages are produced by generative vision models and should not be treated as verified laboratory or taxonomic accuracy. Poor lighting, extreme distance, partial foliage, or rare ornamental cultivars increase the likelihood of misidentification.
* **Unverified Toxicity Metadata:** Although every care sheet includes dog, cat, and human toxicity indicators, live scan results are not cross-checked against an authoritative veterinary or poison-control database such as the ASPCA registry. Always verify safety independently before exposing pets or children to an unfamiliar plant.
* **Browser-Scoped Persistence Without Accounts:** Saved plants, watering history, and chat threads exist purely inside one browser on one device without cloud synchronization or authentication. Clearing site data permanently removes the saved collection, and storing many custom plant photographs will eventually encounter browser `localStorage` limits (~5 MB).
* **Uniform Preset Thumbnails in My Garden:** Inside [`src/components/MyGarden.tsx`](./src/components/MyGarden.tsx), saved plants that do not carry a custom `photoUrl` (such as demo plants or saved sample presets) currently render the default Monstera SVG illustration regardless of the actual plant species. Matching each saved preset to its own `svgBadge` is tracked on the roadmap.
* **In-Memory Rate-Limiting Counters:** `express-rate-limit` stores counters in process memory by default. On a standalone server, counters reset on restart; on a serverless platform such as Vercel, each warm function instance tracks its own independent counter, making the `20 req / 15m` limit approximate under distributed concurrency.
* **Static Model Label on Initial Greeting:** Dr. Flora's hardcoded welcome message in `App.tsx` initializes with `modelUsed: 'gemini-3.8-flash'` as a default display label before any live API call occurs. Every subsequent reply reflects the true `modelUsed` returned by the backend.
* **No Automated Test Suite Yet & English-Only UI:** Verification currently relies on strict TypeScript compilation (`npm run lint`), production build checks (`npm run build`), and manual browser testing. All UI labels, prompts, and care guides are currently written in English.

---

## Roadmap

### Completed in `1.0.0`

- [x] Multimodal plant identification with structured JSON `responseSchema` matching `src/types.ts`
- [x] Leaf health diagnostic panel with organic-first treatments and 8-point care matrix
- [x] **My Garden** watering tracker with dynamic overdue countdowns, search, filters, and selective **Water All Due**
- [x] **Dr. Flora** multi-turn chat with lifted tab state, full plant context injection, three selectable model modes, and `DOMPurify` sanitization
- [x] **Care Guides** featuring the potting-soil amendment calculator, four-season calendar, and rapid leaf symptom troubleshooter
- [x] Express API proxy with cascaded model fallback, rate limiting, strict input validation, model allowlist, and Vercel serverless compatibility
- [x] Client-side `1024 px` canvas image resizing, mobile thumb-zone navigation, and visible `localStorage` quota warning banner

### Planned Improvements

- [ ] **Automated Unit & E2E Testing:** Add unit tests covering server input validation, fallback ordering, and watering countdown math, alongside end-to-end Playwright tests for scanning presets, saving to **My Garden**, and verifying **Dr. Flora** context handoff.
- [ ] **Species-Matched Thumbnails in My Garden:** Persist `presetBadge` on `SavedGardenPlant` records so demo and preset specimens render their corresponding botanical SVG illustration instead of falling back to the default Monstera badge.
- [ ] **Continuous Integration (GitHub Actions):** Introduce a lightweight workflow executing `npm run lint` and `npm run build` automatically on every pull request and push to `main`.
- [ ] **Streaming Responses for Dr. Flora:** Replace buffered JSON chat replies with server-sent event (SSE) streaming so horticultural advice appears incrementally as Gemini generates tokens.
- [ ] **Accounts, Cloud Sync & Media Storage:** Move saved plants and custom photos out of `localStorage` into authenticated cloud storage so collections persist reliably across phones and desktop browsers without hitting browser quota limits.
- [ ] **Authoritative Toxicity Cross-Check:** Pair AI identifications with a curated lookup dataset for common houseplants (such as ASPCA-referenced entries) to ground dog and cat safety badges more reliably.
- [ ] **Distributed Rate Limiting:** Back `express-rate-limit` with Redis or Upstash on serverless deployments so quota enforcement remains accurate across concurrent function instances.
- [ ] **Multi-Language Support:** Internationalize interface strings and botanical response prompts, starting with Indonesian alongside English.

---

## Troubleshooting

| Issue | Likely Cause & Recommended Fix |
|---|---|
| `npm install` fails with peer or engine errors | Confirm you are running Node.js `20.19+` or `22.12+` (Vite 8 requirement) and run a clean `npm install` without `--force`. You can also install via `bun install` using the included `bun.lock`. |
| Scan or chat returns HTTP `503` | `GEMINI_API_KEY` is missing or empty in the server environment. Copy `.env.example` to `.env.local`, insert your key from Google AI Studio, and restart the dev server (or redeploy on Vercel after saving the variable). |
| Scan or chat returns HTTP `500` | The request reached the backend, but every Gemini fallback candidate failed—typically due to an invalid API key, exhausted quota, or upstream outage. Check the terminal locally or **Logs → Runtime** inside Vercel for the detailed server log. |
| Scan or chat returns HTTP `429` | The `express-rate-limit` cap of `20` requests per `15` minutes per IP was reached. Wait for the window to reset, or use the six sample presets in the meantime since they do not touch the API. |
| `npm start` fails or shows a `404` page | The `dist/` directory has not been generated yet. Run `npm run build` first so both the Vite SPA and `dist/server.js` exist before launching `npm start`. |
| Live camera stream does not open | Browsers restrict `getUserMedia` to HTTPS origins and `localhost`, and users may deny camera permissions. When blocked, `PlantScanner.tsx` automatically falls back to the native camera file picker or standard image upload. |
| Red storage warning banner appears | Browser `localStorage` quota (~5 MB) is full—usually caused by multiple saved plants with embedded custom photographs. Remove unused entries in **My Garden** to reclaim browser space. |
| Port `3000` is already occupied | Another local process is bound to port `3000`. Launch on a different port with `PORT=3001 npm run dev` (or `$env:PORT=3001; npm run dev` in PowerShell). |

---

## Contributing

Contributions, bug reports, and documentation improvements are always welcome:

1. Fork the repository and create a feature branch (`git checkout -b feature/your-feature`).
2. Keep changes focused and well-typed, then run `npm run lint && npm run build` to verify TypeScript compliance and production bundling.
3. Commit with a clear message describing *what* changed and *why*, then open a pull request referencing any related issue.

For larger architectural proposals or bug reports, please open a thread in the [issue tracker](https://github.com/viochris/botanica-ai/issues) first so the approach can be discussed cleanly.

---

## License

Released under the [MIT License](./LICENSE).

---

<div align="center">

Built by [@viochris](https://github.com/viochris)

🌿 **[Live Demo](https://botanica-ai-mu.vercel.app/)** · 🐙 **[GitHub Repository](https://github.com/viochris/botanica-ai)** · 🐛 **[Report an Issue](https://github.com/viochris/botanica-ai/issues)**

</div>

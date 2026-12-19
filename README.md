# AI-Driven 3D Blender & Procedural Animation Showcase

> **Showcase / Case Study Repository** — Directed, scripted, and rendered by **Khemraj Kubal** using AI-assisted Blender Python (`bpy` / `bmesh`) procedural 3D modeling, keyframe choreography, shader engineering, and programmatic audio synthesis.  
> *Note: All `.py` generation scripts, `.blend` scene files, textures, and audio source files are kept in a private repository to protect intellectual property and client/brand assets.*

---

## Overview

This portfolio showcase demonstrates end-to-end **code-first 3D commercial and medical animation** inside Blender—moving from concept and storyboard to fully rigged scenes, lighting, camera cuts, and H.264 video renders driven purely through Python automation.

| Project | Domain | Duration / Format | Render Pipeline | Video Output |
|---|---|---|---|---|
| **Root Canal Treatment 3D** | Medical / Endodontic Patient Education | 20s (480 frames @ 24 fps), 1280×720 | Blender EEVEE + AgX, procedural `bmesh` + Boolean cutaway | [`root_canal_treatment_20s.mp4`](./dental-clinic-root-canal/root_canal_treatment_20s.mp4) |
| **Gramin Tech Christmas Ad** | SaaS / EdTech Commercial | 42s (1,008 frames @ 24 fps), 1280×720 | Blender 5.2 EEVEE + AgX, 8-camera marker pipeline + VSE audio mux | [`gramin_tech_christmas_ad.mp4`](./gramin-tech-christmas-ad/gramin_tech_christmas_ad.mp4) |

---

## 1. Endodontic Root Canal Treatment — 3D Medical Animation

A 20-second patient-education animation illustrating all six clinical stages of a dual-canal molar root canal procedure using a clean `Y = 0` anatomical cutaway and camera-parented 3D HUD stage labels.

**Watch Video:** [`dental-clinic-root-canal/root_canal_treatment_20s.mp4`](./dental-clinic-root-canal/root_canal_treatment_20s.mp4)

### Technical Highlights
- **Procedural Anatomical Cutaway:** Built via `bmesh` lofting and `EXACT` Boolean slicing across enamel, dentin, gingiva, alveolar bone, pulp chamber, curved root canals, and apical abscesses.
- **Physically Based Shaders:** Principled BSDF materials with subsurface scattering for enamel, dentin, gingiva, and ceramic crown; metallic stainless-steel handpiece and diamond bur; translucent emissive irrigant fluid.
- **6-Stage Clinical Choreography:** Timed transitions across handpiece rotation, K-file canal instrumentation, irrigant flush, dual gutta-percha obturation, composite core buildup, and final crown seating.

### Stage Preview Renders

| 1. Infected Pulp & Decay (f030) | 2. Access Cavity Prep (f115) | 3. Cleaning & Shaping (f195) |
|---|---|---|
| ![Stage 1 - Infected Pulp & Decay](./dental-clinic-root-canal/previews/frame_030.png) | ![Stage 2 - Access Cavity Preparation](./dental-clinic-root-canal/previews/frame_115.png) | ![Stage 3 - Cleaning & Shaping Canals](./dental-clinic-root-canal/previews/frame_195.png) |

| 4. Disinfection & Irrigation (f305) | 5. Gutta-Percha Obturation (f380) | 6. Final Crown Restoration (f460) |
|---|---|---|
| ![Stage 4 - Disinfection & Irrigation](./dental-clinic-root-canal/previews/frame_305.png) | ![Stage 5 - Gutta-Percha Obturation](./dental-clinic-root-canal/previews/frame_380.png) | ![Stage 6 - Final Crown Restoration](./dental-clinic-root-canal/previews/frame_460.png) |

---

## 2. Gramin Tech Christmas Commercial — *"Business, beyond the register."*

A 42-second, 8-shot 3D holiday brand commercial portraying a study library transitioning from chaotic paper registers and scattered payment alerts to unified digital seat-map and fee clarity with **Gramin Tech**.

**Watch Video:** [`gramin-tech-christmas-ad/gramin_tech_christmas_ad.mp4`](./gramin-tech-christmas-ad/gramin_tech_christmas_ad.mp4)

### Technical Highlights
- **Modular 3D Architectural Scene:** Custom-modeled Indian study library, study desks, characters, reception counter, festive Christmas tree, 3D extruded geometric brand logo, and a 60-tile floating 3D Seat Map UI.
- **Multi-Camera Marker Pipeline:** Automated timeline-marker camera switching across 8 dedicated cameras (`Cam_Shot01`–`Cam_Shot08`) with dynamic UI transforms, shader color transitions (`#FB9A55` → `#F12D00`), and an animated NURBS light ribbon.
- **Programmatic Soundtrack & SFX:** Synthesized stereo soundtrack (`Cmaj9 → Am7 → Fmaj7 → G6` felt-piano arpeggios, warm pads, celesta bells, and frame-locked UI/magic SFX) muxed with the rendered sequence inside Blender's VSE.

### Shot Preview Renders

| Shot 01 — Establishing Library (f060) | Shot 02/03 — Tree Spark & Transition (f260) | Shot 03/04 — Floating 3D Seat Map (f420) |
|---|---|---|
| ![Shot 01 - Establishing](./gramin-tech-christmas-ad/previews/shot_01_f60.png) | ![Shot 02 - Spark Transition](./gramin-tech-christmas-ad/previews/shot_02_f260.png) | ![Shot 03 - 3D Seat Map](./gramin-tech-christmas-ad/previews/shot_03_f420.png) |

| Shot 04/05 — Seat Assignment (f580) | Shot 05/06 — Payment & Receipt (f720) | Shot 06/07 — Library in Control (f840) |
|---|---|---|
| ![Shot 04 - Seat Assignment](./gramin-tech-christmas-ad/previews/shot_04_f580.png) | ![Shot 05 - Payment & Receipt](./gramin-tech-christmas-ad/previews/shot_05_f720.png) | ![Shot 06 - Library in Control](./gramin-tech-christmas-ad/previews/shot_06_f840.png) |

| Shot 08 — Studio Brand End Card (f960) | 1080p Detail Check — Seat Assignment | 1080p Detail Check — Payment Fold-Out |
|---|---|---|
| ![Shot 07 - End Card](./gramin-tech-christmas-ad/previews/shot_07_f960.png) | ![1080p Check - Seat Map](./gramin-tech-christmas-ad/previews/check_1080p_f580.png) | ![1080p Check - Payment](./gramin-tech-christmas-ad/previews/check_1080p_f720.png) |

---

## Tech Stack & Capabilities Demonstrated
| Layer | Approach |
|---|---|
| **3D Geometry & Rigging** | Procedural Blender Python (`bpy`, `bmesh`), `EXACT` Booleans, NURBS curves, extruded brand meshes |
| **Materials & Lighting** | Principled BSDF (SSS, clearcoat, metallic, emission), 3-point & evening/tungsten multi-area lighting, `AgX` color management |
| **Animation & Cameras** | Keyframed multi-phase choreography, multi-camera timeline markers, animated shader properties |
| **Audio & Post** | Python WAV synthesis (harmonics, ADSR envelopes, stereo panning) + Blender VSE H.264/AAC encoding |

---

## Intellectual Property & Access Notice
This repository is published strictly as a **portfolio showcase** for review by hiring managers, collaborators, and clients.  
**All Rights Reserved** — see [`LICENSE`](./LICENSE). No `.py` scripts, `.blend` scene files, or raw assets are included here, and no part of this repository's content may be copied, reused, or distributed without explicit written permission.

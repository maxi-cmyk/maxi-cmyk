# Max Leong

`REV 2026.12` · `SMU CS` · `SINGAPORE` · `HW / SEC / AI`

[Portfolio](https://max-portfolio-sandy.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/maxleongruisheng) · [Devpost](https://devpost.com/maxi-cmyk) · [maxleong32@gmail.com](mailto:maxleong32@gmail.com)

CS student at SMU building at the intersection of low-level logic, hardware, cybersecurity, and applied AI. I like taking messy real-world signals—audio, video, network traffic, and sensor data—and turning them into working systems.

---

### On the Bench
- **[`homelab`](https://github.com/maxi-cmyk/homelab)** — Reusing an unrooted Android phone (S22 Ultra) as a zero-trust Immich + Tailscale private cloud (`edge-lab`, ~0.4–0.8 W unplugged), paired with a $5 ESP32 Rogue-AP MitM lab (`esp32-mitm`) empirically comparing plain LAN exposure (`233` cleartext HTTP hits) vs. WireGuard (`0` hits) and split-tunnel leaks.
- **[`DAP-Echo`](https://github.com/maxi-cmyk/DAP-Echo)** *(in progress)* — Extended, 100% on-device evolution of `Echo`: privacy-first personalised reminiscence feed for people with dementia using Flutter, local TFLite vision encoders, and contextual bandits with zero cloud inference.
- **[`timing-attack-lab`](https://github.com/maxi-cmyk/timing-attack-lab)** — Localhost side-channel lab showing how early-exit byte comparisons leak secrets vs. `hmac.compare_digest()` across Python and C servers.

---

### Subsystems & Builds

#### `BUS 01` · Signals & Hardware
| Module | Function | Stack |
|---|---|---|
| [`music_LED`](https://github.com/maxi-cmyk/music_LED) · [live](https://musicled-webpage.vercel.app) | Custom radix-2 FFT on an ESP32 driving an RGB LED by frequency band, streamed over Web Serial to a 7-stage walkthrough | `C++` `ESP32` `Web Serial` `JS` |
| [`asteroids`](https://github.com/maxi-cmyk/asteroids) | One C++ gameplay core compiled for both an ESP32 handheld (128×64 OLED) and a WebAssembly browser canvas with Gamepad support | `C++` `ESP32` `WebAssembly` `Canvas` |
| [`conway_game_of_life`](https://github.com/maxi-cmyk/conway_game_of_life) | Bit-packed toroidal 32×8 Game of Life on ESP32 + MAX7219 LED matrix, streamed over SSE to a React telemetry dashboard | `C++` `ESP32` `MAX7219` `SSE` `React` |
| [`sentinel`](https://github.com/maxi-cmyk/sentinel) | Dual-ESP32 PIR trigger + ESP32-CAM that pauses QVGA MJPEG live streaming to flash-capture VGA stills on motion | `C++` `ESP32-CAM` `Blynk` `MJPEG` |

#### `BUS 02` · Systems & Security
| Module | Function | Stack |
|---|---|---|
| [`homelab`](https://github.com/maxi-cmyk/homelab) | Unrooted Android zero-trust node (Immich, Caddy, Tailscale, loopback port-probe monitor) + ESP32 L3 packet-tap MitM lab | `Python` `C++` `ESP32` `Tailscale` `WireGuard` |
| [`timing-attack-lab`](https://github.com/maxi-cmyk/timing-attack-lab) | Reproducible localhost timing side-channel lab comparing early-exit vs. constant-time verification in Python and C | `Python` `Flask` `C` `hmac` |
| [`network_sniffer`](https://github.com/maxi-cmyk/network_sniffer) | Real-time packet capture and protocol telemetry streamed from Scapy through FastAPI WebSockets to Next.js | `Python` `Scapy` `FastAPI` `WebSockets` `Next.js` |

#### `BUS 03` · Applied AI & Products
| Module | Function | Verification | Stack |
|---|---|---|---|
| [`it'sPEAK`](https://github.com/maxi-cmyk/it-sPeak) | Rehearsal coach scoring pace, pitch, filler words, posture, and eye contact via async media pipeline | **2nd / 15** · SMU HEAP 2026 (w/ Huawei) | `FastAPI` `Celery` `Redis` `MediaPipe` `OpenAI` |
| [`cya`](https://github.com/maxi-cmyk/cya-techjam26) | Real vs. AI-generated image detector (CLIP ViT-L/14-336 intermediate layers) tested on JPEG, blur, and resize | **99.29%** held-out test (`140/141`) | `PyTorch` `CLIP` `FastAPI` `React` |
| [`Echo`](https://github.com/maxi-cmyk/echo) | Adaptive memory companion for dementia care with local LLaVA drafting, caregiver review gate, and voice narration | **Best Freshmen** · iNTUition 2026 | `Next.js` `Supabase` `PostgreSQL` `LLaVA` `ElevenLabs` |

<details>
<summary><code>AUX</code> · Additional prototypes & hackathon builds</summary>

- [`epicenter`](https://github.com/maxi-cmyk/epicenter) — Clinic workflow & reviewed document assistant (`FastAPI`, `Next.js`, `Supabase`, `Clerk`, `OpenAI`)
- [`cekcek`](https://github.com/maxi-cmyk/cekcek) — Household energy & grid forecast dashboard (`FastAPI`, `Next.js`, `ClickHouse`)
- [`lockingang`](https://github.com/maxi-cmyk/lockingang) — Desktop study planner & review app (`Electron`, `React`, `FastAPI`, `SQLite`)
- [`shifting_work`](https://github.com/maxi-cmyk/shifting_work) — Desktop focus-session app (`Electron`, `TypeScript`, `Vite`)
- [`hologram_AR`](https://github.com/maxi-cmyk/hologram_AR) — Gesture-driven AR prototype (`Python`, `MediaPipe`)

</details>

---

### Policy & Leadership
- **Law Associate (EXCO), SMU Legal Innovation & Technology Society** — Authored a [published policy paper](https://lit556.wixstudio.com/smulit/publications) examining agentic AI liability and indirect prompt injection under Singapore's Computer Misuse Act (CMA) and PDPA.

---

### Bill of Materials
| Layer | Components |
|---|---|
| **Languages** | `Python` `C++` `C` `TypeScript` `JavaScript` `Dart` |
| **Hardware & Protocols** | `ESP32` `ESP32-CAM` `MAX7219` `Web Serial` `WebSockets` `SSE` `WebAssembly` `Tailscale / WireGuard` |
| **Backend & Data** | `FastAPI` `Celery` `Redis` `PostgreSQL` `Supabase` `ClickHouse` `SQLite` `Railway` |
| **Frontend & Mobile** | `React` `Next.js` `Flutter` `Electron` `Vite` |
| **AI & Vision** | `PyTorch` `CLIP` `TFLite` `MediaPipe` `OpenAI` `LLaVA` `YOLOv8` `ElevenLabs` |

---

<sub>`GND` · Open to hackathon teams, hardware/security side projects, and coffee chats — <a href="mailto:maxleong32@gmail.com">email</a> or <a href="https://max-portfolio-sandy.vercel.app/">portfolio</a>.</sub>

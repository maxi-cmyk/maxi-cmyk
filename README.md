# hey, i'm max

CS student building applied AI systems, real-time interfaces, and projects at the physical–digital boundary.

I like working with messy real-world signals—video, audio, network traffic, and sensor data—and turning them into tools that people can actually use.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maxleongruisheng)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:max.leong.2025@computing.smu.edu.sg)

---

## Current focus

- Building **applied AI products** with computer vision, audio analysis, and useful user feedback.
- Designing **real-time systems** with streaming data, asynchronous processing, and responsive interfaces.
- Exploring **physical–digital interaction and signal processing** through ESP32s, sensors, FFTs, and visual interfaces.
- Digging into **low-level security**, including how timing leaks information in real code.
- Strengthening practical full-stack engineering with **React, Next.js, FastAPI, TypeScript, Python, and Supabase**.

---

## Projects

### Hardware & signal processing

| Project | Description |
| --- | --- |
| [Music LED](https://github.com/maxi-cmyk/music_LED) | A hardware-based linear-algebra teaching aid that turns sound into colour. A microphone captures 128-sample frames, a hand-written radix-2 FFT (alongside a direct DFT for comparison) splits them into three frequency bands, and an RGB LED shows their strength. A browser visualizer streams the live spectrum over USB and can freeze a single frame to trace every FFT stage against the DFT. ESP32 was used to showcase how hardware does processing in real time.|
| [Conway's Game of Life Data Factory](https://github.com/maxi-cmyk/conway_game_of_life) | ESP32-powered Conway's Game of Life on a 32×8 LED matrix, streaming entropy and birth/death telemetry to a React dashboard. |
| [ESP32 Asteroids](https://github.com/maxi-cmyk/asteriods) | A breadboard Asteroids arcade game on an ESP32 with a 128×64 OLED, joystick controls, PWM sound effects, persistent high scores, adaptive difficulty, and an AI-driven attract mode. |

### Systems & security

| Project | Description |
| --- | --- |
| [Timing Attack Lab](https://github.com/maxi-cmyk/timing-attack-lab) | A localhost-only lab showing how early-exit byte comparisons leak a secret through response time. A Flask login server with a vulnerable compare is attacked byte by byte, ranking all 256 candidates per position with mean, median, and trimmed-mean scoring over repeated samples. The same experiments are then rerun against a constant-time fix and a C server over a shared TCP protocol. |
| [Network Sniffer](https://github.com/maxi-cmyk/network_sniffer) | Real-time packet capture and telemetry dashboard built with Scapy, FastAPI, WebSockets, and Next.js. |

### Interactive software & computer vision

| Project | Description |
| --- | --- |
| [Shiftwork](https://github.com/maxi-cmyk/shifting_work) | A desktop productivity app built around a six-speed manual gearbox. Tasks are assigned to gears, then worked through with an H-pattern shifter to make pace feel deliberate and physical. |
| [Hologram AR](https://github.com/maxi-cmyk/hologram_AR) | Real-time webcam AR using MediaPipe hand tracking for interactive overlays, gesture-triggered effects, and spatial interaction. |
| [anti\_brainrot](https://github.com/maxi-cmyk/anti_brainrot) | Webcam focus monitor using face-landmark tracking to detect phone distraction and trigger interventions. |

---

## Hackathons

[View my Devpost profile →](https://devpost.com/maxi-cmyk)

### Notable Wins

### [it'sPEAK](https://github.com/maxi-cmyk/it-sPeak)

**2nd Place · SMU .Hack Enrichment Application Programme (HEAP) Hackathon 2026**

A private presentation-practice coach that turns a short recording into evidence-based feedback.

it'sPEAK analyses observable delivery signals including pacing, pitch variation, filler words, pause quality, eye-contact proxy, posture, gesture range, and movement. Users can compare later rehearsals against a protected baseline to see measurable progress.

`Python` `FastAPI` `Next.js` `MediaPipe` `Librosa` `Whisper` `Celery` `Redis` `Supabase`

### [Echo](https://github.com/maxi-cmyk/echo)

**Best Freshmen Award · iNTUition 2026**

A reminiscence-therapy companion for people with dementia.

Echo prioritises familiar memories over constant novelty and adapts its interactions to reduce overload during vulnerable moments.

`TypeScript` `Next.js` `Supabase` `Computer Vision`

---

## Languages & tools

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

**Frontend & product**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-191970?style=for-the-badge&logo=electron&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

**Backend & data**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-0A0A0A?style=for-the-badge&logoColor=white)

**AI, audio & computer vision**

![MediaPipe](https://img.shields.io/badge/MediaPipe-4285F4?style=for-the-badge&logo=google&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-27338E?style=for-the-badge&logo=opencv&logoColor=white)
![Librosa](https://img.shields.io/badge/Librosa-F97316?style=for-the-badge&logoColor=white)
![Whisper](https://img.shields.io/badge/Whisper-412991?style=for-the-badge&logo=openai&logoColor=white)

**Hardware**

![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Blynk](https://img.shields.io/badge/Blynk-23C48E?style=for-the-badge&logo=blynk&logoColor=white)

---


<p align="center">
  <a href="https://ellops.github.io/">
    <img src="./assets/banner.svg" alt="Ewerton Vasconcelos Lopes — Embedded Systems, IoT &amp; Mechatronics Engineer" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://ellops.github.io/">
    <img src="https://img.shields.io/badge/Portfolio-ellops.github.io-14b8a6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Portfolio" />
  </a>
  <a href="https://ellops.github.io/#lab">
    <img src="https://img.shields.io/badge/Interactive_Lab-8_Live_Simulations-0f172a?style=for-the-badge&logo=espressif&logoColor=2dd4bf" alt="Interactive Engineering Lab" />
  </a>
  <a href="https://ellops.github.io/images/resume.pdf">
    <img src="https://img.shields.io/badge/Resume-EN_PDF-1e293b?style=for-the-badge&logo=readthedocs&logoColor=f1f5f9" alt="Resume English" />
  </a>
  <a href="https://ellops.github.io/images/resume_port.pdf">
    <img src="https://img.shields.io/badge/Curr%C3%ADculo-PT_PDF-1e293b?style=for-the-badge&logo=readthedocs&logoColor=f1f5f9" alt="Currículo Português" />
  </a>
  <a href="https://www.linkedin.com/in/ellops/">
    <img src="https://img.shields.io/badge/LinkedIn-Ewerton_Lopes-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn Ewerton Lopes" />
  </a>
  <a href="mailto:ewerton.va.lopes@gmail.com">
    <img src="https://img.shields.io/badge/Contact-Email-0d9488?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Ewerton" />
  </a>
</p>

---

### TGW1 / TGW2 End-to-End Systems Suite (Rust · Linux Kernel · C++20 · Python)

A 6-repository interoperable telemetry, control, and signed-OTA stack sharing **byte-for-byte `TGW1` / `TGW2` binary wire parity** across bare-metal RISC-V, Linux kernel space, lock-free C++20, async Rust, and typed Python. Frames use a `"TG"` synchronization preamble, big-endian network order, `CRC-16/CCITT-FALSE` integrity, dynamic `TLV` channels, constant-time `HMAC-SHA256` anti-replay downlink commands, and `Ed25519`-signed A/B flash OTA updates. A seventh, **TGW Studio**, is the desktop tool that flashes and provisions the nodes.

| Repository | CI | Stack | Architecture & Verification Highlights |
| :--- | :--- | :--- | :--- |
| **[`telemetry-node-esp32`](https://github.com/Ellops/telemetry-node-esp32)** | [![CI](https://github.com/Ellops/telemetry-node-esp32/actions/workflows/ci.yml/badge.svg)](https://github.com/Ellops/telemetry-node-esp32/actions/workflows/ci.yml) | `Rust (#![no_std])` · `ESP32-C3` · `Embassy` · `esp-hal` | Bare-metal RISC-V async Wi-Fi/TCP firmware, zero-alloc `tgw1-wire` (`#![forbid(unsafe_code)]`) codec & resync `StreamFramer`, `TGW2` TLV/HMAC frames, host `node-sim`, and **Ed25519-signed A/B OTA installs relayed by the gateway, tested on an ESP32-C3 SuperMini** (trial boot, anti-rollback, automatic rollback). |
| **[`tgw-chardev`](https://github.com/Ellops/tgw-chardev)** | [![CI](https://github.com/Ellops/tgw-chardev/actions/workflows/ci.yml/badge.svg)](https://github.com/Ellops/tgw-chardev/actions/workflows/ci.yml) | `Linux 6.x Kernel C` · `POSIX C11` · `Rust` · `QEMU` | Out-of-tree `/dev/tgw_ring` character driver (`kfifo`, `spin_lock_irqsave`, `wait_queue`, `poll()`, `ioctl`, `sysfs`), zero-FPU 40B fixed-point UAPI ABI (`6.2`–`6.16+`), 7-stage `tgw_ctl selftest` booted in QEMU CI, and Rust `tgw-bridge` daemon. |
| **[`tgw-rt-engine`](https://github.com/Ellops/tgw-rt-engine)** | [![CI](https://github.com/Ellops/tgw-rt-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/Ellops/tgw-rt-engine/actions/workflows/ci.yml) | `Modern C++20` · `Lock-Free SPSC` · `DSP` · `ASan/UBSan/TSan` | Cache-line-aligned (`alignas(64)`) lock-free SPSC rings (`160M msg/s`), zero-heap EMA + 16-pt RMS + online Welford Z-score anomaly pipeline (`3.40M frames/s`), `consteval` CRC-16, GCC/Clang/MSVC sanitizer matrix. |
| **[`tgw-control-ota`](https://github.com/Ellops/tgw-control-ota)** | [![CI](https://github.com/Ellops/tgw-control-ota/actions/workflows/ci.yml/badge.svg)](https://github.com/Ellops/tgw-control-ota/actions/workflows/ci.yml) | `Rust (#![no_std] + Tokio)` · `Ed25519` · `HMAC-SHA256` | 4-crate workspace (`#![forbid(unsafe_code)]` core): pure-Rust SHA-256/HMAC `CommandGuard`, `ed25519-dalek` signed A/B flash OTA with anti-rollback & watchdog recovery, Tokio `RulesEngine`, and Home Assistant MQTT Discovery. |
| **[`telemetry-gateway`](https://github.com/Ellops/telemetry-gateway)** | [![CI](https://github.com/Ellops/telemetry-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/Ellops/telemetry-gateway/actions/workflows/ci.yml) | `Rust` · `Loco.rs 1.4` · `Axum 0.8` · `Tokio` · `SeaORM` | Async binary TCP ingest server (`:9000` `FrameCodec`), bidirectional `TcpDeviceRegistry` command dispatch, JWT-authenticated fleet REST API (`:5150`), SQLite storage, and background `AlertEvaluator` worker. |
| **[`tgw-py-sdk`](https://github.com/Ellops/tgw-py-sdk)** | [![CI](https://github.com/Ellops/tgw-py-sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/Ellops/tgw-py-sdk/actions/workflows/ci.yml) | `Python 3.11+` · `asyncio` · `mypy --strict` · `Hypothesis` | Zero-mandatory-dependency SDK covering all 9 `TGW1`/`TGW2` frame payloads, multiplexed `AsyncTgwClient`/`AsyncTgwServer`, `CommandGuard`, Ed25519 `TGW-OTA-V1` signing, online Welford/EWMA anomaly detector, and Hypothesis property fuzzer. |
| **[`tgw-studio`](https://github.com/Ellops/tgw-studio)** | [![CI](https://github.com/Ellops/tgw-studio/actions/workflows/ci.yml/badge.svg)](https://github.com/Ellops/tgw-studio/actions/workflows/ci.yml) | `Rust` · `Tauri 2` · `espflash` · `spikeguard` | Desktop app and CLI that set up the nodes over USB: checks a package's Ed25519 signature before it opens the port, flashes and provisions an ESP32-C3 in one job (5.7 s on a SuperMini), gives each node its own command key, and flags vibration spikes live with `spikeguard`. |

---

### Roboldo — UERN Humanoid Robot, Design Consulting (Fusion 360 · Eagle · Raspberry Pi 5)

*A master's research project at UERN, which owns the design. I work on its body and electronics as an outside consultant.*

<table>
  <tr>
    <td width="42%"><img src="./assets/roboldo-render.webp" alt="Roboldo humanoid robot modeled in Fusion 360" width="100%" /></td>
    <td>

- **Body:** 16 servos, bearing-supported joints, and wheeled feet, designed for 3D printing in Fusion 360.
- **Main PCB (ROBOLDO MAIN v1):** 2-layer, 2 oz copper, 72 × 100 mm to JLCPCB rules, with two `PCA9685` servo drivers for a Raspberry Pi 5.
- **Power:** 3S LiPo into dual buck converters (6.0 V servos / 5.1 V logic) with E-Stop protection, sized with energy-balance scripts.
- An Eagle component library for the robot's parts.

[UERN's CAD repository →](https://github.com/ROBOLDO-UERN/Roboldo-Hardware-CAD)

</td>
  </tr>
</table>

---

### Interactive Engineering Lab — Run Firmware & Systems Logic in the Browser

Instead of static screenshots, my [Live Lab (`ellops.github.io/#lab`)](https://ellops.github.io/#lab) hosts **8 interactive browser simulations** modeled directly on my C, C++20, Rust, Linux kernel, Python, ESP-IDF, and RP2040 PIO repositories:

| Live Simulation | Modeled Repository | What You Can Test Live |
| :--- | :--- | :--- |
| **[01 // PID Reflow Oven Oscilloscope](https://ellops.github.io/?lab=reflow#lab)** | [`Ellops/iotoven`](https://github.com/Ellops/iotoven) | Tune discrete PID gains (`dpid.c` — Ziegler-Nichols & Cohen-Coon presets), switch SAC305 / Sn63 curves, watch 13-bit LEDC PWM, and inject an *"Open Oven Door (-25 °C)"* disturbance. |
| **[02 // Resilient MQTT + SPIFFS Pipeline](https://ellops.github.io/?lab=iot#lab)** | [`Ellops/iotcurrent`](https://github.com/Ellops/iotcurrent) | Adjust SCT-013 AC load, trigger surges, and **cut/restore Wi-Fi** to watch packets buffer into SPIFFS (`/spiffs/offline_records.bin`) and auto-drain in zero-heap JSON batches (`MAX_BATCH_RECORDS = 5`). |
| **[03 // Stack Explorer & RP2040 PIO Matrix](https://ellops.github.io/?lab=github#lab)** | [`Ellops/BitDog_C`](https://github.com/Ellops/BitDog_C) & `Ellops/*` | Explore verified code across 5 hardware-to-cloud layers and draw on a live **5×5 WS2812B PIO LED matrix** generating real `BitDog_C` C code & serpentine GRB buffers. |
| **[04 // Rust Binary Gateway & Wire Dissector](https://ellops.github.io/?lab=tgw1#lab)** | [`Ellops/telemetry-gateway`](https://github.com/Ellops/telemetry-gateway) & [`Ellops/telemetry-node-esp32`](https://github.com/Ellops/telemetry-node-esp32) | Inspect live 41B `TGW1` hex frames, inject bit-flips or line noise to test `StreamFramer` resync & CRC-16 rejection, and monitor `Loco.rs` fleet alerts. |
| **[05 // TGW2 Control Plane & Ed25519 A/B OTA](https://ellops.github.io/?lab=ota#lab)** | [`Ellops/tgw-control-ota`](https://github.com/Ellops/tgw-control-ota) | Dispatch HMAC-SHA256 commands, test replay/tamper rejection in `CommandGuard`, stage Ed25519-signed A/B flash OTA updates, and trigger watchdog rollback. |
| **[06 // Linux 6.x Kernel Ring Driver (/dev/tgw_ring)](https://ellops.github.io/?lab=chardev#lab)** | [`Ellops/tgw-chardev`](https://github.com/Ellops/tgw-chardev) | Drive the 64-slot `kfifo` ring, run `ioctl` fault injection & `poll()`/`wait_queue` consumers, and inspect 40B fixed-point ABI frames bridged to `TGW1`. |
| **[07 // C++20 Lock-Free SPSC & Welford DSP](https://ellops.github.io/?lab=rtengine#lab)** | [`Ellops/tgw-rt-engine`](https://github.com/Ellops/tgw-rt-engine) | Visualize `alignas(64)` producer/consumer cache lines, tune EMA/RMS/Welford Z-score thresholds, and inject vibration spikes without outlier self-masking. |
| **[08 // Python 3.11+ Asyncio SDK & Hypothesis Fuzzer](https://ellops.github.io/?lab=pysdk#lab)** | [`Ellops/tgw-py-sdk`](https://github.com/Ellops/tgw-py-sdk) | Run round-trip, bit-flip, and TCP-fragmentation fuzz campaigns across all 9 `TGW1`/`TGW2` frame types with live Welford/EWMA anomaly scoring. |

---

### More Repositories: Rust Libraries & Backend, Embedded Firmware, Hardware & Applied AI

| Repository | Stack | Engineering Highlights |
| :--- | :--- | :--- |
| **[`spikeguard`](https://github.com/Ellops/spikeguard)** | `Rust` · `PyO3` · `NumPy` · `no_std` | Python package written in Rust, published on [PyPI](https://pypi.org/project/spikeguard/) and [crates.io](https://crates.io/crates/spikeguard): streaming EMA, sliding RMS with compensated summation, and a z-score spike detector whose baseline ignores the spikes it flags. 3–5× faster than the matching NumPy/pandas code on 1M samples; after a synthetic sensor fault it catches 49 of 50 spikes where an expanding z-score catches 0. Hypothesis property tests, wheels for Linux, Windows and macOS. |
| **[`bthome`](https://github.com/Ellops/bthome)** | `Rust` · `no_std` · `BLE` · `ESP32-C3` | Library and CLI for BTHome v2, the Bluetooth LE format that Home Assistant reads without any setup, published on [crates.io](https://crates.io/crates/bthome): all 97 objects, AES-CCM encryption with replay protection, no heap, no unsafe code. Same values as Home Assistant's own parser on 497,526 random frames, whole and damaged; checked with 25,000 frames on a real ESP32-C3; 2.6 KB of flash to send readings. |
| **[`crakit`](https://github.com/Ellops/crakit)** | `Rust` · `CLI` · `Ed25519` · `CycloneDX` · `SPDX` | Release checks for the EU Cyber Resilience Act, published on [crates.io](https://crates.io/crates/crakit-cli): makes the SBOM of a Rust project from `Cargo.lock`, looks for known vulnerabilities without a network, and signs the release so that customers can verify it offline. Same results as Google's `osv-scanner` on 24,647 crate versions; the same SBOM bytes on Windows and Linux; checks 476 crates against 3,363 advisories in about one second. |
| **[`FiguresLoja`](https://github.com/Misians/FiguresLoja/tree/main/backend)** | `Rust` · `Axum 0.8` · `SQLx` · `SQLite` | REST API I wrote for an online shop of resin figures 3D-printed and painted to order: 21 endpoints, Argon2 + JWT auth with customer/admin roles, single-transaction checkout (stock check, order, stock decrement, cart clear), order pipeline `confirmed → printing → painting → shipped → delivered`, and 6 end-to-end API tests. |
| **[`iotcurrent`](https://github.com/Ellops/iotcurrent)** | `C` · `ESP8266 RTOS` · `SPIFFS` · `MQTT` · `Docker` | Battery-powered SCT-013 AC current monitor with deadband ($\Delta I \ge 0.5\text{ A}$) & heartbeat logging, zero-heap stack JSON batching, atomic SPIFFS rollback, Light Sleep (~1.5 mA), OTA, and Mosquitto → Telegraf → InfluxDB v2 → Grafana backend. |
| **[`iotoven`](https://github.com/Ellops/iotoven)** | `C` · `ESP-IDF` · `FreeRTOS` · `Python` | SMD reflow oven retrofit controller featuring 4 Hz FreeRTOS tasks, VSPI 2 MHz thermocouple acquisition, discrete filtered-derivative PID (`N_filter=100`), 13-bit 500 Hz LEDC PWM, and Python thermal modeling. |
| **[`SafePredict`](https://github.com/Ellops/SafePredict)** | `C` · `RP2040` · `PIO` · `LWIP` · `mbedTLS` | Predictive motor monitoring firmware on Raspberry Pi Pico (RP2040) combining MPU6050 vibration, DHT11 PIO capture, current sensing, moving-average filtering, SSD1306 OLED, and Wi-Fi telemetry. |
| **[`BitDog_C`](https://github.com/Ellops/BitDog_C)** | `C` · `RP2040` · `PIO ASM` · `CMake` | Modular Pico-SDK driver suite for BitDogLab hardware, including an 800 kHz WS2812B 5×5 LED matrix PIO state machine (`matrix.c` / `matrix.pio.h`) and SSD1306 I2C display drivers. |
| **[`VisualAttendanceTracker`](https://github.com/Ellops/VisualAttendanceTracker)** | `C` · `ESP32-CAM` · `Python` · `OpenCV` | Ultra-low-cost edge-to-cloud visual attendance tracker pairing an ESP-IDF OV2640 HTTP MJPEG server with a Python HOG 128-D `face_recognition` pipeline and CSV history logging. |
| **[`Esp32Construction`](https://github.com/Ellops/Esp32Construction)** | `C` · `ESP-IDF` · `FreeRTOS` · `SPIFFS` | Core ESP32 Device Creation Library built for the **SAIOT (UFRN)** IoT cloud platform: provisioning, JSON telemetry serialization, clock sync, and local persistence. |
| **[`iotweatherstation`](https://github.com/Ellops/iotweatherstation)** | `C` · `ESP8266` · `MQTT` | Open-source weather telemetry node with custom microsecond bit-banged DHT11 driver, UV & GPS readings, and MQTT publishing. |
| **[`ESP_GAMING`](https://github.com/Ellops/ESP_GAMING)** | `C` · `ESP-IDF` · `SPI` · `I2C` | Embedded graphics & power management experiments featuring ST7735S TFT SPI drivers, JPEG/PNG decoding, and AXP192 I2C PMIC control. |
| **[`solargrid-p2p`](https://github.com/Ellops/solargrid-p2p)** | `Solidity` · `Hardhat` · `Python` · `web3.py` | Decentralized P2P local solar energy trading MVP combining Solidity smart contracts (ERC-20, staking with `ReentrancyGuard` & Chainlink oracle, DAO) with a Python `web3.py` smart meter edge node. |

---

### Codebase & Architecture Footprint

<p align="center">
  <img src="./assets/code-footprint.svg" alt="Verified GitHub Codebase Breakdown and 5-Layer Silicon-to-Cloud Stack" width="100%" />
</p>

---

### Background & Capabilities

- **Experience:**
  - **Freelance Embedded Systems & Edge AI Specialist** — *Upwork, Workana & Direct Contracts* *(May 2023 – Present)* — Delivered 20+ IoT products for 4–5 clients (schematics, firmware, hand-built prototypes, manufacturing files), including an Edge AI queue monitor (YOLO on Raspberry Pi 5 + Hailo-8), an I2S-audio mouse-detection sensor, and a BLE health sensor; connected ESP devices to Dockerized MQTT / InfluxDB / Grafana backends; wrote and graded LLM-training tasks (Outlier AI).
  - **Embedded Systems Resident** — *EmbarcaTech (MCTI / Softex), IFRN* *(May 2024 – May 2025)* — Optimized real-time Edge AI vision on constrained embedded targets for fish recognition and biometric tracking; integrated cameras and sensors over SPI / I2C / UART with low-power routines; co-authored the residency's paper (*Revista ft*, 2026).
  - **IoT Research Developer** — *SAIOT Project @ UFRN* *(Jan 2021 – Dec 2024)* — Architected a reusable ESP32 C/C++ device library (provisioning, local persistence, MQTT/WebSocket telemetry) used across 40+ IoT devices; built sensor/actuator nodes and maintained containerized Node.js / React / MySQL / Redis services on GitLab.
  - **Embedded Systems Intern** — *Cabugi Solar* *(Feb 2022 – Apr 2023)* — Engineered C/C++ peripheral drivers and hardware PWM controllers on ESP32 / ARM Cortex-M; assisted with multi-layer PCB layout and SMT prototyping; verified signal integrity with oscilloscopes and logic analyzers.
- **Education:**
  - **B.Sc. in Mechatronics Engineering** — Federal University of Rio Grande do Norte (UFRN) *(2026)*
  - **B.Sc. in Science and Technology** — UFRN *(2023)* · **Academic Merit Award (Top Graduate of the Period)**
- **Publications, Registration & Certification:**
  - E. V. Lopes et al., "Design and implementation of an IoT based wheelchair for the treatment of spinal cord injuries," *IEEE MetroInd4.0&IoT 2023*, Brescia, Italy. [doi:10.1109/MetroInd4.0IoT57462.2023.10180020](https://doi.org/10.1109/MetroInd4.0IoT57462.2023.10180020)
  - A. K. M. da Silva, E. V. Lopes et al., "Quality classification and logistic traceability of tuna using computer vision" (in Portuguese), *Revista ft*, vol. 30, no. 157, Apr. 2026. [doi:10.69849/jn8fqd45](https://doi.org/10.69849/jn8fqd45)
  - **AcessaECT** — co-developer of INPI-registered software (UFRN, 2022) · **Embedded Systems & Edge AI Training**, 74 h — PNAAT (MCTI Futuro / Softex, 2026)
- **Core Toolkit:**
  - **Embedded & Low-Level:** `C`, `C++20 (Lock-Free / DSP)`, `Rust (no_std / Embassy)`, `Linux Kernel & Drivers`, `ESP-IDF (ESP32 / ESP32-C3 / ESP8266)`, `FreeRTOS`, `ARM Cortex-M / STM32`, `RP2040 / PIO`, `ATmega`, `Assembly`, `MicroPython`
  - **IoT, Security & Protocols:** `TGW1/TGW2 Binary (CRC-16 / TLV)`, `HMAC-SHA256`, `Ed25519 Signed A/B OTA (hardware-tested)`, `MQTT (Mosquitto)`, `TCP/IP`, `BLE`, `WebSockets`, `SPIFFS`
  - **Cloud, SDKs & Data:** `Rust (Loco.rs / Axum / Tokio / SQLx)`, `Rust ↔ Python (PyO3 / maturin, PyPI)`, `Python 3.11+ (asyncio / mypy --strict / Hypothesis / OpenCV)`, `Node.js`, `React`, `Docker`, `QEMU & Sanitizers (ASan/UBSan/TSan)`, `Telegraf`, `InfluxDB`, `Grafana`, `MySQL / SQLite`, `Redis`, `Linux`, `Git`
  - **Engineering CAD & Languages:** `PCB Design (Fusion 360 / Eagle)`, `Mechanical CAD & 3D Printing (Fusion 360)`, `SolidWorks`, `AutoCAD`, `MATLAB/Simulink` · Portuguese (Native), English (Advanced), Spanish & German (Basic)

---

<p align="center">
  <sub>Explore the full interactive portfolio at <a href="https://ellops.github.io/">ellops.github.io</a> &middot; Connect on <a href="https://www.linkedin.com/in/ellops/">LinkedIn</a> &middot; Reach out at <a href="mailto:ewerton.va.lopes@gmail.com">ewerton.va.lopes@gmail.com</a></sub>
</p>

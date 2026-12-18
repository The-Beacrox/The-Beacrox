# Hi, I'm Nguyễn Trần Quang 👋

### IC Design student · Physical Design (place & route, timing closure) · Ho Chi Minh City, Vietnam

Third-year **Semiconductor IC Design** student at FPT University (GPA 8.4/10).
I take digital blocks from netlist to routed layout with **Synopsys ICC2** and **Cadence Innovus**, and close
timing by hand when the tool stops. I'm looking for a **Physical Design internship**; long term I want to work on
full-chip integration, power optimization and timing signoff.

<p align="left">
<a href="https://www.linkedin.com/in/quang-nguyen-tran"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
</p>

---

## 🧑‍💻 About me

- Physical design: floorplan → power plan → placement → CTS → route → ECO, on three blocks so far
- MCMM timing closure: setup/hold, Vt swap, buffering, useful skew, DRV fixing
- Low-power implementation with UPF: power switches, isolation cells, multiple voltage areas
- RTL in Verilog/SystemVerilog, FPGA prototyping on Artix-7
- Research: hardware compression accelerator with a custom RV32I CPU (co-author, manuscript in preparation)
- Also build hardware: ESP32-S3 boards from schematic to firmware

---

## ⚙️ Tech stack

### EDA

<p align="left">
<img src="https://img.shields.io/badge/Synopsys_ICC2-5A2A82?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Cadence_Innovus-C4161C?style=for-the-badge"/>
<img src="https://img.shields.io/badge/OpenLane_%2F_OpenROAD-1F6FEB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Cadence_Virtuoso-7A1F1F?style=for-the-badge"/>
<img src="https://img.shields.io/badge/LTspice-900C3F?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Vivado-E01F27?style=for-the-badge"/>
<img src="https://img.shields.io/badge/ModelSim-0B5394?style=for-the-badge"/>
<img src="https://img.shields.io/badge/KiCad-314CB0?style=for-the-badge&logo=kicad&logoColor=white"/>
</p>

### Languages & scripting

<p align="left">
<img src="https://img.shields.io/badge/Verilog-000000?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SystemVerilog-2E3440?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Tcl-E4CC98?style=for-the-badge&logo=tcl&logoColor=black"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black"/>
<img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white"/>
<img src="https://img.shields.io/badge/C_Shell_%2F_awk-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white"/>
<img src="https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge"/>
</p>

### Platforms & tools

<p align="left">
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black"/>
<img src="https://img.shields.io/badge/Red_Hat_%2F_CentOS-EE0000?style=for-the-badge&logo=redhat&logoColor=white"/>
<img src="https://img.shields.io/badge/Vim-019733?style=for-the-badge&logo=vim&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/VMware-607078?style=for-the-badge&logo=vmware&logoColor=white"/>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
<img src="https://img.shields.io/badge/ESP--IDF-E7352C?style=for-the-badge&logo=espressif&logoColor=white"/>
</p>

---

## 🔬 Featured projects

### bslice: power-gated block, full-flow P&R

> Synopsys ICC2 O-2018.06, SAED32 nm 1P9M · Nov 2026 – present

- Block with 16 SRAMs, **1 197 power switches** and **512 isolation cells** (UPF power gating) at 196 MHz
- Wrote my own `generate_pg_script` for ICC2 2018, placed the switch grid with a via staircase, buffered 512 tri-state SRAM outputs
- Post-route: **0 setup / 0 hold violations on 3 MCMM scenarios** (worst setup +4 ps) using capture-side useful skew done by hand, no reroute
- Still open: 21 max-capacitance violations and chip finish

`ICC2` `UPF` `MCMM` `Useful skew` `Tcl`

[Repository](https://github.com/The-Beacrox/bslice-ICC2-PnR-LowPower)

### ORCA_TOP: multi-voltage full-flow P&R

> Synopsys ICC2, SAED32 nm · Aug 2026 – Sep 2026

- 40 SRAMs, 2 voltage areas, clocks up to 417 MHz
- Floorplan, PG mesh, `place_opt`, CTS with CCD, secondary-PG routing, `route_opt`
- Closed **0 setup / 0 hold on all scenarios** with 0 opens and 0 antenna violations, fixing the last paths by hand in 5 ECO rounds

`ICC2` `UPF` `CTS/CCD` `ECO`

[Repository](https://github.com/The-Beacrox/ICC2-PnR-Flow-ORCA_TOP)

### DTMF receiver: physical design optimization

> Cadence Innovus · team project

- Pushed the clock to **3.5 ns (+57 % frequency)** and cut core area by **20.7 %**, all clean with SI on, closed with manual ECO

`Innovus` `SI` `ECO`

Team repository, public link coming soon

### CROC SoC: chip-level P&R with IO ring

> ICTC final project, Cadence Innovus, IHP SG13G2 130 nm · Dec 2025 – Jan 2026

- Chip-level SoC with IO ring: 45.5k instances, 2 SRAMs, 3.39 mm² die, 100 MHz
- Floorplan (SRAM, halo, endcap, well-tap), power grid, placement, CTS with a 0.15 ns skew target, routing, ECO
- Timing closed at 100 MHz: **WNS +25 ps, TNS 0**, hold met, 0 shorts at 66.6 % placement density

`Innovus` `IO ring` `Open PDK`

### AI face-recognition attendance machine

> ESP32-S3, KiCad, ESP-IDF · May 2026 – Jul 2026

- 2-layer 83 × 42 mm PCB with 60 parts: 5 V → 3.3/2.8/1.2 V rails, CH340C USB-C auto-flash, USB ESD, PCF8574 I/O expander
- ESP-IDF firmware: on-device face recognition, AS608 fingerprint driver, LCD menu, CSV log, PIR wake

`ESP32-S3` `ESP-DL` `KiCad` `C`

[Repository](https://github.com/The-Beacrox/CDP-Biometric-Attendance)

### More

- [Embedded Linux labs](https://github.com/battousai1504-semi/linux-os-labs-and-assignments) (team of 4): U-Boot, Linux 5.15, BusyBox, kernel drivers on ARMv7 / QEMU
- [Rescue Robot Car](https://github.com/The-Beacrox/Rescue-Robot-Car): ESP32 robot with Wi-Fi web server, live telemetry, obstacle avoidance

---

## 🧭 The flow I work in

```text
   netlist + SDC + UPF
          │
          ▼
   ┌──────────────┐   die / core, macro placement, pins, blockages
   │  Floorplan   │
   └──────┬───────┘
          ▼
   ┌──────────────┐   PG mesh M1–M9, power switches, isolation
   │  Power plan  │
   └──────┬───────┘
          ▼
   ┌──────────────┐   MCMM, place_opt, DRV / congestion
   │  Placement   │
   └──────┬───────┘
          ▼
   ┌──────────────┐   skew target, CCD / useful skew, hold fix
   │     CTS      │
   └──────┬───────┘
          ▼
   ┌──────────────┐   SI-aware routing, route_opt, antenna, redundant vias
   │    Route     │
   └──────┬───────┘
          ▼
   ┌──────────────┐   Vt swap, sizing, buffering, clock skew by hand
   │     ECO      │
   └──────┬───────┘
          ▼
   filler · DRC / LVS · GDS
```

---

## 🎓 Education & certifications

- **FPT University, Ho Chi Minh City**: B.Eng. in Semiconductor IC Design, GPA 8.4/10 (Sep 2024 – present)
- **Fundamental of Physical Design**, IC Training Center (ICTC), class PD07 (Feb 2026)
- **Electrodynamics** (4 courses), KAIST via Coursera (Jun 2026)
- **CCNA: Introduction to Networks**, Cisco Networking Academy (Nov 2025)

Languages: Vietnamese (native) · English (fluent) · Chinese (conversational)

---

## 📊 GitHub stats

<p align="center">
<img src="https://github-readme-stats-fast.vercel.app/api?username=The-Beacrox&show_icons=true&theme=github_dark&hide_border=true"/>
</p>

<p align="center">
<img src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=The-Beacrox&layout=compact&theme=github_dark&hide_border=true"/>
</p>

# Nguyễn Trần Quang

**IC Design student · Physical Design (place & route, timing closure)** · Ho Chi Minh City, Vietnam

Third-year Semiconductor IC Design student at FPT University (GPA 8.4/10).
I take digital blocks from netlist to routed layout with Synopsys ICC2 and Cadence Innovus, and close timing by hand
when the tool stops. I am looking for a **Physical Design internship**; longer term I want to work on full-chip
integration, power optimization and timing signoff.

[LinkedIn](https://www.linkedin.com/in/quang-nguyen-tran)

---

### Focus

- **Physical design:** floorplan, power plan, placement, CTS, routing and ECO, completed on three blocks
- **Timing closure:** MCMM setup/hold, Vt swap, buffering, useful skew, DRV fixing
- **Low power:** UPF power switches, isolation cells, multiple voltage areas
- **RTL and FPGA:** Verilog/SystemVerilog, prototyping on Artix-7
- **Research:** hardware compression accelerator with a custom RV32I CPU (co-author, manuscript in preparation)

### Tools

<p>
<img src="https://img.shields.io/badge/Synopsys_ICC2-333333?style=flat-square"/>
<img src="https://img.shields.io/badge/Cadence_Innovus-333333?style=flat-square"/>
<img src="https://img.shields.io/badge/OpenLane_%2F_OpenROAD-333333?style=flat-square"/>
<img src="https://img.shields.io/badge/Cadence_Virtuoso-333333?style=flat-square"/>
<img src="https://img.shields.io/badge/LTspice-333333?style=flat-square"/>
<img src="https://img.shields.io/badge/Vivado-333333?style=flat-square"/>
<img src="https://img.shields.io/badge/ModelSim-333333?style=flat-square"/>
<img src="https://img.shields.io/badge/KiCad-333333?style=flat-square"/>
<br/>
<img src="https://img.shields.io/badge/Tcl-0B5394?style=flat-square"/>
<img src="https://img.shields.io/badge/Verilog-0B5394?style=flat-square"/>
<img src="https://img.shields.io/badge/SystemVerilog-0B5394?style=flat-square"/>
<img src="https://img.shields.io/badge/Python-0B5394?style=flat-square"/>
<img src="https://img.shields.io/badge/C%2FC%2B%2B-0B5394?style=flat-square"/>
<img src="https://img.shields.io/badge/C_Shell_%2F_awk-0B5394?style=flat-square"/>
<img src="https://img.shields.io/badge/Linux-0B5394?style=flat-square"/>
<img src="https://img.shields.io/badge/Git-0B5394?style=flat-square"/>
</p>

---

### Featured projects

#### [bslice: power-gated block, full-flow P&R](https://github.com/The-Beacrox/bslice-ICC2-PnR-LowPower)
*Synopsys ICC2 O-2018.06, SAED32 nm 1P9M · Nov 2026 – present*

- Block with 16 SRAMs, 1 197 power switches and 512 isolation cells (UPF power gating) at 196 MHz
- Wrote a `generate_pg_script` replacement for ICC2 2018, placed the switch grid with a via staircase, buffered 512 tri-state SRAM outputs
- Post-route: **0 setup / 0 hold violations on 3 MCMM scenarios** (worst setup +4 ps) through capture-side useful skew done by hand, with no reroute
- Open: 21 max-capacitance violations and chip finish

#### [ORCA_TOP: multi-voltage full-flow P&R](https://github.com/The-Beacrox/ICC2-PnR-Flow-ORCA_TOP)
*Synopsys ICC2, SAED32 nm · Aug 2026 – Sep 2026*

- 40 SRAMs, 2 voltage areas, clocks up to 417 MHz
- Floorplan, PG mesh, `place_opt`, CTS with CCD, secondary-PG routing, `route_opt`
- **0 setup / 0 hold on all scenarios**, 0 opens and 0 antenna violations; last paths fixed by hand in 5 ECO rounds

#### DTMF receiver: physical design optimization
*Cadence Innovus · team project · repository link to follow*

- Clock pushed to **3.5 ns (+57 % frequency)** and core area cut by **20.7 %**, clean with SI on, closed with manual ECO

#### CROC SoC: chip-level P&R with IO ring
*ICTC final project, Cadence Innovus, IHP SG13G2 130 nm · Dec 2025 – Jan 2026*

- Chip-level SoC with IO ring: 45.5k instances, 2 SRAMs, 3.39 mm² die, 100 MHz
- Floorplan (SRAM, halo, endcap, well-tap), power grid, placement, CTS with a 0.15 ns skew target, routing, ECO
- **WNS +25 ps, TNS 0** at 100 MHz, hold met, 0 shorts at 66.6 % placement density

#### [AI face-recognition attendance machine](https://github.com/The-Beacrox/CDP-Biometric-Attendance)
*ESP32-S3, KiCad, ESP-IDF · May 2026 – Jul 2026*

- 2-layer 83 × 42 mm PCB with 60 parts: 5 V → 3.3/2.8/1.2 V rails, CH340C USB-C auto-flash, USB ESD, PCF8574 I/O expander
- ESP-IDF firmware: on-device face recognition, AS608 fingerprint driver, LCD menu, CSV log, PIR wake

#### Other

- [Embedded Linux labs](https://github.com/battousai1504-semi/linux-os-labs-and-assignments) (team of 4): U-Boot, Linux 5.15, BusyBox and kernel drivers on ARMv7 / QEMU
- [Rescue Robot Car](https://github.com/The-Beacrox/Rescue-Robot-Car): ESP32 robot with Wi-Fi web server, live telemetry and obstacle avoidance

---

### Education and certifications

| | |
|---|---|
| **FPT University, Ho Chi Minh City** | B.Eng. Semiconductor IC Design, GPA 8.4/10 · Sep 2024 – present |
| **Fundamental of Physical Design** | IC Training Center (ICTC), class PD07 · Feb 2026 |
| **Electrodynamics** (4 courses) | KAIST via Coursera · Jun 2026 |
| **CCNA: Introduction to Networks** | Cisco Networking Academy · Nov 2025 |

Languages: Vietnamese (native), English (fluent), Chinese (conversational)

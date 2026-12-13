<p align="center">
  <img src="assets/banner.svg" alt="Gokul Sooraj — ECE · Digital Design · VLSI · Embedded" width="100%"/>
</p>

<p align="center">
  <a href="https://linkedin.com/in/gokul-sooraj"><img src="https://img.shields.io/badge/LinkedIn-gokul--sooraj-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:gokulsooraj53@gmail.com"><img src="https://img.shields.io/badge/Email-gokulsooraj53%40gmail.com-c8a24a?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Location-Thiruvananthapuram%2C%20Kerala-0b1f17?style=flat-square" alt="Location"/>
  <img src="https://img.shields.io/badge/B.Tech%20ECE-CGPA%209.1-5ef2a8?style=flat-square&labelColor=0b1f17" alt="CGPA 9.1"/>
</p>

---

### `1` General description

Third-year **Electronics & Communication Engineering** undergraduate at TKM College of Engineering, Kollam.
I work where the analog world meets digital logic: **ADC analog front ends, sequential logic and state machines,
signal processing on microcontrollers, and 2-layer PCBs** I can debug at the bench.

I'm heading toward **VLSI and digital design**, and I like projects that make me own the whole chain:
sensor → front end → ADC → firmware → board.

### `2` Features

- 🔌 **Mixed-signal front ends**: mic preamps, Hall-effect current sensing, resistor-divider scaling into ADC range
- 📈 **DSP on Cortex-M4**: FFT spectral analysis, digital filtering, wavelet denoising
- 🧮 **Digital design without a CPU**: hardware state machines from gates, flip-flops and counters
- 🛠️ **Board bring-up**: schematic → 2-layer PCB → solder → probe → fix
- 🩺 **Biomedical bias**: stethoscopes, closed-loop stimulation, physiological sensing

### `3` Pin configuration

| Pin group | Signals |
|---|---|
| **CORE** | Digital logic design (sequential logic, FSMs) · DSP (FFT, filtering) · Embedded systems |
| **HDL / LANG** | Verilog · Embedded C · Python |
| **ANALOG** | Analog front end · ADC interfacing · 2-layer PCB design · Board debugging |
| **MCU** | STM32 (Cortex-M4) · ESP32 · Arduino |
| **BUS** | ADC · GPIO · I²C · UART · Wi-Fi |
| **EDA** | Cadence (VLSI flow) · EasyEDA · Proteus · Tinkercad · Git |

<p>
  <img src="https://img.shields.io/badge/Verilog-1f2328?style=for-the-badge&logo=v&logoColor=c8a24a" alt="Verilog"/>
  <img src="https://img.shields.io/badge/Embedded%20C-1f2328?style=for-the-badge&logo=c&logoColor=c8a24a" alt="Embedded C"/>
  <img src="https://img.shields.io/badge/Python-1f2328?style=for-the-badge&logo=python&logoColor=c8a24a" alt="Python"/>
  <img src="https://img.shields.io/badge/STM32-1f2328?style=for-the-badge&logo=stmicroelectronics&logoColor=c8a24a" alt="STM32"/>
  <img src="https://img.shields.io/badge/ESP32-1f2328?style=for-the-badge&logo=espressif&logoColor=c8a24a" alt="ESP32"/>
  <img src="https://img.shields.io/badge/Arduino-1f2328?style=for-the-badge&logo=arduino&logoColor=c8a24a" alt="Arduino"/>
  <img src="https://img.shields.io/badge/EasyEDA-1f2328?style=for-the-badge&logo=easyeda&logoColor=c8a24a" alt="EasyEDA"/>
  <img src="https://img.shields.io/badge/Firebase-1f2328?style=for-the-badge&logo=firebase&logoColor=c8a24a" alt="Firebase"/>
</p>

### `4` Functional block diagram

```mermaid
flowchart LR
    S["Sensors<br/>mic · GSR · ECG/PPG<br/>IMU · ACS712"] --> AFE["Analog front end<br/>amplify · filter · scale"]
    AFE --> ADC["ADC"]
    ADC --> MCU["MCU firmware<br/>STM32 · ESP32"]
    MCU --> DSP["DSP<br/>FFT · filters · wavelets"]
    MCU --> IO["Actuation / alerts<br/>stimulation · LEDs"]
    MCU --> NET["Wi-Fi → cloud<br/>dashboards"]
    FSM["Discrete logic<br/>gates · flip-flops · counters"] -. "no-CPU designs" .-> IO
```

### `5` Application circuits (projects)

| # | Project | What it shows | Stack |
|:-:|---|---|---|
| 01 | 🧠 **[Closed-Loop Bio-Adaptive TENS Unit](https://github.com/gokulsooraj53-star/bio-adaptive-tens)** · *in progress* | ESP32 controller that adapts stimulation intensity from GSR, heart-rate and motion; AFE blanking against HV pulses; current-sense safety cutoff | `ESP32` `Mixed-signal` `Biomedical` |
| 02 | 🩺 **[Digital Stethoscope with Real-Time DSP](https://github.com/gokulsooraj53-star/digital-stethoscope-dsp)** | STM32 Black Pill + MAX4466 capture; FFT, filtering and adaptive wavelet-regression denoising to separate heart and lung sounds | `STM32` `DSP` `Python` |
| 03 | ⚙️ **[Water Pump Failure Prediction](https://github.com/gokulsooraj53-star/pump-failure-prediction)** | Predictive maintenance from vibration (MPU6050/I²C), current, voltage and temperature; green/yellow/red alerts; 2-layer PCB | `Arduino` `I²C` `PCB` |
| 04 | ☀️ **[IoT Solar Panel Health Monitor](https://github.com/gokulsooraj53-star/solar-panel-health-monitor)** | ESP32 + ACS712 V/I/P measurement streamed to Firebase; live web dashboard, health evaluation, analytics | `ESP32` `IoT` `Firebase` |
| 05 | 🔐 **[Discrete-Logic Digital Code Lock](https://github.com/gokulsooraj53-star/discrete-logic-code-lock)** | 4-bit passcode lock as a hardware state machine: gates, flip-flops, counters, no MCU; breadboard → PCB | `Digital design` `FSM` `PCB` |

### `6` Electrical characteristics

| Parameter | Value |
|---|---|
| Degree | B.Tech, Electronics & Communication Engineering, TKM College of Engineering (2024 – 2028) |
| CGPA | **9.1 / 10** (till date) |
| Class XII | 92%, Loyola School, Thiruvananthapuram |
| Certifications | Cadence Workshop (VLSI flow & simulation) · STM32 Workshop · NPTEL Internet of Things (**Elite**) · EV Workshop, NIT Calicut |
| Leadership | Web Team, IEEE Student Branch · Execom Member, TKMCE |
| Languages | English · Hindi · Malayalam |

### `7` Ordering information

Looking for **internships in VLSI, digital design, or embedded hardware**.
Reach me on [LinkedIn](https://linkedin.com/in/gokul-sooraj) or at **gokulsooraj53@gmail.com**.

<sub>Datasheet subject to change without notice; the engineer is under active development. 🔧</sub>

# Injector Analyzer Project

### Purpose
A compact, open-source platform for **driving and analyzing fuel injectors**.  
The goal is to create a test bench capable of:
- Driving up to **6 injectors** with ECU-realistic pulse patterns  
- **Measuring and visualizing current profiles** with high temporal resolution  
- Logging data for media production, diagnostics, and educational use  

---

## 🚗 1. Injector Type
**Bosch 0 280 150 785** (Volvo 850)  
- High-impedance (14 Ω) → *saturation drive*  
- Flow: 237 g/min @ 3 bar (n-heptane)  
- No need for Peak & Hold  
- Typical current: 0.8 A steady-state @ 14 V  
- Opening time: ~1 ms  
- Full opening: ≥2 ms

---

## ⚙️ 2. ECU Pulse Simulation
Driven via Arduino or compatible MCU (UNO, Nano, etc).

### Features
- 6-cyl, 4-stroke pattern → `frequency = RPM / 120`
- Simulated sweep: **1000 → 8500 RPM** in 5 s
- Pulse width: **2 → 11 ms**
- Continuous up/down sweep (no pause)

### Example Code (1-channel)
```cpp
const int injectorPin = 9;
const int rpmStart = 1000;
const int rpmEnd   = 8500;
const int sweepTime = 5000;
const float pwIdle_ms = 2.0;
const float pwFull_ms = 11.0;

void setup() {
  pinMode(injectorPin, OUTPUT);
  digitalWrite(injectorPin, LOW);
}

void loop() {
  simulateSweep(rpmStart, rpmEnd);   // up
  simulateSweep(rpmEnd, rpmStart);   // down
}

void simulateSweep(int startRpm, int endRpm) {
  unsigned long startTime = millis();

  while (millis() - startTime < sweepTime) {
    float progress = (millis() - startTime) / (float)sweepTime;
    float rpm = startRpm + progress * (endRpm - startRpm);

    float freq = rpm / 120.0;
    float period_us = 1e6 / freq;

    float loadFactor = (endRpm > startRpm) ? progress : (1.0 - progress);
    float pulseWidth_ms = pwIdle_ms + loadFactor * (pwFull_ms - pwIdle_ms);
    unsigned long on_us = (unsigned long)(pulseWidth_ms * 1000.0);
    if (on_us > period_us - 100) on_us = period_us - 100;

    digitalWrite(injectorPin, HIGH);
    delayMicroseconds(on_us);
    digitalWrite(injectorPin, LOW);

    unsigned long off_us = period_us - on_us;
    if (off_us > 16000) {
      delay(off_us / 1000);
      delayMicroseconds(off_us % 1000);
    } else {
      delayMicroseconds(off_us);
    }
  }
}
```

---

## ⚡ 3. Power Stage (MOSFET Board)
Each channel uses:
- **N-channel MOSFET** (IRLZ44N or similar, 60–100 V, logic-level gate)
- **Gate resistor:** 100 Ω  
- **Flyback protection:** 58 V TVS diode between drain (+) and +12 V
- **DTM06-2S connector** for injector output
- **Common 12–14 V power bus**

Optional: add LED indicator (with 1 kΩ series resistor) across injector.

---

## 🔍 4. Current Measurement Options

### A. Entry-level: INA219
- 12-bit, 532 samples/s → ~1.9 ms/sample  
- Great for DC and low-speed pulse averages  
- Not enough bandwidth for sub-millisecond transients  

Use for:
- Health monitoring  
- Comparative flow testing  
- Long-term logging

### B. Advanced: High-Speed Scope Board
For full waveform visualization.

#### Recommended Components
| Function | Part | Notes |
|-----------|------|-------|
| Current shunt | 0.05 Ω, 1%, 2 W (WSL2512) | per channel |
| Amplifier | INA240A1 | 400 kHz BW, 50 V common mode |
| ADC | ADS131M06 | 6-channel simultaneous sampling, 1 MS/s total |
| MCU | Teensy 4.1 / STM32H7 / ESP32-S3 | SPI + USB streaming |
| TVS protection | 58 V SMAJ58A | across MOSFET drain-source |

#### Expected performance
- ≥100 kHz sampling per channel  
- 16-bit resolution  
- Real-time streaming to PC  
- Shows opening ramp, magnetic saturation, closing transient  

---

## 💻 5. Visualization
### Option A – Simple
Use Arduino Serial Plotter or Python (matplotlib) to view INA219 logs.

### Option B – High-speed
Python + PyQtGraph viewer:
- Plots 6 current traces in real time  
- Displays RPM, pulse width, and status  
- Logs CSV for replay or export to video

---

## 🧰 6. Suggested Board Architecture
```
12V Input → Power Rail → 6× MOSFET + TVS + Shunt → 6× INA240 → ADC → MCU → USB-C → PC
```
Add connectors:
- 1× DTM12-2S (injector harness)
- 1× XT60 (power)
- 1× 4-pin JST (I²C/SPI expander)
- 1× USB-C (data/power)

---

## 🧪 7. Future Add-ons
- PWM control per injector for sequential firing  
- CAN output for integration with ECUs  
- Temperature sensors for coil heating studies  
- Python app with RPM sweep control and data export  
- Support for alternative injector harnesses (EV1, EV6, DTM, etc.)

---

## 🧠 8. Summary
| Feature | Status | Notes |
|----------|---------|-------|
| ECU pulse simulation | ✅ | 1000–8500 RPM, 2–11 ms PW |
| Saturation drive | ✅ | High-impedance injectors |
| Peak-Hold | ❌ | Not needed for Bosch 14 Ω type |
| 6-channel measurement | 🔧 Planned | Using INA240 + ADS131M06 |
| Live visualization | 🔧 Planned | PyQtGraph or Grafana dashboard |

---

### 💬 Author notes
This project originated from hands-on experiments with Bosch injectors on an Arduino-controlled test bench.  
The goal is to merge **mechanical realism**, **electronic insight**, and **media-ready data** —  
turning injector behavior into something *visible, measurable, and shareable*.

---

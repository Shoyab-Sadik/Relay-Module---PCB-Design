# 1-Channel Relay Module - by Pico Robotics

**Author:** M. Shoyab Sadik  
**Organization:** Pico Robotics  
**Contact:** [LinkedIn Profile](https://www.linkedin.com/in/shoyabsadik/)  

----

## Overview  

This project is a **1-Channel Relay Module** designed for switching AC or DC loads using a low-voltage control signal. It is fully through-hole, making it easy for hobbyists and beginners to assemble on a PCB.  

The module can be used in **home automation, IoT projects, robotics, or any electronics project** requiring load switching.  

---

## Features  

- 1 Channel Relay (5V)  
- Through-hole design for easy soldering  
- Indicator LEDs (Red: Relay ON, Green: Power ON)  
- Protection diode (1N4007) to prevent back EMF  
- Current-limiting resistors (220Ω) for LEDs  
- Compact PCB design using EasyEDA  

---

## Components  

| Component             | Quantity | Notes                  |
|----------------------|----------|----------------------|
| BC557                  | 1        | PNP Transistor        |
| 5V Relay               | 1        | Standard through-hole |
| P1 Block Terminal      | 1        | For load connection   |
| Header (Male rail)     | 1        | For control input     |
| 220Ω Resistor          | 2        | For LEDs              |
| LED Red (3mm)          | 1        | Relay status          |
| LED Green (3mm)        | 1        | Power indicator       |
| 1N4007 Diode           | 1        | Flyback protection    |

---

## Wiring  

### Control Side  

- **VCC:** 5V DC supply  
- **GND:** Ground  
- **IN:** Relay control signal  

### Load Side  

- Connect your AC/DC load to the **block terminal (P1)** according to the relay rating.  

---

## Notes  

- Ensure the **relay voltage rating** matches your control circuit.  
- Always double-check **AC wiring safety**.  
- The module is designed for **low to medium current loads** (as per your relay specifications).  
- All components are **through-hole**, making it beginner-friendly for soldering.  

---

## EasyEDA Files  

- `1CH_Relay.easyeda` → Source design for EasyEDA  
- `1CH_Relay.json` → EasyEDA project JSON export  
- `Gerber.zip` → Files for PCB fabrication  

> All files can be found in the `/EasyEDA` folder in this repository.  

---

## Author / Contact  

**M. Shoyab Sadik** – Pico Robotics  

- [LinkedIn Profile](https://www.linkedin.com/in/your-profile/)  
- Contact Number: 01575317604  

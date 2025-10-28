# Humidity Sensor Design for Smart Food Packaging (VLSI Project)

##  Project Overview

This repository contains the complete design, simulation, and documentation for a **CMOS-based humidity sensor** intended for integration into **biodegradable smart food packaging**. The project was developed as part of the **EEE 4861 VLSI Design** course at the **Islamic University of Technology (IUT)**.

The sensor uses a **3-stage CMOS ring oscillator** with a **humidity-sensitive capacitive element** to detect changes in relative humidity (RH) inside food packaging. The output frequency shifts proportionally with RH, enabling real-time food quality monitoring.

---

##  Objectives

- Design a low-cost, low-power CMOS humidity sensor using VLSI design principles.
- Simulate and validate the sensor using **Cadence Virtuoso** with **gpdk045 technology**.
- Propose integration of the sensor into **biodegradable packaging materials** like **Polylactic Acid (PLA)**.
- Develop a **decision-making framework** aligned with **Bangladesh Environmental Conservation Rules 2023**.
- Address food safety, sustainability, and waste reduction in the context of Bangladesh.

---
<img width="1237" height="656" alt="diagram-export-8-24-2025-6_57_51-PM" src="https://github.com/user-attachments/assets/0806bd92-2ebf-45a5-9bc3-4cf38396dfd4" />
<img width="1036" height="687" alt="image" src="https://github.com/user-attachments/assets/fde1aebf-4bb1-432a-ae41-cd8c20abf139" />


##  Tools Used

- **Cadence Virtuoso** – Schematic design, SPICE simulation, layout, DRC/LVS
- **Microwind** – Stick diagram design and conceptual verification
- **GPDK045** – 45 nm CMOS technology library
<img width="1104" height="620" alt="image" src="https://github.com/user-attachments/assets/695ef87f-46c3-4076-867b-80ead6b43858" />

---

##  Sensor Performance Summary

| Parameter | Value |
|-----------|--------|
| Frequency Range | 7.55 – 8.50 MHz |
| RH Range | 20% – 80% |
| Sensitivity | ~15.8 kHz/%RH |
| Capacitance Range | 1.0 – 1.5 pF |
| Resolution (1% RH) | ≥ 63 µs gate time |

---
<img width="2023" height="1296" alt="diagram-export-8-24-2025-7_02_54-PM" src="https://github.com/user-attachments/assets/331625c9-9a8c-4a3b-b694-b8cc480844b6" />
<img width="953" height="486" alt="image" src="https://github.com/user-attachments/assets/773f9bc4-bb84-4ab9-96a0-9aac79c3303c" />

---

##  Key Features

- **CMOS-Compatible**: Designed using standard 45 nm CMOS process.
- **Digital Output**: Frequency-based output for easy microcontroller interfacing.
- **Biodegradable Integration**: Designed for PLA-based packaging.
- **Battery-Free Operation**: Supports RFID/NFC for wireless readout.
- **Decision Framework**: Includes a threshold-based alert system for food safety.

---
<img width="1245" height="744" alt="image" src="https://github.com/user-attachments/assets/1a328839-9168-4629-a9e0-55f6fd4941ed" />
<img width="992" height="747" alt="image" src="https://github.com/user-attachments/assets/8527cf56-c327-4870-b42e-81e34cd7db15" />
<img width="1042" height="773" alt="image" src="https://github.com/user-attachments/assets/4d012e86-8dc6-46c0-aa77-6a448f2bb845" />

##  Project Phases

1. **Literature Review** – Study of smart packaging and biodegradable materials.
2. **Circuit Design** – 3-stage ring oscillator with humidity-sensitive capacitor.
3. **Simulation** – Transient and parametric analysis in Cadence.
4. **Physical Design** – Stick diagram and layout creation.
5. **Integration Proposal** – Sensor embedding in PLA packaging.
6. **Decision Algorithm** – Rule-based system for food quality alerts.

---
<img width="870" height="1163" alt="image" src="https://github.com/user-attachments/assets/2dd4d45a-852c-4c67-b3c3-f3adaea4938f" />

##  Sustainability & Compliance

- Aligns with **Bangladesh Environmental Conservation Rules 2023**.
- Uses **biodegradable PLA** to reduce plastic waste.
- Promotes **food safety** and **reduced post-harvest loss**.

---

##  Authors

- **Feehad Kamal** (200021218)
- **Shafin Ibnul Mohasin** (200021244)
- **K.M. Sirazul Monir** (200021247)

**Supervisor:**  
Dr. Md Masum Billah  
Assistant Professor, Dept. of EEE, IUT

---

##  License

This project is for academic and research purposes. Please cite appropriately if used.

---

##  Contact

For questions or collaborations, please open an issue or contact the authors via the university email system.


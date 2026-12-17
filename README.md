# Performance Comparison of Single-Mode Optical Fibers Using a 1×2 Optical Coupler

## Project Overview
This project focuses on the design, simulation, and experimental evaluation of a 1×2 optical coupler-based signal distribution system using single-mode optical fibers.

The system distributes an optical signal into two fiber branches of different lengths and evaluates their transmission performance using optical power measurements, eye diagrams, Q-factor, and Bit Error Rate (BER).

## System Specifications
- **Bit Rate:** 10 Gbps
- **Operating Wavelength:** 1550 nm
- **Optical Source:** Continuous-Wave (CW) Laser
- **Modulation:** Mach-Zehnder Modulator (MZM), NRZ
- **Optical Coupler:** 1×2 Power Splitter (50:50)
- **Transmission Medium:** Single-Mode Optical Fiber (SMF)
- **Fiber Lengths:** 10 km and 50 km
- **Optical Receiver:** PIN Photodiode

## Work & Analysis
- Design and simulation of a dual-branch optical communication link.
- Analysis of optical power distribution and coupler splitting losses.
- Optical link power budget calculations.
- Performance evaluation at different fiber lengths.
- Investigation of transmitter launch power and chromatic dispersion effects.
- Analysis of received signals, eye diagrams, Q-factor, and BER.
- Laboratory demonstration and measurement of optical power using a 1×2 optical coupler.
- Comparison of theoretical, simulated, and experimental results.

## Tools & Software
- **OptiSystem 7:** Optical communication system design and simulation.
- **Laboratory Equipment:** 1550 nm laser source, 1×2 optical coupler, and single-mode fiber spools.

## Project Files
This repository includes:
- **OptiSystem Simulation File:** Complete optical link model with two fiber branches and receiver analysis.
- **MATLAB Code:** Mathematical modelling and performance analysis of the optical communication system.

## Key Findings
- The simulated 1×2 coupler demonstrated approximately 3.11 dB splitting loss per output.
- The 10 km branch achieved better received power and signal quality than the 50 km branch.
- Fiber attenuation was identified as the primary factor responsible for the performance difference between the two branches.
- Laboratory measurements demonstrated a practical power distribution close to the expected 50:50 splitting ratio.

## Academic Information
- **Course:** ES-425L Fiber Optics Communication Lab
- **Project Type:** Undergraduate Laboratory Project
- **Submitted by:** Dua Amir
- **Instructor:** Engr. Wajahat Ali Khan
- **Institution:** GIKI

## Reference
G. Keiser, *Optical Fiber Communications*, 5th Edition, McGraw-Hill Education, 2013.

---

*An undergraduate project exploring optical communication system design, simulation, and experimental characterization.*

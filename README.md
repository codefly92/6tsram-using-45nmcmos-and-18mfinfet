# Energy-Efficient 6T SRAM Design – CMOS vs FinFET

This project presents the design and simulation of a **6-transistor (6T) SRAM cell** using **45 nm CMOS** and **18 nm FinFET** technologies. The objective is to improve **power efficiency**, **leakage control**, and **stability** in low-power, high-performance memory applications such as **IoT devices**, **wearables**, and **biomedical implants**.

##  Project Overview
With the rapid scaling of integrated circuits, traditional CMOS memory designs face challenges like short-channel effects, high leakage, and reduced noise margins. FinFET-based SRAM offers better gate control, lower leakage currents, and improved stability, making it ideal for energy-constrained applications. This project compares both technologies using **Cadence Virtuoso**, analyzing metrics such as **read/write delay**, **power consumption**, and **static noise margin (SNM)**.

##  Key Features
- Designed and simulated **6T SRAM cells** using **Cadence Virtuoso**.
- Compared **45 nm CMOS** and **18 nm FinFET** implementations.
- Achieved ~**50% lower power consumption** with FinFET.
- Significantly **reduced leakage current** and improved reliability.
- Enhanced **read/write stability** through butterfly curve analysis.
- Targeted applications in **IoT**, **wearables**, and **biomedical systems**.

##  Tools & Technologies
- **Cadence Virtuoso** – circuit design and simulation
- **CMOS 45 nm** and **FinFET 18 nm** technology nodes
- Static noise margin (SNM) analysis
- Power, delay, and leakage evaluation

##  Results Summary
- **Read delay** remained similar across both designs (~20 ns).
- **Write delay** improved from ~5 ns (CMOS) to ~3 ns (FinFET).
- **Power consumption** reduced from ~70 nW (CMOS) to ~35 nW (FinFET).
- **Leakage current** decreased drastically with FinFET (~0.036 nA).

##  Folder Structure

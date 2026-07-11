# IoT-based Smart Disaster Alert System (Cisco Packet Tracer)

[![Project Demo](https://img.shields.io/badge/YouTube-Video%20Demo-red?logo=youtube&logoColor=white)](https://youtu.be/YJR4pM5KwUk?si=8yOX9XzsuRVnELZ8)
[![Academic Status](https://img.shields.io/badge/Status-Academic%20Project-blue)](#)
[![Field](https://img.shields.io/badge/Domain-IoT%20%26%20Automation-emerald)](#)

An autonomous, **IoT-based Disaster Management & Safety System** fully simulated and configured within **Cisco Packet Tracer**. This project demonstrates how interconnected smart sensors can detect critical environmental hazards (such as fire, smoke, high water levels, or unauthorized motion) and instantly trigger automated fail-safe alert actuators to minimize response delay.

---

##  Main Project Highlights

*   **Purpose:** To showcase an automated IoT network capable of early hazard detection and quick emergency response without manual human intervention.
*   **Real-time Monitoring:** Continuous polling of environmental parameters via multi-sensor tracking zones.
*   **Low-latency Automation:** Direct programmatic communication between sensors and actuators through a centralized gateway to ensure immediate public safety warnings.

---

##  Network Design & Topology Diagram

### Project Topology Matrix
This is the complete star-topology framework designed inside the simulation, showing wireless and wired links bridging the sensors back to the core tracking controller.

![Smart Disaster Alert System Topology](topology.png)

---
##  Project Walkthrough & Video Tutorial
A complete video overview detailing step-by-step device configurations, threshold rules, and structural testing phases is available on YouTube:

 **[Watch the Full Step-by-Step Guide on YouTube](https://youtu.be/YJR4pM5KwUk?si=8yOX9XzsuRVnELZ8)**


## System Component & Data Flow Taxonomy

The operational logic is mapped into a clear inputs-to-outputs data flow:

```text
[ IoT Sensors ]  ──(Analog Data)──>  [ Home Gateway ]  ──(Logic Trigger)──>  [ Actuators & Alerts ]
  - Smoke Detector                     - Central Hub                           - Audio Siren
  - Water Level Monitor                                                        - Flashing Smart Light
  - Temp Monitor                                                               - Remote Laptop Monitor
  - Motion Detector
```

---

##  How to Run the Simulation

1. **Download Project Assets:** Download or clone this repository to your local machine.
2. **Launch Simulation:** Open the `Smart_Disaster_Alert_System.pkt` file using **Cisco Packet Tracer (v8.0 or higher)**.
3. **Execution & Interaction:**
   * Switch the tracking environment toggle to **Realtime Mode** to watch dynamic operations.
   * *To test automated hazards:* Hold the `Alt` key and interact with environment elements (e.g., spraying smoke near the Smoke Detector or altering water variables) to watch the system dynamically activate the flashing light indices and sound the high-decibel siren.

---


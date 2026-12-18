# Vendawa (`Vendawa_v1`)

> **Automated, Prescription-Verified Medication Dispensing System**  
> Built by **Newton Kamau** · [Portfolio](https://engnewtonkamau.vercel.app) · [GitHub](https://github.com/newton_f150)

---

## 💡 Why I Want to Build Vendawa

Manual medication dispensing in busy hospitals, outpatient clinics, and pharmacies is slow, repetitive, and vulnerable to human error. A single mix-up in dosage or medication pack can put a patient's life at risk, while long pharmacy queues waste critical time for both patients and overworked healthcare staff.

I started building **Vendawa (`Vendawa_v1`)** to solve that gap using the same level of engineering rigor found in industrial automation. My goal is to create an affordable, locally deployable, pharmaceutical-grade dispensing system that eliminates manual dispensing errors, speeds up patient turnaround, and gives clinics a verifiable digital trail for every single dose handed out.

---

## 🧩 What Vendawa Is

**Vendawa** is a mechatronics-based, automated medication dispensing platform that merges **industrial PLC control**, **embedded electronics**, **edge computing**, and **full-stack software** into one cohesive machine.

Unlike standard commercial snack vending machines (such as my separate school retail project, `Vendica_v1`), Vendawa is engineered specifically around **pharmaceutical safety and accountability**. Every release is gated by prescription verification, hardware safety interlocks, and closed-loop sensor confirmation before the machine ever marks an order as complete.

---

## ⚙️ What It Does

Vendawa handles the full medication pickup workflow—from scanning a doctor-issued prescription to confirming the physical pack is in the tray and updating the pharmacy's records in real time.

### End-to-End Workflow
1. **Prescription Verification:** A patient or pharmacist scans a QR code or barcode prescription at the flush-mounted Raspberry Pi 5 touchscreen terminal.
2. **Backend Validation:** The Rust API checks the prescription against PostgreSQL to verify authenticity, dosage, expiry status, and live stock availability.
3. **Order Queueing & Dispatch:** Validated orders enter the dispense queue and transmit a structured command to the Siemens PLC and STM32/ESP32 control layer.
4. **Safe Mechanical Actuation:** The PLC verifies all door and E-Stop safety interlocks before driving the corresponding dispensing chute or actuator.
5. **Dual-Sensor Dispense Confirmation:** Two independent sensors verify that the medication pack physically dropped and exited into the pickup tray—preventing "ghost dispenses" if a slot jams or runs empty.
6. **Real-Time Audit Logging:** The dispense result (or fault alert) is immediately logged to the database and pushed to the pharmacist's Next.js monitoring dashboard.

---

## 🛠 How It's Built (Core Subsystems)

* **Mechanical & CAD:** Cabinet layout, dispensing chutes, pickup tray, and actuator mounts designed in **SolidWorks**.
* **Industrial Automation (PLC & HMI):** Deterministic dispensing logic, safety interlocks, fault latching, and operator diagnostics built in **Siemens TIA Portal V21** (Organization, Function, and Data Blocks plus HMI screens).
* **Embedded Edge:** **STM32 / ESP32** microcontrollers handling low-level actuator driving, dual-sensor reading, and hardware telemetry.
* **POS & Kiosk Terminal:** **Raspberry Pi 5** with a capacitive touchscreen and 2D barcode/QR scanner for patient/pharmacist interaction, queue management, and POS checkout/release flow.
* **Backend & Database:** **Rust** (`axum`, `sqlx`, `tokio`) and **PostgreSQL** powering prescription validation, inventory tracking, role-based access, and immutable audit logs.
* **Websites & Dashboard:** **Next.js** web interfaces for live stock monitoring, fault alerts, dispense history, and public product documentation.

---

## 🛡 Safety & Reliability Guarantees

* **No-Ghost-Dispense Protection:** If dual-sensor confirmation does not trigger within the timeout window, the system flags a jam or empty-slot fault instead of marking the prescription as fulfilled.
* **Hardware Interlocks:** Open service doors or a triggered E-Stop immediately inhibit all mechanical actuation.
* **Full Traceability:** Every dispense event links a timestamp, prescription ID, slot ID, and physical confirmation result.

---

## 📌 Project Status & Media

*This README is a living document. As each subsystem is finalized, I will drop in the corresponding visuals, exports, and links below:*

* **SolidWorks CAD Diagrams & Renders:** *(coming soon)*
* **POS & Kiosk UI Screenshots:** *(coming soon)*
* **Siemens TIA Portal PLC Program Blocks & HMI Screens:** *(coming soon)*
* **Electrical / PCB Schematics:** *(coming soon)*
* **Websites & Dashboard Links:** *(coming soon)*
* **Demo Video:** *(coming soon)*

---

## 📌 Project Status & Media

*This README is a living document. All visuals and demos are pulled directly from the `assets/` folder in this repository.*

### 🔩 SolidWorks CAD Diagrams & Renders
![Vendawa Main Assembly](assets/solidworks-assembly.png)
![Dispensing Chute Detail](assets/solidworks-chute.png)

### 🖥 POS & Kiosk Terminal UI
![Vendawa POS & Kiosk UI](assets/pos-kiosk-ui.png)

### 🏭 Siemens TIA Portal PLC Program Blocks & HMI Screens
![PLC Program Blocks](assets/plc-program-blocks.png)
![HMI Overview Screen](assets/hmi-overview.png)

### ⚡ Electrical & PCB Schematics
![Electrical Schematic](assets/electrical-schematic.png)

### 🌐 Websites & Monitoring Dashboard
![Pharmacist Dashboard](assets/web-dashboard.png)
* **Dashboard:** *(add live URL)*
* **Product Website:** *(add live URL)*

### 🎥 Hardware & System Demo Video
> Note: On GitHub, dragging and dropping an `.mp4` directly into your README editor automatically creates a playable inline video embed. You can also link or embed it directly from `assets/`:

<video src="assets/vendawa-demo.mp4" controls width="100%"></video>

*(If your Markdown viewer doesn't render `<video>` tags directly, use a clickable thumbnail or direct link instead:)*
[![Watch Vendawa Demo](assets/demo-thumbnail.png)](assets/vendawa-demo.mp4)

## 📄 License

Proprietary / All Rights Reserved — **Newton Kamau** (Lydatron / Vendawa).
# 📡 UART Communication System with FIFO Buffer

### FSM-Based Serial Communication Architecture using Verilog HDL

![Verilog](https://img.shields.io/badge/Language-Verilog-blue)
![UART](https://img.shields.io/badge/Protocol-UART-green)
![FIFO](https://img.shields.io/badge/Memory-FIFO-orange)
![Vivado](https://img.shields.io/badge/Tool-Xilinx%20Vivado-red)

---

## 📌 Project Overview

This project implements a complete UART (Universal Asynchronous Receiver Transmitter) Communication System using Verilog HDL. The design integrates a UART Transmitter (TX), UART Receiver (RX), FIFO Buffer, Baud Rate Generator, and an FSM-Based Controller to achieve reliable serial data communication.

The system supports buffered data transfer, parity-based error detection, framing validation, and synchronized transmission control, making it suitable for FPGA-based embedded communication applications.

---

## 🎯 Project Objectives

| Objective               | Description                                |
| ----------------------- | ------------------------------------------ |
| Reliable Communication  | Enable robust serial data transfer         |
| Data Buffering          | Store and manage incoming data efficiently |
| Error Detection         | Detect parity and framing errors           |
| Flow Control            | Coordinate FIFO and UART operations        |
| Hardware Implementation | Develop a synthesizable RTL design         |

---

## ✨ Key Features

| Feature                    | Description                                   |
| -------------------------- | --------------------------------------------- |
| 📤 UART Transmitter        | Serializes parallel data into UART frames     |
| 📥 UART Receiver           | Reconstructs serial data into parallel format |
| 🧠 FSM-Based Controller    | Controls transmission workflow                |
| 📦 FIFO Buffer             | Temporary storage for smooth data flow        |
| ⏱ Baud Rate Generator      | Synchronizes communication timing             |
| ⚠ Error Detection          | Supports parity and framing error checks      |
| 🔄 Automatic Data Transfer | FIFO-to-UART communication management         |
| 🎯 FPGA Ready              | Fully synthesizable RTL implementation        |

---

## 🏗️ System Architecture

```text
Input Data
    │
    ▼
 FIFO Buffer
    │
    ▼
Controller FSM
    │
    ▼
UART Transmitter
    │
    ▼
Serial Channel
    │
    ▼
UART Receiver
    │
    ▼
Recovered Data
```

The architecture ensures reliable end-to-end communication through buffering, timing synchronization, and error-checking mechanisms.

---

## 📡 UART Transmitter (TX)

| Feature               | Function                                |
| --------------------- | --------------------------------------- |
| FSM-Based Design      | Controls frame generation               |
| Start Bit Generation  | Indicates beginning of transmission     |
| Data Serialization    | Converts parallel data to serial format |
| Parity Bit Generation | Enables error detection                 |
| Stop Bit Generation   | Marks end of frame                      |
| Busy Signal           | Indicates active transmission           |
| Transmission Counter  | Tracks transmitted frames               |

---

## 📥 UART Receiver (RX)

| Feature                       | Function                       |
| ----------------------------- | ------------------------------ |
| FSM-Based Reception           | Controls data recovery process |
| Serial-to-Parallel Conversion | Reconstructs transmitted data  |
| Parity Checker                | Detects transmission errors    |
| Stop Bit Verification         | Detects framing errors         |
| rx_done Signal                | Indicates successful reception |

---

## 📦 FIFO Buffer

| Feature         | Function                          |
| --------------- | --------------------------------- |
| 4 × 8 Memory    | Stores transmission data          |
| Write Operation | Accepts incoming data             |
| Read Operation  | Supplies data to UART TX          |
| Full Flag       | Prevents overflow                 |
| Empty Flag      | Prevents underflow                |
| Flow Control    | Supports continuous communication |

---

## ⏱️ Baud Rate Generator

| Capability          | Description                       |
| ------------------- | --------------------------------- |
| Clock Division      | Generates UART timing pulses      |
| Configurable Design | Supports parameterized baud rates |
| Synchronization     | Ensures TX/RX timing alignment    |

---

## 🧠 Controller FSM

The Controller FSM acts as the communication coordinator.

### Responsibilities

* Monitors FIFO status
* Reads data when available
* Loads UART transmitter
* Initiates transmission automatically
* Waits for transmission completion
* Continues until FIFO becomes empty

---

## 🔄 Communication Flow

### Step 1

Data is written into the FIFO Buffer.

### Step 2

Controller FSM detects available data.

### Step 3

Data is loaded into UART TX.

### Step 4

UART TX serializes and transmits the frame.

### Step 5

UART RX receives and reconstructs the frame.

### Step 6

Parity and framing checks are performed.

### Step 7

Valid data is delivered at the receiver output.

---

## 🧪 Functional Verification

The complete system was verified using Xilinx Vivado simulation.

### Example Data Transfer

| Transmitted Data | Received Data |
| ---------------- | ------------- |
| AA               | AA            |
| BB               | BB            |
| CC               | CC            |
| DD               | DD            |

---

## ✅ Verification Results

| Test Case                | Status |
| ------------------------ | ------ |
| FIFO Write/Read          | Passed |
| UART Transmission        | Passed |
| UART Reception           | Passed |
| Data Integrity Check     | Passed |
| Parity Generation        | Passed |
| Parity Detection         | Passed |
| Framing Error Detection  | Passed |
| Transmission Counter     | Passed |
| End-to-End Communication | Passed |

---

## 🛠️ Technologies Used

| Category               | Tool / Technology |
| ---------------------- | ----------------- |
| HDL                    | Verilog HDL       |
| Communication Protocol | UART              |
| Controller Design      | FSM               |
| Memory Architecture    | FIFO              |
| Simulation             | Xilinx Vivado     |
| Design Methodology     | RTL Design        |

---

## 📊 Skills Demonstrated

* RTL Design and Verification
* UART Protocol Implementation
* Finite State Machine Design
* FIFO Memory Architecture
* Digital Communication Systems
* Timing and Clock Management
* Error Detection Techniques
* FPGA-Oriented Hardware Development

---

## 🚀 Future Enhancements

| Enhancement                | Benefit                       |
| -------------------------- | ----------------------------- |
| Configurable Data Width    | Supports multiple frame sizes |
| Larger FIFO Buffer         | Increased throughput          |
| Interrupt-Based Controller | Improved efficiency           |
| FPGA Hardware Deployment   | Real-world validation         |
| Multi-UART Support         | Scalable communication system |
| DMA Integration            | High-speed data transfer      |

---

## 🎓 Learning Outcomes

This project provided hands-on experience in:

✔ UART Communication Protocol Design

✔ FSM-Based Hardware Control

✔ FIFO Buffer Implementation

✔ RTL Development using Verilog HDL

✔ Serial Data Transmission and Reception

✔ Hardware Verification and Debugging

✔ FPGA Design Methodology

✔ Digital Communication System Design

---

## 👩‍💻 Author

**Patta Snehita**
B.Tech, Electrical Engineering
National Institute of Technology Durgapur

📌 Interests: RTL Design • FPGA Development • Digital Systems • VLSI Design • Verilog HDL

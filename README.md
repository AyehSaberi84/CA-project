# MIPS Processor with UART Protocol Implementation

This repository contains the implementation of a hardware design project featuring a Custom MIPS Processor, a custom-designed UART communication protocol, and integration with peripheral devices such as Keyboards, LEDs, and TTY displays. The project was designed and simulated using Logisim.

---

## 📌 Project Overview

The project is divided into two main phases:
1. **Core Project:** Designing the UART protocol from scratch, integrating it with a MIPS CPU to calculate and transmit the Fibonacci sequence, and displaying the results on LEDs.
2. **Bonus Project:** Expanding the system into an interactive command-driven processor by integrating a simulation Keyboard and a TTY display to process complex text commands and control system states dynamically.

---

## 🛠️ Phase 1: Core Features

### 1. Custom UART Protocol Design
A fully functional, asynchronous serial communication protocol was implemented using only two lines (`TX` and `RX`), completely independent of the master clock bandwidth.
* **Frame Format:** 10-bit packets consisting of **1 Start Bit (0)**, **8 Data Bits (LSB first)**, and **1 Stop Bit (1)**.
* **Transmitter (TX):** Waits for the line to be idle, packs the 8-bit data with start/stop bits, and transmits them sequentially.
* **Receiver (RX):** Detects the falling edge (Start Bit), reads the 8-bit data over the next 8 clock cycles, validates the Stop Bit, and outputs the parallel byte.

### 2. MIPS-Based Fibonacci Generator
* A custom assembly program was written to calculate the Fibonacci sequence inside an infinite loop.
* Pseudo-instructions were translated into real MIPS instructions and encoded specifically for our CPU architecture.
* The program instructions are stored sequentially in a **ROM** (starting at address `0`), controlled by the Program Counter (`PC`).
* **Interactive Reset (`r` key):** Inside the control unit, if the ASCII code `72` (or the character 'r') is received from the keyboard, the `PC` resets back to `0`, restarting the sequence.

### 3. LED Visualization
The 8-bit outputs of the MIPS processor (the calculated Fibonacci numbers) are transmitted byte-by-byte via the UART protocol to update an array of LEDs.

---

## 🚀 Phase 2: Bonus Features (Interactive Command Processor)

In this phase, an external Keyboard and a TTY display were added. To synchronize the Keyboard (which outputs 1 character/clock) with the UART transmitter (which takes 10 clocks per frame), the Keyboard clock rate was scaled down to exactly **1/10th** of the main system clock.

Four custom interactive commands were implemented inside the Control Unit by tracking the ASCII sequence of the last three keyboard inputs:

### 📑 Command Specifications

| Command | Action | Control Logic Implementation |
| :--- | :--- | :--- |
| **`FIB`** | Starts the Fibonacci sequence | Loads `2` into the `PC` to jump past the initialization loop. |
| **`QUIT`** (via `q` key) | Stops execution | Resets `PC` to `0` to trap the processor in an idle `nop` loop. |
| **`RESET`** (via `r` key)| Restarts the sequence | Reloads `2` into the `PC` to restart the sequence from the beginning. |
| **`TEXT(...)`** | Displays text on TTY | Automatically translates the opening parenthesis `(` into a newline character and prints the inner string on the TTY. |
| **`X ON` / `X OF`** | Toggles specific LEDs | Uses specialized `ledON` and `ledOFF` control signals to change the state of the target LED `X` while locking and preserving the states of all other LEDs. |

> 💡 **Idle Mode Design:** To prevent the Fibonacci program from running automatically at startup, the ROM instructions were shifted by two addresses. Address `0` contains an infinite `nop` loop, ensuring the CPU remains completely idle until it receives the explicit `FIB` command.

---

## 💻 Tech Stack & Tools
* **Hardware Simulation:** Logisim
* **Architecture:** MIPS (Reduced Instruction Set)
* **Language:** Assembly / Machine Code Encoding
* **Protocols:** Custom Serial UART

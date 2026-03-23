# 🧮 8-bit ALU Design in Verilog

## 📌 Project Overview

This project implements an **8-bit Arithmetic Logic Unit (ALU)** using Verilog HDL.
The ALU performs multiple arithmetic and logical operations based on control inputs and is verified through simulation.

---

## ⚙️ Features

* 🔢 8-bit input operands
* ➕ Arithmetic operations (Addition, Subtraction)
* 🔀 Logical operations (AND, OR, XOR, NOT)
* ⚡ Fast combinational design
* 🧪 Fully tested using a Verilog testbench

---

## 🧠 Operations Supported

| Operation | Description |
| --------- | ----------- |
| ADD       | A + B       |
| SUB       | A - B       |
| AND       | A & B       |
| OR        | A | B       |
| XOR       | A ^ B       |
| NOT       | ~A          |

---

## 🛠️ Tools & Technologies

* Verilog HDL
* Icarus Verilog
* GTKWave

---

## ▶️ How to Run

```bash id="3qozc1"
iverilog -o alu design.v testbench.v
vvp alu
gtkwave dump.vcd
```

---

## 📸 Simulation Output
![Waveform](waveform.png)

---

## 📁 Project Structure

```id="d0qfsl"
alu-8bit-verilog/
│── design.v
│── testbench.v
│── README.md
│── screenshots/
│     └── waveform.png
```

---

## 📈 Key Learnings

* Digital design using Verilog
* ALU architecture and operations
* Writing and validating testbenches
* Simulation and debugging using waveform tools

---

## 🚀 Future Improvements

* Add multiplication and division
* Implement status flags (Zero, Carry, Overflow)
* FPGA implementation

---

## 👨‍💻 Author

**Dharan Koratala**


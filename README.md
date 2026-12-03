# SAP-1 | Custom 8-bit CPU Architecture

**Design and implementation of a custom 8-bit processor using digital logic components in Logisim Evolution.**

![Simulator](https://img.shields.io/badge/Simulator-Logisim%20Evolution-blue)
![Architecture](https://img.shields.io/badge/Architecture-8--bit-orange)
![RAM](https://img.shields.io/badge/RAM-16%20%C3%97%208%20bits-green)
![Status](https://img.shields.io/badge/Status-Implemented-success)

---

## 1. Project Overview

SAP-1 (Simple-As-Possible) is a custom-designed 8-bit CPU architecture developed and simulated using Logisim Evolution.

The project focuses on understanding the internal working of a processor by designing and integrating fundamental digital components such as registers, RAM, an Arithmetic Logic Unit (ALU), a Program Counter, and a Control Unit.

The processor implements a custom Instruction Set Architecture (ISA) and supports memory operations, register transfers, arithmetic operations, and logical operations.

The primary objective is to understand how individual digital logic circuits work together to form a functional CPU.

---

## 2. CPU Architecture

### Complete Processor Architecture

![SAP-1 Main Architecture](images/MAIN.png)

The complete processor integrates the datapath, memory, registers, ALU, and control unit into a single architecture.

### Arithmetic Logic Unit (ALU)

![SAP-1 ALU Design](images/ALU.png)

The ALU performs arithmetic and bitwise logical operations on the processor operands.

### Control Unit

![SAP-1 Control Unit](images/CONTROL_UNIT.png)

The Control Unit generates the necessary control signals to coordinate register transfers, memory operations, and ALU execution.

---

## 3. Technical Specifications

| Specification | Implementation |
|---|---|
| CPU Architecture | 8-bit |
| Instruction Width | 8 bits |
| RAM Organization | 16 × 8 bits |
| RAM Capacity | 16 bytes |
| Design Platform | Logisim Evolution |
| Simulator Version | 5.0.0 |
| ISA | Custom-designed |

---

## 4. Core Components

| Component | Description |
|---|---|
| Program Counter (PC) | Maintains the instruction address |
| RAM | Stores instructions and data |
| Instruction Register (IR) | Holds the current instruction |
| Register A | Stores an ALU operand |
| Register B | Stores another ALU operand |
| ALU | Performs arithmetic and logical operations |
| Control Unit | Generates processor control signals |
| Output Register | Holds the processor output |

---

## 5. Instruction Set Architecture (ISA)

The processor uses a custom 8-bit instruction format.

The instruction set supports the following categories:

- **LDA:** Load data into processor registers.
- **STR:** Store register data into memory.
- **RST:** Reset operation.
- **Arithmetic instructions:** Perform mathematical operations.
- **Logical instructions:** Perform bitwise operations.

The opcode mapping and instruction encoding are part of the custom ISA design.

---

## 6. Arithmetic Logic Unit

The ALU supports the following operations:

| Operation | Function |
|---|---|
| ADD | Addition |
| SUB | Subtraction |
| AND | Bitwise AND |
| OR | Bitwise OR |
| NOT | Bitwise NOT |
| XOR | Bitwise XOR |

The ALU is designed using individual digital logic circuits and integrated into the main processor architecture.

---

## 7. Processor Operation

The Control Unit coordinates the processor's internal operations through control signals.

The main operations include:

1. Instruction retrieval from memory.
2. Instruction handling through the Instruction Register.
3. Register and memory data transfers.
4. ALU operation selection.
5. Result storage and output.

---

## 8. Project Structure

```text
SAP-1-8bit-CPU/
│
├── SAP(1).circ
├── README.md
├── LICENSE
│
└── images/
    ├── architecture.png
    ├── alu.png
    └── control-unit.png
```

The main `.circ` file contains the complete Logisim Evolution project, including its integrated subcircuits.

---

## 9. Tools and Technologies

- Logisim Evolution 5.0.0
- Digital Logic Design
- Computer Architecture
- Custom ISA Design
- Combinational and Sequential Logic

---

## 10. Future Improvements

- Expand the instruction set.
- Introduce conditional jump instructions.
- Implement additional registers.
- Improve processor control and execution sequencing.
- Develop an advanced processor architecture (SAP-2).

---

## 11. Author

**Prithviraj R.**

- GitHub: [@prithvirajoo01](https://github.com/prithvirajoo01)
- LinkedIn: [Prithviraj R.](https://www.linkedin.com/in/prithvirajr2501/)

---

*Designed and implemented as a computer architecture and digital system design project.*

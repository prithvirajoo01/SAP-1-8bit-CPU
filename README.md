# SAP-1 | Custom 8-bit CPU Architecture

**A custom-designed 8-bit processor built from digital logic components using Logisim Evolution.**

[![Logisim Evolution](https://img.shields.io/badge/Simulator-Logisim%20Evolution-blue)](https://github.com/logisim-evolution/logisim-evolution)
![Architecture](https://img.shields.io/badge/Architecture-8--bit-orange)
![Status](https://img.shields.io/badge/Status-Implemented-success)

---

## Overview

SAP-1 (Simple-As-Possible) is an 8-bit CPU architecture designed and simulated from the ground up using Logisim Evolution.

The project explores fundamental computer architecture concepts, including instruction execution, memory addressing, register operations, arithmetic and logical processing, and control signal generation.

The objective was to understand how individual digital logic components can be integrated to construct a functional processor.

## Architecture

![SAP-1 CPU Architecture](images/architecture.png)

*Complete processor architecture implemented in Logisim Evolution.*

## Specifications

| Specification | Implementation |
|---|---|
| Architecture | 8-bit |
| RAM Capacity | 16 × 8 bits |
| Instruction Width | 8 bits |
| Simulator | Logisim Evolution 5.0.0 |
| Design Type | Custom CPU architecture |

## Core Components

| Component | Function |
|---|---|
| Program Counter (PC) | Maintains the instruction address |
| RAM | Stores instructions and data |
| Instruction Register (IR) | Holds the current instruction |
| Register A | Stores an ALU operand |
| Register B | Stores another ALU operand |
| ALU | Performs arithmetic and logical operations |
| Control Unit | Generates processor control signals |
| Output Register | Holds the processor output |

## Instruction Set Architecture (ISA)

The processor uses a custom instruction set designed for its 8-bit instruction format.

Supported instruction categories include:

- Load operations (LDA)
- Store operations (STR)
- Reset operation (RST)
- Arithmetic operations
- Logical operations

*Detailed opcode mapping will be documented here.*

## Arithmetic Logic Unit (ALU)

The ALU implements arithmetic and logical operations, including:

- Addition
- Subtraction
- AND
- OR
- NOT
- XOR

## Instruction Execution

The processor integrates memory, registers, the ALU, and the control unit to perform instruction execution.

The control unit coordinates the required data transfers and operations through control signals.

## Project Files

| File | Description |
|---|---|
| `SAP(1).circ` | Complete SAP-1 CPU design |

The main Logisim project contains the processor architecture and its integrated subcircuits.

## Tools & Technologies

- Logisim Evolution 5.0.0
- Digital Logic Design
- Computer Architecture
- Custom ISA Design

## Future Improvements

- Expand the instruction set
- Introduce conditional jump instructions
- Implement additional registers
- Develop a more advanced processor architecture (SAP-2)

## Author

**Prithviraj R.**

- GitHub: [@prithvirajoo01](https://github.com/prithvirajoo01)
- LinkedIn: [Prithviraj R.](https://www.linkedin.com/in/prithvirajr2501/)

---

*Designed, implemented, and simulated as a computer architecture learning project.*

# Intel CPU Architecture Document

## Overview

This repository accompanies Intel's *Architecture Instruction Set Extensions and Future Features Programming Reference* (revision **319433-038**, published March 2020), a 137-page reference covering Intel CPU architecture features and instruction-set extensions.

## Reference at a glance

| Field | Value |
| --- | --- |
| Document | Intel Architecture Instruction Set Extensions and Future Features Programming Reference |
| Revision | 319433-038 |
| Publication date | March 2020 |
| Length | 137 pages |

## Topics and learning path

The following features are organized by their approximate location in the reference and expected difficulty.

| Feature | What it covers | PDF pages | Difficulty |
| --- | --- | --- | --- |
| CPUID | Processor identification and capability detection | 17–55 | Easy |
| Performance monitoring | Measuring CPU performance | 17–55 | Easy |
| Scaled displacement addressing | Efficient memory addressing | 56 | Easy |
| BF16 | Neural-network computation | 57 | Advanced |
| ENQCMD | Communication with GPUs and NPUs | 60–64 | Moderate |
| SERIALIZE | Instruction-execution synchronization | 72 | Moderate |
| SIMD | Parallel data processing | 77–80 | Moderate |
| Cache write-back | Cache-memory management | 81–82 | Moderate |
| Model-Specific Registers (MSR) | Processor configuration | 85–92 | Easy |
| PASID | Process identification for hardware devices | 85–88 | Advanced |
| Hardware Feedback Interface | Processor performance feedback | 89–92 | Moderate |
| TSX | Hardware transactional memory | 93–94 | Very advanced |
| HLAT | Virtualization and memory protection | 95–110 | Very advanced |
| Last Branch Records (LBR) | Hardware execution debugging | 111–122 | Easy |
| RDT | Shared hardware-resource management | 129–134 | Advanced |

## Suggested reading order

1. Start with **CPUID**, performance monitoring, and scaled displacement addressing.
2. Continue with **SIMD**, cache write-back, and synchronization instructions.
3. Explore specialized processor and accelerator features such as **BF16**, **ENQCMD**, and the Hardware Feedback Interface.
4. Finish with advanced isolation, virtualization, transactional-memory, and resource-management topics: **PASID**, **TSX**, **HLAT**, and **RDT**.

## Processor Identification (CPUID)

**Reference:** Chapter 1, Section 1.4. &#x20;

Intel processors allow software to discover information about the CPU on which it is running.

This includes:

- Manufacturer identification
- Processor family
- Processor model
- Supported instruction sets
- Number of CPU cores
- Cache configuration
- Clock frequency
- Supported floating-point operations
- Virtualization capabilities

| CPUID selector | Returned information |
| -------------- | -------------------- |
| `0x00`         | Manufacturer ID      |
| `0x01`         | CPU model            |
| `0x02`         | Architecture version |
| `0x03`         | Supported features   |
| `0x04`         | Clock frequency      |
| `0x05`         | Number of CPU cores  |
| `0x06`         | Cache size           |
| `0x07`         | Register width       |

Operating system and emulator can use this instruction to discover the processor's capabilities automatically.

### Feature detection

You can represent supported CPU features using individual bits.

This will tell what features are support by the CPU

| Bit | CPU feature            |
| --- | ---------------------- |
| 0   | Integer ALU            |
| 1   | Multiplication         |
| 2   | Interrupts             |
| 3   | Division               |
| 4   | Floating-point unit    |
| 5   | SIMD                   |
| 6   | Memory management unit |
| 7   | Hardware debugging     |
| 8   | NPU interface          |
| 9   | GPU interface          |
| 10  | Cache controller       |
| 11  | Virtualization         |

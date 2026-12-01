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

## Model-Specific Registers (MSR)

Intel processors use specialized registers to configure and monitor processor behavior.

These registers are separate from ordinary general-purpose registers.

| General-purpose registers | System registers |
| ------------------------- | ---------------- |
| R0                        | CPU_ID           |
| R1                        | CPU_STATUS       |
| R2                        | CPU_FEATURES     |
| R3                        | INTERRUPT_ENABLE |
| R4                        | CYCLE_COUNT      |
| R5                        | CACHE_CONTROL    |
| R6                        | MMU_CONTROL      |
| R7                        | DEBUG_CONTROL    |

- `RDSR`: Read system register.
- `WRSR`: Write system register.

Some system registers should be read-only, while others should require supervisor privileges to modify.

## Scaled Memory Addressing

**Reference:** Chapter 1, Section 1.5, PDF page 56.

Intel describes a compressed displacement mechanism where an instruction's displacement is multiplied by a scaling factor.

### Ordinary addressing

\\[
Address = Base + Offset
\\]

### Scaled displacement addressing

\\[
Address = Base + (Displacement \times Scale)
\\]

For example:

| Data type | Size     | Scale |
| --------- | -------- | ----- |
| BYTE      | 8 bits   | 1     |
| WORD      | 16 bits  | 2     |
| DWORD     | 32 bits  | 4     |
| QWORD     | 64 bits  | 8     |
| VECTOR    | 128 bits | 16    |

Suppose an integer array starts at address `1000`, and you want to access its element at index 3.

\\[
Address = 1000 + (3 \times 4) = 1012
\\]

Shifting allows multiplication by powers of two without implementing a general-purpose multiplier.

This module would become part of the **Address Generation Unit (AGU)**.

## SIMD — Single Instruction, Multiple Data

SIMD allows one instruction to perform the same operation on multiple pieces of data.

This is especially relevant in:

- Neural networks
- Computer vision
- 2D and 3D graphics
- GPU design
- Signal processing
- Image processing

### Traditional ALU

```
10 + 20 = 30
```

### SIMD ALU

| Lane | Input A | Input B | Result |
| ---- | ------- | ------- | ------ |
| 0    | 10      | 20      | 30     |
| 1    | 15      | 25      | 40     |
| 2    | 20      | 30      | 50     |
| 3    | 25      | 35      | 60     |

All four operations can be processed in parallel.

### A simple 32-bit SIMD ALU

Your 32-bit register can be divided into four independent 8-bit lanes.
```sql
module simd_alu (
    input  wire [31:0] a,
    input  wire [31:0] b,
    output wire [31:0] result
);

    assign result[7:0]   = a[7:0]   + b[7:0];
    assign result[15:8]  = a[15:8]  + b[15:8];
    assign result[23:16] = a[23:16] + b[23:16];
    assign result[31:24] = a[31:24] + b[31:24];

endmodule
```

Each lane independently wraps on overflow.

### Recommended SIMD instructions

| Instruction | Operation             |
| ----------- | --------------------- |
| `VADD`      | Vector addition       |
| `VSUB`      | Vector subtraction    |
| `VMUL`      | Vector multiplication |
| `VAND`      | Vector AND            |
| `VOR`       | Vector OR             |
| `VXOR`      | Vector XOR            |
| `VCMP`      | Vector comparison     |
| `VMIN`      | Vector minimum        |
| `VMAX`      | Vector maximum        |
| `VDOT`      | Vector dot product    |

## BF16 and Neural Network Acceleration

**Reference:** Chapter 1, Section 1.6 and Chapter 2, PDF pages 57 and 73–78.

This is one of the most interesting technologies in the document for CPU and NPU.

Intel uses **bfloat16 (BF16)** for machine learning computation.

### Floating-point formats

| Format | Sign | Exponent | Fraction | Total   |
| ------ | ---- | -------- | -------- | ------- |
| FP32   | 1    | 8        | 23       | 32 bits |
| FP16   | 1    | 5        | 10       | 16 bits |
| BF16   | 1    | 8        | 7        | 16 bits |

BF16 offers approximately the exponent range of FP32 while requiring half the storage.

It sacrifices precision to reduce memory consumption and computational requirements.

### Intel's dot-product instruction

The document describes VDPBF16PS, which multiplies pairs of BF16 values and accumulates the results in FP32.

The underlying mathematical idea is:

\[
Accumulator = Accumulator + A_0B_0 + A_1B_1
\]

This relates directly to the way neurons perform computation:

\[
y = \sum_{i=0}^{n-1} w_ix_i + b
\]

### Your NPU execution unit

The pasted diagram includes these labels: Input vector, Multipliers, Weight vector, Adder tree, 32-bit accumulator, and Output.

I recommend developing the arithmetic units in this order:

1. INT8 multiplication
2. INT16 multiplication
3. INT32 accumulation
4. Integer multiply-accumulate (MAC)
5. Vector dot product
6. BF16 multiplication
7. FP32 floating-point accumulation

Starting with integers will make your first hardware neural network accelerator much easier to implement and verify.

## Last Branch Records (LBR)

**Reference:** Chapter 7, PDF pages 111–122.

This is a feature I strongly recommend implementing early.

Intel processors can maintain a record of recently executed branches and control-flow transfers.

For example, if your program jumps between instructions, the processor records where each jump occurred.

| Record | Source PC | Destination PC | Type |
| ------ | --------- | -------------- | ---- |
| 0      | `0x0010`  | `0x0040`       | CALL |
| 1      | `0x004C`  | `0x0060`       | JMP  |
| 2      | `0x0068`  | `0x0044`       | RET  |
| 3      | `0x0048`  | `0x0020`       | JMP  |

This makes it possible to inspect how a program reached its current execution point.

### Your hardware implementation
```ruby
reg [31:0] branch_from [0:15];
reg [31:0] branch_to   [0:15];

reg [3:0] write_pointer;

always @(posedge clk) begin

    if (reset) begin
        write_pointer <= 0;
    end
    else if (branch_committed) begin

        branch_from[write_pointer] <= current_pc;
        branch_to[write_pointer]   <= target_pc;

        write_pointer <= write_pointer + 1'b1;

    end

end
```

This simplified design implements a 16-entry circular branch history buffer.

The source PC and target PC must correspond to the instruction actually completing execution, particularly if you introduce pipelining later.

### Applications

- Detecting infinite loops
- Debugging assembly programs
- Inspecting function calls
- Analyzing program execution
- Debugging your operating system
- Comparing execution against your C++ CPU emulator

You could eventually expose these records through a JTAG or UART debugging interface.

Unlike a branch predictor, LBR records execution history; it does not itself predict future branches.

## Hardware Performance Monitoring

Intel provides mechanisms that allow software to measure processor activity.

You can create your own **Performance Monitoring Unit (PMU)**.

### Recommended performance counters

| Register           | Purpose                      |
| ------------------ | ---------------------------- |
| CYCLE_COUNT        | Number of clock cycles       |
| INSTRUCTION_COUNT  | Completed instructions       |
| BRANCH_COUNT       | Executed branches            |
| BRANCH_MISPREDICT  | Incorrect branch predictions |
| MEMORY_READ_COUNT  | Memory read operations       |
| MEMORY_WRITE_COUNT | Memory write operations      |
| CACHE_HIT_COUNT    | Successful cache accesses    |
| CACHE_MISS_COUNT   | Failed cache accesses        |
| STALL_COUNT        | Pipeline stall cycles        |
| INTERRUPT_COUNT    | Processed interrupts         |

### Verilog example
```arduino
always @(posedge clk) begin
    if (reset) begin
        cycle_count       <= 0;
        instruction_count <= 0;
        stall_count       <= 0;
    end
    else begin

        cycle_count <= cycle_count + 1;

        if (instruction_retired)
            instruction_count <= instruction_count + 1;

        if (pipeline_stalled)
            stall_count <= stall_count + 1;

    end
end
```

With these counters, you can calculate instructions per cycle:

\\[
IPC = \frac{Completed\ Instructions}{Clock\ Cycles}
\\]

For example, a CPU completing 80,000 instructions over 100,000 clock cycles has:

\\[
IPC = 0.8
\\]

This gives you a way to measure real improvements when you modify your processor architecture.

## ENQCMD — Communication with Hardware Accelerators

Reference: Chapter 2, PDF pages 60–64; Chapter 3, pages 85–88.

Intel describes instructions that allow software to submit commands to hardware devices through special memory-mapped registers.

This is particularly relevant because you are developing multiple types of hardware controllers.

Imagine the CPU submitting an operation to an NPU without performing the entire computation itself.

Diagram labels: CPU, Command queue, System interconnect, GPU, NPU, Network controller, Storage controller.

You could introduce a custom instruction:

```text
DEVICE_SEND R1, R2
```

Where:

- R1 contains the device address.
- R2 points to a command descriptor in memory.

### Example command descriptor

| Field               | Size    |
| ------------------- | ------- |
| Operation code      | 8 bits  |
| Device ID           | 8 bits  |
| Flags               | 16 bits |
| Source address      | 32 bits |
| Destination address | 32 bits |
| Data length         | 32 bits |

A command descriptor could instruct your NPU to perform matrix multiplication, or instruct your GPU to render a graphic.

The device command queue should indicate whether it accepted the command or whether software needs to retry.

## SERIALIZE — Instruction Synchronization

**Reference:** Chapter 2, PDF page 72.

Intel's `SERIALIZE` instruction establishes a boundary where earlier instructions must finish and prior buffered writes must become globally visible before subsequent instruction fetching and execution proceed.

This becomes important when you introduce:

- Instruction pipelining
- Write buffers
- Out-of-order execution
- Cache memory
- Multiple CPU cores

You could introduce a simple instruction called:
```asm
SYNC
```

A future implementation could check:
```
assign sync_complete =
    execution_idle &&
    pipeline_empty &&
    write_buffer_empty &&
    memory_idle;
```

Your CPU would resume instruction fetching once the required previous operations are complete.

For an initial strictly sequential CPU without buffered memory operations, this instruction may require little additional hardware.

## Other advanced technologies

| Technology                  | What it does                                                       | Recommended prerequisite             |
| --------------------------- | ------------------------------------------------------------------ | ------------------------------------ |
| PASID                       | Associates device requests with a process address space            | Multitasking OS                      |
| HLAT                        | Provides hypervisor-managed address translation                    | MMU and virtualization               |
| TSX                         | Supports transactional execution of memory operations              | Multicore architecture               |
| Hardware Feedback Interface | Reports performance and energy-efficiency capabilities to software | Scheduler and performance monitoring |
| RDT                         | Monitors and controls shared cache and memory resources            | Multicore CPU with shared resources  |
| WBNOINVD                    | Writes modified cache data back without invalidating cache lines   | Write-back cache                     |
| PCONFIG                     | Configures certain platform-level hardware functions               | Advanced platform architecture       |

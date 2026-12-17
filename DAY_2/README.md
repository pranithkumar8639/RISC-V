# Day 2: Understanding ABI and Fundamentals of Verification

## Introduction

Day 2 focused on understanding the Application Binary Interface (ABI), RISC-V register conventions, memory organization, instruction formats, and communication between C programs and assembly language.

The practical exercises were performed using the RISC-V GNU toolchain and Spike simulator in GitHub Codespaces.

The session also introduced the fundamentals of functional verification and the differences between ISA simulation, RTL simulation, and gate-level verification.

---

## 1. Application Binary Interface (ABI)

### 1.1 Understanding API, ABI, ISA and RTL

The Application Binary Interface (ABI) defines the rules that allow independently compiled software components to communicate and work together.

It specifies how functions pass arguments, return values, use registers, manage the stack, and represent data.

The important software and hardware abstraction levels are:

| Concept | Description |
|---|---|
| API | Provides an interface for applications to access functions and libraries. |
| ABI | Defines binary-level rules for communication between compiled programs. |
| ISA | Defines processor instructions and architectural behavior. |
| RTL | Describes hardware functionality using register transfers and digital logic. |

An API is mainly concerned with source-level interaction, while an ABI ensures compatibility at the compiled binary level.

The operating system may also provide a system-call ABI that allows applications to request services from the kernel.

### 1.2 Memory Organization and Register Structure

The RISC-V RV64I architecture contains 32 general-purpose integer registers, numbered from x0 to x31.

Each register is 64 bits wide, represented by:

```text
XLEN = 64
```

Important characteristics:

- Register x0 always contains zero.
- Registers are used to hold data and addresses.
- Load and store instructions transfer data between registers and memory.
- Memory is byte-addressable.

The common data sizes are:

| Data Unit | Bits | Bytes |
|---|---:|---:|
| Byte | 8 | 1 |
| Halfword | 16 | 2 |
| Word | 32 | 4 |
| Doubleword | 64 | 8 |

**Image 1 – RISC-V Register Organization and Memory Structure**

[INSERT YOUR RISC-V REGISTER / MEMORY ORGANIZATION SCREENSHOT HERE]

### 1.3 Understanding Load Instructions

RISC-V uses load instructions to transfer data from memory into registers.

Example:

```asm
ld x8, 16(x23)
```

Explanation:

| Component | Meaning |
|---|---|
| ld | Load doubleword instruction |
| x8 | Destination register |
| x23 | Base address register |
| 16 | Offset in bytes |

The processor calculates the effective memory address using:

```text
Effective Address = Base Address + Offset
```

For example, if x23 contains zero:

```text
Effective Address = 0 + 16 = 16
```

The processor reads eight consecutive bytes, from address 16 through address 23.

In a little-endian system, the least significant byte is stored at the lowest memory address.

For an array containing 64-bit elements, the address of an element at index i is:

```text
Address = Base Address + (8 * i)
```

Therefore, an offset of 16 bytes accesses the third element when array indexing starts from zero.

### 1.4 Load, Add and Store Operations

RISC-V follows a load-store architecture. Arithmetic operations are performed using register values, while memory is accessed explicitly through load and store instructions.

Consider the following instructions:

```asm
ld  x8, 16(x23)
add x8, x24, x8
sd  x8, 8(x23)
```

Execution process:

1. `ld` loads a 64-bit value from memory into register x8.
2. `add` adds the contents of x24 and x8.
3. `sd` stores the resulting value into memory at the address x23 + 8.

Instruction details:

| Instruction | Format | Function |
|---|---|---|
| LD | I-type | Loads a 64-bit value from memory |
| ADD | R-type | Adds two register values |
| SD | S-type | Stores a 64-bit value into memory |

**Image 2 – RISC-V Load, Add and Store Operations**

[INSERT YOUR LOAD / ADD / STORE INSTRUCTION DIAGRAM HERE]

---

## 2. RISC-V Instruction Encoding

The base RV64I instructions discussed in this session use a 32-bit instruction encoding, even though the processor's integer registers are 64 bits wide.

Different instruction formats are used depending on the operation.

### 2.1 R-Type Instruction Format

R-type instructions are commonly used for register-to-register arithmetic and logical operations.

Fields include:

- funct7
- rs2
- rs1
- funct3
- rd
- opcode

### 2.2 I-Type Instruction Format

I-type instructions contain a 12-bit immediate value.

They are commonly used for immediate arithmetic and load operations.

### 2.3 S-Type Instruction Format

S-type instructions are used for store operations.

The immediate field is divided into two parts and combined during instruction decoding.

Instruction format comparison:

| Format | Main Fields |
|---|---|
| R-type | funct7, rs2, rs1, funct3, rd, opcode |
| I-type | immediate, rs1, funct3, rd, opcode |
| S-type | immediate, rs2, rs1, funct3, immediate, opcode |

### 2.4 Instruction Opcode and Function Fields

The instruction fields help the processor identify the operation to be performed.

| Instruction | Opcode | funct3 | funct7 |
|---|---|---|---|
| LD | 0000011 | 011 | — |
| ADD | 0110011 | 000 | 0000000 |
| SD | 0100011 | 011 | — |

The processor uses these fields to determine register operations, immediate generation, ALU functionality and memory access.

**Image 3 – RISC-V R-Type, I-Type and S-Type Instruction Formats**

[INSERT YOUR INSTRUCTION ENCODING DIAGRAM HERE]

---

## 3. RISC-V ABI Register Mapping

The RISC-V ABI assigns standard names to the 32 architectural registers.

These names describe the conventional purpose of each register.

### 3.1 Register Mapping Table

| Register | ABI Name | Purpose | Preserved Across Calls |
|---|---|---|---|
| x0 | zero | Constant zero | Immutable |
| x1 | ra | Return address | No |
| x2 | sp | Stack pointer | Yes |
| x3 | gp | Global pointer | Fixed |
| x4 | tp | Thread pointer | Fixed |
| x5–x7 | t0–t2 | Temporary registers | No |
| x8 | s0/fp | Saved register / frame pointer | Yes |
| x9 | s1 | Saved register | Yes |
| x10–x11 | a0–a1 | Arguments and return values | No |
| x12–x17 | a2–a7 | Function arguments | No |
| x18–x27 | s2–s11 | Saved registers | Yes |
| x28–x31 | t3–t6 | Temporary registers | No |

### 3.2 Caller-Saved and Callee-Saved Registers

The calling convention divides registers into two important groups.

**Caller-saved registers:**

These registers may be modified by a called function. The calling function must save any values it needs after the function returns.

Examples:

- a0–a7
- t0–t6
- ra

**Callee-saved registers:**

If a function modifies these registers, it must restore their original values before returning.

Examples:

- s0–s11

The stack pointer must remain aligned to a 16-byte boundary under the standard LP64 calling convention.

**Image 4 – RISC-V ABI Register Mapping Diagram**

[INSERT YOUR RISC-V ABI REGISTER MAPPING SCREENSHOT HERE]

---

## 4. Practical Implementation Using ABI Function Calls

### 4.1 Objective: Calculate the Sum from 1 to 9

The practical session introduced how assembly language can be integrated with a C application.

The objective was to calculate the sum of natural numbers from 1 to 9.

The mathematical expression is:

\[
S = \sum_{i=1}^{9} i
\]

Using the summation formula:

\[
S = \frac{N(N+1)}{2}
\]

For N = 9:

\[
S = \frac{9 \times 10}{2} = 45
\]

### 4.2 Algorithm

The calculation can be performed using the following steps:

1. Initialize an accumulator with zero.
2. Set the counter to one.
3. Add the current counter value to the accumulator.
4. Increment the counter.
5. Repeat until all numbers from 1 to 9 are processed.
6. Return or display the final sum.

This exercise demonstrates how a calculation can be implemented using assembly instructions and connected to a C program.

### 4.3 Integrating C and Assembly

C and assembly language can be combined within the same application.

The C program handles the main application logic, while an assembly routine performs low-level operations.

The RISC-V integer calling convention uses the following registers:

| Register | Purpose |
|---|---|
| a0–a7 | Pass integer arguments |
| a0 | Normally holds an integer return value |
| ra | Holds the return address |

The interaction can be represented as:

```text
       Main C Program
              |
              |
       Arguments in a0, a1...
              |
              v
       Assembly Function
              |
              |
        Result in a0
              |
              v
       Main C Program
```

For successful integration, the function declaration in C must match the assembly function's symbol name and calling convention.

The assembly function must also follow ABI rules, including preserving callee-saved registers and restoring the stack pointer when necessary.

### 4.4 Source Files Used

The practical exercise used two source files:

| File | Purpose |
|---|---|
| 1to9_custom.c | Contains the main C application |
| load.S | Contains the assembly routine |

The `.S` extension indicates assembly source that is processed by the C preprocessor before assembly.

**Image 5 – C Program and Assembly Function Integration**

[INSERT YOUR C AND ASSEMBLY SOURCE CODE SCREENSHOT HERE]

---

## 5. Cross-Compilation and Linking

### 5.1 Compile C and Assembly Together

The following command was used to compile and link the C and assembly files for the RV64I architecture:

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.S
```

Explanation of the options:

| Option | Purpose |
|---|---|
| riscv64-unknown-elf-gcc | RISC-V GNU cross-compiler |
| -Ofast | Enables aggressive compiler optimization |
| -mabi=lp64 | Selects the LP64 ABI |
| -march=rv64i | Specifies the RV64I architecture |
| -o 1to9_custom.o | Specifies the output filename |

The compiler driver processes the C source, assembles the assembly source and links the generated object files.

Although the output filename ends in `.o`, it is a linked executable because the `-c` option was not used.

### 5.2 Execute the Program Using Spike

After compilation, the generated executable was run using the Spike RISC-V ISA simulator.

Command:

```bash
spike pk 1to9_custom.o
```

Observed output:

```text
bbl loader
Sum of number from 1 to 9 is 45
```

The program successfully calculated the expected result of 45.

This confirms that the C and assembly application executed correctly for the tested input.

**Image 6 – RISC-V Compilation and Spike Execution Output**

[INSERT YOUR TERMINAL SCREENSHOT SHOWING COMPILATION AND OUTPUT HERE]

### 5.3 Inspect the Executable Using Objdump

GNU Objdump was used to inspect the generated executable.

Command:

```bash
riscv64-unknown-elf-objdump -d 1to9_custom.o | less
```

Explanation:

- `riscv64-unknown-elf-objdump` starts the RISC-V disassembly tool.
- `-d` disassembles executable sections.
- `1to9_custom.o` specifies the executable.
- `less` displays the output in a scrollable terminal view.

Disassembly helps us understand function calls, register usage, arithmetic operations, branch instructions and return operations.

**Image 7 – RISC-V Executable Disassembly**

[INSERT YOUR OBJDUMP TERMINAL SCREENSHOT HERE]

---

## 6. Introduction to Basic Verification

### 6.1 Functional Verification at the ISA Level

The Spike simulation performed during the practical session provides an initial functional check of the compiled RISC-V application.

The overall process can be represented as:

```text
C and Assembly Source Files
           |
           v
RISC-V Compilation and Linking
           |
           v
RISC-V ELF Executable
           |
           v
Spike Functional Simulation
           |
           v
Compare Actual Output
with Expected Output
```

The test result was:

| Test Case | Expected Output | Observed Output | Result |
|---|---:|---:|---|
| Sum from 1 to 9 | 45 | 45 | PASS |

The matching output confirms correct execution for this particular test case.

However, one successful test case does not establish complete verification of the application or processor.

### 6.2 Difference Between ISA Simulation and RTL Verification

Spike and RTL simulation are used for different purposes.

**ISA Simulation:**

Spike simulates the architectural behavior of RISC-V instructions. It helps verify that a program produces the expected architectural results.

**RTL Simulation:**

RTL simulation evaluates a particular hardware implementation. It examines clock-driven state changes, datapath operations, control logic and other implementation-specific behavior.

An ISA simulator can also act as a reference model for comparing the architectural results of an RTL processor.

Possible comparison points include:

- Register updates.
- Memory read and write operations.
- Program counter changes.
- Instruction execution results.

**Image 8 – ISA Simulation and RTL Verification Flow**

[INSERT YOUR VERIFICATION FLOW DIAGRAM HERE]

### 6.3 Different Levels of Verification

| Verification Level | Purpose |
|---|---|
| ISA Simulation | Checks architectural instruction behavior |
| RTL Simulation | Evaluates the behavior of a hardware implementation |
| Gate-Level Simulation | Checks the synthesized gate-level netlist |
| Static Timing Analysis | Evaluates timing constraints without functional simulation stimulus |

The available practical evidence confirms successful C and assembly compilation, linking and Spike simulation.

A separate RTL processor verification experiment was not demonstrated in this session.

---

## 7. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| GitHub Codespaces | Linux-based development environment |
| RISC-V GNU GCC | Compiles C and assembly programs for RISC-V |
| RISC-V GNU Objdump | Inspects executable machine instructions |
| Spike | Simulates RISC-V instruction set behavior |
| RISC-V Proxy Kernel (pk) | Provides runtime support during simulation |
| GitHub | Maintains source code and project documentation |

---

## 8. Learning Outcomes

After completing Day 2, I gained knowledge and practical experience in:

- Understanding the differences between API, ABI, ISA and RTL.
- Learning the RV64 integer register organization.
- Understanding memory addressing and data sizes.
- Studying load, add and store instructions.
- Understanding RISC-V I-type, R-type and S-type instruction formats.
- Learning ABI register mapping and register responsibilities.
- Understanding function argument passing and return values.
- Learning caller-saved and callee-saved register conventions.
- Integrating C programs with assembly routines.
- Compiling and linking mixed-language applications.
- Executing RISC-V applications using Spike.
- Inspecting machine instructions using GNU Objdump.
- Understanding the difference between ISA simulation and RTL verification.

---

## 9. Conclusion

Day 2 provided a deeper understanding of how software communicates with processor hardware through the Application Binary Interface.

The session covered RISC-V register conventions, memory organization, instruction encoding and function calling rules.

The practical C and assembly integration exercise demonstrated how multiple source files can be compiled and linked into a RISC-V executable.

The generated program was successfully executed using Spike and produced the expected summation result of 45.

These concepts provide a strong foundation for further learning in RISC-V assembly programming, ABI-compliant software development, processor architecture and RTL verification.

---

## Acknowledgement

This documentation is based on the VSDIAT RISC-V Chip Design Training.

The theoretical concepts were introduced through VLSI System Design (VSD) training material, and the practical exercises were performed using GitHub Codespaces.
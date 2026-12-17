# Day 1: RISC-V ISA Fundamentals and GNU Toolchain

## Introduction

Day 1 focused on understanding the RISC-V Instruction Set Architecture (ISA), the relationship between software and hardware, and the GNU compiler toolchain. The practical exercises were performed using GitHub Codespaces, the RISC-V GNU compiler, and the Spike simulator.

The session also introduced processor architecture, RTL implementation, physical design, machine instructions, and 64-bit integer representation.

---

## 1. Understanding RISC-V Architecture

### 1.1 What is RISC-V?

RISC-V is an open and modular Instruction Set Architecture based on Reduced Instruction Set Computer (RISC) principles.

An ISA defines the instructions supported by a processor, the registers available to software, and how instructions behave during execution.

RISC-V provides different instruction set variants, including RV32 and RV64. In this session, we focused on the RV64I base integer instruction set, which supports 64-bit integer operations.

### 1.2 Relationship Between ISA, RTL and Physical Design

A processor goes through several stages during its development:

1. ISA – Defines the instruction set and processor behavior.
2. Microarchitecture – Describes how instructions are internally executed.
3. RTL Design – Represents hardware functionality using a hardware description language.
4. Logic Synthesis – Converts RTL into a gate-level logic network.
5. Standard Cell Mapping – Maps the logic into technology-specific cells.
6. Physical Design – Performs placement and routing to create the physical layout.

RTL describes the hardware behavior, while the physical layout represents the actual placement and connections of the circuit components.

The training material introduced PicoRV32 as an example of processor RTL implementation and showed its corresponding physical layout.

**Image 1 – RISC-V Architecture, RTL Implementation and Physical Layout**

![RISC-V Architecture](images/riscv-architecture-rtl-layout.webp)

### 1.3 Application Software, System Software and Hardware

Computer systems consist of three important layers:

- Application Software: Programs used by users to perform specific tasks.
- System Software: Operating systems and other software that manage resources and provide system services.
- Hardware: Physical components that execute instructions and perform operations.

System software manages memory, handles input/output operations, and provides services required by applications.

**Image 2 – Application Software, System Software and Hardware**

![software_to_hardware_flow.](file:///c%3A/24eg104b62%28riscv%29/img/software_to_hardware_flow.png)

---

## 2. C Program Compilation Flow

A C program passes through multiple stages before becoming an executable program.

The compilation process includes:

1. Preprocessor
2. Compiler
3. Assembler
4. Linker
5. Executable generation

The compiler translates C source code into assembly language. The assembler converts assembly instructions into machine code, and the linker combines the required object files and libraries to generate the final executable.

```text
C Source Code
     |
     v
Preprocessor
     |
     v
Compiler
     |
     v
Assembly Code
     |
     v
Assembler
     |
     v
Object File
     |
     v
Linker
     |
     v
Executable File
```

---

## 3. Practical Exercise 1: Sum of Natural Numbers

### 3.1 Objective

The first practical exercise was to write a C program that calculates the sum of natural numbers from 1 to a user-provided value N.

### 3.2 C Program

```c
#include <stdio.h>

int main(void)
{
    int i, sum = 0, n;

    printf("Enter n value: ");
    scanf("%d", &n);

    for (i = 1; i <= n; i++)
    {
        sum = sum + i;
    }

    printf("Sum from 1 to %d is %d\n", n, sum);

    return 0;
}
```

### 3.3 Compilation and Execution

The program was compiled using GCC:

```bash
gcc sum1ton.c -o sum1ton_result
```

Execute the program:

```bash
./sum1ton_result
```

### 3.4 Output

For the input value 12, the program produced:

```text
Enter n value : 12
Sum from 1 to 12 is 78
```

The result can be verified using the mathematical formula:

S = N(N + 1) / 2

For N = 12:

S = (12 × 13) / 2 = 78

**Image 3 – C Program and Execution Result**

![!\[Sum Program\]c:\24eg104b62(riscv)\img\sum1ton_riscv_disassembly.png](file:///c%3A/24eg104b62%28riscv%29/img/sum1ton_riscv_disassembly.png)

---

## 4. Practical Exercise 2: RISC-V Cross Compilation

### 4.1 Cross Compilation Using RISC-V GCC

After executing the program on the host system, the next step was to compile it for the RISC-V architecture.

The following command was used:

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
```

Explanation of the compiler options:

| Option | Description |
|---|---|
| riscv64-unknown-elf-gcc | RISC-V cross compiler |
| -Ofast | Enables aggressive compiler optimizations |
| -mabi=lp64 | Selects the LP64 application binary interface |
| -march=rv64i | Targets the RV64 base integer instruction set |
| -o sum1ton.o | Specifies the output filename |

Although the filename ends with `.o`, this command generates a linked executable because the `-c` option is not specified.

### 4.2 Executing the Program Using Spike

Spike is a functional RISC-V instruction set simulator. It allows us to execute and debug programs compiled for RISC-V.

The proxy kernel (pk) provides runtime support for application execution.

Command:

```bash
spike pk sum1ton.o
```

### 4.3 Execution Output

```text
bbl loader
Sum from 1 to 15 is 120
```

For N = 15:

S = (15 × 16) / 2 = 120

The observed output matches the expected mathematical result.

**Image 4 – RISC-V Cross Compilation and Spike Execution**

![!\[RISC-V Compilation\]c:\24eg104b62(riscv)\img\rv64i_compilation_and_spike.png](file:///c%3A/24eg104b62%28riscv%29/img/rv64i_compilation_and_spike.png)

---

## 5. Machine Code Analysis Using GNU Objdump

### 5.1 Disassembling the Executable

GNU Objdump was used to examine the machine instructions generated by the RISC-V compiler.

Command:

```bash
riscv64-unknown-elf-objdump -d sum1ton.o | less
```

The `-d` option displays the disassembled instructions, while `less` allows us to navigate through the output.

The executable was identified as:

```text
elf64-littleriscv
```

This indicates a 64-bit little-endian RISC-V ELF executable.

Some instructions observed in the disassembly include:

| Instruction | Description |
|---|---|
| LUI | Loads an upper immediate value |
| ADDI | Adds an immediate value to a register |
| LI | Loads an immediate value |
| SD | Stores a doubleword |
| LD | Loads a doubleword |
| JAL | Performs a jump and saves the return address |
| RET | Returns from a function |

The disassembly showed that the compiler loaded constant values directly into registers. This is an example of compiler optimization.

**Image 5 – RISC-V Machine Code Disassembly**

![Objdump Disassembly](images/riscv-objdump-disassembly.webp)

### 5.2 Understanding the LUI Instruction

LUI stands for Load Upper Immediate.

It is a U-type instruction in the RISC-V instruction set.

The LUI instruction places a 20-bit immediate value into bits 31–12 of the destination register, sets the lower 12 bits to zero, and sign-extends the result in RV64.

The U-type instruction format contains:

| Bit Position | Field |
|---|---|
| 31–12 | Immediate |
| 11–7 | Destination Register (rd) |
| 6–0 | Opcode |

Example instructions:

```asm
lui  a0, 0x21
addi a0, a0, 384
```

The LUI instruction generates the value:

```text
0x21000
```

The ADDI instruction adds 384 (0x180).

Final result:

```text
0x21180
```

This address is used as the format-string address passed to printf in the displayed disassembly.

**Image 6 – LUI Instruction Format and Immediate Representation**

![!\[LUI Instruction\]c:\24eg104b62(riscv)\img\lui_instruction_encoding.png](file:///c%3A/24eg104b62%28riscv%29/img/lui_instruction_encoding.png)

---

## 6. Debugging RISC-V Programs Using Spike

Spike provides an interactive debugging environment that allows us to execute instructions step by step and examine register values.

### 6.1 Starting Spike in Debug Mode

Command:

```bash
spike -d pk sum1ton.o
```

### 6.2 Debugging Commands

The following commands were used:

```text
until pc 0 100b0
reg 0 a0
reg 0 a1
reg 0 a2
reg 0 sp
```

Explanation:

- `until pc` – Runs the program until the specified program counter.
- `reg 0 a0` – Displays the value of register a0.
- `reg 0 a1` – Displays the value of register a1.
- `reg 0 a2` – Displays the value of register a2.
- `reg 0 sp` – Displays the stack pointer.

Pressing Enter advances the program one instruction at a time.

### 6.3 Register Values

The following register values were observed during debugging:

| Register | Before Stepping | After Stepping |
|---|---|---|
| a0 | 0x1 | 0x21180 |
| a1 | 0x7f7e9b58 | 0xf |
| a2 | 0x0 | 0x78 |
| sp | 0x7f7e9b50 | 0x7f7e9b40 |

The argument registers contain the format-string address, the input value 15, and the result 120 after the relevant instructions execute.

The stack pointer decreases by 16 bytes to reserve space for the function's stack frame.

**Image 7 – Spike Debugging and Register Inspection**

![c:\24eg104b62(riscv)\img\spike_instruction_and_register_debug.png](file:///c%3A/24eg104b62%28riscv%29/img/spike_instruction_and_register_debug.png)

---

## 7. Integer Number Representation in RISC-V

### 7.1 Data Sizes

RISC-V RV64 supports 64-bit integer registers.

The common data units are:

| Data Unit | Bits | Bytes |
|---|---:|---:|
| Byte | 8 | 1 |
| Halfword | 16 | 2 |
| Word | 32 | 4 |
| Doubleword | 64 | 8 |

In RV64, XLEN = 64, meaning the general-purpose integer registers are 64 bits wide.

### 7.2 Unsigned 64-bit Integer

An unsigned integer with N bits can represent values from:

0 to (2^N - 1)

The maximum unsigned 64-bit value is:

```text
18446744073709551615
```

Its hexadecimal representation is:

```text
0xFFFFFFFFFFFFFFFF
```

### 7.3 Signed 64-bit Integer

Signed integers use two's-complement representation.

The range of an N-bit signed integer is:

```text
-2^(N-1) to 2^(N-1)-1
```

For a signed 64-bit integer:

| Type | Decimal Value | Hexadecimal Value |
|---|---:|---|
| Maximum | 9223372036854775807 | 0x7FFFFFFFFFFFFFFF |
| Minimum | -9223372036854775808 | 0x8000000000000000 |
| Negative One | -1 | 0xFFFFFFFFFFFFFFFF |

Two's complement allows the processor to perform signed and unsigned addition using the same basic addition hardware.

**Image 8 – Integer Operations and 64-bit Number Representation**

![!\[RV64 Integer Basics\]c:\24eg104b62(riscv)\img\64bit_integer_limits_verification.png](file:///c%3A/24eg104b62%28riscv%29/img/64bit_integer_limits_verification.png)

### 7.4 Verifying 64-bit Integer Limits

The signed and unsigned integer limits were verified by creating separate C programs and compiling them for the RV64 architecture.

Unsigned integer compilation:

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o unsignedHighest.o unsignedHighest.c
spike pk unsignedHighest.o
```

Signed integer compilation:

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o signedHighest.o signedHighest.c
spike pk signedHighest.o
```

The following values were observed:

| Data Type | Limit | Observed Value |
|---|---|---:|
| unsigned long long int | Maximum | 18446744073709551615 |
| signed long long int | Maximum | 9223372036854775807 |
| signed long long int | Minimum | -9223372036854775808 |

The results match the expected 64-bit integer limits.

**Image 9 – Signed and Unsigned Integer Limits Execution Output**

![c:\24eg104b62(riscv)\img\unsigned_64bit_representation.png](file:///c%3A/24eg104b62%28riscv%29/img/unsigned_64bit_representation.png)

---

## 8. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| GitHub Codespaces | Linux development environment |
| GCC | Native C program compilation |
| RISC-V GNU GCC | RISC-V cross compilation |
| Spike | RISC-V instruction set simulation |
| Proxy Kernel (pk) | Runtime support during simulation |
| GNU Objdump | Machine instruction analysis |
| Vim | Source code editing |

---

## 9. Learning Outcomes

After completing Day 1, I gained practical knowledge of:

- Understanding the RISC-V Instruction Set Architecture.
- Learning the relationship between ISA, microarchitecture, RTL and physical design.
- Understanding the C compilation process.
- Compiling and executing C programs using GCC.
- Cross-compiling applications for the RV64I architecture.
- Running RISC-V executables using the Spike simulator.
- Inspecting machine instructions using GNU Objdump.
- Understanding the LUI instruction and its encoding.
- Debugging programs and inspecting registers using Spike.
- Understanding signed and unsigned 64-bit integer representation.

---

## 10. Conclusion

Day 1 provided a strong introduction to the RISC-V architecture and its software development toolchain.

Through practical exercises, I learned how C programs are compiled for RISC-V, how executable programs are simulated using Spike, and how machine instructions and processor registers can be examined using debugging tools.

The session also helped me understand the RV64 architecture, instruction encoding, compiler optimization, and 64-bit integer representation.

These concepts provide a foundation for further learning in RISC-V assembly programming, ABI concepts, function calls, processor verification, and hardware implementation.

---

## Acknowledgement

The theoretical concepts and illustrations were introduced through VLSI System Design (VSD) training material. The practical exercises and terminal outputs were recorded during the Day 1 activities using GitHub Codespaces.
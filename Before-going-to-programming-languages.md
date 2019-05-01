[<< Back](https://github.com/leandronsp/endinir/wiki)

# What is a CPU?

A CPU (Central Processing Unit) is the main electronic circuit within a computer that performs operations from a set of instructions. 

Such operations can be basic arithmetic, logic or IO (input/output) controlling. They may affect the main memory (RAM) and other external devices, including monitor screens, networking cards and storage disks (HD).

Principal components of a CPU include:

- Arithmetic Logic Unit (ALU), for performing basic arithmetic operations
- Processor Registers, that supply operands for the ALU and store the results of ALU operations

### CPU Instructions

A CPU is contained in an integrated circuit, full of transistors using silicon as a semiconductor. So how can we tell the CPU a set of instructions to execute?

Registers are the answer.

### Registers

A register is a quickly available location to a CPU. 

It's basically a hardware function, used for helping the ALU in performing arithmetic operations but also for storing some data that can be loaded by the CPU control unit. Registers are loaded on top of the main memory when the computer boots up.

Registers are normally measured by the number of bits they can hold, for example, an "8-bit register", "32-bit register" or a "64-bit register" or even more. Different types of registers define the "CPU Architecture".

### Architectures

Some of the main known CPU architectures:

- x86, used on Intel processor for PC's. Former x86 CPU's used "16-bit registers", then "32-bit registers" later.
- x64, an extension of x86 but using "64-bit registers"

### Machine code

In order to use the registers, we can use "Machine code" which are numeric codes (0 and 1). 

For example, decrementing the register `B`:
```
00000101
```
Sounds weird? What about programming using numeric codes? No way! How to overcome that? 
Using "Mnemonic codes" instead.

### Mnemonic code

Mnemonic codes are easier to read and understand, because they can use letters and numbers as well. The above example (decrementing register B) could be written using a more readable instruction, like:
```
DECREMENT B
```
Much better, uh?

And that's where programming languages start to appear. 

### The "first" programming language

Some computer engineers decided to write a program that converts a bunch of mnemonic codes into machine codes. What's the program called? **Assembler**. They then gave a name to this "programming language", called **Assembly**.

The example of decrementing register `B` in Assembly would be as follows:
```
DEC B
```

Today there are many "assembler" compilers, but the first Assembler compiler was written in 1947 and the very first version was written using machine (numeric) code.

[<< Back](https://github.com/leandronsp/endinir/wiki)
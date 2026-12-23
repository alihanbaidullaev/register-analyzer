# Assignment 2: Registers, Addressing Modes, Processor Flags, and Bitwise Operations

## A. Project Overview
This project is a NASM x86-64 assembly program (`register_analyzer.asm`) developed and debugged in SASM. It serves as an analyzer to explore how x86-64 general-purpose registers are structured, how different memory addressing modes access array elements, how arithmetic operations update processor flags (`RFLAGS`), and how bitwise logical instructions manipulate individual bits.

## B. Register Organization

### General-Purpose Registers & Sizes
In x86-64, general-purpose registers (`RAX`, `RBX`, `RCX`, `RDX`) can be accessed at multiple sizes:
- **64-bit:** `RAX`, `RBX`, `RCX`, `RDX`
- **32-bit:** `EAX`, `EBX`, `ECX`, `EDX` (lower 32 bits)
- **16-bit:** `AX`, `BX`, `CX`, `DX` (lower 16 bits)
- **8-bit:** `AH`/`AL`, `BH`/`BL`, `CH`/`CL`, `DH`/`DL` (upper and lower bytes of the 16-bit register)

### Experiment: Modifying Smaller Registers
When `0x123456789ABCDEF0` is loaded into `RAX`:
1. Writing `0x55` to `AL` changes only the lowest 8 bits (`RAX` becomes `0x123456789ABCDE55`).
2. Writing `0x1122` to `AX` changes only the lowest 16 bits (`RAX` becomes `0x123456789ABC1122`).
3. Writing `0xAABBCCDD` to `EAX` updates the lower 32 bits **and automatically clears (zero-extends) the upper 32 bits** of `RAX`, resulting in `0x00000000AABBCCDD`. This is a design rule of the x86-64 architecture to prevent partial-register stalls and simplify 64-bit execution.

> ![Addressing Direct](<docs/Screenshot 2026-12-23 195341.png>)
  ![Addressing Direct](<docs/Screenshot 2026-12-23 195359.png>)
> ![Addressing Direct](<docs/Screenshot 2026-12-23 195433.png>)
> 
### Special-Purpose Registers
- **RIP (Instruction Pointer):** Stores the memory address of the next instruction to execute. As observed in SASM, it advances sequentially after each instruction (e.g., `0x4015a2` -> `0x4015aa` -> `0x4015ae`).
- **RFLAGS / EFLAGS:** Stores processor status flags updated by arithmetic/logical instructions.
- **RSP (Stack Pointer):** Points to the top of the current stack.
- **RBP (Base Pointer):** Marks the base of the current stack frame for accessing local variables and arguments.
- **Segment Registers (`CS`, `DS`, `SS`, `ES`):** Used conceptually to identify Code, Data, Stack, and Extra segments; not modified directly in 64-bit flat memory mode.

## C. Addressing Modes

### Part A: Register and Immediate Addressing
- `mov rax, rbx` — **Register addressing** (source: `RBX`, destination: `RAX`). Copies a value directly between CPU registers.
- `mov rcx, 100` — **Immediate addressing** (source: constant `100`, destination: `RCX`). Uses a literal value encoded in the instruction.
- `mov rdx, 0x1234` — **Immediate addressing** (source: constant `0x1234`, destination: `RDX`).

### Part B: Memory Addressing
Using `numbers dq 10, 20, 30, 40, 50` (each 64-bit integer is **8 bytes**):
Effective address formula: `base + (index * scale) + displacement`

1. **Direct Addressing:** `mov rax, [numbers]` reads `numbers[0] = 10` (`0xa`).
2. **Register Indirect Addressing:** `lea rbx, [numbers]` loads the base address (`0x40302b`), and `mov rax, [rbx]` reads `10`.
3. **Based-Indexed Addressing:** With `rcx = 2`, `mov rax, [rbx + rcx*8]` reads `numbers[2] = 30` (`0x1e`).
4. **Displacement & Indexed Addressing:**
   - `numbers[1]` via `[rbx + rcx*8]` (`rcx = 1`) -> `20`
   - `numbers[2]` via `[rbx + 16]` -> `30`
   - `numbers[4]` via `[rbx + 32]` -> `50` (`0x32`)

>![Addressing Direct](<docs/Screenshot 2026-12-23 200937.png>)
>![Addressing Direct](<docs/Screenshot 2026-12-23 200953.png>)
>![Addressing Direct](<docs/Screenshot 2026-12-23 201033.png>)

## D. Processor Flags

- **ZF (Zero Flag):** Set to `1` when the result of an operation is zero.
- **CF (Carry Flag):** Set to `1` on an unsigned carry or borrow.
- **SF (Sign Flag):** Mirrors the most significant bit (MSB) of the result.
- **OF (Overflow Flag):** Set to `1` when a signed arithmetic operation overflows the representable range.

| Operation | Result | ZF | CF | SF | OF | EFLAGS (SASM) |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `25 - 25` | `0` | `1` | `0` | `0` | `0` | `0x246 [ PF ZF IF ]` |
| `3 - 5` (16-bit) | `0xFFFE` | `0` | `1` | `1` | `0` | `0x293 [ CF AF SF IF ]` |
| `127 + 1` (8-bit) | `0x80` | `0` | `0` | `1` | `1` | `0xa92 [ AF SF IF OF ]` |

**Signed Overflow vs Unsigned Carry:**
`CF` tracks errors in **unsigned** arithmetic (e.g., `3 - 5` borrows below 0), while `OF` tracks errors in **signed** arithmetic (e.g., adding `1` to signed 8-bit max `127` flips the sign bit to `-128` / `0x80`, without producing a carry out of bit 7).

> ![Addressing Direct](<docs/Screenshot 2026-12-23 202146.png>)
> ![Addressing Direct](<docs/Screenshot 2026-12-23 202204.png>)
> ![Addressing Direct](<docs/Screenshot 2026-12-23 202219.png>)

## E. Bitwise Operations
Using `bit_a = 0x3C` (`0011 1100`) and `bit_b = 0x0F` (`0000 1111`) with 8-bit register `AL`:

| Operation | Operand A (Hex / Bin) | Operand B (Hex / Bin) | Result (Hex / Bin) |
| :--- | :---: | :---: | :---: |
| **AND** | `0x3C` (`0011 1100`) | `0x0F` (`0000 1111`) | `0x0C` (`0000 1100`) |
| **OR** | `0x3C` (`0011 1100`) | `0x0F` (`0000 1111`) | `0x3F` (`0011 1111`) |
| **XOR** | `0x3C` (`0011 1100`) | `0x0F` (`0000 1111`) | `0x33` (`0011 0011`) |
| **NOT** | `0x3C` (`0011 1100`) | — | `0xC3` (`1100 0011`) |

- **AND** keeps a bit set only if both operands have `1` in that position.
- **OR** sets a bit if at least one operand has `1`.
- **XOR** sets a bit where the two operands differ.
- **NOT** inverts every bit and **does not modify processor flags** because it is a simple one's-complement operation rather than an arithmetic comparison.

> ![Addressing Direct](<docs/Screenshot 2026-12-23 201119.png>)
> ![Addressing Direct](<docs/Screenshot 2026-12-23 201155.png>)
> ![Addressing Direct](<docs/Screenshot 2026-12-23 201214.png>)
> ![Addressing Direct](<docs/Screenshot 2026-12-23 201345.png>)
> ![Addressing Direct](<docs/Screenshot 2026-12-23 201358.png>)
> ![Addressing Direct](<docs/Screenshot 2026-12-23 201410.png>)
> ![Addressing Direct](<docs/Screenshot 2026-12-23 201423.png>)

## F. Instructions to Compile and Run
1. Install **SASM** (SimpleASM) configured for **NASM** and **x64** mode.
2. Open `src/register_analyzer.asm` in SASM.
3. Click **Build and run** (or set breakpoints and press **F5** to start the debugger).
4. Inspect registers, `RIP`, `EFLAGS`, and memory values in the right-hand panel.

## G. Reflection
Working through this assignment helped me clearly understand how x86-64 registers overlap in size and why writing to a 32-bit sub-register like `EAX` automatically zeros out the upper half of `RAX`. Practicing the different memory addressing modes made it much easier to see how arrays are laid out in memory and why scaling by 8 bytes is necessary for 64-bit integers.

Debugging the processor flags directly in SASM reinforced the practical difference between signed overflow (`OF`) and unsigned borrow (`CF`), as well as how `AND`, `OR`, `XOR`, and `NOT` manipulate individual bits. The main challenge was setting breakpoints immediately after arithmetic instructions and scrolling the register view to capture `eflags` before subsequent instructions altered them.

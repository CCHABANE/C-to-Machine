# C-to-Machine
# Under the Hood: C Source to Intel 8086 Machine Level
A practical reference illustrating how C works under the hood, from source code down to machine level.
> [!NOTE]
> This repository documents how high-level C constructs map down to Assembly, machine code, binary, and actual hardware execution on the **Intel 8086 (16-bit)** architecture.

---

## 1. The Actual `printf` Source Code (`musl` libc)

Many beginners assume `printf` itself is hundreds of lines of complex formatting logic. In reality, the official `printf` source code in **musl** (`src/stdio/printf.c`) is just a tiny wrapper:

```c
#include <stdio.h>
#include <stdarg.h>

int printf(const char *restrict fmt, ...)
{
    int ret;
    va_list ap;
    va_start(ap, fmt);
    ret = vfprintf(stdout, fmt, ap);
    va_end(ap);
    return ret;
}
```

### Line-by-Line Breakdown

```diff
# Function Signature
+ const char *restrict fmt, ...
#   Accepts a format string followed by a variable number of arguments.
#   "restrict" guarantees no other pointer aliases fmt for better optimization.

# Variable Arguments Handling
+ va_list ap;
#   Declares a handle used to step through the unnamed arguments.

+ va_start(ap, fmt);
#   Initializes ap to point to the first argument right after fmt.

# The Real Work
! ret = vfprintf(stdout, fmt, ap);
#   Passes stdout, the format string, and the arguments to vfprintf.
#   Saves the total number of printed characters in ret.

# Cleanup & Return
- va_end(ap);
#   Cleans up the argument list handle before returning.

+ return ret;
#   Returns the count of printed characters to the caller.
```

> [!IMPORTANT]
> **Where is the actual formatting logic?**  
> Inside `vfprintf` (and `printf_core` in `musl/src/stdio/vfprintf.c`), which parses specifiers like `%d`, `%s`, and `%f`, converts values to text, and writes them to an output buffer before calling the OS `write` syscall.

---

## 2. From `int x = 6;` to the Machine (Intel 8086)

Assuming `x` is a local variable inside `main()`:

### Layer 1 — C Source Code
```c
int main(void) {
    int x = 6;
    return 0;
}
```
> [!TIP]
> On 16-bit 8086 compilers, an `int` occupies **2 bytes (16 bits)**. The compiler knows it must reserve 2 bytes on the **stack frame** and store the value `6` there.

### Layer 2 — 8086 Assembly
```x86asm
push bp                  ; Save the caller's base pointer
mov  bp, sp              ; Set up a new stack frame reference
sub  sp, 2               ; Allocate 2 bytes on the stack for x
mov  word ptr [bp-2], 6  ; Store 16-bit value 6 at address [bp-2]
```
* **`SP` (Stack Pointer):** Moves downward to reserve space on the stack.
* **`BP` (Base Pointer):** Stays fixed inside the function, giving `x` the offset `[bp-2]`.
* **`word ptr`:** Specifies a **2-byte (16-bit)** write instead of a single byte.

### Layer 3 — Machine Code (Hexadecimal)
```ini
[push bp]                = 55              ; 1 byte  -> Push BP onto the stack
[mov bp, sp]             = 89 E5           ; 2 bytes -> Copy SP into BP
[sub sp, 2]              = 83 EC 02        ; 3 bytes -> Subtract 2 from SP
[mov word ptr [bp-2], 6] = C7 46 FE 06 00  ; 5 bytes -> C7 (MOV imm16), 46 ([bp+disp8]), FE (-2), 06 00 (6 Little Endian)
```

Full byte sequence in memory (11 bytes):
```diff
+ 55 89 E5 83 EC 02 C7 46 FE 06 00
```

### Layer 4 — Binary (0s and 1s)
Looking at `mov word ptr [bp-2], 6` (`C7 46 FE 06 00`) as stored in RAM:
```ini
C7 = 11000111   ; Opcode: MOV r/m16, imm16
46 = 01000110   ; Mod=01, Reg=000, R/M=110 -> [bp + disp8]
FE = 11111110   ; Displacement: -2 in two's complement
06 = 00000110   ; Low byte of 6
00 = 00000000   ; High byte of 6
```

### Layer 5 — 8086 Hardware Execution
```diff
# 1. Fetch (BIU)
+ Fetches instruction bytes from CS:IP into the prefetch queue.

# 2. Decode (EU)
+ Decodes C7 46 FE as a 16-bit immediate write to [BP - 2] in Stack Segment (SS).

# 3. Physical Address Calculation (20-bit)
! Physical Address = (SS * 16) + (BP - 2)

# 4. Memory Write (Little Endian via Address & Data Bus)
- Address [BP - 2]  <--  06  (00000110)  [Low Byte]
- Address [BP - 1]  <--  00  (00000000)  [High Byte]
```

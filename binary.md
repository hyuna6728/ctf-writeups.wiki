
# **PWN / BINARY EXPLOITATION NOTES**

## **1. Where to start**

Usually given:

- ELF executable (`chall`, `pwn`, `vuln`)
- C source code (`chall.c`)
- Sometimes `libc.so.6` and a loader
- Sometimes an organiser-provided remote service

Don't immediately run an unknown executable. Inspect it first.

```
file chall
strings chall
readelf -h chall
readelf -s chall
objdump -d -M intel chall
```

## **2. Understanding the file output**

| Output             | Meaning                                 |
| ------------------ | --------------------------------------- |
| ELF 64-bit         | Linux 64-bit executable                 |
| ELF 32-bit         | Linux 32-bit executable                 |
| PE32               | Windows executable                      |
| Stripped           | Most ordinary debugging symbols removed |
| Not stripped       | Function names may be available         |
| Dynamically linked | Uses external libraries                 |
| Statically linked  | Libraries included in executable        |
| LSB                | Little-endian                           |

## **3. Tools to know**

| Tool     | Use                             |
| -------- | ------------------------------- |
| Ghidra   | Understand program logic        |
| GDB      | Observe program execution       |
| pwndbg   | Enhanced GDB interface          |
| GEF      | Enhanced GDB interface          |
| checksec | Identify binary protections     |
| objdump  | Disassemble instructions        |
| readelf  | Inspect ELF structure           |
| strings  | Find printable text             |
| nm       | Find available symbols          |
| strace   | Observe system calls            |
| ltrace   | Observe library calls           |
| pwntools | Python binary challenge library |

## **4. CHECKSEC — understanding protections**

| Protection    | What it means                                          |
| ------------- | ------------------------------------------------------ |
| NX enabled    | Certain memory regions cannot execute instructions     |
| PIE enabled   | Executable can be loaded at varying addresses          |
| Canary found  | Stack corruption detection present                     |
| Full RELRO    | Relocation-related data protected against modification |
| Partial RELRO | Some relocation protection                             |
| ASLR          | Memory addresses randomised by OS                      |
| Fortify       | Additional checks on certain library operations        |

Protections being absent doesn't automatically mean a program is exploitable.

## **5. GHIDRA — how to read a binary**

1. Open Ghidra.
2. New project → Non-shared project.
3. Import binary.
4. Double-click binary.
5. Analyse → Yes.
6. Go to Symbol Tree → Functions.
7. Find `main`.
8. Read the decompiler panel.

Things to understand:

- Where user input comes from.
- How input is stored.
- What conditions are checked.
- Which functions are called.
- How the program handles errors.
- Whether buffer lengths are checked.

Decompiler output isn't always accurate C code.

## **6. GDB — basic commands**

Use these on a harmless program you've compiled yourself.

```
gdb ./program
```

```
break main
run
next
step
print variable
info locals
info registers
backtrace
disassemble main
continue
quit
```

| Command          | Meaning                      |
| ---------------- | ---------------------------- |
| `b main`         | Breakpoint at main           |
| `r`              | Run                          |
| `n`              | Next source line             |
| `s`              | Step into function           |
| `c`              | Continue                     |
| `bt`             | Call stack                   |
| `p variable`     | Print variable               |
| `info registers` | Register values              |
| `ni`             | Next machine instruction     |
| `si`             | Step one machine instruction |
| `q`              | Quit                         |

## **7. Stack vs heap**

## **8. Types of binary vulnerabilities**

| CTRL+F keyword           | Meaning                                                               |
| ------------------------ | --------------------------------------------------------------------- |
| Stack buffer overflow    | Writing past a stack buffer                                           |
| Heap buffer overflow     | Writing past a heap allocation                                        |
| Format string            | User input incorrectly treated as formatting instructions             |
| Integer overflow         | Number exceeds representable range                                    |
| Integer underflow        | Number falls below representable range                                |
| Use after free (UAF)     | Accessing freed memory                                                |
| Double free              | Freeing the same allocation twice                                     |
| Off-by-one               | Boundary calculation incorrect by one                                 |
| Out-of-bounds read       | Reading outside valid memory                                          |
| Out-of-bounds write      | Writing outside valid memory                                          |
| Null pointer dereference | Accessing memory through a null pointer                               |
| Ret2win                  | CTF concept involving unintended control flow to an existing function |
| Ret2libc                 | Control-flow reuse involving library functions                        |
| ROP                      | Return-oriented programming                                           |
| Shellcode                | Machine instructions designed as a payload                            |
| Heap exploitation        | Abuse of heap memory-management weaknesses                            |

## **9. Recognising unsafe C code**

### **gets**

`gets()` does not enforce an input length. It should not be used.

### **strcpy**

Copies a string into a destination without checking its capacity.

### **scanf**

String input requires appropriate width restrictions.

### **printf**

User-controlled strings should be passed as data, not as the format argument.

Safe example:

```
printf("%s", user_input);
```

### **malloc / free**

Memory must not be accessed after being freed.

### **fgets**

Safer bounded input when supplied with the correct buffer size.

```
char name[32];
fgets(name, sizeof(name), stdin);
```

## **10. Assembly cheat sheet**

| Instruction | Meaning            |
| ----------- | ------------------ |
| `mov`       | Copy value         |
| `lea`       | Calculate address  |
| `push`      | Push onto stack    |
| `pop`       | Remove from stack  |
| `call`      | Call function      |
| `ret`       | Return             |
| `cmp`       | Compare            |
| `test`      | Bitwise test       |
| `je`        | Jump if equal      |
| `jne`       | Jump if not equal  |
| `jg`        | Jump if greater    |
| `jl`        | Jump if less       |
| `jmp`       | Unconditional jump |
| `xor`       | XOR                |
| `add`       | Addition           |
| `sub`       | Subtraction        |
| `nop`       | No operation       |

Example:

```
cmp eax, 5
jne failed
```

Means compare EAX with 5. Jump to `failed` if they aren't equal.

## **11. Registers — x86-64**

| Register | Purpose                        |
| -------- | ------------------------------ |
| RAX      | Usually return value           |
| RBX      | General purpose                |
| RCX      | General purpose                |
| RDX      | General purpose                |
| RSP      | Stack pointer                  |
| RBP      | Frame pointer, when used       |
| RIP      | Instruction pointer            |
| RDI      | First integer/pointer argument |
| RSI      | Second argument                |
| RDX      | Third argument                 |

Argument order for Linux x86-64 System V functions:

```
RDI RSI RDX RCX R8 R9
```

## **12. Endianness**

```
import structprint(struct.pack("<I", 0x12345678).hex())print(struct.pack(">I", 0x12345678).hex())
```

```
Little endian: 78563412
Big endian:    12345678
```

## **13. Segmentation fault / SIGSEGV**

Usually means the program accessed an invalid memory address or violated memory permissions.

Other signals:

| Signal  | Meaning               |
| ------- | --------------------- |
| SIGSEGV | Invalid memory access |
| SIGABRT | Program aborted       |
| SIGILL  | Illegal instruction   |
| SIGFPE  | Arithmetic exception  |
| SIGTRAP | Debugging trap        |

A crash alone does not establish that a vulnerability is exploitable.

## **14. Beginner practice — understand a program**

Create `practice.c`:

```
#include <stdio.h>

int main(void) {
    int number;

    printf("Enter number: ");

    if (scanf("%d", &number) != 1) {
        return 1;
    }

    if (number == 42) {
        puts("Correct");
    } else {
        puts("Wrong");
    }

    return 0;
}
```

Compile with debugging information:

```
gcc -g -O0 practice.c -o practice
```

Inspect:

```
file practice
strings practice
objdump -d -M intel practice
gdb ./practice
```

This teaches you how source code, assembly instructions, conditional jumps and runtime behaviour relate to each other.

## **15. What to do when stuck**

| Situation                       | Next step                                     |
| ------------------------------- | --------------------------------------------- |
| Don't recognise file            | `file`                                        |
| Don't understand program        | Ghidra                                        |
| Need function names             | `nm`, `readelf -s`                            |
| Need printable text             | `strings`                                     |
| Need assembly                   | `objdump`                                     |
| Don't understand a condition    | Read decompiled `main`                        |
| Need runtime understanding      | GDB on a safe local practice program          |
| Don't recognise a vulnerability | Compare source with vulnerability definitions |
| Unknown tool option             | `man tool` or `tool --help`                   |

## **16. Learning resources**

- [pwn.college](https://pwn.college/?utm_source=chatgpt.com) — structured binary security education.
- [Ghidra](https://ghidra-sre.org/?utm_source=chatgpt.com) — reverse engineering.
- [GDB documentation](https://sourceware.org/gdb/documentation/?utm_source=chatgpt.com) — debugging.

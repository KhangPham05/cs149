# Operating Systems — Systems Programming & Kernel Exploration

A collection of low-level systems programming projects exploring OS concepts through MIT's xv6 teaching kernel, written in C.

---

## About
This repository documents hands-on work with operating system internals including system calls, process management, and kernel-user interactions. Projects are implemented on **xv6**, a simplified Unix-like OS running on a RISC-V architecture emulated via QEMU.

---

## Projects

### `sleep` — User-level System Call Program
A user-space program that interfaces directly with the xv6 kernel via the `sleep()` system call.

**Concepts demonstrated:**
- Writing user-level programs for a real OS kernel
- Parsing command-line arguments in C
- Making system calls from user space
- Cross-compilation for RISC-V architecture
- Modifying a Makefile to include new programs in a build system

**Usage inside xv6:**
```bash
$ sleep 10
(process pauses for 10 ticks)
$
```

**Implementation highlights:**
```c
#include "kernel/types.h"
#include "kernel/stat.h"
#include "user/user.h"

int main(int argc, char *argv[]) {
  if(argc < 2){
    fprintf(2, "Usage: sleep <ticks>\n");
    exit(1);
  }
  sleep(atoi(argv[1]));
  exit(0);
}
```

---

## Tech Stack
| Tool | Purpose |
|------|---------|
| C | Systems programming language |
| xv6 (MIT) | RISC-V teaching OS kernel |
| QEMU | Hardware emulator |
| RISC-V GCC | Cross-compiler toolchain |
| Git | Version control |
| Homebrew | Mac package management |

---

## Environment Setup

```bash
# Install dependencies (macOS)
brew tap riscv-software-src/riscv
brew install riscv-tools
brew install qemu

# Clone and build xv6
git clone git://g.csail.mit.edu/xv6-labs-2023
cd xv6-labs-2023
make qemu
```

---

## Repository Structure
```
cs149/
└── WS_bonus/
    ├── sleep.c        # User-level sleep system call implementation
    ├── cmds.log       # Environment setup command history
    └── worksheetB.log # Project command history
```

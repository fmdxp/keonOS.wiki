# How to Build and Run keonOS 🛠️

This guide explains how to compile and run keonOS in a virtual machine, or on real hardware.

---

## 🔹 Requirements

- **Operating System:** Linux or WSL recommended  
- **Compiler:** a g++/gcc cross compiler for x64 ELF with C++17 support  
- **Assembler:** `nasm` recommended, but `yasm` can also be used  
- **Build tools:** `make` (OSDev standard), but `ninja` or other build systems work too  
- **QEMU** (or another x86_64 emulator) for testing, such as VirtualBox or VMware  

Optional but recommended:  
- `GDB` for debugging  

---

## 🔹 Cloning the Repository

```bash
git clone https://github.com/fmdxp/keonOS.git
cd keonOS
```

Now you've got the repository on your PC.


---

## 🔹 Building keonOS

As of version 0.4, the kernel and ISO are built in **different steps**:

1. **Build the kernel**:

```bash
make
```

This compiles all the kernel source files (`.cpp` and `.asm`) into object files and links them into the final `kernel.bin`.


2. **Build the ISO**:

```bash
make iso
```

This step prepares the bootable ISO using GRUB and includes the initial RAM disk (`initrd.img`).

---

## 🔹 Makefile Overview

The Makefile automates compilation and ISO creation. Key points:

* `CC` &rarr; cross-compiler for x64 ELF
* `LD` &rarr; linker
* `ASM` &rarr; assembler (`nasm`)
* `CFLAGS` and `ASMFLAGS` &rarr; configure compilation for kernel mode
* Object files are stored in `build/` following the same folder structure as the source
* `kernel.bin` &rarr; compiled kernel in the root of `build/`
* `iso/` &rarr; contains the necessary files for GRUB to create the ISO
* `initrd.img` &rarr; initial RAM disk packed via Python script
* `HDA_IMG` &rarr; FAT32 disk image with a basic `readme.txt`

---

## 🔹 Output

After building, you will have:

* `build/` &rarr; contains all `.o` files and `kernel.bin`
* `iso/` &rarr; contains GRUB configuration and files required to create the ISO
* `keonOS.iso` &rarr; the bootable ISO generated after `make iso`
* `harddisk.img` &rarr; the system's FAT32 disk image

---

## 🔹 Running keonOS

The **keonOS Makefile** already provvides a fast way to test and run the OS by running:

```bash
make run
```

This command uses `QEMU` as a backend to:

* Boot the ISO
* Attach the FAT32 hard disk
* Display serial output in your terminal
* Allocate 512 MB RAM for the VM

Optionally, you could **modify QEMU options** to adjust memory, CPU cores, or enable debugging.

---

## 🔹 Debugging with GDB

If unexpected behavior occurs, debugging is useful. `GDB` comes in handy:

1. Start QEMU in debug mode.

```bash
qemu-system-x86_64 -kernel build/kernel.bin -S -s
```

> You can add custom settings like memory or CPU cores here too.

2. Connect GDB

```bash
gdb build/kernel.elf
target remote :1234
```

You can now step through kernel code, inspect memory, and debug low-level issues.

> Note: The keonOS Makefile includes debug symbols with each release to make debugging easier.

---

## 🔹 Notes & Tips

* Keep dependencies installed and updated
* The OS is under active development; build instructions may change
* Testing in a VM is safer than on real hardware
* Clean your build environment regularly to avoid **old object files causing errors**

> Tip: This page is meant to guide developers and contributors in setting up keonOS. Follow each step carefully for a successful build and run.
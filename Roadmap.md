# keonOS Roadmap 🧭

This page outlines the planned evolution of keonOS.  
The roadmap is **feature-driven**, not date-driven: each release focuses on architectural milestones rather than deadlines.

---

## ✅ Current Status — v0.4 (Alpha)

keonOS 0.4 focuses on kernel foundations and low-level infrastructure:

* 64-bit x86_64 kernel (long mode)
* Multiboot2 boot process
* Paging and virtual memory
* Physical memory allocator
* Kernel heap
* Preemptive threading
* Timer & IRQ handling
* Virtual File System (VFS)
* RAMFS (KeonFS) via initrd
* FAT32 driver over ATA
* Basic shell running in kernel context

This release establishes a **stable base** for higher-level features.

---

## 🔜 Next Release — v0.5 (User-Space Foundations)

Version 0.5 will mark the **transition toward user-space**.  
The exact scope is still flexible, but the main goal is to stop doing *everything* in kernel mode.

### Planned / Likely Goals

* **User-space execution model**
  * Ring 3 support
  * Separate user and kernel address spaces
  * Controlled transitions via syscalls

* **System call interface**
  * Minimal syscall ABI
  * Syscall dispatcher in kernel
  * Basic syscalls (I/O, process control, memory)

* **Process abstraction**
  * Process vs thread distinction
  * User processes loaded from filesystem
  * Basic ELF loader (very minimal at first)

* **Shell migration**
  * Move the shell out of kernel space
  * Run it as the first user-space process

### Non-Goals (for now)

* Security model
* Permissions / users
* Complex IPC
* POSIX compatibility

> v0.5 is intentionally experimental: the focus is on *making user-space exist*, not perfecting it.

---

## 🔮 Future Directions (Post-0.5)

These features are planned but **not scheduled**:

### User-space Expansion
* Standard user libraries (libc-like)
* More syscalls
* Better process isolation

### Filesystem Improvements
* File permissions
* Path caching

### Kernel Improvements
* SMP support
* Better scheduler
* Improved memory management
* Kernel modules (maybe)

### Tooling
* Better debugging tools
* Improved build system
* Automated tests

---

## 🧠 Philosophy

keonOS is developed as a **learning-oriented but serious OS project**:
* No shortcuts for the sake of “features”
* Clear separation of responsibilities
* Architecture before polish

Some design decisions may change as the system evolves — and that’s expected.

---

> Note: This roadmap is intentionally flexible. keonOS evolves based on architectural needs, not checklists.
# Welcome to keonOS Wiki 🚀

keonOS is a monolithic 64-bit x86_64 operating system built from scratch in C++ and Assembly.  
It is designed to explore advanced OS concepts, including memory management, custom scheduling, virtual file systems, and low-level hardware interaction, while remaining a personal, experimental OS project.

> keonOS is experimental software. Expect bugs, crashes, and unfinished subsystems.

---

## 📝 Quick Links

- [How to Build & Run](How-to-Build-and-Run) - Step-by-step guide to compile and run keonOS
- [Kernel Architecture](Kernel-Architecture) - Overview of kernel subsystems, scheduler, VFS, heap, and initrd
- [Subsystems](Subsystems) - Deep dive into VFS, ATA/FAT32 drivers, and other modules
- [Roadmap](Roadmap) - Planned features and improvements
- [Changelog](Changelog) - Notes on past releases and current status
- [Design Philosophy](Design-Philosophy) - Core design choices, trade-offs, and non-goals
- [License & Usage](License-and-Usage) - Custom GNU GPLv3, permissions, and restrictions

> Note: keonOS is licensed under a custom GNU GPLv3. You must preserve author attributions, mark modified versions, and cannot use the project or author name for publicity without permission. Read the [License & Usage](License-and-Usage) section for more details.
---

## ⚡ Key Features

- x86_64 long mode kernel
- Higher-half memory mapping
- Cooperative scheduler with zombie threads
- Virtual File System (VFS)
- ATA/FAT32 driver support
- Initial RAM Disk (initrd)
- Custom kernel heap management

---

## 🚀 Getting Started

For now, keonOS is under active development. Check out [How to Build & Run](How-to-Build-and-Run) to get it running in a VM.

---

## 👀 Who is keonOS for?

keonOS is built for:
- OSDev learners
- Low-level programming enthusiasts

It is NOT meant to be:
- A daily-use OS
- POSIX-complete
- Stable or safe for real hardware

--- 

> This wiki is a living document. As keonOS grows, more detailed guides, code snippets, and subsystem explanations will be added here.
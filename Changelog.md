# Changelog

All notable changes to keonOS will be documented in this file.

This project follows **semantic-ish versioning**, adapted for OS development:
major architectural changes may happen even in minor versions during the alpha stage.

---

## [0.4 + < 0.4] – Current + Old Versions (Alpha)

> Early versions prior to 0.4 were, unfortunately, not individually tracked.
> This section summarizes all features that survived into the current codebase.

### Added
- 64-bit x86_64 kernel (long mode)
- Multiboot2-compliant boot process
- Paging and higher-half kernel mapping
- Physical frame allocator
- Virtual memory manager (`VMM`)
- Kernel heap allocator
- Preemptive threading system
- Timer-based scheduling
- Virtual File System (VFS)
- RAM-based filesystem (KeonFS) via initrd
- FAT32 filesystem driver over ATA
- Device nodes (`/dev`)
- Basic shell running in kernel space
- VGA text mode terminal
- Serial output support

### Changed
- Improved memory layout and linker script
- Refactored filesystem mounting logic

### Fixed
- Early boot stability issues
- Paging-related crashes during heap initialization
- Various undefined behaviors during filesystem access

---
# Design Philosophy 🧠

keonOS is not built around strict academic rules or dogmas.
Most design choices come from experimentation, practicality, and what felt right while building the kernel.

This page explains *why keonOS is the way it is*.

---

## 🔹 Monolithic Kernel (by accident)

keonOS is technically a **monolithic kernel**.

This was not a philosophical choice at first - it simply happened naturally:
- Drivers live in kernel space
- Filesystems run in kernel space
- There is no strict separation between services

Over time, this structure proved to be:
- Easier to debug
- Simpler to reason about
- Faster to iterate on during early development

This approach may change in the future, but for now it matches the project's goals.

---

## 🔹 C++ over C

keonOS is written mostly in **C++**, with Assembly where required.

Reasons:
- C++ feels more natural and expressive than C
- Better abstraction for complex systems (VFS, schedulers, nodes)
- Stronger type system
- Modern features (RAII, namespaces, constructors)

> Note: This is my personal opinion (@fmdxp).

The kernel does **not** use:
- Exceptions
- RTTI
- STL

C++, as of 0.4, is used as a *tool*, not as a high-level language.
It is planned to implement a minimal libc++ in the future to support this direction.

---

## 🔹 Pragmatism > Purity

keonOS does not aim to be:
- POSIX-complete
- UNIX-perfect
- Feature-rich for users (for now)

Instead, it focuses on:
- Building things from scratch
- Keeping the code readable and working

If something works and is understandable, it is considered valid.

---

## 🔹 Incremental Development

Features are added when:
- They are needed
- The kernel structure can support them
- The author feels like implementing them

There is no fixed schedule.
Some subsystems may remain incomplete for a long time - and that is fine.
But if you're willing to help or contribute, it would be greatly appreciated.

---

## 🔹 What keonOS is NOT

- Not a production OS
- Not secure (yet)
- Not stable (yet)
- Not optimized for performance (yet)

keonOS is a **learning-oriented operating system**. That does not mean it is "just a hobby".
For me keonOS is more than just some exercise, for this I'll try to mentain it.

---

## 🔹 Final Note

keonOS exists because building an OS is fun, painful, and educational.

No hype. No fake promises. Just code.
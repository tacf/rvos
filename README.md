# rvos
RISC-V OS from scratch

Learning how to implement a OS based on [OS in 1000 lines](https://operating-system-in-1000-lines.vercel.app/en/)

## Host details

- Arch Linux (CachyOS)

## Requirements

- llvm
- lld
- qemu
- clang

On Arch simply run,

```sh
pacman -Syu lld llvm qemu clang
```

Check if your clang installation supports RISC-V with

```sh
clang -print-targets | grep riscv32
```

It should show the riscv target lines.



## Useful QEMU shortcuts

```sh
C-a h    print this help
C-a x    exit emulator
C-a s    save disk data back to file (if -snapshot)
C-a t    toggle console timestamps
C-a b    send break (magic sysrq)
C-a c    switch between console and monitor
C-a C-a  sends C-a
```

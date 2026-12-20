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

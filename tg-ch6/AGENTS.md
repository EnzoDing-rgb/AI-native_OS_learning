# Agent Instructions for tg-ch6

## Project Overview

This is **Chapter 6** of the rCore Tutorial - an OS kernel teaching project implementing file system support with easy-fs and VirtIO block device.

- **Language**: Rust (Edition 2024)
- **Target**: `riscv64gc-unknown-none-elf` (bare-metal RISC-V)
- **Architecture**: No-std OS kernel running in QEMU

## Build & Test Commands

### Build
```bash
cargo build                    # Build kernel
cargo build --features exercise # Build with exercise features
```

### Run
```bash
cargo run                      # Run kernel in QEMU (base mode)
cargo run --features exercise  # Run with exercise test suite
```

### Test
```bash
./test.sh                      # Run all tests (base + exercise)
./test.sh base                 # Run base tests only
./test.sh exercise             # Run exercise tests only
```

### Lint/Format
```bash
cargo fmt                      # Format code
cargo clippy                   # Run clippy (RISC-V target)
rustfmt --check src/**/*.rs    # Check formatting
```

## Code Style Guidelines

### Imports
- Group imports: std/core → external crates → local modules
- Use `use crate::{...}` for local imports
- External crates: `tg_*` family (tg-console, tg-kernel-vm, etc.)

### Naming Conventions
- **Types**: PascalCase (`Process`, `FileHandle`)
- **Functions**: snake_case (`read_all`, `map_portal`)
- **Constants**: UPPER_SNAKE_CASE (`PAGE_SIZE`, `PROTAL_TRANSIT`)
- **Static**: PascalCase or UPPER_SNAKE (`FS`, `PROCESSOR`)
- **Modules**: snake_case (`virtio_block`, `process`)

### Error Handling
- Use `isize` return values for syscalls (0/-1 for success/failure)
- Return `-1` on error, `0` or positive value on success
- Use `log::error!()` for kernel-level errors
- Panic only for unrecoverable errors (OOM, invalid state)

### Documentation
- All public items must have doc comments (`///`)
- Module-level docs explain the module's purpose
- Use `//!` for module-level documentation
- Document safety invariants for `unsafe` blocks

### Unsafe Code
- Minimize unsafe blocks; keep them small and focused
- Always document safety invariants
- Prefer safe abstractions when possible
- Use `unsafe` keyword on functions, not just blocks

### Type Patterns
- Use `VmFlags<Sv39>` for page table flags
- Use `VAddr<Sv39>`, `VPN<Sv39>`, `PPN<Sv39>` for addresses
- Prefer `Option<T>` over null pointers
- Use `Arc<Inode>` for shared file system objects

### System Calls
- Implement via traits in `impls` module
- Follow Linux syscall conventions where applicable
- Use `Caller` struct for syscall context
- Return `isize` for all syscall implementations

## Architecture Notes

### Key Modules
- `main.rs`: Kernel entry, syscall dispatch, memory management
- `process.rs`: Process struct with fd_table
- `fs.rs`: File system wrapper (easy-fs)
- `virtio_block.rs`: VirtIO block device driver
- `processor.rs`: Process manager and scheduling

### System Call Categories
- **IO**: read, write, open, close, linkat, unlinkat, fstat
- **Process**: fork, exec, wait, spawn, exit, getpid
- **Memory**: mmap, munmap, sbrk
- **Scheduling**: sched_yield, set_priority
- **Clock**: clock_gettime

### Testing
- Tests run via tg-checker crate (auto-installed)
- Base tests: basic functionality
- Exercise tests: extended features (mmap, spawn, hard links)
- Use `CHAPTER` env var to control test mode

## Common Tasks

### Adding a New System Call
1. Add trait implementation in `impls` module
2. Initialize in `rust_main()` via `tg_syscall::init_*()`
3. Update documentation
4. Add test case

### Running Single Test
```bash
# Interactive mode
cargo run --features exercise
# Then type test name in shell (e.g., "ch6_file0")

# Via test.sh (runs all)
./test.sh exercise
```

## Constraints

- No standard library (`#![no_std]`)
- No heap allocation in interrupt handlers
- All memory accesses via address space translation
- Stack size limited (32 pages = 128 KiB for kernel)

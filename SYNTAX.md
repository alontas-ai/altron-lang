# ALTRON v35.2 — Language & Runtime Overview

ALTRON is an independent, self-hosting native systems language targeting **x86-64 (Linux ELF64 & Windows PE64)** and **AArch64** directly, with **0% GCC, 0% LLVM, 0% C/C++, and 0% libc** in the shipped runtimes.

> **Source availability note:** The compiler backend (`altrc`) is currently kept private. This repository publishes the verified release binaries (see [Releases](https://github.com/alontas-ai/altron-lang/releases)), SHA-256 checksums, and runnable `.altr` examples showing the language syntax and capabilities.

## Core Syntax Highlights

### 1. Compiler Directives
Top-of-file directives control binary hardening, type/scope strictness, and C-ABI interop:

```altr
#@harden         // Enforce strict W^X ELF64/PE64 section permissions
#@strict         // Enable strict semantic checks
#@emit_cabi      // Export `pub fn` symbols using the platform C ABI
#@emit_bindings  // Generate C header & FFI binding metadata
```

### 2. Visibility, Functions & Loops
```altr
priv fn hidden_internal_helper(x) {
    return x * 7;
}

pub fn altr_fact(n) {
    let acc = 1;
    for (let i = 2; i <= n; i += 1) {
        acc = acc * i;
    }
    return acc;
}
```

### 3. Enums, Structs, `match` & Method Calls
```altr
#@harden
#@strict

enum OpCode {
    Add = 1,
    Sub = 2,
    Mul = 3
}

struct Point {
    px,
    py
}

fn point_norm2(self_p) {
    return self_p.px * self_p.px + self_p.py * self_p.py;
}

fn eval_op(op, a, b) {
    let res = 0;
    match op {
        OpCode::Add => { res = a + b; },
        OpCode::Sub => { res = a - b; },
        OpCode::Mul => { res = a * b; },
        _ => { res = 0 - 1; }
    }
    return res;
}
```

### 4. Direct Memory & Hardware Intrinsics
ALTRON exposes low-level memory and CPU primitives without pulling in a C standard library:

- **Memory:** `alloc(bytes)`, `mem_set64(ptr, idx, val)`
- **Hardware Timing:** `rdtsc_now()` (direct x86-64 cycle counter)
- **SIMD:** `simd_dot8_f32(...)` (256-bit AVX `vmovups`/`vmulps`/`vaddps`/`vhaddps`/`vzeroupper`)
- **I/O:** `print_str(...)`, `print_int(...)` (direct Linux syscalls / native Win64 APIs)

## Examples in This Repo

- [`examples/enums_match_structs.altr`](examples/enums_match_structs.altr) — `#@harden`, `#@strict`, `enum`, `struct`, `match` with wildcard, and method-call syntax.
- [`examples/ffi_cabi.altr`](examples/ffi_cabi.altr) — `#@emit_cabi`, `#@emit_bindings`, `priv fn` vs `pub fn` exports.
- [`examples/rdtsc_crypto_bench.altr`](examples/rdtsc_crypto_bench.altr) — Bitwise mixing loop timed directly with `rdtsc_now()`.

## Planned for v36.0
- Dynamic stack frames
- SSA intermediate representation (IR) and graph-coloring register allocation
- PIE / DWARF debug metadata support

---
*Copyright (c) 2026 Alok Bhardwaj / Alontas AI (@alontas_ai). All Rights Reserved.*

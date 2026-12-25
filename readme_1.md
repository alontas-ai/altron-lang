# Alontas AI — ALTRON-LANG v35.2 & Sealed AI Runtime

> *Seamless flow of verified intelligence.*

This repository contains the public developer preview for **ALTRON-LANG v35.2** (an independent native compiler and toolchain) alongside two standalone runtime applications built with it (**Alontas Sealed AI Inference Server v1.2** and **Alontas Sovereign Studio v1.1**).

## Architecture: Compiler vs. Runtime

To keep language capabilities and application security clearly separated, the project is split into two distinct layers:

| Layer | Component | What It Does |
| :--- | :--- | :--- |
| **Compiler & Toolchain** | **ALTRON-LANG v35.2** | Compiles `.altr` source directly to native x86-64 (Win64 PE / Linux ELF64) and AArch64 ELF64 machine code with zero `libc`, `msvcrt`, GCC, or LLVM runtime dependencies. Enforces strict `W^X` ELF segments, exports C ABI / Python FFI (`libaltron_v30.so`), and includes `altr.toml` / `altr.lock` and a VS Code LSP. |
| **Runtime Applications** | **Sealed AI Server v1.2** & **Sovereign Studio v1.1** | Application-layer runtimes written in ALTRON. Implement external-key **ChaCha20-Poly1305 AEAD** model unsealing with 1-bit tamper rejection, **Q4_0** 4-bit weight dequantization, **256-bit AVX** floating-point dot products (`vmovups`/`vmulps`/`vaddps`/`vhaddps`), and a 95 KB zero-libc HTTP/1.1 local web server. |

*Note: ChaCha20-Poly1305 AEAD sealing is an application/runtime feature used by the Sealed AI Server and Sovereign Studio, not a compiler or language primitive.*

## Repository Contents

- `SYNTAX.md` — Language syntax reference for ALTRON v35.2.
- `altr.toml` — Project manifest format.
- `examples/` — Public `.altr` source examples (`enums_match_structs.altr`, `ffi_cabi.altr`, `rdtsc_crypto_bench.altr`).
- `BOOTSTRAP_PROOF.md` — Reproducible `ldd`, `readelf -lW`, and `sha256sum` verification logs for v35.2 binaries, plus the v36.0 Stage 1 → Stage 2 fixed-point bootstrap protocol.
- `LICENSE.txt` — Proprietary evaluation and verification license.

## Release Assets (`v35.2.0`)

| File | Purpose | SHA-256 |
| :--- | :--- | :--- |
| `Alontas_Sovereign_Studio_v1.1_Win64_Linux.zip` | Cross-platform interactive web app: Native Windows 11 `.exe` (`run_studio_win11.bat`, 0% WSL) + 95 KB 0%-libc Linux ELF64 (`http://127.0.0.1:18095`) | `bd26aba3ca04f7a4f25114e532cc03577935e0798df93d9f5bdbbf2c151c1d42` |
| `ALTRON_LANG_v35.2_Release.zip` | SDK, Windows CLI tools, Python/C FFI (`libaltron_v30.so`), Linux x86-64 & AArch64 ELFs, `altr.toml`, `altr.lock`, VS Code LSP | `1faee673b0cae46778040ea78e925a222ae974dfeff6f72a7f71d8b4ac91e075` |
| `Alontas_Sealed_AI_Inference_Server_v1.2.zip` | Linux 0%-libc HTTP/1.1 server + Windows 11 hardened binary & `verify_win11.bat` | `9d60dcc9d65da773bf98283ac5f5de6e410360d79fa67ffae0577633062fcebf` |

## Verify Locally in 30 Seconds

### 1. Run the 95 KB Zero-Libc Web Studio (Linux / WSL2)

```bash
unzip Alontas_Sovereign_Studio_v1.1_Win64_Linux.zip -d studio && cd studio
ldd alontas_studio.elf
readelf -lW alontas_studio.elf
chmod +x alontas_studio.elf && ./alontas_studio.elf
```

Open `http://127.0.0.1:18095` to test the **256-bit AVX 32-weight Q4_0 slider** (with hardware `rdtsc` cycle counter) and the **1-bit ChaCha20-Poly1305 AEAD tamper gate**.

### 2. Verify Lockfile (9/9) & Zero-Glue Python FFI

```bash
unzip ALTRON_LANG_v35.2_Release.zip -d altron && cd altron
sha256sum -c altr.lock
nm -D ffi/libaltron_v30.so
python3 -c "import sys; sys.path.insert(0,'ffi'); import altron_exports as a; print(a.altr_sum3(100,200,300), a.altr_fact(10), a.altr_mix_secret(6))"
# Expected output: 600 3628800 43
```

### 3. Verify Windows 11 Hardening

Extract `Alontas_Sealed_AI_Inference_Server_v1.2.zip` on Windows 11 x64 and run:

```bat
verify_win11.bat
```

Expected result: normal execution `5/5_GATES_PASS` (`EXIT=0`) and 1-bit `.text` tamper rejection (`EXIT=77`).

## Honest Scope & Roadmap

- **Verification model scope:** The bundled `models/alontas_prod_v1.altrm` (196 bytes) is a 1-block (32-weight) `ALTR_Q4_0` verification artifact demonstrating AEAD unsealing, Q4_0 dequantization, and 256-bit AVX execution — not a full LLM.
- **SIMD instruction set:** `simd_dot8_f32` uses 256-bit AVX floating-point instructions (`vmovups`, `vmulps`, `vaddps`, `vhaddps`, `vzeroupper`), not AVX2 integer instructions.
- **Demo key:** `models/alontas_prod_v1.key` (32 bytes) is bundled strictly for reproducible local verification. Production deployments must provision keys out-of-band via a KMS or vault.
- **Compiler source:** The self-hosting ALTRON compiler source is proprietary and excluded from public releases (`0` `altrc_*.altr` files).
- **v36.0 priorities:** Reproducible Stage 1 == Stage 2 bootstrap proof (`BOOTSTRAP_PROOF.md`), formal `SPEC.md`, SSA IR, graph-coloring register allocation, dynamic stack-frame sizing, and PIE/DWARF metadata.

## License

Proprietary — Evaluation & Verification Only. See `LICENSE.txt` for terms.
Copyright (c) 2026 Alok Bhardwaj / Alontas AI (`@alontas_ai`). All Rights Reserved.

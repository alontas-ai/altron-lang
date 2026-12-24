# Alontas AI — ALTRON v35.2, Sealed AI Server v1.2 & Sovereign Studio v1.1

> *Seamless flow of verified intelligence.*

Independent zero-dependency systems toolchain (**ALTRON-LANG v35.2**) and AEAD-sealed native runtime prototypes by **Alontas AI** (`@alontas_ai`).

- **0% libc / 0% C/C++ / 0% OpenSSL / 0% Python / 0% LLVM / 0% GCC** in the native runtime
- **Strict W^X** across all shipped ELF64 artifacts (`LOAD R E`, `GNU_STACK RW`, zero `RWE` segments)
- **Independently audited** (Linux x86-64: `GO` across ZIP integrity, strict W^X, `-z noexecstack` Python FFI, 9/9 lockfile, JSON-RPC LSP, external-key ChaCha20-Poly1305 AEAD, and live HTTP/1.1)

## Release Assets (`v35.2.0`)

| File | Purpose | SHA-256 |
| :--- | :--- | :--- |
| `Alontas_Sovereign_Studio_v1.1_Win64_Linux.zip` | Cross-platform interactive web app: Native Windows 11 `.exe` (`run_studio_win11.bat`, 0% WSL) + 95 KB 0%-libc Linux ELF64 (`http://127.0.0.1:18095`) | `bd26aba3ca04f7a4f25114e532cc03577935e0798df93d9f5bdbbf2c151c1d42` |
| `ALTRON_LANG_v35.2_Release.zip` | SDK, Python/C FFI, AArch64 ELF, `altr.toml`, `altr.lock`, VS Code LSP | `1faee673b0cae46778040ea78e925a222ae974dfeff6f72a7f71d8b4ac91e075` |
| `Alontas_Sealed_AI_Inference_Server_v1.2.zip` | Linux 0%-libc HTTP/1.1 server + Windows 11 hardened binary & `verify_win11.bat` | `9d60dcc9d65da773bf98283ac5f5de6e410360d79fa67ffae0577633062fcebf` |

## Verify It Yourself in 30 Seconds

### 1. Run Alontas Sovereign Studio v1.1 (Windows 11 Native or Linux)
- **Windows 11 (0% WSL)**: Extract `Alontas_Sovereign_Studio_v1.1_Win64_Linux.zip` and double-click `run_studio_win11.bat` → opens `http://127.0.0.1:18095`.
- **Linux x86-64**:
```bash
unzip Alontas_Sovereign_Studio_v1.1_Win64_Linux.zip -d studio && cd studio
ls -lh alontas_studio.elf && readelf -l alontas_studio.elf
chmod +x alontas_studio.elf && ./alontas_studio.elf
```
Open `http://127.0.0.1:18095` in your browser to test the live **256-bit AVX 32-weight Q4_0 slider** (with hardware `rdtsc` cycle count) and the **live 1-bit ChaCha20-Poly1305 AEAD tamper gate**.

### 2. Verify Lockfile (9/9) & Zero-Glue Python FFI
```bash
unzip ALTRON_LANG_v35.2_Release.zip -d altron && cd altron
sha256sum -c altr.lock
nm -D ffi/libaltron_v30.so
python3 -c "import sys; sys.path.insert(0,'ffi'); import altron_exports as a; print(a.altr_sum3(100,200,300), a.altr_fact(10), a.altr_mix_secret(6))"
# Output: 600 3628800 43
```

### 3. Verify Windows 11 Hardening
Extract `Alontas_Sealed_AI_Inference_Server_v1.2.zip` on Windows 11 x64 and run:
```bat
verify_win11.bat
```
Expects normal execution `5/5_GATES_PASS` (`EXIT=0`) and 1-bit `.text` tamper rejection (`EXIT=77`).

## Honest Scope & Roadmap
- **Prototype scope:** The bundled `models/alontas_prod_v1.altrm` (196 bytes) is a 1-block (32-weight) `ALTR_Q4_0` verification artifact demonstrating AEAD unsealing, exact 16-entry Q4_0 dequantization, and 256-bit AVX execution — not a multi-billion-parameter LLM.
- **Key management:** A demo key (`models/alontas_prod_v1.key`) is bundled strictly for reproducible local verification; production deployments must provision keys out-of-band via KMS/vault.
- **Compiler source:** The self-hosting ALTRON compiler source is proprietary and excluded from public releases (`0` `altrc_*.altr` files).
- **Next milestones (v36+):** Dynamic stack-frame sizing, SSA IR & register allocation, PIE/DWARF metadata, and full GPU LLM inference (Alontas-3).

## License
Proprietary — Evaluation & Verification Only. See `LICENSE` for terms.
Copyright (c) 2026 Alok Bhardwaj / Alontas AI (`@alontas_ai`). All Rights Reserved.

# ALTRON Verification & Bootstrap Proof (`v35.2` → `v36.0`)

This document records independently reproducible binary checks for all shipped **ALTRON v35.2** Linux ELF64 artifacts and defines the **Stage 1 → Stage 2 fixed-point bootstrap proof protocol** targeted for **v36.0**.

## Part 1: Verified `v35.2` ELF64 Artifacts (Reproducible Today)

Every Linux binary shipped in the `v35.2.0` GitHub release can be checked locally with standard binutils (`sha256sum`, `file`, `ldd`, `readelf`).

### Artifact Checksums & Linkage Summary

| Binary | Source Archive | Size | Architecture | `ldd` Output | W^X Status (`readelf -lW`) | SHA-256 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `alontas_studio.elf` | `Alontas_Sovereign_Studio_v1.1_Win64_Linux.zip` | 97,260 B | x86-64 ELF64 | `not a dynamic executable` | `LOAD R E`, `GNU_STACK RW` (0 `RWE`) | `8d0e94c3fcfce82364380454a9fdc8d3daaa06dc6041b5ce76083d6f18c37a90` |
| `alontas_ai_httpd.elf` | `Alontas_Sealed_AI_Inference_Server_v1.2.zip` | 80,631 B | x86-64 ELF64 | `not a dynamic executable` | `LOAD R E`, `GNU_STACK RW` (0 `RWE`) | `4bb22ab287db5c61747ad4728337fc0a542d83e0b8d1688bb7ca93ebe4723bbe` |
| `altr_http_multi_v34.elf` | `ALTRON_LANG_v35.2_Release.zip` | 8,077 B | x86-64 ELF64 | `not a dynamic executable` | `LOAD R E`, `GNU_STACK RW` (0 `RWE`) | `a3dcac53b3f6dd23a508a4360f5dd6f64b7c4369430af1806c4954d2f3a32090` |
| `altron_arm64.elf` | `ALTRON_LANG_v35.2_Release.zip` | 4,136 B | AArch64 ELF64 | `not a dynamic executable` | `LOAD R E`, `GNU_STACK RW` (0 `RWE`) | `cde4762b4a835c8b7c074e4e47873e058b2582ff2b6765133099ed8df433a2e3` |
| `libaltron_v30.so` | `ALTRON_LANG_v35.2_Release.zip` | 13,240 B | x86-64 Shared Object | `statically linked` | `LOAD R`, `LOAD R E`, `LOAD RW`, `GNU_STACK RW` (0 `RWE`) | `319afcfaf4f4805ffaa84b3db27761399ffd068c7a1f317dee61d1bd208ab087` |

### Verbatim Program Header Inspection (`alontas_studio.elf`)

```text
$ file alontas_studio.elf
alontas_studio.elf: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked, no section header

$ ldd alontas_studio.elf
	not a dynamic executable

$ readelf -lW alontas_studio.elf
  Type           Offset   VirtAddr           PhysAddr           FileSiz  MemSiz   Flg Align
  LOAD           0x000000 0x0000000000400000 0x0000000000400000 0x017bec 0x017bec R E 0x1000
  GNU_STACK      0x000000 0x0000000000000000 0x0000000000000000 0x000000 0x000000 RW  0x10
```

### Reproduce These Checks Locally

```bash
for bin in alontas_studio.elf linux/alontas_ai_httpd.elf linux/altr_http_multi_v34.elf linux/altron_arm64.elf ffi/libaltron_v30.so; do
  sha256sum "$bin"
  file "$bin"
  ldd "$bin" || true
  readelf -lW "$bin" | grep -E "Type|LOAD|GNU_STACK"
done
```

## Part 2: `v36.0` Self-Hosting Fixed-Point Bootstrap Protocol (In Progress)

In `v35.2`, the compiler binaries (`bin/altrc_v35_1.exe`) are shipped as prebuilt proprietary binaries, and a public Stage 1 vs. Stage 2 fixed-point transcript has **not yet been published**. Rather than claiming reproducibility without evidence, `v36.0` will publish a verifiable fixed-point bootstrap log following this protocol:

1. **Stage 0 → Stage 1 (Bootstrap Compile):** Compile the `v36.0` compiler source using the previous verified compiler binary (`altrc_v35` → `altrc_stage1`).
2. **Stage 1 → Stage 2 (Self-Compile):** Compile the exact same `v36.0` compiler source using `altrc_stage1` to produce `altrc_stage2`.
3. **Bit-for-Bit Fixed-Point Verification:** Compare cryptographic hashes of both stages:
   ```bash
   sha256sum altrc_stage1 altrc_stage2
   ```
   Pass criterion: `SHA256(altrc_stage1) == SHA256(altrc_stage2)` with deterministic output (no embedded build timestamps or non-deterministic section ordering).
4. **Published Proof Record:** Append the verified Stage 1 and Stage 2 hashes, build environment metadata, and `readelf -lW` / `ldd` outputs to this file for the `v36.0` release tag.

## Part 3: `v36.0` Compiler Engineering Roadmap

To address technical feedback from systems and compiler engineers, `v36.0` focuses on core compiler internals rather than application features:

| Milestone | Status | Goal |
| :--- | :--- | :--- |
| **Formal Language Specification (`SPEC.md`)** | Planned (`v36.0`) | Formal grammar, type rules, memory model, and ABI contract beyond `SYNTAX.md`. |
| **Stage 1 == Stage 2 Fixed-Point Log** | Planned (`v36.0`) | Deterministic, bit-identical self-hosting compiler output verification. |
| **SSA IR & Register Allocation** | Planned (`v36.0`) | Static Single Assignment intermediate representation and graph-coloring / linear-scan register allocator. |
| **Dynamic Stack-Frame Sizing** | Planned (`v36.0`) | Replace fixed frame layouts with exact per-function stack frame sizing. |
| **PIE & DWARF Debug Metadata** | Planned (`v36.0`) | Position-Independent Executables and DWARF line/symbol metadata for `gdb`/`lldb`. |

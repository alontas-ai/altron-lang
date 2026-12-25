# ALTRON v35.2 — Windows Quickstart Guide

This guide walks through downloading **ALTRON-LANG v35.2** on Windows 10/11 (x64), verifying the archive checksum, compiling a Hello World program, and running the bundled examples.

No GCC, LLVM, C/C++ toolchain, Python, or WSL is required.

## 1. Download & Verify the Release

1. Download **`ALTRON_LANG_v35.2_Release.zip`** from the [v35.2.0 Release page](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Falontas-ai%2Faltron-lang%2Freleases).
2. Open **PowerShell** in your download folder and verify the SHA-256 checksum:

```powershell
Get-FileHash .\ALTRON_LANG_v35.2_Release.zip -Algorithm SHA256
```

Expected SHA-256:

```text
1FAEE673B0CAE46778040EA78E925A222AE974DFEFF6F72A7F71D8B4AC91E075
```

3. Extract the archive and enter the extracted directory:

```powershell
Expand-Archive .\ALTRON_LANG_v35.2_Release.zip -DestinationPath .\altron-v35.2
cd .\altron-v35.2
```

## 2. Write `hello.altr`

Create a file named `hello.altr` in the extracted folder:

```altr
#@harden
#@strict

fn main() {
    print_str("Hello from ALTRON v35.2!\n");
}
```

## 3. Compile & Run

Compile `hello.altr` using the shipped Windows x64 compiler (`bin\altrc_v35_1.exe`) and run the resulting native executable:

```powershell
.\bin\altrc_v35_1.exe hello.altr hello.exe
.\hello.exe
```

Expected output:

```text
Hello from ALTRON v35.2!
```

## 4. Try the Bundled Examples

You can compile the included examples in `examples\` or run the prebuilt binaries in `bin\`:

```powershell
# Compile and run enum/struct/match example
.\bin\altrc_v35_1.exe examples\t32_ergonomics.altr t32_test.exe
.\t32_test.exe

# Compile and run hardware RDTSC bitwise benchmark
.\bin\altrc_v35_1.exe examples\t33_crypto_opt_bench.altr bench.exe
.\bench.exe
```

See `SYNTAX.md` for language syntax (`enum`, `struct`, `match`, loops, `print_str`, `print_int`, and `rdtsc_now`).

## 5. Optional: Run the Windows 11 Studio & Hardening Test

- **Alontas Sovereign Studio v1.1:** Extract `Alontas_Sovereign_Studio_v1.1_Win64_Linux.zip` and run `run_studio_win11.bat`, then open `http://127.0.0.1:18095`.
- **Alontas Sealed AI Server v1.2:** Extract `Alontas_Sealed_AI_Inference_Server_v1.2.zip` and run `verify_win11.bat` (expects `5/5_GATES_PASS` with `EXIT=0` on normal run and `EXIT=77` on 1-bit tamper test).

## Notes & Current Limitations

- **Early preview scope:** `v35.2` is designed for small CLI tools, benchmarks, and evaluation experiments — it is not yet ready for full production applications.
- **Unsigned indie binaries:** Because release executables are not code-signed yet, Windows SmartScreen may display an "Unknown publisher" prompt on first launch. Always verify the SHA-256 hash above before running.
- **License:** Evaluation and local testing only. See `license.txt` for full terms.

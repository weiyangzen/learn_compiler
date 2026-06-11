# Research: sources/llvm-project/llvm/tools/llvm-readobj/ARMWinEHPrinter.h

Source group: `group-007213-fbd2d3319e68`
Grouped report: `Docs/researches/groups/group-007213-fbd2d3319e68_research.md`

## `sources/llvm-project/llvm/tools/llvm-readobj/ARMWinEHPrinter.h`
- Declares the `ARM::WinEH::Decoder` interface and its opcode-decoding machinery.
- The class encapsulates `ScopedPrinter`, output stream, architecture mode (`isAArch64`), decode tables (`Ring`, `Ring64`), opcode handlers, symbol/section lookup helpers, and high-level dump routines for `.pdata`/`.xdata`.
- Public surface is intentionally small: construct with printer + architecture flag, then call `dumpProcedureData(const COFFObjectFile&)`.
- Integration role: separates the unwind-printer implementation from the main `llvm-readobj` driver while exposing just enough for architecture-specific dispatch.
- Study note: the header documents the full decoding surface area and makes the ARM vs ARM64 opcode families explicit; most complexity lives in the `.cpp` implementation.

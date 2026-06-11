# Research: sources/mold/third-party/blake3/c/blake3_sse41_x86-64_windows_msvc.asm

Source group: `group-007388-0470e2238b37`
Grouped report: `Docs/researches/groups/group-007388-0470e2238b37_research.md`

## `sources/mold/third-party/blake3/c/blake3_sse41_x86-64_windows_msvc.asm`
- Purpose: MASM syntax version of the same SSE4.1 backend for MSVC-based Windows builds.
- Important symbols: identical exported routines, but expressed with MASM `PROC/ENDP`, segment declarations, and named labels like `outerloop4`, `innerloop4`, `final3blocks`.
- Dependencies: MASM toolchain, Win64 ABI, and `.rdata` constants. Like the GNU Windows version, it preserves XMM nonvolatile registers where required.
- Integration role: Windows/MSVC-specific assembly implementation backing Rust/C FFI calls for SSE4.1.
- Risks: three independent copies of effectively the same backend now exist across Unix/GNU Windows/MSVC; behavioral fixes must be mirrored carefully. MASM syntax differences also make automated diffing/refactoring harder.
- Study notes: this file is the most readable of the assembly variants because labels are descriptive. It is useful as the reference when studying the control flow of the 4-lane, 2-lane, and 1-lane paths.

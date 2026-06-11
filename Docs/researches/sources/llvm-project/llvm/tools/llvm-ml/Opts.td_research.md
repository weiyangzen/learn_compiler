# Research: sources/llvm-project/llvm/tools/llvm-ml/Opts.td

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-ml/Opts.td`
- Purpose: declarative option schema for `llvm-ml`, covering both LLVM-style flags and ML.EXE-compatible slash options.
- Important symbols/config: helper classes (`LLVMFlag`, `MLFlag`, `UnsupportedFlag`, etc.) define accepted prefixes; options cover target bitness, lex-only mode, output type, formatting/debug knobs, macro definitions, include paths, timestamp/UTC handling, and a large set of explicitly unsupported ML.EXE compatibility switches.
- Dependencies: TableGen `OptParser.td`; consumed by CMake-generated `Opts.inc`.
- Integration role: drives `llvm-ml.cpp` argument parsing and help generation, including aliasing (`/WX` -> `--fatal-warnings`, `/Zs` -> `--filetype null`, `/gmtime` -> `/utc`).
- Risks: many compatibility options parse successfully but are ignored with warnings; users may assume support that does not exist. Prefix rules deliberately reject `/` for LLVM-specific options to separate them from ML.EXE compatibility flags.
- Study notes: `bitness` uses `-m32`/`-m64`-style joined syntax under the name `"m"` rather than a full `--arch`-type spelling.

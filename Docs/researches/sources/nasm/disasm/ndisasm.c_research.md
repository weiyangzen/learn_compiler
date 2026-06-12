# Research: sources/nasm/disasm/ndisasm.c

## Purpose
`ndisasm.c` is the standalone Netwide Disassembler command-line program. It parses options, opens binary input, manages read buffering, coordinates sync/skip regions, calls the decoder, and prints address, hex bytes, and assembly output.

## Important APIs/Data Structures
- `main()` owns all CLI state: bitness, origin offset, autosync, vendor preference flags, max bytes, initial skip, and sync ranges.
- `output_ins()` prints one decoded line plus continuation hex lines when instruction bytes exceed the configured bytes-per-line width.
- `skip()` advances an input file by seeking or by read-discard fallback, updating the tracked file offset.
- Global `_progname` and `bpl` support diagnostics and output formatting.

## Control Flow
Startup initializes NASM defaults, character tables, instruction preference flags, and the sync heap. Option parsing handles compact single-dash switches and options with inline or following arguments. After opening the file or stdin, the main loop reads into a sliding `INSN_MAX * 2` buffer, limits reads around sync points and `-z`, skips requested ranges, repeatedly calls `disasm()`, falls back to `eatbyte()` when needed, and compacts the buffer once consumed bytes pass the first instruction window.

## Dependencies
The program includes shared NASM infrastructure (`compiler.h`, `nctype.h`, `nasm.h`, `nasmlib.h`, `error.h`, `ver.h`) plus disassembler headers (`insns.h`, `sync.h`, `disasm.h`). It depends on generated instruction tables through `disasm()` and `insns.h`.

## Integration Points
This is the executable boundary for the disassembler library code. It configures `prefer` feature flags used by `disasm()` to resolve ambiguous templates, uses `sync.c` for manual and autosync points, and uses `diserror.c` for usage/errors.

## Risks
The `-b` option validation appears to test the old `bits` value rather than the parsed `b` value before assignment, so invalid bitness handling should be reviewed. The buffer loop is sensitive to EOF, sync ranges, and `datamax` arithmetic. Offset and file-offset tracking must stay in sync when skipping ranges.

## Test/Build Signals
CLI tests should cover `-b 16/32/64`, `-u/-l`, `-w`, `-o`, `-e`, `-z`, `-s`, `-k`, vendor preferences, stdin input, truncated input, and sync skips. Build success requires the standalone error stubs and generated instruction tables.

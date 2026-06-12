# Research: sources/valgrind/auxprogs/s390-check-opcodes.pl

## Purpose
`s390-check-opcodes.pl` checks Valgrind's s390 opcode status table against binutils' opcode list and Valgrind's VEX s390 decoder implementation.

## Important APIs/Data Structures
- Inputs are `s390-opcodes.csv`, binutils `s390-opc.txt`, and `guest_s390_toIR.c`; with no args it infers paths from a checkout layout containing `valgrind/` and `binutils-gdb/`.
- `%opc_desc`, `%csv_desc`, `%csv_implemented`, `%toir_implemented`, and `%toir_decoded` store opcode descriptions and implementation state.
- `%known_arch` filters supported architecture levels.
- `@extended_mnemonics` compiles into `$extended_mnemonics_pattern` for known aliases/special mnemonics to skip.

## Control Flow
The script reads binutils opcodes, skipping comments, wildcards, alternates, indistinguishable forms, unsupported architecture levels, and extended mnemonics. It reads Valgrind's CSV and records descriptions plus implemented status. It then scans `guest_s390_toIR.c` for generated IR functions and explicit `goto unimplemented` decoder cases. Finally it reports missing or extra opcodes, description mismatches, implemented-status mismatches, decoder omissions, and the implemented opcode count.

## Dependencies
It depends on Perl, binutils opcode file format, Valgrind's CSV format, and naming conventions in `guest_s390_toIR.c` such as `s390_irgen_MNEMONIC` and comments near `goto unimplemented`.

## Integration Points
This is a maintenance tool for `docs/internals/s390-opcodes.csv` and `VEX/priv/guest_s390_toIR.c`. It helps keep documentation, decoder handling, and upstream opcode definitions synchronized.

## Risks
- The parser is regex-based and can break if binutils or VEX formatting changes.
- Long skip lists encode policy; new aliases may require explicit additions.
- CSV parsing uses a simple comma split, so descriptions containing commas are warned about and problematic.
- Unsupported architecture names are warned once and skipped.

## Test/Build Signals
A clean run should report no `***` mismatch lines and end with a plausible implemented opcode count. Run it after s390 decoder or opcode CSV changes and against the intended binutils revision.

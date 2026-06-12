# Research: sources/nasm/misc/nasmstab

## Purpose
Perl utility that post-processes NASM assembly/listing output to add `.stab` and `.rel.stab` debug sections for ELF output.

## Important APIs/Data Structures
Defines `StabLine`, `RStabLine`, `OutBin`, and `DispHelp`. Runtime arrays `@stab` and `@rel_stab` collect source line, offset, and relocation records derived from the listing.

## Control Flow
Parses command-line options, runs `nasm -f elf` with a listing file, copies the original assembly into a second assembly file, scans listing lines for `.text` offsets and macro/include adjustments, appends generated stab sections, then uses `readelf -s` to find section symbols for relocations.

## Dependencies
Requires Perl, `nasm`, `readelf`, ELF output, and NASM listing format. It writes and rereads temporary output/listing/assembly paths chosen from options.

## Integration Points
Installed as a miscellaneous helper. It bridges NASM listing data to legacy STABS debug information without modifying the assembler backend.

## Risks
Parsing is fragile: listing regexes, macro line decrement logic, and shell command interpolation depend on stable formats and trusted filenames. It predates modern debug formats.

## Test/Build Signals
A practical signal is running it on a small `.asm` with `.text`, then verifying the final object has `.stab` and `.rel.stab` sections via `readelf`.

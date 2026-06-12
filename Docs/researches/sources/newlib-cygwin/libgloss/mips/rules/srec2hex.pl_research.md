# Research: sources/newlib-cygwin/libgloss/mips/rules/srec2hex.pl

## Purpose
Converts Motorola S-record input into a MIPS hex word-addressed format for simulation environments.

## Important APIs/Data Structures
Command-line switches are `-EL`, `-EB`, `-help`, and `-verbose`; positional arguments are optional input and output files. Internal state tracks endian order, current word text, byte position, expected next address, and output word address.

## Control Flow
The script parses switches, validates endian and file arguments, prints an endian header, selects byte insertion order, then reads S1/S2/S3 records until an S7-S9 termination record. It strips checksum bytes, pads gaps and unaligned starts with zero bytes, emits completed 32-bit words as `word-address hexword`, and lowercases hex output.

## Dependencies
Uses Perl plus `File::Basename` and `Cwd`, though the imported modules are not central to the conversion loop.

## Integration Points
Called by `mipshal.mk` when converting `%.rec` to `%.hex`. It consumes `objcopy -O srec` output.

## Risks
Checksum validation is not implemented; malformed records can pass if structurally parseable. The script exits on unknown records and may not flush a partial trailing word after EOF if no address discontinuity occurs.

## Test/Build Signals
Test with known S1/S2/S3 records in both endian modes, unaligned starts, address gaps, and explicit output files. Compare emitted word addresses and byte order with simulator expectations.

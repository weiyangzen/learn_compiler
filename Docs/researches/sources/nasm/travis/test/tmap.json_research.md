# Research: sources/nasm/travis/test/tmap.json

## Purpose
This JSON defines the Travis regression case for `tmap.asm`, described as a section-flag abuse that broke NASM 0.98.37.

## Important APIs/Data Structures
The fixture object contains `description`, `format`, `source`, `option`, and `target` keys. `format` is `elf`, `source` is `tmap.asm`, and `option` is `-Ox -DLINUX`. The target list declares `tmap.o` output and `tmap.stderr`.

## Control Flow
The test harness reads this object, invokes NASM using the declared format and options, then compares the produced object and stderr against the checked-in expectations.

## Dependencies
It depends on the Travis test runner's JSON schema, NASM's ELF output backend, and `tmap.asm` being present beside the JSON file.

## Integration Points
This file is the declarative bridge from the test runner into the assembly fixture. The `-DLINUX` option selects the branch in `tmap.asm` that maps `CODE_SEG` to `.data`, which is central to the regression.

## Risks
Changing the format or options could stop exercising the section-flag edge case. If expected stderr is regenerated without checking the object layout, a section regression could be hidden.

## Test/Build Signals
The expected signal is a generated `tmap.o` and `tmap.stderr` under the Travis test harness with no unexpected assembler failure.

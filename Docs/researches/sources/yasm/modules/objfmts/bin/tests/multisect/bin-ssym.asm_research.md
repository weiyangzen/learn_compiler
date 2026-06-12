# Research: sources/yasm/modules/objfmts/bin/tests/multisect/bin-ssym.asm

## Purpose
Tests special section symbols exposed by the bin object format: section start, virtual start, and section length.

## Important APIs/Data Structures
Uses `section foo start=0x10 vstart=0x6000` and symbol-like references `section.foo.start`, `section.foo.vstart`, and `section.foo.length`.

## Control Flow
The file declares one section with distinct file and virtual starts, then emits three moves loading the special symbol values into `si`, `di`, and `cx`.

## Dependencies
Depends on expression evaluation for object-format-provided special symbols and on the x86 encoder producing deterministic immediate operands.

## Integration Points
Run by the multisect bin harness. Its output validates that raw binary section metadata is available to assembly expressions.

## Risks
Confusing `start` and `vstart` would still assemble but produce wrong immediates. Length is sensitive to instruction-size changes if the fixture is edited.

## Test/Build Signals
Passing requires byte-for-byte `.hex` output and matching map file. No expected error path is involved.

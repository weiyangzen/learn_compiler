# Research: sources/valgrind/coregrind/m_debuginfo/README.txt

## Purpose
This README documents the intended layering of the `m_debuginfo` reader after a major cleanup. It explains the module order and the rationale for making debug-info parsing easier to maintain and extend.

## Important APIs and Data Structures
- No executable APIs or data structures are defined in this text file.
- The documented module stack is `debuginfo.c` above `readelf.c`, above `readdwarf.c`, above `storage.c`.
- `storage.c` is described as owning `SegInfo` and arrays for symbols, line numbers, and DWARF CFI records.

## Control Flow
- The README prescribes one-way calls down the stack: top-level `debuginfo.c` calls lower modules, `readelf.c` reads ELF and delegates DWARF parsing, `readdwarf.c` parses DWARF and stores results, and `storage.c` maintains searchable storage.
- It notes that STABS support was removed after being broken, so the current flow is ELF/DWARF-oriented.

## Dependencies
- The file itself has no code dependencies.
- Architecturally, it documents a dependency direction intended to reduce tangling among debug-info components.

## Integration Points
- Maintainers can use this file as a design guide when modifying `m_debuginfo`.
- It explains where new object-format readers or debug-format readers should fit.
- It contextualizes why STABS-related files are absent from the active module stack.

## Risks
- Documentation can drift from the actual code if module dependencies change.
- The layering guidance is concise and does not spell out all helper modules such as private headers or image abstractions.
- Historical STABS references are useful context but not actionable for active code paths.

## Test and Build Signals
- There are no direct tests for this README.
- Indirect signals are clean `m_debuginfo` builds and preservation of the documented call direction.
- Dependency-analysis or include-cycle checks would be appropriate if the layering is enforced mechanically.

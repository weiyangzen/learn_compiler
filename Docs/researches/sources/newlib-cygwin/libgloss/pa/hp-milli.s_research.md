# Research: sources/newlib-cygwin/libgloss/pa/hp-milli.s

## Purpose
Carries Hewlett-Packard PA-RISC millicode support definitions and routines used by generated PA code for operations too large or specialized for inline instruction sequences.

## Important APIs/Data Structures
The file defines hardware register aliases for general, space, floating-point, and control registers, then exposes millicode entry points such as `$$divI`, `$$divI_10`, `$$divI_12`, `$$divI_14`, `$$divI_15`, `$$divI_16`, `$$divI_17`, `$$divI_2`, `$$divI_3`, `$$divI_4`, `$$divI_5`, `$$divI_6`, `$$divI_7`, `$$divI_8`. The data model is assembler-level register names, frame conventions, and PA millicode calling sequences.

## Control Flow
Control enters individual millicode routines from compiler-generated calls, performs the requested arithmetic/control helper operation in PA assembly, and returns through the millicode return register convention rather than through C call frames.

## Dependencies
Depends on PA assembler syntax, PA register numbering, compiler expectations for HP millicode helper names, and the PA libgloss archive that includes `hp-milli.o`.

## Integration Points
The PA makefile includes `hp-milli.o` in both OP50N and W89K board support libraries so user programs can resolve compiler-emitted millicode references.

## Risks
Any mismatch with the compiler's expected millicode ABI can break integer arithmetic, division, shifts, or other lowered operations at runtime. The file is large and low-level, so accidental edits are hard to validate without PA execution coverage.

## Test/Build Signals
Assembler success and board test links without unresolved millicode symbols are the first signals; runtime arithmetic-heavy tests on PA hardware or simulator provide stronger coverage.

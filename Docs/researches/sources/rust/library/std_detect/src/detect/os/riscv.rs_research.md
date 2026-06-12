# Research: sources/rust/library/std_detect/src/detect/os/riscv.rs

## Purpose
This file implements OS-independent RISC-V feature implication rules.

## Important APIs/Data Structures
The main API is `imply_features(cache::Initializer) -> cache::Initializer`. Local `imply!` and `group!` macros encode one-way dependencies, multi-requirement dependencies, and bidirectional group/member relationships.

## Control Flow
The function loops until the feature bitset converges. Each iteration applies implication rules such as group extensions implying members, members implying group extensions when all are present, and extension dependencies.

## Dependencies
It depends on the generated RISC-V `Feature` enum and `cache::Initializer`.

## Integration Points
`linux/riscv.rs` calls this after collecting auxv/hwprobe/prctl features so public detection sees implied dependencies consistently.

## Risks
The function does not validate conflicting or impossible combinations; callers must avoid inconsistent inputs. Missing implication rules can cause underreporting.

## Test/Build Signals
`os/riscv/tests.rs` verifies simple, complex, forward, backward, and convergence behavior.

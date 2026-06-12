# Research: sources/rust/library/rtstartup/rsend.rs

## Purpose
`rsend.rs` builds the matching runtime startup object placed after user code and libraries. It can terminate special sections that were opened by `rsbegin.rs`.

## Important APIs/Data Structures
Like `rsbegin.rs`, it declares minimal no-core lang items and `drop_glue`. On Windows GNU x86 it defines `eh_frames::__EH_FRAME_END__` as a zero `u32` in the `.eh_frame` section, acting as a sentinel.

## Control Flow
There is no normal runtime control flow. The linker orders this object after user objects; on the MinGW x86 target the sentinel is placed at the end of `.eh_frame`.

## Dependencies
The file depends only on compiler no-core/lang-item support. It has no external function dependencies.

## Integration Points
It pairs with `rsbegin.rs` in the startup object sandwich. The `.eh_frame` terminator helps unwinder metadata consumers identify the end of frame information on the affected target.

## Risks
The file's effect depends entirely on linker order and section naming. A wrong section, missing sentinel, or unexpected linker sorting can break unwinder discovery. Differences from `rsbegin.rs` lang item definitions must stay intentional.

## Test/Build Signals
Validation occurs through target bootstrap/link success and unwinding behavior on Windows GNU x86. No local tests are defined.

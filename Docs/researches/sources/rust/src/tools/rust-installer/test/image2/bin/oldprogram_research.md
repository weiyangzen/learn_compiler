# Research: sources/rust/src/tools/rust-installer/test/image2/bin/oldprogram

## Purpose

Executable fixture representing an older program in a second installer image. It supports tests around legacy or alternate image contents.

## Important APIs and Data Structures

The file is a minimal shell-script payload. Its important data is the `image2/bin/oldprogram` path and executable mode, not internal code.

## Control Flow

When image2 is used as input, generation would manifest this as a binary file and the template would install it under bindir. The listed file itself contains no branching control flow.

## Dependencies

Depends on the rust-installer fixture directory structure and shell-script file conventions.

## Integration Points

Integrated as a payload candidate for tests involving alternate images and old binary names, tying fixture content to manifest generation behavior.

## Risks

Risks include stale fixture coverage if no test uses image2, or mode/path changes that stop exercising binary-file handling.

## Test and Build Signals

Signals are installer tests or targeted generation using image2, followed by checking that `bin/oldprogram` appears in `manifest.in` and installs/removes correctly.

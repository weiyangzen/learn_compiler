# Research: sources/rust/x

## Purpose

`sources/rust/x` is a Rust repository bootstrap wrapper/entry point used to dispatch developer commands into the bootstrap system.

## Important APIs and Data Structures

- entry content: `#!/bin/sh`
- entry content: `# Modern Linux and macOS systems commonly only have a thing called \`python3\` and`
- entry content: `# not \`python\`, while Windows commonly does not have \`python3\`, so we cannot`
- entry content: `# directly use python in the x.py shebang and have it consistently work. Instead we`
- entry content: `# have a shell script to look for a python to run x.py.`
- entry content: `set -eu`

## Control Flow

- User or automation invokes the wrapper, it locates/selects the bootstrap implementation, forwards command-line arguments, and exits with the delegated command status.

## Dependencies

- Python interpreter/bootstrap scripts
- process execution APIs used to hand off to bootstrap tooling
- the Rust bootstrap `x.py` entry point

## Integration Points

- Sits at the root of `sources/rust`, so it is a primary command developers and CI can invoke.
- Integrates with platform-specific shell behavior and the Rust bootstrap command model.
- The file name itself is the interface; callers may invoke it directly from scripts.

## Risks

- Wrapper behavior is sensitive to argument forwarding, interpreter discovery, executable bits, and platform-specific shell semantics.
- Changing this file can affect every bootstrap command even if no Rust source changes.

## Test and Build Signals

- Run the wrapper with a harmless bootstrap option such as help/version in the intended shell.
- Check that argument forwarding and exit status propagation still match the delegated bootstrap command.

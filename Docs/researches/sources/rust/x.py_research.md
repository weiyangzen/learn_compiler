# Research: sources/rust/x.py

## Purpose

`sources/rust/x.py` is a Rust repository bootstrap wrapper/entry point used to dispatch developer commands into the bootstrap system.

## Important APIs and Data Structures

- entry content: `#!/usr/bin/env python3`
- entry content: `# Some systems don't have \`python3\` in their PATH. This isn't supported by x.py directly;`
- entry content: `# they should use \`x\` or \`x.ps1\` instead.`
- entry content: `# This file is only a "symlink" to bootstrap.py, all logic should go there.`
- entry content: `# Parts of \`bootstrap.py\` use the \`multiprocessing\` module, so this entry point`
- entry content: `# must use the normal \`if __name__ == '__main__':\` convention to avoid problems.`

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

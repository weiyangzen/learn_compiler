# Research: sources/rust/x.ps1

## Purpose

`sources/rust/x.ps1` is a Rust repository bootstrap wrapper/entry point used to dispatch developer commands into the bootstrap system.

## Important APIs and Data Structures

- entry content: `#!/usr/bin/env pwsh`
- entry content: `# See ./x for why these scripts exist.`
- entry content: `$ErrorActionPreference = "Stop"`
- entry content: `# syntax check`
- entry content: `Get-Command -syntax ${PSCommandPath} >$null`
- entry content: `$xpy = Join-Path $PSScriptRoot x.py`

## Control Flow

- User or automation invokes the wrapper, it locates/selects the bootstrap implementation, forwards command-line arguments, and exits with the delegated command status.

## Dependencies

- Python interpreter/bootstrap scripts
- PowerShell execution environment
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

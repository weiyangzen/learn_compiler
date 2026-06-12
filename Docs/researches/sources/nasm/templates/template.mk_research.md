# Research: sources/nasm/templates/template.mk

## Purpose
`template.mk` is a minimal makefile template containing makefile editor mode, SPDX license, and copyright boilerplate.

## Important APIs/Data Structures
There are no make targets, variables, or recipes. The important fields are the `# -*- makefile -*-` hint and project license header.

## Control Flow
Make sees only comments, so there is no target graph or recipe execution.

## Dependencies
It depends only on standard make comment syntax and project license conventions.

## Integration Points
Developers can copy it when adding new makefile fragments so metadata starts in the expected form.

## Risks
The file has no functional content; using it as-is in a build include would silently add nothing. Header years may need updating when copied.

## Test/Build Signals
Parsing it with make should be a no-op. License/header checks are the primary validation signal.

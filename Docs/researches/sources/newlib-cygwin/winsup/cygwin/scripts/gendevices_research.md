# Research: sources/newlib-cygwin/winsup/cygwin/scripts/gendevices

## Purpose
This Perl script generates device-name recognizer C code and `_device` storage from a templated input. It expands device patterns, builds Shilka recognizer rules, inserts generated storage and pointer declarations, then post-processes Shilka output into the requested C output.

## Important APIs/Data Structures
- Positional arguments: input template and output C file.
- `@patterns` collects quoted device patterns from the template.
- `@storage` accumulates `_device` initializer rows.
- `%pointers` records named `_device *` aliases requested with `=<name>_dev`.
- `generate`, `fixup`, `evalit`, and `devsort` expand device ranges and normalize output ordering.

## Control Flow
The script reads the template line by line. It records the `%storage_here` insertion point and batches quoted pattern lines. When a non-pattern line follows a batch, it sorts patterns naturally, expands `%(<low>-<high>)` or `%{...}` range fragments recursively, emits Shilka rules, and stores `_device` initializer rows. It writes a temporary `.shilka`, invokes Shilka in `/tmp`, deletes generator boilerplate from the generated C, and writes the final output, retrying chmod if needed.

## Dependencies
It depends on Perl, `File::Basename`, `Cwd`, the external `shilka` command, `/tmp`, and a specific Cygwin device template grammar. It uses Perl `eval` in `evalit` to compute expressions inside braces.

## Integration Points
The output feeds Cygwin's device lookup tables and recognizer logic. It pairs with the `cygwin-shilka` helper but contains additional device storage synthesis and pointer alias generation.

## Risks
Template grammar changes can break range expansion. `evalit` evaluates template-controlled expressions, so inputs must be trusted build sources. Shilka output filtering is version-sensitive. Natural sorting affects recognizer precedence, so changes in `devsort` can alter which device pattern wins.

## Test/Build Signals
Tests should use a small `.in` fixture with scalar devices, numeric ranges, expression substitutions, `/dev/` flags, pointer aliases, and `%storage_here`. Build signals include Shilka availability, generated C compiling, and stable diffs for generated device tables.

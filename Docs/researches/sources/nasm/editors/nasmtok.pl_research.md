# Research: sources/nasm/editors/nasmtok.pl

## Purpose
`nasmtok.pl` generates NASM syntax token lists for editor integrations, primarily Emacs Lisp and JSON output. It extracts tokens from generated C tables, directive data, version metadata, and macro files.

## Important APIs/Data Structures
- Command form: `nasmtok.pl [-format] outfile srcdir objdir`, with default format `el`.
- `%tokens` maps token categories to ordered token arrays; `%token_category` prevents duplicate token assignment.
- VPATH helpers `open_vpath()` and `must_open()` read generated or source files from object/source directories.
- Readers parse `asm/tokhash.c`, `asm/pptok.c`, `asm/directiv.dat`, `version.mak`, and `.mac` files.
- Writers `write_output_el()` and `write_output_json()` render editor-consumable output.

## Control Flow
The script parses an optional format flag and paths, builds a source/object search path, adds special-case tokens, reads token sources in a fixed order, scans macro directories, then dispatches to a format-specific writer. Token normalization combines categories via `%override`, handles braced/parametric tokens, and emits macro aliases without `__?...?__` wrappers when applicable.

## Dependencies
It uses Perl with `strict`, `integer`, `File::Spec`, and `File::Find`; JSON output additionally requires the `JSON` module. It depends on build-generated NASM files and source macro/directive files.

## Integration Points
Editor build rules can invoke this script after NASM tables are generated. It bridges compiler/parser token definitions into editor syntax highlighting and completion data.

## Risks
Regex parsers are coupled to generated C formatting. JSON support fails at runtime if the Perl JSON module is unavailable. Duplicate tokens keep the first assigned category, so source-read ordering affects categorization. Macro scanning reads all `.mac` files in selected directories and may include tokens unintentionally if comments or internal forms match.

## Test/Build Signals
Generate both `el` and `json` outputs from a configured build tree. Validate that expected instruction, register, directive, preprocessor directive, decorator, smacro, and mmacro categories appear and that version fields match `version.mak`.

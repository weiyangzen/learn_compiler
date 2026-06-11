# Research: sources/llvm-project/llvm/tools/llvm-objcopy/ObjcopyOpts.td

Source group: `group-007207-2a34be6bab96`
Grouped report: `Docs/researches/groups/group-007207-2a34be6bab96_research.md`

## `sources/llvm-project/llvm/tools/llvm-objcopy/ObjcopyOpts.td`
Full option schema for `llvm-objcopy`, layered on `CommonOpts.td`. It defines format selection, section/symbol mutation, compression, address/LMA edits, note removal, symbol visibility/binding changes, DWO flows, partition extraction, and many GNU-compatibility aliases; the `B` multiclass generates paired `--foo`/`--no-foo` flags like `verify-note-sections`. It integrates by generating `ObjcopyOpts.inc`, which drives `ObjcopyOptTable` and the large parser in `ObjcopyOptions.cpp`. Study note: this file is the authoritative CLI surface; many parser validation rules mirror the metavar/help constraints encoded here.

# Research: sources/llvm-project/llvm/test/MC/ARM/directive-eabi_attribute.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-eabi_attribute.s`
Purpose: comprehensive positive suite for `.eabi_attribute` names, numeric aliases, pretty-printing, and object decoding across many ARM ABI tags. Important symbols are dozens of `Tag_*` names plus compatibility/alias checks (`Tag_ABI_align8_*`, numeric expressions for tag ids); integration is the main reference for directive-to-attribute serialization; risk is size and dependence on exact descriptions, but it is the key study file for EABI attribute semantics.

# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZSelectionDAGInfo.h

Source group: `group-006597-f04aa3546c71`
Grouped report: `Docs/researches/groups/group-006597-f04aa3546c71_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZSelectionDAGInfo.h`
Purpose: Declares the SystemZ SelectionDAG target-info subclass and the SystemZ-specific DAG opcode namespace additions.

Important symbols/configuration: `SystemZISD::NodeType` adds `GET_CCMASK` after the generated opcode range. `SystemZISD::isPCREL` classifies `PCREL_WRAPPER` and `PCREL_OFFSET`. `SystemZSelectionDAGInfo` overrides target hooks for `Memcpy`, `Memset`, `Memcmp`, `Memchr`, `Strcpy`, `Strcmp`, `Strlen`, and `Strnlen`, returning either an `SDValue` or `(value, chain)` pair depending on the libcall.

Dependencies/integration: Inherits from `SelectionDAGGenTargetInfo`, includes generated SDNode enums from `SystemZGenSDNodeInfo.inc`, and is exposed through `SystemZSubtarget::getSelectionDAGInfo()`.

Risks: The header only exposes `GET_CCMASK` explicitly; other opcodes are generated elsewhere, so readers need both this file and generated headers to fully map the namespace. The libcall override surface is broad, so declaration/definition drift would be easy to introduce if new hooks are added upstream.

Study notes: This header is small but central: it defines the backend’s custom DAG identity and advertises which libcalls SystemZ handles specially during DAG lowering.

# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZSelectionDAGInfo.cpp

Source group: `group-006597-f04aa3546c71`
Grouped report: `Docs/researches/groups/group-006597-f04aa3546c71_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZSelectionDAGInfo.cpp`
Purpose: Implements SystemZ-specific SelectionDAG lowering hooks for memory/string libcalls and target DAG node naming.

Important symbols/configuration: `SystemZSelectionDAGInfo::getTargetNodeName` only adds a custom name for `SystemZISD::GET_CCMASK`; other names come from generated info. Helper functions are the core of the file:
`getMemMemLenAdj`, `createMemMemNode`, `emitMemMemImm`, `emitMemMemReg`, `memsetStore`, `addIPMSequence`, and `getBoundedStrlen`.
Lowering methods specialize `memcpy`, `memset`, `memcmp`, `memchr`, `strcpy`/`stpcpy`, `strcmp`, `strlen`, and `strnlen` using SystemZ DAG opcodes such as `MVC`, `MEMSET_MVC`, `XC`, `CLC`, `SEARCH_STRING`, `STPCPY`, `STRCMP`, `IPM`, and `SELECT_CCMASK`.

Dependencies/integration: Depends on generated SDNode metadata (`SystemZGenSDNodeInfo.inc`), `SelectionDAG`, `SystemZTargetMachine.h`, and `SystemZISD` opcodes declared in the header/generated files. These hooks are called by generic LLVM libcall lowering to emit SystemZ-specific DAGs that later become pseudo-instructions and machine instructions.

Risks: The mem-mem helpers rely on target-specific length conventions where pseudo expansion adds back 1 or 2 bytes; off-by-one mistakes would be backend bugs. Variable-size lowering always widens length to `i64` for register cases. `memcmp`/`strcmp` intentionally swap operands to map condition-code semantics into the desired signed result; that inversion is subtle and easy to break. Volatile operations intentionally fall back by returning empty `SDValue`.

Study notes: This file is the best entry point for understanding how SystemZ uses string/memory instructions as first-class lowering targets instead of expanding to loops. The `addIPMSequence` helper is also a compact example of condition-code materialization on SystemZ.

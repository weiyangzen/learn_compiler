# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-xsave.s

Source group: `group-007162-2e1d9979984e`
Grouped report: `Docs/researches/groups/group-007162-2e1d9979984e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-xsave.s`
Purpose: small regression for Znver2 modeling of XSAVE-family state-management instructions.

Important configuration and symbols:
- Covers `xgetbv`, `xrstor`, `xrstors`, `xsave`, `xsetbv`.
- Same `llvm-mca`/`FileCheck` structure and same Znver2 resource inventory.

Dependencies and integration role:
- Depends on instruction decoding plus the Znver2 scheduling model entries for XSAVE/XRSTOR/XGETBV/XSETBV.
- Acts as a narrow guardrail for privileged architectural state instructions that should remain recognized and consistently flagged.

Visible model behavior worth noting:
- Every instruction is modeled as `1` uop, latency `100`, throughput `0.25`.
- Memory-state instructions are marked both `MayLoad` and `MayStore`.
- Resource pressure is entirely blank, so the model intentionally does not attribute these to normal execution resources.

Risks and study notes:
- This is clearly a placeholder/conservative modeling test rather than a high-fidelity performance test.
- If backend resource accounting is later refined for XSAVE-family ops, this file will need broad expectation updates despite its small size.
- Good example of LLVM separating “instruction recognized and specially flagged” from “instruction fully resource modeled.”

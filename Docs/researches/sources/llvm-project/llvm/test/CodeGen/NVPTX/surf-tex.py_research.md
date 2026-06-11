# Research: sources/llvm-project/llvm/test/CodeGen/NVPTX/surf-tex.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/surf-tex.py`
Python IR generator for NVPTX surface/texture tests; it prints LLVM IR plus `CHECK` lines, writes a generated intrinsic/instruction list, and optionally verifies coverage against `IntrinsicsNVVM.td` and `NVPTXIntrinsics.td`. Key helpers normalize PTX/LLVM types and operand shapes (`get_llvm_geom`, `get_ptx_reg`, `get_*_access`), while `gen_suld_tests`, `gen_sust_tests`, `gen_tex_tests`, and `gen_tld4_tests` enumerate supported combinations with explicit skips for missing intrinsics/features. Integration is with `llc`, `ptxas`, FileCheck, and NVVM metadata; the main risk is combinatorial logic drift versus TableGen/PTX evolution, partly mitigated by the disabled `--verify` mode and the hardcoded FIXME exception lists.

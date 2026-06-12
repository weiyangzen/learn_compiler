# Research: sources/llvm-project/mlir/utils/spirv/gen_spirv_dialect.py

## Purpose
This generator updates MLIR SPIR-V dialect TableGen definitions from Khronos SPIR-V HTML and JSON specifications, including enum attrs, opcode attrs, operation templates, and coverage reports.

## Important APIs/Data Structures
Key constants identify SPIR-V spec URLs and generated-section markers. Fetch/parsing functions read HTML docs and JSON grammar. Generation functions include `gen_operand_kind_enum_attr`, `gen_opcode`, `get_op_definition`, and `gen_instr_coverage_report`. Update functions rewrite marked TableGen sections or op-definition chunks.

## Control Flow
The CLI parses paths and modes such as `--new-enum`, `--new-opcodes`, `--new-inst`, `--gen-cl-ops`, and `--gen-inst-coverage`. It fetches grammar, optionally fetches HTML docs, filters requested and existing definitions, preserves manual op sections extracted from current TableGen, regenerates text, and writes files back.

## Dependencies
Uses standard Python modules plus third-party `requests`, `yaml`, and BeautifulSoup from `bs4`. It depends on remote Khronos/GitHub spec URLs and local TableGen file structure.

## Integration Points
Driven by the shell wrappers in the same directory. It edits `SPIRVBase.td` and SPIR-V op TableGen files under `include/mlir/Dialect/SPIRV/IR`.

## Risks
Network changes or spec HTML structure changes can break parsing. Section rewriting asserts exact generated markers and chunk separators. Several operand kinds are explicitly unimplemented. Generated op templates are not final semantic definitions and need manual review.

## Test/Build Signals
Run wrapper scripts on a clean tree, inspect diffs, regenerate TableGen outputs, and run SPIR-V dialect build/tests. Coverage mode should emit valid YAML.

# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/BenchmarkResult.cpp

Source group: `group-007201-b776dc06ead5`
Grouped report: `Docs/researches/groups/group-007201-b776dc06ead5_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/BenchmarkResult.cpp`
- Purpose: serializes/deserializes exegesis benchmark results and related MC-level structures to/from YAML.
- Important symbols: internal `YamlContext` maps opcode/register names to numeric forms and serializes `MCInst`/`MCOperand`; YAML traits cover `MCInst`, `BenchmarkMeasure`, validation-counter maps, `RegisterValue`, `BenchmarkKey`, `Benchmark`, and `TripleAndCpu`; `Benchmark::readYaml(s)`, `writeYamlTo()`, `readTriplesAndCpusFromYamls()` implement the API; `PerInstructionStats::push()` aggregates measurements.
- Dependencies/integration: depends on `LLVMState`, object YAML, validation events, and benchmark types; central to file interchange for llvm-exegesis.
- Risks/study notes: YAML decoding accumulates textual errors in `YamlContext`; operand support only covers regs, integer immediates, and DFP immediates, with everything else serialized as `INVALID`; backward-compatibility shims exist for `debug_string` and `num_repetitions`.

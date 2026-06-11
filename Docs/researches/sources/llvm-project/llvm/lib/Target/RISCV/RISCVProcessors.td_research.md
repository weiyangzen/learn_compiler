# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVProcessors.td

Source group: `group-006573-1a04bdb64304`
Grouped report: `Docs/researches/groups/group-006573-1a04bdb64304_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVProcessors.td`
- Purpose/integration: main TableGen catalog of supported RISC-V CPU models and tuning bundles used by `-mcpu=`/subtarget selection.
- Key symbols/config: `RISCVTuneInfo`, `RISCVTuneInfoTable`, `getRISCVTuneInfo`, `RISCVProcessorModel`, `RISCVTuneProcessorModel`, and many concrete processor defs such as `GENERIC_RV64`, `SIFIVE_P550`, `VENTANA_VEYRON_V1`, `SPACEMIT_X100`, `XUANTIE_C920V2`.
- Core logic/deps: ties processor names to scheduling models, ISA feature lists, tune-feature lists, optional `DefaultMarch`, configurable tune features, and occasionally hardware IDs (`MVendorID`, `MArchID`, `MImpID`). Reuses profile feature sets like `RVA23U64Features` and many `FeatureStdExt*`/`Tune*` records.
- Risks/study notes: this is high-impact configuration surface; a wrong feature list changes ABI/legalization/codegen globally. Large vendor-specific lists are maintenance-heavy, especially where `!listconcat`/`!listremove` derive profiles from shared baselines.

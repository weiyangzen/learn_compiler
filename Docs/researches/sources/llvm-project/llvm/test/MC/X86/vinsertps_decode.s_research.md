# Research: sources/llvm-project/llvm/test/MC/X86/vinsertps_decode.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/vinsertps_decode.s`
Purpose: Intel-syntax decode/pretty-print regression for `insertps`/`vinsertps` comments and hex-immediate parsing (`0x0B0`). Important symbols: `%xmm29` high register in the third form and expected semantic comments. Integration role: combines parser acceptance with shuffle-comment generation; risk is comment mismatch or immediate parsing bugs.

# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-lea.s

Source group: `group-007100-b16890c66fee`
Grouped report: `Docs/researches/groups/group-007100-b16890c66fee_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-lea.s`
- Purpose: a dense matrix for `lea` scheduling on BtVer2, varying destination width, base/index choice, scale, displacement size/sign, and combined addressing forms.
- Key configuration: the source intentionally includes many syntactic variants that collapse to the same effective address; the checks reveal LLVM’s canonicalized printed form and the scheduler’s classification of “simple” versus “complex” LEA shapes.
- Visible behavior: `leaw` is consistently much slower than `leal`/`leaq` at 3-cycle latency and 2.00 throughput. Simple 32/64-bit LEAs are 1-cycle/0.50-throughput, while scaled-by-2 or more complex base+index(+disp) forms typically degrade to 2-cycle/1.00-throughput and start using `JSAGU`.
- Dependencies and integration: this is effectively a specification test for address-generation cost modeling in `llvm-mca` for BtVer2. The resource table shows `leal`/`leaq` can be pure ALU for simple forms but become partially AGU-backed for more complex addressing.
- Risks: source redundancy can hide that multiple spellings map to one encoded form, so check churn may come from printer/canonicalization changes as much as scheduler changes. The very different `leaw` behavior is an easy detail to overlook.
- Study notes: the high-value lesson is that BtVer2 does not treat all LEAs equally. Complexity comes from scaled indexing and compounded address terms, not merely from having a displacement, and 16-bit destinations are a distinct slow path.

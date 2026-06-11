# Research: sources/llvm-project/llvm/utils/DSAextract.py

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/utils/DSAextract.py`
- Legacy Python script that extracts selected DSA graph nodes and only edges whose endpoints are both retained.
- Important symbols/assumptions: `node_name_set`, compiled regex list, `nodeexp = re.compile("Node")`, `arrowexp = re.compile("->")`, and the hard-coded assumption that node IDs occupy 13 characters.
- Risks are high and explicitly documented in comments: false positives on lines containing `->`, dependence on DSA-specific node formatting, use of deprecated `string.strip`, and no robust DOT parsing.

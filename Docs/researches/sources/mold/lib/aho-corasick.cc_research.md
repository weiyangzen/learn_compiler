# Research: sources/mold/lib/aho-corasick.cc

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/lib/aho-corasick.cc`
- Purpose: substring/glob fast path implementation using an Aho-Corasick trie for patterns simple enough to reduce to anchored/unanchored substring search.
- Important symbols: `AhoCorasick::can_handle`, `add`, `compile`, `find`, internal `TrieNode`, `fix_suffix_links`, `fix_values`; sentinel `'\0'` encodes start/end anchoring.
- Dependencies/integration: used by `Glob` in `glob.cc` as a faster matcher when patterns lack complex glob metacharacters.
- Risks/study notes: `fix_suffix_links` is recursive, so compile cost scales with trie depth; value propagation keeps the maximum associated value, matching `Glob`’s priority semantics.

# Research: sources/systemtap/language-server/stap-code-completion.cxx

Source group: `group-007651-8e8ce225964e`
Grouped report: `Docs/researches/groups/group-007651-8e8ce225964e_research.md`

## `sources/systemtap/language-server/stap-code-completion.cxx`
**Purpose:** Implements SystemTap language-server completion by reparsing the current code fragment and deriving suggestions from parser state, tapsets, workspace-local declarations, and filesystem context. **Important symbols:** `lsp_method_text_document_completion::{handle,complete,complete_body,complete_probe_signature,complete_string,complete_path,add_completion_item}`, plus helper `pc2str`. **Dependencies/integration:** Uses `pass_1`, parser completion state in `language_server::c_state`, semantic probe derivation (`derive_probes`), workspace `document` state, and session-level functions/globals/macros/pattern tree. **Risks/study notes:** Completion is parse-failure-driven and therefore tightly coupled to parser internals; `complete_path` calls `closedir(dr)` even when `opendir` fails, and completion logic intentionally swallows many exceptions, so silent misses are possible.

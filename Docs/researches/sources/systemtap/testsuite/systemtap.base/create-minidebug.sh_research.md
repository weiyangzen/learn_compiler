# Research: sources/systemtap/testsuite/systemtap.base/create-minidebug.sh

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/create-minidebug.sh`
- Script building a binary with embedded `.gnu_debugdata` minidebuginfo.
- Important steps: separate dynamic symbols, keep selected function/data symbols, strip the binary, `objcopy --only-keep-debug`, compress with `xz`, and inject as `.gnu_debugdata`.
- Integration role: prepares binaries for tests around minidebuginfo and symbol fallback.
- Risks/study notes: toolchain-sensitive (`nm`, `strip`, `objcopy`, `xz`, `comm`) and hardcodes filenames like `binary`, `binary.test`.

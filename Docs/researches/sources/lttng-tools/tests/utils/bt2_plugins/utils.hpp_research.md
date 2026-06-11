# Research: sources/lttng-tools/tests/utils/bt2_plugins/utils.hpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/utils/bt2_plugins/utils.hpp`
- Purpose: small RAII utility header wrapping BT2 refcounted objects in `std::unique_ptr`.
- Important symbols: `value_ref`, `event_class_const_ref`, `message_const_ref`, `message_iterator_ref`, `make_value_ref()`, custom deleter shims.
- Dependencies: `common/make-unique-wrapper.hpp`, BT2 refcount APIs.
- Integration role: removes manual ref-put bookkeeping from plugin code and standardizes ownership patterns.
- Risks/study notes: deleter typing is subtle; `message_iterator_ref` uses a deleter instantiated from `const bt_message_iterator`, so this header is worth studying when extending BT2 wrappers.

# Research: sources/perfetto/ui/src/widgets/modal.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/modal.ts`
- Purpose: modal dialog system with both singleton fullscreen API (`showModal`/`closeModal`) and component-level nested usage.
- Key symbols: `ModalAttrs`, `ModalButton`, `Modal`, lifecycle hooks for fade-out (`onbeforeremove`) and focus, global `currentModal`, `maybeRenderFullscreenModalDialog()`, `showModal()`, `closeModal()`, `getCurrentModalKey()`.
- Dependencies/integration: uses deferred promises, `Icon`, `Button`, `Intent`, and `modal.scss`.
- Risks/study: `onBackdropClick()` checks for class `modal-backdrop`, but the rendered/scss class is `pf-modal-backdrop`, so outside-click dismissal looks broken; the tag selector string uses `[aria-model]` instead of `aria-modal`; direct `<Modal content=...>` usage would not render `attrs.content` because `Modal.view()` reads `vnode.children`.

# Learzo Editor — Fork Changelog

> This file tracks all customizations made to the Puck editor fork for the Learzo platform.
> **Upstream:** [puckeditor/puck](https://github.com/puckeditor/puck)
> **Fork:** [ecom1empire/learzo-editor](https://github.com/ecom1empire/learzo-editor)
> **Base version:** Puck 0.21.x (forked from `main` on 2026-04-09)

---

## Branching Strategy

| Branch | Purpose |
|--------|---------|
| `main` | Mirror of upstream `puckeditor/puck:main` — never commit directly |
| `learzo/main` | Primary working branch for all Learzo customizations |
| `learzo/feat/*` | Feature branches off `learzo/main` |

## Upstream Sync Process

```bash
git fetch upstream
git checkout main
git merge upstream/main
git checkout learzo/main
git rebase main
# Resolve conflicts, then:
git push origin learzo/main --force-with-lease
```

---

## Planned Customizations

### Phase 1 — Core UI Overhaul
- [ ] Custom sidebar shell (left: layers/blocks, right: properties)
- [ ] Learzo design system (black #1a1a1a + Shopify green #008060)
- [ ] Block overlay redesign (hover outlines, selection indicators)
- [ ] Keyboard shortcuts (Cmd+K command palette, Cmd+Z/Y undo/redo)

### Phase 2 — Inline Editing
- [ ] Native InlineEditable v2 with floating rich-text toolbar
- [ ] Bold, italic, link, heading, color, alignment controls
- [ ] AI rewrite button in floating toolbar (OpenRouter integration)
- [ ] EditableImage with click-to-replace popover

### Phase 3 — AI Integration
- [ ] AI rail slot in plugin system
- [ ] Section-level AI copywriting suggestions
- [ ] AI image generation with credit system
- [ ] CopilotKit integration for conversational editing

### Phase 4 — Advanced Features
- [ ] Drag-and-drop tuning (snap guides, spacing indicators)
- [ ] Command palette (Cmd+K) for quick block insertion
- [ ] Version history with diff view
- [ ] Multi-viewport preview (desktop/tablet/mobile)

---

## Modified Files Log

| File | Change Description | Date |
|------|-------------------|------|
| `LEARZO_CHANGES.md` | Initial fork documentation | 2026-04-09 |

---

## Integration with Learzo

In `learzo/package.json`, point to this fork:

```json
{
  "@learzo/editor": "github:ecom1empire/learzo-editor#learzo/main"
}
```

Or for local development with `yarn link`:

```bash
cd learzo-editor/packages/core
yarn link
cd ../../../learzo
yarn link @puckeditor/core
```

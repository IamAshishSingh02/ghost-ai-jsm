# Progress Tracker

Update this file whenever the current phase, active feature, or implementation state changes.

---

# Current Phase

- Editor / chrome

---

# Current Goal

- Move on to the next feature unit defined under `context/feature-specs/`.

---

# Completed

- `01-design-system` — shadcn/ui configured (Button, Card, Dialog, Input, Tabs, Textarea, ScrollArea), `lucide-react` installed, `lib/utils.ts#cn` helper added, and `app/globals.css` seeded with the dark-theme tokens from `ui-context.md` (surface/copy/accent/state custom properties plus a `@theme inline` mapping that aliases shadcn's semantic tokens — `--background`, `--foreground`, `--primary`, `--card`, `--border`, etc. — onto those design tokens so the generated `components/ui/*` render in the project's dark theme without edits). `npm run build` and `tsc --noEmit` pass.
- `02-editor` — editor chrome shells in place:
  - [components/editor/editor-navbar.tsx](components/editor/editor-navbar.tsx) — fixed `h-14` top bar with three flex sections, `bg-surface` + `border-b border-surface-border`. Left section renders a ghost `Button` toggle that swaps between `PanelLeftOpen` and `PanelLeftClose` based on the `isSidebarOpen` prop; center and right sections are intentionally empty placeholders for future chapters.
  - [components/editor/project-sidebar.tsx](components/editor/project-sidebar.tsx) — `absolute inset-y-0 left-0 w-72` overlay (does not push canvas content), slides via `translate-x` on the `isOpen` prop, semi-transparent `bg-surface/95` + `backdrop-blur-md` + `border-r border-surface-border` per the floating-overlay sidebar pattern. Header has the `Projects` title and an `X` close button that calls `onClose`. Body uses shadcn `Tabs` (`My Projects` / `Shared`) with `EmptyState` placeholders. Footer holds a full-width primary `Button` with the `Plus` icon labelled `New Project`. `aria-hidden` + `pointer-events-none` are toggled with `isOpen` so the hidden sidebar does not steal clicks from the canvas.
  - Dialog pattern: the existing shadcn `Dialog` / `DialogTitle` / `DialogDescription` / `DialogFooter` primitives already read from the globals.css token aliases (`--background`, `--foreground`, `--border`, ...), so the pattern is ready for future concrete dialogs without further work this chapter.
  - `npm run build`, `tsc --noEmit`, and `eslint components/editor` all pass with no errors or warnings.

---

# In Progress

- None.

---

# Next Up

- Next feature unit under `context/feature-specs/` (see directory for the next file).

---

# Open Questions

- None.

---

# Architecture Decisions

- shadcn semantic tokens (`--background`, `--foreground`, `--primary`, `--secondary`, `--muted`, `--accent`, `--destructive`, `--border`, `--input`, `--ring`, `--card`, `--popover`, `--radius`) are kept as a layer of aliases on top of the design tokens in `ui-context.md`. App-level code should reference the design utilities directly (`bg-base`, `bg-surface`, `text-copy-primary`, `text-brand`, `bg-accent-dim`, ...); the shadcn aliases exist only so the generated `components/ui/*` files stay unmodified and themed.
- `components/ui/*` files are foundation components and are not edited per `context/ai-workflow-rules.md`.

---

# Session Notes

- shadcn CLI was invoked with `npx shadcn@latest add ...` against a hand-written `components.json` rather than `shadcn init`, because `init --defaults` would have overwritten `app/globals.css` with the `base-nova` preset and erased the dark theme tokens from `ui-context.md`.
- Deps added: `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`, `tw-animate-css`, plus `radix-ui` (pulled in transitively by `shadcn add`).

# Progress Tracker

Update this file whenever the current phase, active feature, or implementation state changes.

---

# Current Phase

- Foundation / design system

---

# Current Goal

- Move on to the next feature unit defined under `context/feature-specs/`.

---

# Completed

- `01-design-system` — shadcn/ui configured (Button, Card, Dialog, Input, Tabs, Textarea, ScrollArea), `lucide-react` installed, `lib/utils.ts#cn` helper added, and `app/globals.css` seeded with the dark-theme tokens from `ui-context.md` (surface/copy/accent/state custom properties plus a `@theme inline` mapping that aliases shadcn's semantic tokens — `--background`, `--foreground`, `--primary`, `--card`, `--border`, etc. — onto those design tokens so the generated `components/ui/*` render in the project's dark theme without edits). `npm run build` and `tsc --noEmit` pass.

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

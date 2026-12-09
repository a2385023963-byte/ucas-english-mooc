# Design System: 国科大英语慕课练习 (UCAS English MOOC Workspace)

## 1. Visual Theme & Atmosphere
A refined, academic-editorial study workspace built with calibrated sapphire-blue restraint. The atmosphere balances gallery-airy breathing room (Density 5) with confident asymmetric structure (Variance 7) and fluid, hardware-accelerated CSS motion (Motion 5). It feels like a quiet, sun-lit university reading room paired with a precision Swiss study instrument — calm enough for multi-hour exam preparation, crisp enough for rapid keyboard-driven drilling.

## 2. Color Palette & Roles
- **Alabaster Slate** (`#F6F8FB`) — Primary canvas background
- **Pure Paper** (`#FFFFFF`) — Elevated reading cards and interactive workspaces
- **Cool Mist** (`#EFF3F9`) — Recessed controls, chip surfaces, subtle table headers
- **Deep Slate Ink** (`#0F172A`) — Primary English stems, headings, high-contrast typography (never pure `#000000`)
- **Secondary Slate** (`#334155`) — Chinese sentence translations, explanations, body copy
- **Muted Steel** (`#64748B`) — Metadata, question IDs, keyboard hints, inactive controls
- **Hairline Border** (`#E2E8F0`) — 1px structural dividers and card outlines
- **Deep Academic Teal** (`#0F5E5C`) — Singular primary accent for active tabs, primary CTAs, focus rings, and interactive blank slots
- **Teal Deep** (`#0A4644`) — Hover/pressed state for primary actions
- **Teal Tint** (`#E8F5F4`) — Subtle active chip fills and hover highlights
- **Semantic Emerald** (`#0F766E` / `#ECFDF5`) — Correct answer confirmation and mastered vocabulary
- **Semantic Crimson** (`#BE123C` / `#FFF1F2`) — Incorrect answer indicator and wrong-question filter
- **Semantic Amber** (`#B45309` / `#FFFBEB`) — Independent answer review discrepancy callouts

## 3. Typography Rules
- **Display & UI Sans:** `"Segoe UI Variable Display", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", system-ui, sans-serif` — Tight tracking (`-0.02em`) on headlines, hierarchy driven by weight and ink contrast rather than oversized text. `Inter` is strictly excluded.
- **Reading Stem:** `19px–21px` medium-semibold English words paired directly above `11.5px` muted cobalt-slate Chinese interlinear glosses (`#3B5E8C`), ensuring zero overlap and clean line wrapping.
- **Monospace Numerals:** `ui-monospace, "Cascadia Mono", Consolas, monospace` with `font-variant-numeric: tabular-nums` for all counters, question IDs, accuracy rates, and keyboard badges.
- **Line Measure:** Body translations and explanations constrained to `<= 65ch` with relaxed `1.7` line height.

## 4. Component Stylings
- **Buttons:** Flat, tactile surfaces with no outer neon glow. `translateY(1px)` tactile press on `:active`. Minimum `44px` touch target on mobile. Solid Calibrated Cobalt for the single primary CTA per view; hairline outline for secondary actions.
- **Cards:** Clean `18px–22px` corners, 1px Hairline Border, and whisper-soft slate-tinted shadow (`0 10px 30px rgba(15, 23, 42, 0.05)`). No decorative emojis anywhere.
- **Interlinear Gloss Tokens:** Inline-flex column pairs (`word` over `zh`), smooth opacity/display toggle with zero vertical jitter when switching Chinese visibility.
- **Option Rows:** Two-column grid on desktop, single column below `768px`, displaying key badge + English option on the left and right-aligned Chinese gloss on the right.
- **Empty States:** Calm editorial typography with a single clear reset/filter action.

## 5. Layout Principles
- **Asymmetric Dashboard:** Left-aligned editorial Hero split with a right-aligned live progress rail; asymmetric 2-column Bento module layout (`1.18fr` featured primary column + `1fr` stacked secondary column) instead of a generic 3-equal-column card row.
- **Max-Width Containment:** Centered `1120px` reading container with generous padding (`24px` desktop, `16px` mobile).
- **Mobile-First Collapse (`< 768px`):** All multi-column grids collapse cleanly to single column with zero horizontal overflow.

## 6. Motion & Interaction
- **Easing:** `cubic-bezier(0.22, 1, 0.36, 1)` for all hover, reveal, and state transitions.
- **Performance:** Animate exclusively via `transform` and `opacity`.
- **Staggered Entrance:** Subtle `fadeUp` entrance on dashboard bento panels and question cards.

## 7. Anti-Patterns (Strictly Banned)
- No emojis anywhere in the interface (use crisp 1.5px stroke inline SVGs only)
- No `Inter` font and no generic serifs
- No pure `#000000` black and no purple/blue neon glow shadows
- No generic 3-equal-column horizontal card rows
- No centered Hero banners or AI marketing clichés
- No fabricated metrics or fake placeholder numbers — every counter reflects real local data

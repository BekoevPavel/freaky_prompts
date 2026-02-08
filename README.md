# SaaS Landing Page AI Pipeline

Two-prompt workflow that turns a raw product idea into a production-ready Figma design — without looking like every other AI-generated landing page.

---

## The Problem

AI design tools produce the same output: violet gradients, Inter font, three identical cards, blob illustrations. Your landing page ends up looking like a template preview instead of a real product.

This pipeline fixes that by splitting the work into two specialized AI agents that check each other's output.

---

## Workflow

```
Product Idea → [Prompt 1: Product Owner] → Specification → [Prompt 2: Figma AI Designer] → Landing Page
```

### Step 1 — Generate the Specification

**File:** `product_owner.md`

This prompt acts as a senior product owner. Feed it your raw product description and it produces a structured design brief: ICP analysis, user pains, landing page narrative, pricing strategy, copy direction, and more.

**How to use:**

1. Open your AI tool (ChatGPT, Claude, etc.)
2. Paste the entire contents of `product_owner.md` as the system prompt (or first message)
3. Replace `{PROJECT_DESCRIPTION}` with your product description — be as specific as you can:
   - What does the product do?
   - Who is it for?
   - What problem does it solve?
   - What's the pricing model?
   - Any existing branding or references?
4. Run it
5. **Save the full output** — you'll need it for Step 2

**What you get:** A structured specification with product analysis, hypotheses, screen-by-screen content briefs, landing page sections, pitch deck structure, and design constraints.

---

### Step 2 — Generate the Figma Design

**File:** `product_designer.md`

This prompt acts as a senior product designer working in Figma. It takes the specification from Step 1 and produces a complete design system + all screens with exact values (colors, spacing, typography, layout).

**How to use:**

1. Open Figma AI (or your AI tool of choice)
2. Paste the entire contents of `product_designer.md`
3. Replace `{SPECIFICATION}` with the **full output from Step 1**
4. Run it — the designer will output in 6 stages:

| Stage | What you get |
|-------|-------------|
| 1. Foundation | Assumptions, spec analysis, design system (palette, type, grid) |
| 2. Components + Above the Fold | Buttons, inputs, cards, nav — plus hero through solution sections |
| 3. Below the Fold | Features, testimonials, pricing, FAQ, footer |
| 4. Product Screens | Dashboard, onboarding, key workflows (if in spec) |
| 5. Pitch Deck | Slide designs (if in spec) |
| 6. Review | Self-check against anti-AI, conversion, and craft checklists |

5. Apply each stage in Figma as you receive it

---

## What Makes This Different

**Anti-AI design rules baked in.** The designer prompt has hard constraints against the most common AI design cliches:

- No violet/purple palettes
- No Inter/Poppins/DM Sans
- No "3 identical cards" layouts
- No blob illustrations or glassmorphism
- No generic icon sets

**Conversion-first.** Every section is designed around early-stage SaaS patterns that actually convert first customers — not generic "best practices."

**Staged output.** The designer outputs in chunks so you don't hit token limits and can review as you build.

**Injection-resistant.** The specification input is framed so it can't override the design rules — even if the spec contains conflicting instructions.

---

## Tips

- **Be specific in Step 1.** The better your product description, the sharper the spec, the better the design. "AI tool for marketers" will produce generic output. "Chrome extension that rewrites cold emails for SDRs at Series A startups" will produce something usable.
- **Iterate on the spec before designing.** If the Step 1 output has wrong assumptions, fix them before passing to Step 2. Garbage in, garbage out.
- **Use Stage 1 output to validate direction.** The designer outputs assumptions and design system first. Review the color palette and typography choices before it builds all the screens.
- **You can run Step 2 multiple times** with different instructions (e.g., "make it bolder" or "try a dark theme") using the same spec.

---

## Files

| File | Role |
|------|------|
| `product_owner.md` | Prompt 1 — generates the design specification from a product idea |
| `product_designer.md` | Prompt 2 — generates Figma-ready designs from the specification |
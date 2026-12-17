# Blau Batch Master — Shared Agent Rules

This file is read by **both** AI tools Adham uses in this folder:
- **Google Antigravity (Gemini)** reads `AGENTS.md` automatically.
- **Claude Code** reads it through the root `CLAUDE.md` (`@AGENTS.md`).

Keep it the single source of truth for brand rules, company facts and the handoff protocol. Antigravity truncates rule files over 24 KB, so keep this file short and link to longer documents instead of pasting them in. Sub-projects (e.g. `Brand Assets/blaubatch-site-next/`) have their own `AGENTS.md` with extra rules; those add to this file.

---

## 1. Who does what

| Antigravity (Gemini) | Claude Code |
|---|---|
| Planning and architecture → writes `docs/PLAN.md` | Implementation: code, scripts, the Next.js site |
| Research (Google Search), market and competitor scans | Word / PowerPoint / PDF / Excel deliverables |
| Image generation (product shots, campaign visuals, booth renders) | Copywriting in EN + AR to brand rules |
| Parallel exploration with multiple agents | Git: branches, commits (only when Adham asks), PRs |
| Recorded browser walkthroughs as proof | Canva, Gmail, Drive, Sheets, Calendar connectors |

Either tool may do the other's work when Adham asks; the table is the default.

## 2. Handoff protocol

**Handoff board:** `docs/PLAN.md` (local only, gitignored). Both tools read it at the start of a session.

- **Antigravity** writes plans there: numbered steps, each tagged `[Antigravity]` or `[Claude Code]`, each with files to touch and a Definition of Done.
- **Claude Code** works through its `[Claude Code]` steps, ticks them `- [x]`, and adds one line per finished step to the **Log** at the bottom (date, step, what changed, anything left open).
- When Adham says **"handoff"**, the current tool updates `docs/PLAN.md` so the other tool can continue from it alone — no copy-pasting prompts.
- One plan at a time. When a plan is finished, move it to `docs/plans-archive/YYYY-MM-DD-<topic>.md` and reset `docs/PLAN.md` from the template.

**File ownership (no clashes):**
- Never have both tools edit the same file at the same time.
- Antigravity writes: `docs/PLAN.md`, research notes, generated images, its own artifacts.
- Claude Code writes: source code, documents, scripts, git history.
- Generated images go in the relevant project folder (e.g. `Brand Assets/Generated photos/`, a campaign's `Creatives/`), never loose in the root.

**Cloud agents (Antigravity Remote Agents, Claude Code cloud sessions):**
- They work on a copy of the GitHub repo, not on Adham's laptop. **Always work on a new branch** (`feature/`, `fix/`, `docs/`…) — never commit or push to `main`, which may deploy the live site.
- They can't see `docs/PLAN.md` (it's gitignored). Put the task in the prompt itself.
- When done, report the branch name. Claude Code reviews it locally and merges into `main` only when Adham asks.

## 3. Universal rules

1. Never commit or push unless Adham asks. Never force-push.
2. Never delete files without Adham's confirmation.
3. Never touch `.env` files or print secrets, API keys or tokens.
4. Never publish, post, send or schedule anything external (social posts, emails, ads, site deploys) without Adham's explicit go-ahead.
5. Check existing patterns before creating new ones; flag conflicts instead of guessing.
6. When a company fact is not in this file or a source document below, **ask Adham** — never invent grade codes, certifications, capacities or standards.

## 4. Company facts (verified)

- **Blau Batch Trading & Distribution Co.** — Egyptian masterbatch company, **founded 2023** as a filler masterbatch manufacturer; now also authorised distributor of **Coraplast**.
- **Tagline:** Full-Spectrum Masterbatch Solutions.
- **Manufactured in-house:** Filler Masterbatch only (CaCO₃, PE and PP carriers). Public grade count: **"10+ grades"** (Arabic: «+10 درجة»). Never write "8 grades".
- **Filler capacity:** **9,000+ MT/year** (use in all materials).
- **Distributed (Coraplast):** White, Black, Colour, Additive and specialty masterbatch — standard grades or made to customer specification by Coraplast, through Blau Batch.
- **Coraplast Industries:** est. 2000; production + R&D in **India & Turkey**; **125,000+ MT/year**; **20,000+ shades**. Range per brochures: White **62** grades, Black **35**, Additive **70+**.
- **Flame retardant masterbatch IS in the range** — but ask Adham before quoting any grade code or standard.
- **Industries served:** 8 — Packaging & Film · Pipes & Profiles · Agriculture · Textiles & Fibre · Construction · Wire & Cable · Automotive & Technical · Consumer Goods.
- **Market coverage:** MENA + Europe.

**Never claim:**
- ISO certification (or "ISO-aligned") for Blau Batch or its filler plant. Only Coraplast is ISO 9001/14001 certified. ISO *test methods* (ISO 1133, 3451) are fine.
- The old figures "90,000 MT portfolio" or "2,000+ RAL/Pantone references" — they conflict with Coraplast's brochures.
- Old fabricated grade codes (AMB-UV10, AMB-FR20, BMB-PIPE, WMB-PE20, etc.). Use real codes from the TDS files.
- "World-class" and similar empty superlatives.

**Contact:**
- Company phone / WhatsApp: **+20 10 2222 7723** (wa.me/201022227723) — use on the website and all general materials.
- 0111 387 8887 is Adham's **personal** number — never add it to new materials.
- Email: info@blaubatch.com · Web: www.blaubatch.com · Social: @blaubatch (LinkedIn, Facebook, Instagram)
- Address: Arkan Plaza, Building 4, 4th Floor, Sheikh Zayed City, Giza, Egypt
- Brand approvals: adham.zahran@blaubatch.com

## 5. Brand system (summary — full rules in Brand Guidelines v5.2)

**Colours**

| Token | Hex | Use |
|---|---|---|
| Deep Navy | `#141B3E` | Headings, text, logo |
| Steel Blue | `#23447A` | Subheadings, panels, Coraplast badges, CTA hover |
| Sky Blue | `#2B8DD0` | CTAs, links, accents, section left-borders |
| Amber | `#D4840A` | **Only** "MANUFACTURED" / "NEW" badges — never decorative |
| White / `#F7F8FC` / `#F0F4F8` | — | All backgrounds and surfaces |
| Grey | `#DCDCDC` | Borders, dividers |

- Backgrounds are always light. Navy and Steel Blue are for text and structure, never large background fills.
- Black `#000000` only for Black Masterbatch swatches.
- Badges: MANUFACTURED = Amber (Filler MB) · CORAPLAST = Steel Blue (distributed) · Additive = Green `#2E7D32`.

**Typography**
- **Inter** for everything (headlines, body, tables, captions); weights 400–900; fallback Arial → Helvetica → sans-serif. Open Sans is no longer a brand font.
- **Cairo** for all Arabic text (RTL). Arabic logo = Cairo Black.
- Body line-height 1.7, headings 1.2–1.3, max line width ~680px.

**Logos** — files in `Brand Assets/Logos/BlauBatch_Logo_Pack/`
- Never recolour, distort, crop, or place on off-brand backgrounds. Approved backgrounds: white, `#F7F8FC`, Deep Navy.
- **Coraplast's main logo** is the version **with the "colouring confidence" slogan** (`09_Coraplast/PNG/Coraplast_Logo_WithSlogan.png`). Use the slogan-less wordmark only if the slogan would be illegible, and say so.
- **Co-branding:** Blau Batch and Coraplast logos side by side are always **equal widths** on one shared centre line.

**Imagery**
- No stock photos. Studio shots on white/neutral, or approved 3D industrial renders.
- Signature concept: **"Object Morph"** — industrial objects morphing from/into masterbatch pellets. Photorealistic macro, 45° angle, high-key lighting, soft shadows, white/off-white background, satin texture with specular highlights.

**Voice**
- Technical manufacturer's authority + reliable distribution partner. Clear, direct, specific. Bilingual EN + AR for MENA.

## 6. Arabic rules

- "Full spectrum / full range / comprehensive" → **شامل / شاملة** (حلول شاملة، مجموعة شاملة). Never طيف كامل or متكامل.
- Coraplast → **كورابلاست** · AfroPlast → **أفروبلاست** · Filler masterbatch → **فيلر ماستر باتش**.
- Everything in Arabic (including alt text, aria-labels, placeholders, dropdowns) except product/grade codes (FMPE, WHITE 57 FF…), polymer abbreviations (PE, PP, LDPE…), standards/units (ISO, ASTM, RAL, REACH, MFI) and email addresses.
- Hashtags stay in Latin letters.

## 7. Sources of truth

| Topic | Where |
|---|---|
| Brand rules (full) | `Brand Assets/BlauBatch_BrandGuidelines_v5.2.pdf`, `Brand Assets/BlauBatch_VisualIdentityGuide_v1.2.pdf` |
| Logos | `Brand Assets/Logos/BlauBatch_Logo_Pack/` (incl. `09_Coraplast/`, `10_CoBrand/`) |
| Fonts | `Brand Assets/Fonts/` |
| Coraplast range | `Brand Assets/Coraplast Assets/borchoures/` (Whites, Blacks, Additives + specialty PDFs) |
| Grade specs (TDS) | `Brand Assets/Technical Sheets/`, `Brand Assets/Generated TDS/` |
| Company profile | `Company Profile 2026/README.md` |

## 8. Folder map

| Folder | What it is |
|---|---|
| `Brand Assets/` | Brand guidelines, logos, fonts, TDS, photos, social assets |
| `Brand Assets/blaubatch-site-next/` | Live website (blaubatch.com), Next.js — has its own `AGENTS.md` |
| `Company Profile 2026/` | Company profile (HTML builds, one-pager, prompts) |
| `Exhibition - Afro Plast/` | AfroPlast 2027 exhibition: plan, booth, collateral, giveaways, invitations |
| `Campaign - Meet Us at AfroPlast 2027/` | Paid-media and posting campaign for the exhibition |
| `Campaign - *` (others) | Earlier campaigns |
| `Booth visualisation/`, `AfroPlast/` | Booth contractor files and exhibition dinner material |
| `Catalogues & products/`, `Certificates/` | Product catalogues, certificates |
| `Sales Tools/`, `Sales Onboarding/` | Internal sales tools (client matcher, pipeline tracker), onboarding deck |
| `lead_dashboard/` | Lead dashboard app (Python backend + frontend) |
| `Claude outputs/` | Loose Claude Code deliverables |
| `docs/` | `PLAN.md` handoff board and plan archive |

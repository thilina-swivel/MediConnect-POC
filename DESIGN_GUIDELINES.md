# MediConnect — Design Guideline

**Direction:** Minimal, clean, flat design on a soft glassy canvas — warm and calm for healthcare.
Derived from the Figma inspiration board (8 references: Carelink, Prodify, Bcupto, Re.trading, Bella Health, AdFlow, BonSanté, Credit dashboard).

---

## 1. Principles

1. **Light & airy.** Whitespace is a feature. Let the canvas breathe.
2. **Flat surfaces, soft glass.** Depth comes from blur + tint, not heavy drop shadows. At most one soft ambient shadow per floating element.
3. **Warm & human.** Personal greetings ("Welcome back, Dr. Kumar"), friendly rounded type, calm pastels — reassuring, not clinical-cold.
4. **Calm clinical colour.** Cool indigo/blue base, green for positive, pastel accents. Red reserved for genuine alerts only.
5. **One accent does the work.** Primary indigo drives actions; everything else stays neutral or pastel.

---

## 2. Colour

### Brand & action
**Accent locked to MediConnect brand blue — an azure → deep-blue gradient.** The moodboard's violet energy is honoured through the glassy canvas and pastel tints, not the primary. The brand gradient runs from a bright azure (`#2E93D2`) into a deep ocean blue (`#18568A`); angle is contextual (135° on buttons/cards) but the two stops are fixed.

| Token | Value | Use |
|---|---|---|
| `--primary` | `#1F73AE` | Primary actions, active states, links |
| `--primary-strong` | `#18568A` | Pressed / gradient deep end |
| `--primary-light` | `#2E93D2` | Gradient bright start / hover |
| `--primary-grad` | `linear-gradient(135deg, #2E93D2, #18568A)` | Primary buttons, hero, active nav |
| `--teal` | `#0EA47A` | Positive: verified, success, bulk-billing |
| `--red` | `#DC2626` | Alerts / negative only |
| `--amber` | `#D97706` | Pending / caution |

Glow / focus rings derive from the primary: `rgba(31,115,174, …)` (e.g. button glow `0 6px 18px rgba(31,115,174,.34)`, focus ring `0 0 0 4px rgba(31,115,174,.16)`).

### Pastel tints (stat tiles, pills, soft fills)
`--t-violet #ECEBFD` · `--t-sky #E6F0FE` · `--t-mint #E4F5EF` · `--t-peach #FEF1E6` · `--t-rose #FCE9F1`
(Pair each with its saturated text colour, e.g. violet text `#5B52E0` on `--t-violet`.)

### Neutrals
| Token | Value |
|---|---|
| `--ink` | `#0F1424` |
| `--ink-soft` | `#6B7280` |
| `--muted` | `#9AA4B2` |
| `--border` | `#E9EBF2` |

### Glassy canvas (the background)
```css
background:
  radial-gradient(640px 460px at 82% 6%, rgba(99,102,241,.16), transparent 60%),
  radial-gradient(580px 540px at 8% 104%, rgba(46,147,210,.12), transparent 55%),
  linear-gradient(158deg, #EEF0FB 0%, #E7EAF6 100%);
```

### Glass surface
```css
background: rgba(255,255,255,.66);
border: 1px solid rgba(255,255,255,.75);
backdrop-filter: saturate(180%) blur(22px);
```

---

## 3. Typography

- **Family:** `Plus Jakarta Sans` (geometric rounded sans, matches the board). Fallback `Inter, sans-serif`.
- **Mono:** `JetBrains Mono` — reserved for codes/IDs (OTP, MBS, Medicare numbers).

| Role | Size | Weight | Tracking |
|---|---|---|---|
| Display / headline / page title | 28–36px | **500** | −0.5 to −0.6px |
| Section title | 16–18px | 700 | −0.3px |
| Body | 14–15px | 400–500 | 0 · line-height 1.6 |
| Metric / number | 24–36px | **500** | −0.5px |
| Label / eyebrow | 10–12px | 700 | +1.2px · UPPERCASE |

**Weight rule (no 800):** weight **800 is not used anywhere** — it reads heavy and shouty against the glassy surfaces. The heaviest weight in the UI is **700**, reserved for small bold elements where weight signals hierarchy at small size (section titles, eyebrow labels, active nav, table emphasis). Everything large — display/page titles **and** big metric numbers — uses weight **500**; the size already carries the emphasis. Body is 400–500.

Body copy uses `--ink-soft`; headings use `--ink`.

---

## 4. Shape & elevation

| Token | Value |
|---|---|
| Radius — field / button | `14px` |
| Radius — card | `20–24px` |
| Radius — pill | `999px` |
| Ambient shadow (use sparingly) | `0 20px 50px rgba(20,30,70,.08)` |
| Focus ring | `0 0 0 4px rgba(31,115,174,.16)` |

**Depth rule — buttons only.** Elevation (drop shadow, glow, gradient fill) is reserved for **buttons** — they are the one element allowed to lift off the surface, so actions feel tactile and clickable. Primary buttons get a brand-blue glow (`0 6px 18px rgba(31,115,174,.34)`) that intensifies on hover; secondary buttons get a soft neutral shadow + subtle top-light gradient. Everything else — **cards, tiles, inputs, nav, pills** — stays flat: at most the single ambient card shadow, or none when sitting on glass. Never stack shadows on non-button surfaces. **This rule applies platform-wide** — Provider Portal, Patient App, and authentication/login screens all use the same gradient + glow treatment on buttons.

**Highlight exception — search/discovery fields.** A search field is the one input allowed to break flat-and-plain, since it's a primary discovery action competing for attention in a busy topbar. Give it a soft brand-blue gradient fill (`linear-gradient(135deg, rgba(46,147,210,.14), rgba(31,115,174,.06))`), a blue-tinted hairline border, a faint resting glow (`0 4px 14px rgba(31,115,174,.10)`), and a blue icon — strengthening to a deeper glow + solid blue border on hover. Regular text inputs stay flat per the rule above.

---

## 5. Components

- **Inputs** — flat, glassy fill (`rgba(255,255,255,.55)`), 14px radius, hairline light border, no decorative icons. Focus = brighten + primary ring.
- **Buttons** — the only element with depth. Primary: gradient indigo + brand-blue glow shadow, lifts 1px on hover. Secondary: top-light gradient fill, soft neutral shadow, blue ring + lift on hover. 8–14px radius.
- **Cards** — white or frosted, rounded 20–24px, borderless on glass.
- **Stat tiles** — flat glass card, bold numeral, tiny label, optional ▲▼ delta in teal/red. Icon is a minimal black/ink line icon with **no tinted background chip** — colour lives in the data (delta text), not the icon.
- **Pills / badges** — soft tinted bg + saturated text (status, % change, priority).
- **Nav** — active item = tinted pill (`--t-violet`) with primary text.
- **Greeting pattern** — hero line is personal and warm (name + question/welcome).
- **Decorative** — soft blurred colour blooms in the canvas; one organic/3D accent shape max, used sparingly.

---

## 6. Do / Don't

✅ Tinted glass canvas · flat cards · depth (glow/shadow/gradient) on buttons only · pastel stat tiles · personal greeting · brand-blue primary · weight 500 for all large text
❌ Weight 800 anywhere · shadows on cards/tiles/inputs · hard borders everywhere · pure-white flat backgrounds · emoji as UI icons · more than one accent competing

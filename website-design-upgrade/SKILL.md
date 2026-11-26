---
name: website-design-upgrade
description: Makes web pages look professionally designed rather than generic or AI-generated. Use this skill whenever the user asks Claude to design, build, mock up, restyle or review a website, landing page, hero section, SaaS page, app screen, form, dashboard or any front-end UI, and whenever they say a design "looks like AI", "looks generic", "looks off", "looks amateur" or "needs polish". Apply it while building (to get the details right first time) and when reviewing (to name and fix problems).
---

# Website Design Upgrade

Two lists. Use both.

- **Part 1: Practical design rules.** 20 small details that separate a polished interface from an amateur one. Follow them by default.
- **Part 2: AI design tells.** 20 visual and copy habits that make a page look AI-made. Any one on its own is fine. **Stack several on the same page and it reads as "AI made this".** Keep the count low and make each one a deliberate choice.

Always use UK English spelling and terminology.

## Part 1: Practical Design Rules

### Typography and text
| # | Rule | In practice |
|---|------|-------------|
| 1 | Left-align long text | Never centre paragraphs longer than two lines. Centred text is for short headings and single lines only |
| 2 | Button text about half the button's height | e.g. 14px text in a ~28px tall button. Big padding with small text looks bloated |
| 3 | Keep body text regular weight | Use 400 for body copy. If everything is bold, nothing stands out |
| 6 | Tighter line height on headlines | Headlines around 1.1 to 1.2, body around 1.5 |
| 8 | Sentence case for labels | "Email notifications", not "Email Notifications" |
| 10 | Align mixed text sizes on the baseline | A big price next to small "/month" sits on a shared baseline, not centred vertically |
| 17 | Right-align numbers in tables | So the digits line up and amounts compare at a glance. Use tabular figures where available |
| 18 | Stacked text gap = the smaller text's height | A 12px label under a big number gets roughly 12px of space, not zero |

### Colour
| # | Rule | In practice |
|---|------|-------------|
| 4 | Tint your greys slightly blue | Pure grey (`#F4F4F4`) looks flat. A cool tint (e.g. `#EEF0F5`) looks deliberate |
| 9 | Tint text on coloured backgrounds | On a yellow banner, use a dark shade of that yellow for the text, not black |
| 12 | One hue per colour | Every shade of a colour (50 to 900) keeps the same hue. Only lightness and saturation change |
| 16 | Mute brand colours in dark mode | Full-strength brand colours glare on dark backgrounds. Lower the saturation |

### Spacing and layout
| # | Rule | In practice |
|---|------|-------------|
| 13 | More padding on the sides than top and bottom | Buttons, pills and inputs: horizontal padding roughly double the vertical |
| 15 | More space above headings than below | A heading belongs to the section under it, so it sits closer to that content |
| 7 | Layer a few small shadows instead of one big one | One large blurry shadow looks vague. Two or three tight, low-opacity shadows look crisp |

### Interaction and forms
| # | Rule | In practice |
|---|------|-------------|
| 5 | Keep Delete far from Save | Destructive actions go on the opposite side of the dialog from the main action |
| 11 | Labels above fields, not placeholders | Placeholders disappear as soon as someone types. Always show a visible label |
| 14 | Say what the button does | "Create account", "Save changes", never "Submit" or "OK" |
| 19 | Add a call to action to every empty state | "No projects yet" plus a "New project" button, not a dead end |
| 20 | Bigger landing page CTAs | The main CTA on a landing page should be much bigger than feels normal |

## Part 2: AI Design Tells

| # | Tell | What it looks like | Do this instead |
|---|------|--------------------|-----------------|
| 1 | Arrows on every button | "Get started →", "Explore ↗" on every CTA | Arrows only where the button genuinely navigates away. Plain labels elsewhere |
| 2 | Little dots between words | "macOS · Linux · Windows · MIT licensed" (interpuncts) | A proper list, line breaks, or just commas |
| 3 | Overusing eyebrows | Small caps label ("THE GAP", "HOW IT WORKS") above every heading | Use an eyebrow once, if at all. Let the heading do the work |
| 4 | Cream backgrounds | Off-white beige, often `#F4F1EA` | Pick a background from the brand, not the default "tasteful" cream |
| 5 | One italic word in the headline | "A better kind of *everyday*." / "Ship from the *shell*." | Keep the headline in one style. Emphasise with words, not a serif italic swap |
| 6 | Sparkle icons | ✨ on buttons and badges to mean "AI" or "magic" | Drop it, or use an icon that means something specific |
| 7 | Everything in a card | Every block of content boxed with border and radius | Use whitespace, rules and layout. Cards only for things that are genuinely separate items |
| 8 | The word "quiet" | "Quiet confidence", "four quiet rules" | Say the specific thing you mean |
| 9 | Numbered sections | "01 / 02 / 03" labels on steps and features | Number only real sequences where order matters |
| 10 | Pulsing green dots | "● All systems nominal", "live" indicators on pages that aren't live | Only show status if there's a real status behind it |
| 11 | Blurry glows behind the hero | Soft gradient blobs of light with no source | A real image, a real product shot, or a flat background |
| 12 | Instrument Serif | The default "editorial" display serif | Choose a typeface for the brand. If you want a serif, pick one on purpose |
| 13 | Coloured left borders | Quotes and callouts with a thick accent bar on the left | Set quotes with type (size, indent, attribution) not a coloured stripe |
| 14 | Three icon cards in a row | Icon + bold word + one line, ×3 ("Fast / Declarative / Cross-platform") | Show the product doing the thing, or write it as copy with proof |
| 15 | Pills above the headline | "v2.4 — parallel sub-agents are here →" badge over the hero | Only if there's genuine news, and not as a permanent fixture |
| 16 | The word "real" | "Real results", "built for real teams" | Name the result or the team |
| 17 | Made-up stats | "99.99% uptime", "12B agent steps/month" with no source | Use numbers you can back up, with a source, or no number |
| 18 | Two-word sentences | "One gateway. Every agent." / "Fast. Simple. Yours." | Write a full sentence that says what the product does |
| 19 | Sections fading in on scroll | Every section slides up and fades in, on repeat | Animate only where it helps understanding. Most sections should just be there |
| 20 | Dithering | Grainy dithered images and textures as decoration | Use real photography or clean illustration |

## How to Use This

### When building a page
1. Before writing any code, decide the brand's own palette, typeface and tone. Most AI tells are what fills the gap when nobody made those decisions.
2. Build the page following the Part 1 rules.
3. Run both checks below and fix anything before showing the user.

### When reviewing a page
1. Go through Part 1 and list every rule the page breaks, with where.
2. Go through Part 2 and count the AI tells, with where.
3. Recommend what to fix first.

## The Checks

**Part 1:** every broken rule is worth fixing. Most are one-line CSS changes.

**Part 2:** count how many of the 20 tells appear.
- **0 to 2:** Fine. Make sure each one is deliberate.
- **3 to 5:** Starting to look generic. Remove the decorative ones.
- **6 or more:** Reads as AI-made. Rework the page.

Copy tells (8, 16, 17, 18) count the same as visual ones. Made-up stats are always a fix, whatever the total. An invented number is a trust problem, not just a style one.

## Output Format for Reviews

```
Design rules broken: X / 20
- [#] [Rule]: where → the fix (CSS if useful)

AI tells: X / 20
- [#] [Tell]: where → what to change

Fix first:
1. ...
2. ...
```

## Rules

- Don't overcorrect into a different cliché. Removing the cream background and serif italic doesn't mean defaulting to dark mode with neon gradients.
- Never invent stats, testimonials, logos or "live" indicators to fill a layout. Leave a clearly marked placeholder and tell the user what's needed.
- If the user's brand guidelines call for one of these (their brand colour is cream, their font is Instrument Serif), follow the brand. The lists are about defaults, not bans.

## Credit

Both lists come from Charles Liu's short videos "20 AI Design Slop Indicators" and "20 Practical Design Tips". He credits the practical tips to Dan Liu's "10 practical tips for improving your text layout" and "10 practical tips for choosing colors" threads, and to Emil Kowalski.

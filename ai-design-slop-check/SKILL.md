---
name: ai-design-slop-check
description: Stops web pages looking AI-generated. Use this skill whenever the user asks Claude to design, build, mock up, restyle or review a website, landing page, hero section, SaaS page, portfolio or any front-end UI, and whenever they say a design "looks like AI", "looks generic", "looks like every other site" or "looks like slop". Apply it while building (to avoid the tells) and when reviewing (to name and fix them).
---

# AI Design Slop Check

AI-generated web pages share a recognisable set of visual habits. Any one of them on its own is fine and often good design. **It's when several are stacked on the same page that it reads as "AI made this".** Your job is to keep the count low and make every remaining one a deliberate choice.

Always use UK English spelling and terminology.

## The 20 Tells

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
1. Before writing any code, decide the brand's own palette, typeface and tone. Most of these tells are what fills the gap when nobody made those decisions.
2. Build the page.
3. Run the check below and fix anything over the limit before showing the user.

### When reviewing a page
1. Go through all 20 and list every tell you can see, with where it appears.
2. Give the total.
3. Recommend which to remove first: the ones that are purely decorative go before the ones doing a job.

## The Check

Count how many of the 20 appear on the page.

- **0 to 2:** Fine. Make sure each one is deliberate.
- **3 to 5:** Starting to look generic. Remove the decorative ones.
- **6 or more:** Reads as AI-made. Rework the page.

Copy tells (8, 16, 17, 18) count the same as visual ones. Made-up stats (17) are always a fix, whatever the total. An invented number is a trust problem, not just a style one.

## Output Format for Reviews

```
Slop count: X / 20

Found:
- [#] [Tell]: where it appears → what to change

Fix first:
1. ...
2. ...
```

## Rules

- Don't overcorrect into a different cliché. Removing the cream background and serif italic doesn't mean defaulting to dark mode with neon gradients.
- Never invent stats, testimonials, logos or "live" indicators to fill a layout. Leave a clearly marked placeholder and tell the user what's needed.
- If the user's brand guidelines call for one of these (their brand colour is cream, their font is Instrument Serif), follow the brand. The list is about defaults, not bans.

## Credit

The list of 20 comes from Charles Liu's short video "20 AI Design Slop Indicators".

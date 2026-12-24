# 🎨 Website Design Upgrade - Claude Skill

Makes the websites Claude builds look professionally designed instead of generic or AI-generated. Two checklists: 20 practical design rules to follow, and 20 AI design habits to avoid.

> Part of the [Claude Marketing Toolkit](../README.md) by [Workflow Experts](https://github.com/Workflow-Experts)

---

## What's Included

```
website-design-upgrade/
└── SKILL.md      ← the skill itself: both checklists, fixes and a scoring check
```

Upload the skill and Claude loads it automatically whenever you ask it to design, build or review a web page.

---

## What It Does

**Part 1: 20 practical design rules.** The small details that make an interface look polished: left-aligned paragraphs, labels above form fields, buttons that say what they do, numbers that line up in tables, greys with a slight blue tint, and so on. Most are one-line CSS fixes.

**Part 2: 20 AI design tells.** The habits that make a page look like every other AI site: cream backgrounds, one italic word in the headline, three icon cards in a row, sparkle icons, made-up stats. Any one is fine on its own. Stack five or six on one page and anyone can tell it was AI-made. Claude counts them:

- **0 to 2:** fine
- **3 to 5:** starting to look generic
- **6 or more:** reads as AI-made, rework it

When building, Claude checks its own page against both lists before showing you. When reviewing, it lists every problem it finds, where it appears, and what to fix first.

---

## Quick Start

### Install the Skill (2 minutes)
1. Download this `website-design-upgrade` folder
2. Zip the folder
3. In [Claude](https://claude.ai), go to Plugins > Add > Upload plugin and choose your zip. If your sidebar says Customize instead, go to Customize > Skills > + > Create skill > Upload a skill.
4. Check that the skill is switched on
5. Done. Claude loads it when you're working on a website or landing page.

**Note:** You need Code Execution enabled for skills to work. Check Settings > Capabilities if the skill isn't triggering.

---

## Example Prompts

**Build a page**
```
Build me a landing page for my personal training studio in Bucks.
Make sure it doesn't look like an AI made it.
```

**Review a page**
```
Here's the HTML for my homepage. Check it against both design lists
and tell me what to fix first.
```

**Review a screenshot**
```
[attach screenshot] Why does this look so generic? What would you change?
```

---

## Part 1: Practical Design Rules

1. Left-align long text
2. Button text about half the button's height
3. Keep body text regular weight
4. Tint your greys slightly blue
5. Keep Delete far from Save
6. Tighter line height on headlines
7. Layer a few small shadows, not one big one
8. Sentence case for labels
9. Tint text on coloured backgrounds
10. Align mixed text sizes on the baseline
11. Labels above fields, not placeholders
12. One hue per colour
13. More padding on the sides
14. Say what buttons do
15. More space above headings than below
16. Mute brand colours in dark mode
17. Right-align numbers in tables
18. Stacked text gap = the smaller text's height
19. Add a call to action to empty states
20. Bigger landing page CTAs

## Part 2: AI Design Tells

1. Arrows on every button
2. Little dots between words
3. Overusing eyebrows
4. Cream backgrounds
5. One italic word in the headline
6. Sparkle icons
7. Everything in a card
8. The word "quiet"
9. Numbered sections
10. Pulsing green dots
11. Blurry glows behind the hero
12. Instrument Serif
13. Coloured left borders
14. Three icon cards in a row
15. Pills above the headline
16. The word "real"
17. Made-up stats
18. Two-word sentences
19. Sections fading in on scroll
20. Dithering

Both lists come from Charles Liu's short videos. He credits the practical tips to Dan Liu and Emil Kowalski.

---

## About Workflow Experts

Tutorials, tools, and templates for workflow automation and marketing.

- 💬 [Community](https://www.facebook.com/groups/workflowexperts/) - Get help and share what you build
- 🌐 [Website](https://workflow-experts.com)

---

## Licence

MIT - use it, modify it, share it. Attribution appreciated but not required.

# 🎨 AI Design Slop Check - Claude Skill

Stops the websites Claude builds from looking AI-generated. It covers the 20 visual and copy habits that make a page look like every other AI site, and how to avoid or fix each one.

> Part of the [Claude Marketing Toolkit](../README.md) by [Workflow Experts](https://github.com/Workflow-Experts)

---

## What's Included

```
ai-design-slop-check/
└── SKILL.md      ← the skill itself, with the 20 tells, fixes and a scoring check
```

Upload the skill and Claude loads it automatically whenever you ask it to design, build or review a web page.

---

## What It Does

Claude has habits when it builds web pages: cream backgrounds, one italic word in the headline, three icon cards in a row, sparkle icons, made-up stats. Any one of these is fine on its own. Stack five or six on the same page and anyone can tell it was AI-made.

This skill gives Claude the full list of 20, what to do instead of each, and a simple score:

- **0 to 2:** fine
- **3 to 5:** starting to look generic
- **6 or more:** reads as AI-made, rework it

When building, Claude checks its own page before showing you. When reviewing, it lists every tell it finds, where it appears, and what to fix first.

---

## Quick Start

### Install the Skill (2 minutes)
1. Download this `ai-design-slop-check` folder
2. Zip the folder
3. Open [claude.ai](https://claude.ai) and go to Settings > Customize > Skills
4. Upload the zip file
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
Here's the HTML for my homepage. Run the slop check on it and tell me
what to fix first.
```

**Review a screenshot**
```
[attach screenshot] Why does this look so generic? What would you change?
```

---

## The 20 Tells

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

The list comes from Charles Liu's short video "20 AI Design Slop Indicators".

---

## About Workflow Experts

Tutorials, tools, and templates for workflow automation and marketing.

- 🎬 [YouTube](https://youtube.com/@WorkflowExperts) - Tutorials and walkthroughs
- 💬 [Community](https://www.facebook.com/groups/workflowexperts/) - Get help and share what you build
- 🔧 [GHL Snapshots](https://workflow-experts.com) - Pre-built automation workflows

---

## Licence

MIT - use it, modify it, share it. Attribution appreciated but not required.

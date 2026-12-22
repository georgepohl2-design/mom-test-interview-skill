# Pass the Mom Test: a free AI skill for better customer interviews

**The 3 rules of Rob Fitzpatrick's *The Mom Test*, built into an AI skill for marketers, founders and researchers.** Say *"Mom Test this"* and paste your interview questions. It marks them like homework: which ones will get you polite lies, and what to ask instead. After the call, paste your notes and it separates real signal from people being nice.

Free to copy, use and share.

[![How to pass the Mom Test: 1. Add the skill. 2. Say "Mom Test this". 3. Get your card.](docs/how-to-use.png)](docs/example-card.png)

*Click the image to see a full example card.*

## The 3 rules it marks against

| Rule | Flags that break it |
|---|---|
| **1. Talk about their life, not your idea** | Compliment bait · Pitching |
| **2. Ask about specific past actions, not hypothetical futures** | Hypothetical · Price guess · Generic · Wishlist |
| **3. Listen more than you talk** | Leading |

## How to use it

### 1. Add the skill

**Claude (web or desktop app)**
1. Download this repo (green **Code** button → **Download ZIP**) and unzip it.
2. Zip up just the `mom-test-interviews` folder.
3. In Claude, open **Settings**, find **Skills** and upload the zip.

**Claude Code:** copy the `mom-test-interviews` folder into `~/.claude/skills/`.

### 2. Before the call: check your questions

> **"Mom Test this.** 1. Would you use an app that chases late invoices for you? 2. How much would you pay for it?…"

You get a score, a card with your 3 worst questions rewritten, and every question marked.

<img src="docs/example-card.png" alt="Example card: 2 of 9 interview questions passed, with the three worst crossed out and rewritten" width="420">

### 3. After the call: check your notes

> **"Mom Test this.** Notes from Tuesday's call: loves the idea, last month a client paid 47 days late…"

You get signal and noise sorted, a verdict, whether they committed to anything, and 3 questions to ask next time.

<img src="docs/example-notes-card.png" alt="Example card: 3 of 8 lines of interview notes are real signal, with no commitment yet" width="420">

*The examples are made up. Where Claude can't draw the card, you get the same thing as text.*

## What's inside

```
mom-test-interviews/
├── SKILL.md                     ← how the skill thinks
├── assets/
│   └── card-template.html       ← the red pen card
└── references/
    ├── question-flags.md        ← the 7 flags, with rewrites
    ├── reading-notes.md         ← signal, noise and commitment
    └── before-you-interview.md  ← a short checklist
```

## All credit to Rob Fitzpatrick

This skill is built on ***The Mom Test: How to talk to customers & learn if your business is a good idea when everyone is lying to you*** by Rob Fitzpatrick, an entrepreneur who also wrote *The Workshop Survival Guide* and *Write Useful Books*.

The skill marks your homework. The book teaches you how to have the conversation. **Buy the book:** 📕 [momtestbook.com](https://www.momtestbook.com/)

## Credits and copyright

The Mom Test and its 3 rules are **Rob Fitzpatrick's**. All writing, the 7 flag names and the card design here are original. No text is copied from the book, and the cards' closing lines are ours, not his quotes. This project isn't affiliated with or endorsed by Rob Fitzpatrick.

© 2026 George Pohl. Free to copy, use and share under the [MIT licence](LICENSE).

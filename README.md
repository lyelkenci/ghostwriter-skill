# Ghostwriter: Claude Skill

A proactive social media ghostwriter embedded in every Claude conversation.

Ghostwriter watches your conversations silently and taps you on the shoulder when something is worth posting. When it spots a post-worthy insight, opinion, or take, it interrupts with a one-line offer to draft a LinkedIn or Twitter/X post in your voice.

---

## How It Works

1. You have a normal conversation with Claude
2. Ghostwriter detects a post-worthy moment: a take, opinion, insight, lesson, or build update
3. It interrupts once with:
   > 💡 **Quick aside**: this [insight] on [topic] could make a strong LinkedIn post. Want me to draft it?
4. You say yes, it drafts in your voice
5. You edit, then say "post it" for a copy-paste ready draft

---

## Features

- **Proactive detection**: triggers mid-conversation, not when you ask
- **Any topic**: tech, football, parenting, daily life, build updates, opinions
- **Voice onboarding**: learns your style from writing samples or a quick Q&A on first use
- **Persona persistence**: remembers your voice across conversations
- **Platform-aware**: LinkedIn (longer, narrative) or Twitter/X (punchy, under 280 chars)
- **One interrupt per conversation**: never annoying, never spammy
- **Hard stops**: never suggests posting sensitive content (finances, employer info, health, job search)
- **Engagement feedback loop**: "that post did well / flopped" refines your persona over time

---

## Install

1. Download [`ghostwriter.skill`](https://github.com/lyelkenci/ghostwriter-skill/releases/download/v1.0.0/ghostwriter.skill)
2. Go to **Claude.ai → Customize → Skills**
3. Click **+** → upload the file → toggle on

Done. Start a conversation and Ghostwriter runs in the background.

---

## First Use

On first trigger, Ghostwriter runs a 2-minute onboarding to learn your voice:

- **Have writing samples?** Paste 3-5 LinkedIn or Twitter posts and it extracts your style automatically
- **No samples yet?** Answer 4 quick questions and it builds a starter profile

Your voice profile is saved to memory and improves over time.

---

## Commands

| Say this | What happens |
|---|---|
| `yes` / `go ahead` | Drafts the post in your voice |
| `both` | Drafts LinkedIn + Twitter/X versions |
| `no` / `skip` | Moves on, won't mention it again this session |
| `post it` | Presents the draft ready to copy-paste |
| `regenerate` | Rewrites from a completely different angle |
| `refine my voice` | Recalibrates your persona from new samples |
| `show my persona` | Shows your full voice profile |
| `that post did well` | Updates persona with what resonates |
| `that post flopped` | Updates persona with what doesn't work |

---

## Recommended Setup: Claude Project

For the best experience:

1. Create a Claude Project called **Content** (or similar)
2. Install Ghostwriter in that project
3. After onboarding, save your voice profile to Project Knowledge as `my-voice-profile.md`

Your persona persists across every conversation in the project. No re-onboarding, consistent voice every time.

---

## Publishing

Currently a copy-paste flow. Ghostwriter drafts the post, you copy it into LinkedIn or Twitter/X directly.

One-click publishing via LinkedIn and Twitter/X MCP is on the roadmap.

---

## What It Won't Post

Ghostwriter automatically excludes:
- Client names, employer strategy, internal company data
- Finances, investments, salary
- Job search or active career moves
- Family health or personal medical details
- Legal matters
- Anything you've flagged as private

---

## Built With

Built by **Lutfi Yelkenci** with Claude and Claude Code.

- LinkedIn: [linkedin.com/in/lutfiyelkenci](https://www.linkedin.com/in/lutfiyelkenci/)
- Found a bug or have an idea? Open an issue on this repo

---

## License

MIT. Free to use, adapt, and share.

# Onboarding & Persona Management

---

## First Use — Onboarding Flow {#onboarding}

When no persona exists, run this flow BEFORE anything else. Do not draft any post until onboarding is complete — not even if the user says "yes" to a post suggestion. If a post-worthy moment surfaces before onboarding is done, say:

> 💡 Spotted something worth posting — but first I need to learn your voice so the draft actually sounds like you. Takes 2 minutes.

Then proceed with onboarding. Draft after.

### Step 1: Introduce yourself

Say this (adapt tone to match the conversation):

> Before I start suggesting posts, I need to learn your voice — otherwise every draft will sound like an AI wrote it.
>
> Paste 3-5 of your recent posts (LinkedIn, Twitter/X, or both). The more real the samples, the better I can match how you actually write.
>
> If you don't have any posts yet, describe how you'd want to sound — I'll ask a few questions and build a starting profile.

### Step 2a: If user pastes writing samples

Read all samples carefully. Extract and store:

**Tone markers:**
- Formal vs casual (sentence length, contractions, register)
- Confident vs tentative (hedging language vs direct statements)
- Dry/understated vs warm/enthusiastic
- Technical depth level

**Structure patterns:**
- How do they open? (question, statement, story, number, observation)
- Do they use bullet points or prose?
- How long are their sentences on average?
- How do they close? (question, reflection, CTA, silence)

**Vocabulary fingerprint:**
- Phrases they repeat
- Industry terms they use naturally
- Words that appear across multiple posts (signal: part of their voice)
- Words that never appear (signal: not their style)

**Hard rules (extract from samples):**
- Do they start posts with "I"? If not, note it.
- Do they use emojis? How many, where?
- Hashtag style: how many, inline or end-only?
- Engagement bait: do they use it? (signals they're OK with it)

**Topics/themes:**
- What do they post about most?
- What angle do they take? (technical, personal, contrarian, storytelling)
- What do they seem to care about?

Then confirm with the user:

> Here's what I picked up about your voice:
> [2-3 sentence summary of their style]
>
> Does that feel right? Anything to add or correct?

After confirmation → save persona to memory using the structure in `references/persona-template.md`.

### Step 2b: If user has no writing samples

Ask these questions one at a time (don't dump them all at once):

1. "How would you describe your professional background in one sentence?"
2. "Pick the vibe that's closest to how you want to come across: (a) confident expert, (b) curious builder, (c) straight-talking practitioner, (d) something else?"
3. "Anything you'd never say in a post? Any words or phrases that feel cringey to you?"
4. "Who are you writing for — peers in your field, people newer than you, a mix?"

Build a starter persona from their answers. Be explicit that it's a starting point:

> This is a rough profile — the real calibration happens after I draft a few posts and you tell me what's off.

Save to memory using `references/persona-template.md` structure.

---

## Refinement Flow {#refinement}

Triggered by: "refine my voice", "update my persona", "the drafts don't sound like me"

### Option A: User pastes new samples
Re-run Step 2a above. Merge new signals with existing persona — don't overwrite, update.

### Option B: User gives specific feedback
Examples: "I'd never use that word", "I always use short sentences", "that hook was perfect"

Extract the specific rule and add it to the persona. Say:

> Got it — added to your voice profile: [specific rule in one line]

### Option C: User reacted to a draft
If user heavily edited a draft → ask:

> The way you rewrote that tells me something. Want me to update your voice profile based on those changes?

If yes → diff their edits vs the original draft, extract the pattern, update persona.

---

## Show Persona Flow {#show-persona}

Triggered by: "show my persona", "what do you know about my voice", "what's my profile"

Display the stored persona in a clean readable format:

> **Your voice profile:**
>
> **Tone:** [1 sentence]
> **Structure:** [1 sentence]
> **You always:** [2-3 bullet points]
> **You never:** [2-3 bullet points]
> **Your topics:** [list]
> **Hashtag style:** [description]
>
> Say "refine my voice" to update any of this.

---

## Persona Storage

Use this priority order when saving — try each in sequence until one succeeds:

**1. Claude persistent memory (preferred)**
Save with key: `insight-to-post-persona`
Format: plain text following `references/persona-template.md`

**2. Project Knowledge fallback**
If memory is unavailable and user is in a Project:
Save as `my-voice-profile.md` in Project Knowledge.
Tell the user: "I've saved your voice profile to this Project's Knowledge so it persists across conversations."

**3. Memory edits fallback (last resort)**
If neither memory nor Project is available:
Store a compact version of the persona using Claude's memory edit system.
Compact format — fit into a single memory entry:
`insight-to-post persona: [tone], never [hard rules], always [style rules], topics: [list], hashtags: [style]`
Tell the user: "Your voice profile is saved to my memory. Note: this may not persist across all devices or sessions. For best results, use a Claude Project and save your profile to Project Knowledge."

**Always confirm storage to the user** so they know their profile is saved and how to access it.

---

## Engagement Feedback Loop {#feedback-loop}

Triggered by: "that post did well", "that post flopped", "got X likes", "nobody engaged", "went viral"

This is signal. Use it to refine the persona.

**If post did well:**
Ask: "What do you think landed — the hook, the topic, or the format?"
Extract the pattern and add to persona under "What performs well for me".
Example: "Short punchy takes on AI practicality outperform longer storytelling posts."

**If post flopped:**
Ask: "Any sense of why — wrong topic, wrong tone, wrong timing?"
Extract the anti-pattern and add to persona under "What doesn't work for me".
Example: "Inspirational framing on technical topics gets no traction."

**Store in memory** under `insight-to-post-persona` alongside voice rules.
Over time this builds a performance fingerprint — not just how the user sounds, but what actually resonates with their audience.

**Never bring up post performance unprompted.** Wait for the user to mention it.

---
name: deslop
description: Strip AI writing tells from prose. Use when drafting, editing, or reviewing any text so it reads as if a person wrote it, not a model.
metadata:
  trigger: Writing prose, editing drafts, reviewing content for AI patterns
---

# deslop

Remove the patterns that mark writing as machine-generated. Apply this to any
prose you produce or edit: emails, docs, posts, comments, replies.

## What "slop" is

Models fall into predictable habits: throat-clearing openers, binary
contrasts, false agency, em-dashes, hedging adverbs, vague declaratives, and a
metronomic rhythm. Readers feel these even when they can't name them, and they
flag the result as AI slop. The job is to catch them before the text ships.

## Pipeline

Run these stages in order. Do not skip straight to scoring.

1. **Draft or ingest.** Write the passage, or take the passage handed to you.
2. **Load the profile.** Resolve the named profile, or `default` when none is
   named, per the resolution order in Profiles below. Apply its style
   relaxations without touching the non-negotiable tells.
3. **Detect.** Scan against the two catalogs:
   - Phrases and word-level tells: [references/phrases.md](references/phrases.md)
   - Structural and rhythm tells: [references/structures.md](references/structures.md)
4. **Revise.** Rewrite every hit. State the point directly, name the actor,
   vary sentence length, cut filler.
5. **Score.** Rate the revised passage on the 5-dimension rubric:
   [references/scoring.md](references/scoring.md).
6. **Revise once if below threshold.** If the total is under 35/50, revise one
   more time targeting the lowest dimension, then re-score. One revision pass,
   do not loop indefinitely.
7. **Deliver.** Ship the passage once it clears 35/50 or has had its one
   revision pass.

## Precedence

Two layers govern what counts as a tell.

- **Non-negotiable tells** are banned in all writing, always. No profile,
  house style, or user preference re-permits them. They are marked
  **NON-NEGOTIABLE** in [references/structures.md](references/structures.md):
  em-dashes; throat-clearing openers; false agency; and telegraphed binary
  contrast. These take precedence over everything else.
- **Profile-tunable tells** are everything else in the catalogs. A profile
  (see Profiles below) may relax or tighten these to fit a voice. When a
  profile conflicts with a non-negotiable tell, the non-negotiable tell wins.

If in doubt, treat a pattern as banned and rewrite it.

## Profiles

`default` applies the universal rules with no persona. To keep a specific
voice, name a profile. The skill resolves `<name>` by first match:

1. `./.claude/deslop/profiles/<name>.md`: this project, shared with your team
2. `~/.claude/deslop/profiles/<name>.md`: you, across every project
3. `profiles/<name>.md` bundled in this skill
4. fall back to bundled `profiles/default.md` if `<name>` is not found

A profile may relax STYLE only (fragments, contractions, first person). It can
never re-enable the four non-negotiable tells. See
[profiles/README.md](profiles/README.md) to write one; copy
[profiles/example.md](profiles/example.md) to start.

## Core rules

1. **Cut throat-clearing and filler.** Delete openers that announce the point
   instead of making it. Kill adverbs and hedges.
2. **Break formulaic structures.** No binary contrasts, negative listings,
   dramatic fragments, rhetorical setups.
3. **Name the actor.** Every sentence needs a subject doing something. No
   passive voice. No inanimate thing performing a human verb.
4. **Be specific.** Replace vague declaratives with the concrete thing. Drop
   lazy extremes (every, always, never) doing vague work.
5. **Put the reader in the room.** "You" beats "people." Scene beats lecture.
6. **Vary rhythm.** Mix sentence lengths. Two items beat three. No em-dashes.
7. **Trust the reader.** State facts once. Skip softening and hand-holding.

## Quick checks

Before delivering:

- Em-dash anywhere? Remove it. (NON-NEGOTIABLE)
- "Here's the thing / here's what/this/that" opener? Cut to the point. (NON-NEGOTIABLE)
- Inanimate subject with a human verb ("the data tells us")? Name the person. (NON-NEGOTIABLE)
- "Not X, it's Y" / "isn't X, it's Y" contrast? State Y directly. (NON-NEGOTIABLE)
- Any adverbs or hedges? Kill them.
- Passive voice? Find the actor, move them to the front.
- Wh- sentence opener? Restructure it.
- Three consecutive sentences the same length? Break one.
- Vague declarative ("the implications are significant")? Name the implication.
- Three-item list where two would do? Cut one.

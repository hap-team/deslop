# Profiles

A profile is the voice layer over the base deslop rules. It can relax or
tighten the STYLE tells to fit a voice. It can never re-permit the four
non-negotiable tells (em-dashes, throat-clearing openers, false agency,
telegraphed "not X, it's Y"). See `../SKILL.md` for the precedence rules.

## How to add a profile

1. Copy `example.md` to `<name>.md`.
2. Fill the **Voice** section with the persona: cadence, stake, point of view.
3. List any **style-only** relaxations. Be explicit about each one and why.
4. Keep the **Guardrail** block verbatim. The four non-negotiable tells stay
   banned no matter what the voice wants.

## Where profiles live

The skill resolves `<name>` by first match:

1. `./.claude/deslop/profiles/<name>.md`: this project, shared with your team
2. `~/.claude/deslop/profiles/<name>.md`: you, across every project
3. `profiles/<name>.md` bundled in this skill
4. fall back to bundled `profiles/default.md` if `<name>` is not found

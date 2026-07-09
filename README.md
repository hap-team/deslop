# deslop

A portable agent skill that strips AI writing tells from your prose. Run it on
a draft and it reads like a person wrote it, not a model. Works in Claude Code,
Codex, and any agent that loads skills.

> Keywords: anti-slop, anti ai slop, ai slop, humanize ai text, ai writing
> tells, remove em-dashes, claude-code, codex, claude-skill, plugin.

## The problem

AI-assisted writing has a texture. The same openers, binary contrasts,
em-dashes, hedging adverbs, and a flat metronomic rhythm. Readers distrust it
before they can say why. Users flag it as AI slop.

deslop catches those patterns and rewrites them. It works from a plain-text
ruleset you can read and change, so nothing about it is a black box.

## What it does

1. Detects phrase-level and structural tells against two catalogs.
2. Rewrites each hit: states the point, names the actor, varies the rhythm.
3. Scores the result on five dimensions and revises once if it falls short.

Four tells stay banned no matter what: em-dashes, throat-clearing openers,
false agency ("the data tells us"), and the telegraphed "not X, it's Y"
reversal.

## Install

**Claude Code:**

    /plugin marketplace add hap-team/deslop
    /plugin install deslop@hap-team

Then run it on any draft:

    /deslop:deslop

**Codex and other agents:** clone the repo and load the `skills/deslop` skill,
or invoke it by name once the plugin is installed. The ruleset is plain
Markdown, so any agent that reads skills can apply it.

## Voice profiles

The default profile applies the universal rules with no persona. To keep your
own voice, write a profile once and pass its name:

    /deslop:deslop myvoice

deslop looks for `myvoice.md` in three places, first match wins:

1. `./.claude/deslop/profiles/`: this project, shared with your team
2. `~/.claude/deslop/profiles/`: you, across every project
3. the profiles bundled in the plugin
4. fall back to the bundled default profile if the named profile is not found

Copy `skills/deslop/profiles/example.md` to start. A profile can loosen style,
allow fragments, contractions, first person, but it can never switch the four
banned tells back on.

## What it is not

deslop improves writing. It does not help you beat AI-detection tools, and it
will not launder machine text past a plagiarism check. Point it at prose you
want to read better.

## License

MIT. Built by [hap.team](https://github.com/hap-team), generalized from a tool
we run on hifi.fan.

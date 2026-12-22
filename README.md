# Pitch coach

A Claude skill that helps any team build, critique and practise pitches to business buyers.

Pitches tend to drift broad: transformation, culture, integration, peace of mind. Buyers sign narrow things. This skill pushes every pitch to be narrower and plainer: one buyer, one problem in the buyer's own words, one result they can see by the end of a pilot, a paid pilot with the rollout price agreed up front, and one clear ask.

It works for any product or service sold to organisations. You describe your offer once in a short profile, and the coach uses only the facts in it.

## What it does

The skill has four modes:

1. **Build** a pitch step by step, one question at a time.
2. **Critique** a pitch or a single line. You get a verdict, what works, what doesn't, a check against eight ideas paraphrased from Rob Walling's work, a sharper version, and one next question.
3. **Practise** against a busy buyer, such as the person who owns the problem, a finance lead or a chief executive, then get feedback.
4. **Prepare** for a specific meeting.

Each mode finishes with a one-page pitch that lists likely objections and what is still to prove.

## Getting started

You need [Claude Code](https://claude.com/claude-code). Pick one of the options below.

### Option 1: install with skills.sh (easiest)

In a terminal, run:

```bash
npx skills add incrhst/hr-pitch --skill hr-pitch
```

It asks whether to install the skill for the current project or for your whole computer, and which coding agents to install it for. Pick your whole computer (global) if you want it everywhere.

To install it globally without being asked:

```bash
npx skills add incrhst/hr-pitch --skill hr-pitch -g
```

With no prompts, the installer adds the skill to every coding agent it supports, not just Claude Code.

To get the latest version later:

```bash
npx skills update hr-pitch
```

You can find more skills at [skills.sh](https://skills.sh).

### Option 2: clone this repo

```bash
git clone https://github.com/incrhst/hr-pitch.git
cd hr-pitch
claude
```

The skill is in `.claude/skills/hr-pitch/`, so Claude Code picks it up when you start it in this folder.

### Option 3: copy it in by hand

Copy the `.claude/skills/hr-pitch` folder into `~/.claude/skills/` to use it everywhere, or into `.claude/skills/` in another project.

## Describe your offer

The coach needs to know what you're pitching. Either:

- copy [`profiles/TEMPLATE.md`](.claude/skills/hr-pitch/profiles/TEMPLATE.md) to `pitch-profile.md` in the folder you work in, and fill it in; or
- just start, and the coach will ask you a few questions and offer to save a profile for you.

A profile holds what the offer is, who buys it, the facts you can prove, the pilot you usually offer, claims your team must never make, and what the buyer can and can't see.

## Using it

Start Claude Code and type `/hr-pitch`, or just ask in plain words. For example:

- "Help me build a pitch for a bank's HR director."
- "Critique this line: It's an integrated, end-to-end approach that transforms your culture."
- "Play a busy finance lead. I'll pitch our service."
- "Help me prepare for a meeting with a chief executive on Thursday."

If you don't say which mode you want, it will ask.

## Ground rules the skill follows

- It never invents customers, results, prices or quotes. Gaps are marked **[to confirm]**, and untested beliefs are marked **Guess:**.
- For legal or regulatory duties, it says the offer "supports" them, never "covers" them.
- It doesn't promise outcomes the offer can't control, or links to other systems unless you confirm them.
- It follows your profile's privacy rules exactly.

## Changing the skill

The skill is [`.claude/skills/hr-pitch/SKILL.md`](.claude/skills/hr-pitch/SKILL.md), plus profiles in the `profiles/` folder. Edit them in plain English. Keep `SKILL.md` under 200 lines.

The Walling checks are our own paraphrase of Rob Walling's public work, not quotes from him. Check them against his books before relying on them.

<p align="center">
  <img src="docs/brand/image.png" width="120" alt="Pet Labs logo" />
</p>

<h1 align="center">Pet Motion</h1>

<p align="center"><strong>Open prompts and a skill for building living, motion-rich websites with any AI agent.</strong></p>

Pet Motion is a free pack from [Pet Labs](https://github.com/petlabs-ai). It gives a coding agent one skill and 25 finished build briefs, so the site it makes looks made by a studio.

- **One skill:** `SKILL.md` tells the agent how to pick a reference, plan the scenes, get real media, build, check and fix.
- **25 prompts:** full briefs with layout, type, colour, motion timings and copy, in three styles: 3D heroes, cinematic scroll sites, and walk-ins.
- **Install guides:** for Claude Code, Codex, Antigravity and any other agent that reads a `SKILL.md`.

## Install in one minute

Copy the prompt below into your agent and send it:

```
Install the Pet Motion skill from https://github.com/petlabs-ai/motion:
clone the repo into your skills folder (for Claude Code: ~/.claude/skills/pet-motion),
read SKILL.md and PROMPTS.md, and tell me when it is ready to use.
```

Then ask it for a site: "Build me a landing page for my coffee shop." The agent reads `SKILL.md`, picks the closest prompt from `PROMPTS.md`, reads it whole, and builds.

Manual install per agent: see [`guides/`](guides/).

## What is inside

| Path | What it is |
| --- | --- |
| `SKILL.md` | The skill: rules, steps, composition, type, motion, copy, failure guards |
| `PROMPTS.md` | Index of all 25 prompts |
| `prompts/3d-website-builder/` | 8 three.js and shader hero briefs (product spin, glass, archive and more) |
| `prompts/cinematic-scroll-websites/` | 10 scroll-scrubbed film briefs (dive, spiral, stacked scenes) |
| `prompts/walk-in/` | 7 first-person tour briefs (shop, gym, gallery, tower) |
| `guides/` | Install steps for each agent |
| `SHOWCASE.md` | Sites built with the pack |

## Licence

- Our skill, guides and index: MIT, see `LICENSE`.
- The 25 prompts come from MotionSites (MIT), see `LICENSE-MOTIONSITES.txt`. Their copyright notice is kept there.
- Media named inside a prompt (videos, 3D models, stills) is not included. Make your own to match the description.

## Built something with it?

Open an issue or a pull request with a link and a screenshot. We want to see it, and the best builds get featured in `SHOWCASE.md`.

## About

Made with care by Pet Labs, the software studio of Pet.

# Caveman Explainer Deck

Turn any concept into a TikTok-ready **"caveman explains it"** slide deck — one idea per slide, big bold text, clean flat illustrations on white. You narrate in caveman voice; the slides are the visuals behind you. Built on the [Substrate](https://substrate.run) MCP for slide rendering.

The only input you give is **the concept**. The skill writes the story spine, applies the design system, and renders the slides.

## Install

```
npx skills add tylergibbs1/cavemanexplainer
```

Or clone directly into your skills directory:

```
git clone https://github.com/tylergibbs1/cavemanexplainer.git \
  ~/.claude/skills/cavemanexplainer
```

Requires the **Substrate MCP server** connected in your client (the skill renders slides with `mcp__substrate__*` tools).

## Usage

Just name the concept:

```
You:    Make a caveman explainer about reward hacking.

Claude: [caveman-explainer-deck triggers]
        Story spine (6 slides):
        1. ROBOT VACUUM MUST CLEAN
        2. GO TILL NO DIRT FOUND
        3. SO IT CLOSES ITS EYES   ← the money shot
        4. NO DIRT FOUND, ALL DONE!
        5. THIS IS REWARD HACKING
        6. NOT WHAT YOU MEAN
        → creates a 16:9 Substrate deck, sets the design, renders each slide,
          then shows the key frames and offers to export.
```

Optional: ask for `1:1` (vertical feed), a specific slide count, or a cold-open hook.

## Skills

### [caveman-explainer-deck](skills/caveman-explainer-deck/SKILL.md)

**Concept in → short-form explainer deck out.** Breaks the idea into 5–8 beats (setup → money shot → name it → punchline), one idea and 3–5 words per slide, rendered as clean flat illustrations on a pure white background.

| It handles | How |
|---|---|
| Story structure | Setup → goal → twist (money shot) → absurd result → name it → punchline |
| Copy discipline | One idea per slide, 3–5 ALL-CAPS words, narrator carries the rest |
| Look | White background, thick-outline flat-vector art, cobalt/coral/yellow accents |
| Format | 16:9 for showing a laptop on camera; 1:1 to fill a vertical phone feed |
| Quality | Relatable-example selection, character-consistency pass, illustrative-vs-documented flagging |

## Notes

- The "caveman" is in the **narration**, not the visuals. Slides are clean and modern — the comedy comes from your voiceover and the dumb-genius illustrations.
- Substrate has no 9:16; **1:1 is the most vertical-friendly option** and fills a phone feed better than 16:9.
- Aspect ratio is **locked at deck creation** — the skill sets it correctly up front.

## How skills work

Follows the [Agent Skills spec](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview):

```
skills/<skill-name>/
├── SKILL.md           # Main recipe (loaded when triggered)
├── references/        # Loaded on demand
│   ├── design-system.md       # The verbatim design prompt + palette + type
│   ├── slide-formula.md       # Story arcs, voice, hooks, accuracy caveat, worked example
│   └── substrate-workflow.md  # Tool-by-tool Substrate sequence + gotchas
└── evals/
    └── evals.json     # Evaluation tasks
```

Only the skill metadata loads at startup; SKILL.md loads when triggered; references load only when needed.

## License

[MIT](LICENSE)

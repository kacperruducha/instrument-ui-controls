# instrument-ui-controls

A [Claude skill](https://docs.claude.com/en/docs/claude-code/skills) for choosing and reviewing the controls of music instrument interfaces: knobs, sliders and faders, buttons, switches, keys, pitch and mod wheels, pads, joysticks and XY pads.

It does two things:

- **Design**: you describe the parameters of a new synth, sampler, drum machine or effect, and it proposes a control for each one, with the reasoning and alternatives.
- **Review**: you point it at an instrument in progress (code, screenshot, Figma frame) and it returns what works, a table of findings with priorities, the top three changes and open questions.

The core idea: **a control follows from the nature of the parameter, not from looks.** Is it continuous or a few named states? Does it have a neutral middle? Is it a gesture that springs back, or a setting that stays? Is it touched while playing or set once? Once that is clear, the control family follows, and the visual style is a separate decision.

## What's inside

```
SKILL.md                        when it triggers, the parameter profile, the decision table,
                                the design and review workflows and output formats
references/families.md          the eight control families: axes, physical types, digital patterns,
                                interaction models, pitfalls
references/web-implementation.md  building them in a browser: Pointer Events, ARIA, Web Audio, Web MIDI
references/sources.md           where the facts come from
evals/                          test cases (prompts and what a good answer contains)
```

Claude reads `SKILL.md` when the task matches, and opens the reference files only when it needs them.

## Install

**Claude Code** (all your projects):

```bash
git clone https://github.com/kacperruducha/instrument-ui-controls ~/.claude/skills/instrument-ui-controls
```

For one project only, clone it into `.claude/skills/instrument-ui-controls` inside that project.

**Claude apps** (claude.ai, desktop): download the repository as a ZIP and upload it in Settings → Capabilities → Skills.

Then just ask, for example:

- "I'm building a granular sampler for phones, which control should each parameter get?"
- "Review the controls of my synth in `index.html`."
- "Knob or slider for filter cutoff on a phone?"

## Background

The taxonomy comes from a visual research board on physical and digital controls (photos from Wikimedia Commons under free licences, with authors and sources), made while building browser instruments with Web Audio. The skill is the text version for the model; the board is for people: [UI Controls for instruments (FigJam)](https://www.figma.com/board/iCCXifBTuOeCeGoCG3J8jd/UI-Controls-for-instruments).

## Tests

`evals/` holds three test cases in the format read by `claude plugin eval`. To run them with and without the skill (real, billed model runs):

```bash
claude plugin eval . --allow-tools Write,Edit,Bash --scaffold
```

## Licence

MIT, see `LICENSE`. Sources are listed in `references/sources.md`.

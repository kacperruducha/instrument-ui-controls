---
name: instrument-ui-controls
description: Choose and review the controls of a music instrument interface (knobs, sliders and faders, buttons, switches, keys, pitch and mod wheels, pads, joysticks and XY pads). Use it when designing a new web or software instrument, synth, drum machine, sequencer, effect or MIDI controller UI, when adding or changing a control ("knob or slider?", "how do I show the waveform choice?", "what should pitch bend look like on a phone?"), and when asked to evaluate, audit or critique the controls of an instrument in progress, even if the user only shares a screenshot, a Figma frame or code and asks whether the panel makes sense.
---

# Instrument UI controls

This skill helps pick the right control for each parameter of a music instrument, and review the controls of an instrument someone is already building. It works from a taxonomy of eight control families (knob, slider, button, switch, keys, wheel, pad, joystick), each described by the same few axes, with notes on how to build them in a browser.

The core idea: **a control is chosen by the nature of the parameter, not by looks.** First describe what the parameter is (how many states, whether it has a neutral middle, whether it springs back, how often it is touched while playing). Then the control family follows almost by itself, and style (skeuomorphic, flat, hardware-like) is a second, separate decision.

## Match the depth to the question

A quick question ("knob or slider for cutoff?") deserves a quick answer: the recommendation, the one or two reasons that decide it, and the main alternative, in a few short paragraphs. Do the profiling below in your head and show only what decides the case. Use the full workflows and output formats (Mode A, Mode B) when the user asks to design a set of controls or to review an instrument.

## Step 1: profile each parameter

For every parameter, answer these questions. In a design or a review, write the answers down (a short table is fine): they are the reasoning the user needs to see, and they make the recommendation checkable.

1. **Continuous or discrete?** A smooth range (cutoff, volume) or a few named states (waveform, octave, filter type)? Count the states. Two states is an on/off; 3–8 named states is a choice; more than ~12 ordered steps behaves like a continuous value with snapping.
2. **Unipolar or bipolar?** Does it run from zero to max, or does it have a neutral middle with minus and plus around it (pan, pitch bend, fine tune, EQ gain, envelope amount)?
3. **Gesture or setting?** Is it performed and released (pitch bend, a drum hit, a momentary effect) or set and left (mod depth, delay time)? Only gestures may spring back.
4. **Absolute or relative?** Does the position mean the value (a pot), or do only the movements count (endless encoder, jog, scroll)? Relative is right for endless or huge ranges, for parameters shared with presets or MIDI recall, and for scrolling lists.
5. **Does force matter?** Velocity, pressure or aftertouch (keys, pads), or is it purely on/off?
6. **How many dimensions move together?** One value, or two that are played together (cutoff + resonance, a 4-source mix)?
7. **Range and curve.** Linear or logarithmic (frequency, time and gain usually want an exponential curve)? Is fine precision needed in part of the range?
8. **When is it touched?** Constantly while playing, occasionally, or set once (calibration, settings)? Performance controls deserve big targets and prime positions; set-and-forget ones can be small or hidden.
9. **Where does it run?** Mouse (hover, fine drags, wheel), touch (no hover, fat fingers, multitouch), computer keyboard (focus and arrows), external MIDI hardware (the control may mirror a physical one).

## Step 2: map the profile to a control

| Parameter profile | First choice | Good alternatives | Avoid, and why |
|---|---|---|---|
| One continuous value, set-and-forget, many of them | Knob with a value arc | Small slider; dot knob with a number | A bare pointer knob: it doesn't show how much range is left |
| One continuous value, part of a group whose shape matters (envelope, EQ bands, drawbars) | Bank of sliders / faders | Knobs in a row | Knobs, when the visual "shape" of the group is the information |
| Continuous with a neutral middle | Bipolar knob or slider (fill from the centre, centre detent) | Number box with ± | A unipolar fill: it hides where zero is |
| 2 states, effect is immediate | Switch / lit toggle button | Checkbox (only if a Save confirms it) | A continuous track |
| 3–8 named, exclusive options | Segmented buttons or radio tray (lit), or a stepped knob with labels around it | Stepped slider | A continuous slider or knob without detents: the in-between positions mean nothing; a dropdown on a performance panel: the choice is hidden |
| Many options (presets, samples, scales) | List with prev / next and a display | Endless encoder + display, search | Dozens of buttons |
| An event (trigger, tap tempo, record) | Button that fires on press | Pad, if strength should matter | Firing on click release: the delay is audible |
| A hit where strength matters | Pad (velocity from position, speed or pressure) | Key | A plain button |
| Pitch | Keys (piano layout) | Isomorphic grid when every interval should look the same in every key; ribbon for continuous pitch | Separate buttons per note without a layout logic |
| Performed bend that returns | Spring-back wheel, ribbon or stick, animated back to centre | Touch strip with return | A wheel that stays where you leave it |
| Depth or amount that stays | Wheel or slider that holds its value | Knob | Spring-back |
| Two parameters played together | XY pad or joystick | Two knobs, if they are rarely moved together | Two separate sliders for a gesture that is one movement |
| Mix of four sources | Vector field (sources in the corners, bilinear weights) | Four faders | |
| Endless scrolling or fine tuning over a big range | Endless encoder / jog / wheel with a value readout | Knob with Shift for fine control | A short slider with a huge range |

When two choices are close, decide by: the rest of the instrument (consistency of the family of controls already used), the device (touch favours big buttons and sliders over small knobs), and space (knobs are the most compact continuous control).

## Mode A: designing controls

Use when the user is starting an instrument or adding a section.

1. List the parameters, grouped by the signal flow (source → shaping → effects → output; control/performance separately). Ask the user only for what you can't infer.
2. Profile each parameter (Step 1) and pick a control (Step 2).
3. Decide the visual language once for the whole instrument (skeuomorphic, flat, hardware-inspired) and keep each control family consistent: one knob style, one button style. Note where the style choice costs usability (for example, skeuomorphic image knobs scale worse) so the user can decide knowingly.
4. Specify for each control: readout (arc, fill, number, LED), default value and reset (double-click), fine mode (Shift), keyboard behaviour, touch target size, and what happens on MIDI input.
5. Layout: performance controls near the playing surface, set-and-forget ones further away, related controls framed together in signal-flow order.

Output for design:
- A table: **Parameter | Profile (short) | Control | Readout and gestures | Notes**.
- Then for any non-obvious choice: the recommended option and one or two alternatives, each with pros and cons, so the user can choose.
- Then build notes, only those that matter for this instrument (read `references/web-implementation.md` when code will be written).

## Mode B: reviewing controls

Use when an instrument exists (code, screenshot, Figma, or a live page) and the user wants to know what to improve.

1. Inventory the controls actually present: what each one sets, its control type, readout, and gestures. Read the code if available: behaviour (spring-back, pointerdown vs click, keyboard support) is often invisible in a screenshot.
2. Profile each parameter (Step 1) and compare the control it has with what the profile suggests (Step 2).
3. Sort findings:
   - **Mismatch**: the control contradicts the parameter (a 4-way choice on a continuous slider, pitch bend that doesn't return, a bipolar value drawn as unipolar).
   - **Missing feedback or access**: value not visible, no keyboard or touch support, tiny targets, state shown by colour only, sound triggered on release.
   - **Consistency**: the same kind of parameter drawn two different ways.
   - **Taste**: style choices. Mention them only if they cost usability, and say so explicitly; respect deliberate aesthetic decisions.
4. Say what already works. A review that only lists problems hides which decisions to keep.
5. While reading the code, keep an eye on bugs in how the controls drive the sound (stuck notes, a voice overwritten before it is released, values that jump and click, a control that never updates the audio). They are outside the taxonomy but they are what the player hears; list them briefly under "Other issues noticed".

Output for review:

```
## What works
- ...

## Findings
| Parameter | Now | Suggested | Why | Priority |
|---|---|---|---|---|
(Priority: High = mismatch or broken interaction, Medium = missing feedback / access / consistency, Low = polish or taste)

## Top 3 changes
1. ...

## Other issues noticed
- (bugs outside the controls themselves; omit the section if there are none)

## Questions for you
- (only decisions that depend on the user's intent)
```

Keep it concrete: name the parameter and the file or place in the UI. Recommend the smallest change that fixes the problem, and don't propose changing controls that are fine just to make them different.

## Principles behind the recommendations

These explain *why* the tables say what they say; use them to handle cases the tables don't cover.

- **The value must be visible.** A control that doesn't show its value forces the player to listen and guess. Endless encoders have no position, so they need a ring, an arc or a number; a skeuomorphic knob with only a pointer line doesn't show how far it is from the ends.
- **Discrete values deserve discrete controls.** A few named states on a continuous track invite in-between positions that mean nothing. Lit buttons, segmented trays or a stepped knob make the states countable at a glance.
- **Only gestures spring back.** Pitch bend returns because it is performed; modulation depth stays because it is a setting. Springing back a setting is as wrong as leaving a bend stuck.
- **Sound starts on press.** Instruments react on `pointerdown`, not on click (release), because latency is audible. Ordinary UI buttons (save, delete) may still act on release so the user can slide off to cancel.
- **Name what it does.** Labels name the parameter or what it moves ("→ Cutoff" on an LFO depth knob says where the modulation goes). Use units. Abbreviations are fine when they are the domain's convention and space is tight (ADSR on a compact synth), and worse when the audience is new to synths: decide by audience and space, not by rule.
- **Bipolar shows its zero.** Draw the centre, fill from it, give it a detent or a double-click reset.
- **Big targets for playing.** At least 44×44 px for touch; pads and keys bigger. Spacing matters as much as size: a finger shouldn't hit the neighbour.
- **State is not colour alone.** Position, shape, a label or a lit icon as well, for colour-blind users and bright stages.
- **Consistency beats local optimum.** If the instrument uses knobs everywhere, a lone slider needs a reason.

## Reference files

Read only what the task needs:

- `references/families.md`: the eight control families. For each: axes, physical types, digital patterns, interaction models, pitfalls. Read the section for every family you recommend or review, and the whole file when designing a full instrument.
- `references/web-implementation.md`: building the controls in a browser (Pointer Events, keyboard and ARIA, Web Audio parameter smoothing, MIDI messages, multitouch, dead zones, vector mix maths). Read before writing or reviewing code.
- `references/sources.md`: where the facts come from (design systems, accessibility patterns, manuals, forums). Use it when the user asks why, or when a claim needs backing.

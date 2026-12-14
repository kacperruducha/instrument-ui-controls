# The eight control families

Each family: what it does, the axes that tell its variants apart, physical types (what players already know from hardware), digital patterns (names used by UI libraries and plugin docs), interaction models, and pitfalls.

Contents:
1. Knob
2. Slider and fader
3. Button
4. Switch
5. Keys
6. Pitch and mod wheel (and jog, scroll wheel, ribbon)
7. Pad
8. Joystick and XY

Axes shared by all families: continuous or stepped; unipolar or bipolar; momentary or persistent; absolute or relative; digital (few states) or analogue (continuous range); force-sensitive or not; how the state is signalled (LED, ring, colour, label at the position); how the value is shown on screen (arc, fill, dot, meter, number).

---

## 1. Knob

Sets a value by rotation. The most compact continuous control.

**Axes**
- Mechanism: potentiometer (analogue, position = value), encoder (sends left/right steps, endless), rotary switch (a few fixed positions).
- Rotation: with end stops (typically 270–300°) or endless.
- Movement: smooth or stepped (detents).
- Polarity: unipolar (0 to max) or bipolar (neutral centre, often with a centre detent).
- Curve: linear or logarithmic ("audio taper").
- Indicator: line on the cap, printed scale, value arc, LED ring, number next to it.
- Gesture on screen: vertical drag, circular drag, hybrid; wheel and arrow keys.

**Physical types**
- Rotary potentiometer: absolute, end stops. Volume, cutoff, resonance.
- Rotary encoder: relative and endless, often clicky, often with a push switch.
- Encoder with LED ring (e.g. Behringer BCR2000): the knob doesn't remember the value, so the ring shows it.
- Bipolar (pan) knob: centre = zero, often a centre detent. Pan, balance, EQ ±dB.
- Rotary switch: a few fixed positions with labels. Chooses an option, not a value: waveform, octave range, source.
- Trimmer: set once with a screwdriver, hidden from the user. The UI equivalent is a calibration setting, not a panel control.
- Cap styles: pointer line on a printed scale (Clavia Nord), fluted cylinder, skirted, long "lever" caps (Moog Rogue). The cap changes grip and how readable the pointer is.

**Digital patterns**
- Arc knob: an arc fills from min to value. The most common pattern in audio plugins, because the value is read from the arc, not from a thin line.
- Bipolar knob: the arc fills from 12 o'clock to the left or right.
- Stepped / notched knob: dots or notches mark fixed positions. For discrete parameters.
- Image (skeuomorphic) knob: a drawn or photographed knob, often a filmstrip of rotation frames. Hardware feel, but scales worse and can be less readable.
- Minimal (dot) knob: circle and dot, no track. Tiny; the value comes from a number below or a tooltip while dragging.
- Endless ring: no end stops, lit dots show the value. For relative or very large ranges.

**Interaction models**
- Vertical drag (up = more): widely considered the most comfortable, because it needs no circular movement.
- Circular drag: looks intuitive, but is tiring and confusing near the centre.
- Hybrid: right/up increases, left/down decreases.
- Wheel and arrow keys: precise steps without dragging; good for accessibility.
- Conventions: double-click resets to default; Shift while dragging = fine (slower) movement.

**Pitfalls**
- A pointer-only knob doesn't show the remaining range: add an arc or a number.
- A stepped parameter on a smooth knob: snap to positions and label them.
- Very large ranges on a 270° knob need an exponential curve or fine mode.

---

## 2. Slider and fader

Sets a value by moving a handle along a track. Shows the whole range, and works well in groups where the pattern of positions is itself information.

**Axes**
- Mechanism: slide potentiometer (analogue), digital fader (position sensor, often motorised), slide switch (fixed positions).
- Throw: short or long (mixers use about 45, 60 or 100 mm; longer = finer).
- Orientation: vertical (channel fader, drawbar) or horizontal (crossfader, player volume).
- Movement: smooth or stepped (Hammond drawbars have 9 positions, 0–8).
- Polarity: unipolar or bipolar (turntable pitch: centre = nominal speed).
- Curve: linear or logarithmic.
- Motor: passive, or motorised (moves itself to a recalled position).
- Indicator: scale beside the track, LED, level meter, number.
- Gestures: drag the handle, click the track, arrows and Home/End, touch.

**Physical types**
- Channel fader with a dB scale; crossfader in DJ mixers (mixes two sources).
- Slide pot (the bare part).
- Motorised fader (e.g. Behringer X32): position follows recall.
- Pitch slider (Technics SL-1200): bipolar, LED at centre.
- Drawbars (Hammond): each sets one harmonic's level in 9 steps; together they are the sound's recipe.
- Slide switch: 2–3 positions, chooses a mode, not a value.
- Fader cap: ridged for the finger; a light behind it often shows state.

**Digital patterns**
- Filled slider: track fills from min to value, thumb shows position. Default for volume and progress.
- Vertical fader with meter: mixer-like, scale, rectangular cap, level meter beside it.
- Range slider: two thumbs set min and max; the thumbs must not cross.
- Stepped slider: snaps to labelled values. When only some values matter.
- Bipolar slider: fill grows from the centre.
- Multi-slider (bank): many vertical sliders whose height pattern is the information: graphic EQ, drawbars, envelopes.

**Interaction models**
- Dragging the thumb is the basic gesture; long ranges need steps, keyboard or a fine mode for precision.
- Clicking the track jumps there, or moves one step towards it.
- Keyboard (W3C ARIA slider pattern): arrows = 1 step, Home/End = ends, PageUp/PageDown = big step.
- A native `<input type="range">` gives keyboard and touch for free; a custom `role="slider"` only when two thumbs or a non-linear scale are needed.
- Conventions: double-click resets; Shift = fine.

**Pitfalls**
- A discrete choice on a continuous track (see the decision table in SKILL.md).
- A short slider for a huge range without a curve.
- Touch targets thinner than ~44 px across the track.

---

## 3. Button

Triggers an action by pressing.

**Axes**
- Action: momentary (returns on release) or latching (stays pressed; the next press releases it).
- Travel and feel: clear click (tact, mechanical), short travel, or none (membrane, capacitive).
- Force: a plain button knows only on and off. Velocity belongs to pads.
- State signalling: LED in or beside the button, or none.
- Size and shape: from tiny PCB buttons to ~22 mm panel buttons, big mushroom heads and footswitches.
- Colour meaning: in industry red = stop or fault, green = start. Colour carries information.
- Protection: guards against accidental presses; emergency stops latch and need a deliberate release.
- In UI: hierarchy (primary, secondary, tertiary), label or icon, states (rest, hover, pressed, focus, disabled, loading).

**Physical types**
- Tact switch (6×6 mm, PCB), arcade buttons (deep, survive hard hits; used in DIY effect controllers), emergency stop (mushroom, latches), illuminated panel button (light shows state, momentary or latching), membrane keypad (sealed, little feel), footswitch (hands stay free; usually latching on guitar effects).

**Digital patterns**
- Filled / primary: one main action per view.
- Outlined / secondary: important but not main (Cancel next to Save).
- Text / ghost: lowest hierarchy, helper actions and dense lists.
- Icon button: saves space; only for recognisable symbols, with an accessible label.
- Toggle button: two persistent states shown by colour or frame (Mute, Solo). The digital latching button; `aria-pressed`.
- Segmented group: joined buttons, one active. Works as a single choice (list or grid view, waveform).

**Interaction and rules**
- One primary button per view; when everything shouts, nothing is important.
- Labels: short, ideally a verb ("Save").
- Trigger moment: ordinary buttons act on release (you can slide off to cancel); instrument buttons and pads act on press, because the delay is audible.
- Touch target at least 44×44 px, visible focus, spacing between neighbours.

**Pitfalls**
- Sound or note triggered on `click`.
- Toggle state shown by colour alone.
- Several "primary-looking" buttons competing on one panel.

---

## 4. Switch

Sets one of a few persistent states and keeps it (usually on/off).

**Axes**
- Poles and throws: SPST (one circuit on/off), SPDT (one circuit, two outputs), DPDT (two circuits at once).
- Positions: two (ON–OFF) or three (ON–OFF–ON, centre off).
- Persistence: maintained (stays) or momentary (springs back; written in brackets, e.g. ON-(ON)).
- Motion: toggle lever, rocker, slide, rotary, key, DIP bank.
- Protection: cover, lock or key against accidental change.
- Rating: what current and voltage it carries (mains vs a synth signal).
- Signalling: labels at each position, pilot LED, backlight.
- The border with buttons is fuzzy: a push-push button is an SPST switch.

**Physical types**
- Toggle lever (visible from afar), labelled toggles (both positions named: ON/OFF, TAPE/RADIO; it selects a mode, so both positions need names), toggles with a pilot LED (OFF / STANDBY / ON on an amp), rocker (bigger target), DIP switches (configuration bits, set once).

**Digital patterns**
- Switch (pill toggle): two states, immediate effect.
- Checkbox: a choice that usually takes effect after confirming a form; allows multiple selections.
- Indeterminate checkbox: only some sub-options are selected. Switches have no such state.
- Radio buttons: mutually exclusive options, all visible, so the choice is deliberate.
- Three-position: off / auto / on; usually a segmented group or a slider with detents.
- Image lever (skeuomorphic): hardware feel and a big target, but takes more space than a pill.

**Which one (NN/g, Helsinki Design System, Apple HIG)**
- Immediate effect: switch. Needs Save to apply: checkbox.
- One of several: radio. Many at once: checkboxes. Nested options and mixed state: checkbox, not switch.
- The label names the setting ("Notifications"), not the action; avoid double negatives ("Disable no sound").
- Web: a native checkbox styled as a switch, or a custom control with `role="switch"` and `aria-checked`. The state must be readable without colour (thumb position, check mark or text).

---

## 5. Keys

Choose pitch by pressing one of many elements in a row or grid.

**Axes**
- Count: 25, 37, 49, 61, 76 or 88 keys: how many octaves you reach without shifting.
- Action: weighted hammer action (graded heavier in the bass), semi-weighted, or light synth action.
- Sensitivity: velocity, aftertouch (pressure after the strike), or none.
- Key size: full, mini, narrow.
- Layout: chromatic piano (7 white + 5 black per octave), isomorphic grid, or a continuous surface.
- Hands and feet: organs have several manuals and a pedalboard.
- A computer key is a momentary switch: pressed or not, no velocity.
- In UI: virtual keys, velocity from the gesture, computer keyboard mapping, scale highlighting, piano roll.

**Physical types**
- Piano keys (velocity from the hammer), hammer mechanism (imitated by weighted keybeds), MIDI controller keybed (light keys plus pads, knobs, faders; sends notes and velocity only), Hammond manuals (usually no velocity; volume by drawbars and expression pedal), manuals + pedalboard, continuous keys (ROLI Seaboard, MPE: side movement and pressure change pitch and timbre per note), isomorphic grid (LinnStrument: an interval has the same shape in every key), mechanical computer key (on/off only, poor for dynamic playing).

**Digital patterns**
- Piano keyboard: instantly recognisable, cramped on small screens.
- Velocity from click position: closer to the front edge = louder (mouse has no force).
- Piano roll: pitch vertically, time horizontally, a note is a rectangle.
- QWERTY as keys: the home row plays white keys, the row above black; about 1.5 octaves, so octave shift keys are needed.
- Scale highlight: notes of the chosen scale marked, roots stronger; fewer wrong notes for beginners.
- Isomorphic grid: the same shape is the same interval in every key (e.g. fourths, like a guitar).

**Build notes**
- Note on at `pointerdown`; note off at `pointerup`, `pointerleave` and `pointercancel`.
- Glissando: when the key under the pointer changes, release the old note and start the new one.
- Black keys sit above white keys and are narrower: hit-test black keys first.
- Velocity: from position on the key, from movement speed, from `PointerEvent.pressure` when the device reports it, or fixed.
- Computer keyboard: ignore `event.repeat` and map by `event.code`, so QWERTY / QWERTZ / AZERTY layouts don't break the musical keyboard.
- Multitouch: a chord is several pointers; track each `pointerId` separately.
- Accessibility: note names on the keys and visible focus, not colour alone.

---

## 6. Pitch and mod wheel (jog, scroll wheel, ribbon)

A wheel sets a value by thumb or hand rotation. In instruments usually a pair: pitch bend and modulation.

**Axes**
- Return: spring-loaded to centre (pitch) or free (modulation stays).
- Centre: a centre detent gives a tactile zero.
- Range: short and limited (synth wheels) or endless (jog, scroll wheel, encoder).
- Placement: wheel protruding from the panel (thumb), flat jog platter, scroll wheel between mouse buttons.
- Sensor: potentiometer (value), incremental encoder (steps), capacitive (touch).
- Resolution: pitch bend is its own 14-bit MIDI message (16384 values, centre 8192); the mod wheel usually sends CC1 (7 bits, 0–127). Default bend range ±2 semitones, usually adjustable.
- Polarity: pitch is bipolar, modulation unipolar.
- Related: ribbon and pitch stick do the same job without a wheel; jogs can be mechanical, capacitive or a motorised platter.

**Physical types**
- Pitch + mod pair (Korg Z1: bend springs back, mod stays), budget controller wheels labelled MIN / MAX (M-Audio Keystation), lit wheels (Moog: easier to find on a dark stage), wheels as part of an instrument's character (Oberheim OB-12), inside a wheel (a potentiometer plus a return spring), jog wheel (Sony BVE-600: REVERSE / FORWARD, frame by frame), scroll wheel (endless incremental encoder, often clickable), click wheel (iPod: circular scrolling plus segment buttons).

**Digital patterns**
- Spring-back pitch wheel: vertical track with a marked centre, returns to zero on release. Bipolar.
- Mod wheel (hold): vertical track filled from the bottom, stays put, because depth is a setting.
- Virtual jog ring: endless circle, incremental angle; scrubbing and fine adjustment.
- Touch strip / ribbon: finger position is the value; on lift it returns or stays. Good on phones, where there is no room for a wheel.
- Click wheel: ring with a centre button; many functions in a small area.
- Scroll list: moved by wheel or swipe, position shown by the scrollbar.

**Build notes**
- Spring-back: on `pointerup`, animate to the centre over tens to a few hundred milliseconds instead of jumping; mark the centre clearly.
- Pitch bend in Web Audio: drive the oscillators' `detune` in cents (100 cents = 1 semitone; ±200 = the default ±2 semitones).
- Modulation: the wheel sets an effect depth (e.g. LFO amount) and stays.
- Smooth changes with `setTargetAtTime` to avoid zipper noise during fast drags.
- Two wheels at once = two pointers (separate `pointerId`).
- Show range and unit (±2 st).

---

## 7. Pad

A large flat button to hit or press with fingers, sticks or a foot, usually velocity-sensitive. For drums, samples, clips.

**Axes**
- Sensor: force (FSR, resistance changes with pressure; rubber controller pads), piezo (detects a hit; drum pads), mixed (one detects, one measures), or a plain contact with no sensitivity.
- Sensitivity: velocity, aftertouch (sometimes position-dependent), or none.
- Surface: rubber or silicone, mesh head, hard plastic, smooth touch surface.
- Layout: 4×4 (16 pads, the MPC classic), 8×8, single large pads, or an XY touch field.
- Lighting: none, single colour, RGB. Colour can carry meaning (clip state, scale root, bank).
- Played by: fingers, sticks, foot (kick pad).
- Function: trigger drums and samples, launch clips, play notes in a grid, enter sequencer steps.
- A pad is a button with a big surface and force sensitivity.

**Physical types**
- Rubber 4×4 (Akai MPC), lit pads (NI Maschine: the active pad is brighter), 8×8 grid (Novation Launchpad: clips and samples, light shows state), RGB grid (Ableton Push: colour means scale roots or clip state), sampling pads for sticks (Roland SPD-S), electronic drum kits, kick pad (same sensor idea at foot scale), XY touch pad (Korg Kaoss Pad: two axes at once, LED trail).

**Digital patterns**
- 4×4 pad grid: big targets, clear pressed state.
- Velocity pads: brightness or a bar shows how hard it was hit; velocity computed from the gesture.
- Step sequencer grid: each cell is a step (usually a 16th); a lit cell plays when the playhead reaches it.
- XY pad: one field, two parameters; good for filters and effects.
- State colours: empty, loaded, playing, queued (clip launchers).
- Pressure pad: rings grow with pressure; pressure can modulate the sound (aftertouch).

**Build notes**
- Sound starts at `pointerdown`.
- Velocity: from the touch position, movement speed, `PointerEvent.pressure` when available, or fixed.
- Multitouch: fast rhythms and chords are several fingers; track each `pointerId`.
- Samples: decode once (`decodeAudioData`), play with a new `AudioBufferSourceNode` per hit (they are one-shot).
- Sequencer: schedule steps ahead on `audioContext.currentTime`; `setTimeout` alone doesn't keep time.
- Show state by colour and shape (rest, pressed, active, muted) plus a short flash on hit.
- Leave gaps so a finger doesn't hit the neighbour. A big target matters more than a dense grid.

---

## 8. Joystick and XY

A stick moved in any direction gives two values at once: X and Y.

**Axes**
- Axes: two, or more (twist, throttle, click).
- Signal: digital (4 or 8 directions, no amount) or analogue (smooth direction and amount).
- Sensor: potentiometers (wear and drift), Hall effect (contactless, less wear), microswitches (clicky arcade sticks), force sensor (pointing stick).
- Return: spring to centre, or holds position in some uses.
- Range: free circle, or a gate (4 or 8 directions).
- Grip: ball or bat top, handle with buttons, thumb cap, tiny pointing nub.
- Dead zone: a small area around the centre that is ignored, so jitter or drift don't move the value; usually configurable.
- Uses: games, vehicles, synths (two parameters with one hand, vector mixing), laptop pointer.

**Physical types**
- Digital stick (Atari 2600: four contacts, direction only), arcade stick (8-way gate, microswitches), analogue flight stick (SideWinder), potentiometer mechanism (Korg Poly-61: pots read X and Y and drift as they wear), synth joystick with corners A–D (Korg Wavestate: mixes four sources or layers), the first vector joystick (Sequential Prophet VS, 1986), pointing stick (reacts to pressure, barely moves), gamepad thumbsticks plus D-pad.

**Digital patterns**
- Fixed virtual stick: base in a fixed place; value = direction and distance from centre; the thumb hides part of the screen.
- Floating stick: the base appears where you touch; no need to hit a fixed point; comfortable on phones.
- D-pad: 4 or 8 directions, no amount; switches, not values.
- Dead zone: a small circle where movement is ignored; outside it the signal rises from zero.
- Vector field: four sources in the corners, the handle sets their mix; one field replaces four volume sliders (Prophet VS).
- 8-way snap: direction rounded to one of eight, like an arcade stick on a touch screen.

**Build notes**
- Position relative to the centre: clamp the vector (dx, dy) to the radius and normalise both axes to −1…1.
- Dead zone: below the threshold (typically a few to about fifteen percent of the radius) return 0 and rescale the rest, so there is no jump when leaving it.
- Animate the return to centre on `pointerup`; offer a hold variant when the parameter should stay.
- `setPointerCapture` so the stick follows the finger outside its own area.
- The thumb covers the screen: place the stick in a corner, give the knob strong contrast and free space around it.
- Vector mix weights (bilinear, sum to 1): A = (1−x)(1−y), B = x(1−y), C = (1−x)y, D = xy, with x and y in 0…1.
- The Gamepad API reports axes in −1…1, but the dead zone is yours to add.

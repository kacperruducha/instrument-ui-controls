# Building instrument controls in the browser

Cross-cutting notes for implementing or reviewing controls in HTML, CSS and JavaScript with the Web Audio and Web MIDI APIs. Family-specific notes are in `families.md`.

## Pointer input

- Use Pointer Events (`pointerdown`, `pointermove`, `pointerup`, `pointercancel`): one code path for mouse, pen and touch.
- Call `element.setPointerCapture(e.pointerId)` on `pointerdown` for knobs, sliders, wheels and sticks, so a drag keeps working when the pointer leaves the control.
- Set `touch-action: none` on draggable controls so the page doesn't scroll or zoom while playing.
- Track every active `pointerId` separately: chords on keys, two wheels, several pads at once.
- Trigger sound on `pointerdown`, never on `click` (which fires on release).
- Release notes on `pointerup`, `pointercancel` and, for keys played by sliding, when the pointer leaves the key.

## Knob and slider gestures

- Vertical drag: value change proportional to vertical movement (e.g. full range over ~200 px); Shift divides the speed (fine mode).
- Wheel: one notch = one step; accumulate small trackpad deltas up to a threshold so a trackpad doesn't jump.
- Double-click resets to the default value.
- Map through a curve for frequency, time and gain (exponential), and show the real value (Hz, ms, dB), not the 0–1 position.
- Show the value while dragging (a readout or tooltip), and keep the arc or fill in sync.

## Keyboard and accessibility

- Prefer native elements: `<input type="range">` (keyboard and touch for free), `<button>`, `<input type="checkbox">`, radio groups.
- When drawing a custom control, keep a hidden or overlaid native input as the source of truth, or implement the ARIA pattern fully:
  - slider: `role="slider"`, `aria-valuemin/max/now`, `aria-valuetext` with units ("440 Hz"), arrows = step, Home/End = ends, PageUp/PageDown = big step;
  - switch: `role="switch"` + `aria-checked`; toggle button: `aria-pressed`;
  - one-of-several: `role="radiogroup"` with `role="radio"` items, arrows move the selection.
- Visible focus for keyboard users. Showing focus only after keyboard use (`:focus-visible`) avoids rings after mouse drags.
- Touch targets at least 44×44 px; hit areas can be bigger than the drawn control.
- Never encode state in colour alone: add position, shape, an icon or text.
- When the computer keyboard plays notes, keep arrow keys and Tab working for the controls, and document which keys play.

## Computer keyboard as a musical keyboard

- Map by `event.code` (physical key), not `event.key`, so QWERTY, QWERTZ and AZERTY all work.
- Ignore `event.repeat`.
- Release all notes on `blur` / `visibilitychange`, otherwise a note sticks when the window loses focus.
- Watch modifier combinations: Shift may change `event.key` (`;` → `:`), but `event.code` stays the same.

## Web Audio parameter changes

- Start audio only after a user gesture (`audioContext.resume()`).
- Change parameters with `param.setTargetAtTime(value, ctx.currentTime, 0.01–0.05)` to avoid clicks and zipper noise during drags.
- Schedule timed events (sequencers, arpeggiators) ahead on `audioContext.currentTime`, with a short look-ahead loop; `setTimeout` alone drifts.
- Pitch bend: drive the `detune` AudioParam of every oscillator of a voice (cents; 100 = one semitone).
- One-shot sources: `AudioBufferSourceNode` and `OscillatorNode` can start only once; create a new one per note or hit.

## Web MIDI

- Note on `0x90` (velocity 0 = note off), note off `0x80`.
- Pitch bend `0xE0`: 14 bits from two data bytes (`lsb + (msb << 7)`), centre 8192.
- Mod wheel: CC1 (`0xB0`, controller 1), 0–127.
- Endless encoders often send relative values (e.g. 1 = +1, 127 = −1; conventions vary by device), so MIDI learn must know whether a control is absolute or relative.
- When a value arrives from MIDI, move the on-screen control too (one source of truth for the parameter).

## Springs, dead zones and vector mixes

- Spring back: animate to centre over roughly 50–300 ms after release (e.g. an exponential approach per animation frame), not an instant jump.
- Dead zone (sticks, XY): if the distance from centre is below the threshold, output 0; above it, rescale `(d − dz) / (1 − dz)` so the output starts at 0 at the edge of the dead zone.
- Vector mix of four corners with x, y in 0…1: A = (1−x)(1−y), B = x(1−y), C = (1−x)y, D = xy (weights sum to 1).

## Rendering

- Draw knobs and arcs with SVG or canvas so they scale; image-strip (filmstrip) knobs need several resolutions.
- Keep the visual state derived from the parameter value, never the other way round, so presets, MIDI and undo all update the UI.

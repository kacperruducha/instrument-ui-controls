# Sources

The taxonomy was researched for a visual board of physical and digital controls (photos from Wikimedia Commons under free licences, credited on the board). These are the written sources behind the text. Claims marked "convention" in the reference files come from common practice in plugins and design systems rather than a single source.

**Knobs**
- Knob categories and shaft types: Little Bird Electronics, RS Components, Futurlec.
- Endless encoders vs potentiometers: MIDIbox forum (forum.midibox.org, thread on endless rotary potentiometers).
- Bipolar knobs and knob styles in UI: plugin-builder-docs-public.pages.dev/widgets/knob; Native Instruments, Massive X manual (Control Elements).
- Vertical, circular and hybrid drag: linux-audio-dev mailing list (June 2004); AudioKit Controls (GitHub); SuperCollider Knob documentation.

**Sliders and faders**
- Slider types, linear and audio tapers, motorised faders, crossfader: SparkFun (Slide Pot, Motorized); Core Electronics; etechnophiles.com (linear potentiometer types).
- Slider pattern and keyboard: W3C ARIA Authoring Practices, Slider Pattern (w3.org/WAI/ARIA/apg/patterns/slider).
- Stepped and range sliders, accessibility: Evinced knowledge base; Syncfusion; Bugcrowd design system; setproduct.com (Slider UI design).

**Buttons**
- Momentary, latching, tact, illuminated and emergency buttons: zbotic.in (push button types); Core Electronics; Schmersal (emergency stop); DigiKey (mechanical buttons and switches).
- Button types and states in UI: SAP Fiori (button usage); Toyota DX Playbook (buttons); babich.biz (Button UX design: types and states); Nathan Curtis (Buttons in design systems).

**Switches**
- Switch types, poles and throws, momentary and maintained: TE Connectivity (switch attributes); DigiKey (What You Need to Know About Switches); Same Sky (Fundamentals of Switches); electronicsclub.info (Switches).
- Switch vs checkbox vs radio: Nielsen Norman Group (Toggle switch guidelines); Helsinki Design System (Checkboxes, radio buttons or toggles?); Apple Human Interface Guidelines (Toggles); Cieden (The art of toggle UI).

**Keys**
- Keyboard actions, velocity, aftertouch: Sweetwater (Keyboard actions explained); Novation (MIDI controllers); vi-control.net (semi-weighted or hammer action).
- Virtual keys and piano roll: FL Studio (touch controllers); MuseScore (variable velocity on the virtual piano keyboard); Reason (on-screen piano keys); Logic Pro and GarageBand (piano roll).

**Wheels**
- Pitch bend, modulation, spring return, centre detent, ±2 semitones, 14 bits: Wikipedia (Pitch wheel); synthesizers.com (Q181W); Cycling ’74 forum; Moog forum (spring return); M-Audio and Akai documentation.
- Jog wheels: Wikipedia (Jog dial); Digital DJ Tips (Know your jogwheels); DJ Gear 2K (jog wheel types).

**Pads**
- Pad sensors (FSR, piezo, mixed) and sensitivity: Wikipedia (DrumKAT, MalletKAT); MIDIbox forum (MPC-style drum pads); Hackaday (DIY USB MIDI controller, MPC style); synth-diy mailing list; product pages of IK Multimedia iRig Pads, Arturia BeatStep, Keith McMillen BopPad.
- Step grids and drums in the browser: web drum machine projects (js-808, drumhaus); Tone.js tutorial (Creating a step sequencer); Chalmers master's thesis on rhythm layouts in touch interfaces.

**Joysticks**
- Sensors (potentiometer, Hall, microswitch), drift and dead zone: SlashGear (Hall effect joysticks); DigiKey and APEM (Hall effect joysticks); RS Components (industrial joysticks).
- Vector synthesis: Wikipedia (Vector synthesis); MusicRadar (How to use vector synthesis in the Prophet-VS); Arturia (Prophet-VS V); Korg Wavestation and Yamaha SY22 descriptions.

**Web platform**
- Pointer Events, `setPointerCapture`, `PointerEvent.pressure`, Gamepad API, `AudioBufferSourceNode`, `AudioContext.currentTime`, `AudioParam.setTargetAtTime`: MDN Web Docs.
- Touch target size (44×44 px): Apple Human Interface Guidelines; WCAG 2.5.5 Target Size.

The same material as a visual board with photos: https://www.figma.com/board/iCCXifBTuOeCeGoCG3J8jd/UI-Controls-for-instruments

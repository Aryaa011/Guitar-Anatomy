# 🎸 Instrument Anatomy — Electric Guitar

> An interactive 3D exploded-view experience of a Fender Stratocaster.  
> Click any component to freeze the animation and learn exactly what it does.

## What It Does

| Action | Result |
|--------|--------|
| Page loads | Guitar appears assembled, rotating slowly in studio lighting |
| Click **Explode** | 6.5 second slow-motion explosion — 120 parts drift apart |
| **Tap any part** | Animation freezes · Info panel slides in with material, role, and "what happens without it" |
| Close panel | Animation resumes if mid-explode |
| Click **Assemble** | 5 second reassembly — parts flow back together |
| Click **Music Off** | Generative guitar arpeggio starts (Em → Am → C → G) with reverb |
| Drag / pinch | Orbit camera freely around the guitar at any time |

---

## Features

### Phase 1 — Core 3D
- Photorealistic GLB model (Fender Stratocaster, 120 separate meshes)
- 3-point studio lighting: warm key, cool fill, orange rim
- ACESFilmic tone mapping + PCF soft shadows
- Custom orbit controls — mouse drag, scroll zoom, touch pinch, touch drag
- Auto-spin idle rotation
- Built-in `Break Apart` animation (26 channels, 10.79s clip)
- Correct animation timing: assembled at `t=8.75s`, exploded at `t=4.0s`
- Progress ring showing explosion/assembly %
- Animated loading screen with progress bar
- Geometry cloned on load to prevent read-only buffer errors

### Phase 2 — Interaction + Info + Music
- **Raycaster click detection** on all 120 meshes → maps to 16 logical part groups
- **Animation freeze** on click — resumes on panel close
- **Info panel** (desktop: right slide · mobile: bottom sheet)
  - Part category tag
  - Part name
  - Material description
  - Role / function
  - Red warning box: "Remove this part → ..."
- **Swipe down** to dismiss panel on mobile
- **Backdrop tap** to close panel on desktop
- **Generative background music** via Web Audio API
  - Karplus-Strong string synthesis (real physics)
  - Em → Am → C → G chord arpeggio
  - Low E drone oscillator at 41.2Hz
  - Convolution reverb (procedural impulse response)
  - Slight tempo variation for human feel
  - Smooth fade in/out on toggle
- **Full mobile responsive**
  - Bottom sheet panel with drag handle
  - 44px minimum tap targets
  - Pinch-to-zoom
  - Panel doesn't block orbit when closed

---

## Part Groups (16 Clickable Sections)

| Group | What You Learn |
|-------|---------------|
| Tonewood Body | Alder resonance, how wood defines sustain |
| Maple Neck | C-shape profile, truss rod, scale length |
| Fret Wire + Markers | Equal temperament, how fretting raises pitch |
| String Set | Wound vs plain steel, gauge sizes |
| Single-Coil Pickups | Electromagnetic induction, Alnico V magnets |
| Tuning Machines | 18:1 gear ratio, why it matters |
| Bridge + Saddles | Intonation, action height, string anchoring |
| Tremolo Arm | Pitch dive mechanics, spring tension |
| Cavity Covers | EMI shielding, electronics protection |
| Pickguard | Scratch protection, pickup mounting assembly |
| Volume + Tone Knobs | 250kΩ pots, capacitor tone rolloff |
| Output Jack | Switchcraft 1/4" signal routing |
| Strap Buttons | Balance mechanics while standing |
| Mounting Screws | Neck joint vibration transfer |
| Fret Position Markers | Octave markers, position reference |

---

## Tech Stack

```
Three.js r128        CDN — 3D engine, scene, camera, renderer
GLTFLoader           CDN — loads .glb model format
Web Audio API        Built-in — all sound synthesis (zero audio files)
Vanilla JS           No framework
Vanilla CSS          No preprocessor
```

Zero npm. Zero build step. Zero backend.

---

## Sound Engine

All audio is synthesised mathematically — no audio files anywhere in the project.

### Karplus-Strong String Synthesis
```
1. Fill N samples with white noise (N = sampleRate / frequency)
2. Run feedback loop: data[i] = 0.495 * (data[i-N] + data[i-N+1])
3. Result: a physically accurate decaying pluck sound
```

### Chord Progression
```
Em  [82.41, 123.47, 164.81, 196.00, 246.94, 329.63] Hz
Am  [110.0, 146.83, 220.00, 261.63, 329.63, 440.00] Hz
C   [130.81, 164.81, 196.00, 261.63, 329.63, 392.00] Hz
G   [98.00, 123.47, 196.00, 246.94, 293.66, 392.00] Hz
```

### Arpeggio Pattern
```
String order: [0, 2, 1, 2, 0, 2, 1, 2]
Tempo: 72 BPM ± 4 BPM (varies per beat for human feel)
Chord changes: every 8 beats
```

---

## Animation Timeline

```
t = 0.00s  ─── (nothing, no keyframes)
t = 4.00s  ─── EXPLODED STATE (parts fully spread)
t = 8.75s  ─── ASSEMBLED STATE (guitar intact) ◄── loaded here
t = 10.79s ─── end of clip
```

```js
// Explode: play backward from assembled → exploded
animAction.timeScale = -(4.75 / 6.5);  // slow, dramatic
animAction.time = 8.75;

// Assemble: play forward from exploded → assembled
animAction.timeScale = (4.75 / 5.0);
animAction.time = 4.0;
```

---

## File Structure

```
instrument-anatomy/
├── instrument-anatomy-phase2.html   ← entire app, self-contained (42MB)
└── README.md
```

The GLB model (31.9MB, compressed from original 52MB) is base64-encoded and embedded directly in the HTML. No external files needed at runtime except the Three.js CDN scripts.

---

## Running Locally

https://app.netlify.com/projects/guitaranatomy



## Phase Roadmap

- [x] **Phase 1** — Core 3D: model, lighting, orbit, explode/assemble animation
- [x] **Phase 2** — Interaction: click detection, info panel, background music, mobile
- [ ] **Phase 3** — Polish: floating labels, hover glow, ambient studio audio, easter egg strum, share screenshot


---

## Credits

- **3D Model** — Electric Guitar Animated Exploded View ( CC license)
- **3D Engine** — [Three.js](https://threejs.org) r128
- **Sound Synthesis** — Karplus-Strong algorithm (1983, Kevin Karplus & Alex Strong)


---

*Built with zero frameworks, zero build tools, and one HTML file.*

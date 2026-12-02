# Frontend Design Lab

Interactive browser craft studies exploring custom Three.js rendering, Web Audio DSP, translucent optics, and tactile 3D hardware controls without frameworks or bundlers.

**[Open the live gallery](https://supplefrog.github.io/frontend-design-lab/)**

## Studies

### [Sondara (`outputs/field-audio/`)](outputs/field-audio/index.html#editor)
A translucent field-audio fragment workstation that synthesizes a 30-second stereo recording in-browser and drives a live WebGL ribbon visualizer from real-time FFT spectral data.
- Web Audio API synthetic field recording + selection playback
- Custom Three.js luminous ribbon renderer (`ribbon-renderer.js`)
- Dithered translucent glass surface and `localStorage` excerpt persistence (`audio-core.js`)

### [Mindlatch (`outputs/mindlatch-maintained/`)](outputs/mindlatch-maintained/index.html#capture)
A physical thought-capture, connection-pairing, and replay console built with interactive Three.js hardware controls, procedural clouds, and unit-tested pointer physics.
- 180° grooved chrome lever, analog mode dial, and tactile play wheel rendered at 3× canvas scale with 2× supersampling and tent filtering (`controls-3d.js`)
- Fitted glass status strip with switchable lab-pink and butter-yellow backgrounds (`outputs/mindlatch-strip-study/` preserves the focused strip study)
- Procedural cloud backdrop (`clouds.js`) and versioned `localStorage` note graph (`notes-core.js`)

## Run locally

No dependency installation is required; Three.js r180 is vendored under `outputs/consistency/components/vendor/`.

```sh
python -m http.server 8784
```

Open `http://localhost:8784/`.

## Tests

Requires Node.js (tested on Node 24):

```sh
node --test work/field-audio/*.test.mjs work/mindlatch/*.test.mjs
```

Covers audio selection transport, storage persistence/migration, undo semantics, and physical dial pointer direction/detent math (`18` tests).

## Notices

See [THIRD-PARTY.md](THIRD-PARTY.md) for vendored Three.js r180 licensing and asset scope.

# ARIS Construct

A scroll-driven 3D website for a made-up steel-frame construction company, built with Three.js. One HTML file, no build step.

- A tower crane lifts the I-beam out of the ARIS logo as you scroll.
- A branded truck drives along while project cards slide sideways underneath, then the camera flies through its container.
- A time-lapse builds a 15-storey tower over 640 days, with a day counter and phase progress.
- A floor picker lets you choose any of the 15 levels and read its plan.

The brand, projects and figures are invented for this demo.

## Run it

Serve the folder with any static server, for example:

```bash
python3 -m http.server 5310
```

Then open http://127.0.0.1:5310.

## Credits

- [Three.js](https://threejs.org) r128, loaded from cdnjs.
- Fonts are self-hosted in `fonts/`: Big Shoulders Display and Atkinson Hyperlegible, both under the SIL Open Font License 1.1.

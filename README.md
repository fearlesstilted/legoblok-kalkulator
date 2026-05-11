# Kalkulator bloczków Legoblok

> Single-file concrete masonry block estimator with real-time 3D preview.  
> Built for a concrete products manufacturer in Poland.

---

## What it does

- Calculates optimal block combinations (240/180/160/120/90/80/60/40 cm) for **Prosta / L / U / Boksy** wall layouts
- Real-time **Three.js 3D model** — rotate, zoom, hover for block info
- Weight, transport runs (27t trucks), volume (m³ for Boksy)
- **Print-ready PDF summary** — A4, branded layout, auto-generated
- Contact modal with WhatsApp + email builder

## Stack

```
Three.js r128 + OrbitControls   3D visualization
Vanilla JS                      wizard, math engine, PDF layout
Barlow + DM Sans + DM Mono      typography
```

Zero dependencies beyond Three.js. No build step — single HTML file.

## Deploy

Drop three files into any web directory:

```
index.html
logo.png      ← your logo
logo.webp     ← watermark for 3D canvas
```

## Config

All business constants at the top of `index.html`:

```js
const CFG = {
  TRUCK_T:          27,   // truck payload (t)
  CONCRETE_DENSITY: 2.4,  // t/m³ — volume back-calculation
  STEP_ANIM_DELAY:  420,  // ms before auto-selecting first result
  COUNTUP_MS:       700,  // count-up animation duration
};
```

---

Built by [fearlesstilted](https://github.com/fearlesstilted)

<p align="center"><img src="assets/banner.svg" alt="Reverie" width="100%"></p>

<p align="center"><img src="assets/demo.gif" alt="Letters forming a heart, then bursting into the word LOVE" width="720"></p>

<h3 align="center">Drop a photo. Press Enter. Watch it come alive.</h3>

## The journey of a digit

```mermaid
flowchart LR
  A[Scattered] --> B[Beating heart] --> C[Burst] --> D[Your portrait] --> E[Ripples to your touch]
```

## What it does

| | |
|---|---|
| 🫀 **Heart intro** | Digits gather into a glowing heart before bursting into the image |
| 🔢 **Three styles** | Digits, your own letters, or stardust |
| ✍️ **Words only** | No photo? The particles spell your text |
| 🖱️ **Alive** | Particles part around the cursor and ripple on tap |
| 🎬 **Reel ready** | Records a 10-second vertical video in supported browsers |
| 🔒 **Private** | Your photo is processed in your browser and never uploaded |

## Run it

Download the repo and open `index.html` in Chrome. There is nothing to install or build.

**Live demo with GitHub Pages:** go to *Settings → Pages → Deploy from a branch → main / root*.

## Controls

| Action | Result |
|---|---|
| `Enter` | Start |
| Move mouse | Show the menu, push particles |
| Click or tap | Ripple |
| `Esc` | Back to the start card |

<details>
<summary><b>How it works</b></summary>

The image is sampled into a grid, sharpened, and turned into one particle per cell. A raw WebGL vertex shader moves tens of thousands of them on the GPU, and each draws a character from a glyph texture. No frameworks or libraries. The font comes from Google Fonts, with a system fallback.

</details>

<details>
<summary><b>Tips for the best portrait</b></summary>

Use a sharp close-up with soft light and a dark background. Only use photos you have the right to share.

</details>

## License

The code is under the [MIT License](LICENSE). The background artwork embedded in `index.html` is not covered by it.

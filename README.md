# Flowers — Procedural WebGL Point-Lines

A collection of **7 standalone, single-file WebGL floral animations**, rendered entirely from hundreds of thousands of procedurally generated 3D points and gossamer lines.

Built with native HTML5, CSS3, JavaScript, and WebGL — no external libraries, frameworks, or build steps required.

![Lily preview](preview.png)

## The Collection

Each flower lives in its own self-contained HTML file with a built-in top-left navigation bar to switch seamlessly between scenes:

| # | Flower | File | Highlights |
| - | ------ | ---- | ---------- |
| 1 | **Lily** | `lily.html` | 6-petal crimson-and-pink spotted lilies, protruding stamens, ribbed bud, and a drooping wilted bloom |
| 2 | **Violets** | `violet.html` | Botanical 5-petal asymmetrical *Viola* blooms with golden-white eyes, dark nectar-guide whiskers, and heart-shaped leaves |
| 3 | **Bleeding Heart** | `bleeding-heart.html` | Arching rose-tinted stems lined with puffy 3D heart-shaped blooms, protruding white-and-crimson teardrops, and fern-like foliage |
| 4 | **Blue Himalayan Poppy** | `poppy.html` | Meadow stand of crinkled sky-blue *Meconopsis* saucer petals, golden-orange stamen crowns, and amber-bristled stems and buds |
| 5 | **Japanese Cherry Blossom** | `cherry-blossom.html` | Weeping *Shidarezakura* tree with cascading curtains of 5-petal V-notched sakura blossoms, drifting petals, and a petal-strewn hill |
| 6 | **Lotus** | `lotus.html` | Sacred pink lotus with tiered boat-shaped veined petals, pitted chartreuse seed receptacle, golden stamens, and wavy umbrella leaves |
| 7 | **Wisteria** | `wisteria.html` | Arching pergola tunnel draped with pendulous tapering purple-lavender racemes of butterfly-shaped florets and pinnate spring leaves |

## How to Run

### Option 1: Open directly in a browser
Double-click any `.html` file (for example, `lily.html`) to open it in a modern browser with WebGL support.

### Option 2: Serve locally
If your browser restricts local file navigation or WebGL context options, serve the folder locally:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000/lily.html](http://localhost:8000/lily.html) in your browser and use the top-left switcher to explore all 7 flowers.

## Interactive Controls & Live Settings

| Input | Effect |
| ----- | ------ |
| **Mouse / Touch** | Gently rotates the 3D scene |
| **`Space`** | Pause / resume the animation |
| **Top-left pills** | Switch between all 7 flowers |
| **Settings button** (top-right) | Toggle the live controls panel |

Inside the **Settings** panel, you can tune each scene in real time:
- **Shimmer (`0.0x – 3.0x`)** — Adjusts grain shimmer movement and sparkle glint intensity.
- **Sway Speed (`0.0x – 3.0x`)** — Controls the organic breeze and animation speed.
- **Background Light** — Switch between pure `Black`, a flower-matched ambient glow, or `Cool White`.
- **Light Intensity (`0% – 100%`)** — Adjusts the radial background glow strength.

## Project Structure

```text
.
├── index.html
├── lily.html
├── violet.html
├── bleeding-heart.html
├── poppy.html
├── cherry-blossom.html
├── lotus.html
├── wisteria.html
├── preview.png
└── README.md
```

## Technologies Used

- **HTML5 & CSS3** — Full-screen canvas and glassmorphic live controls.
- **JavaScript** — Deterministic procedural botanical geometry generation (petals, veins, stamens, buds, stems, and foliage).
- **WebGL & GLSL** — GPU-accelerated point-cloud and line rendering with real-time vertex shader organic sway, ripple, and shimmer.

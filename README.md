# Point-Line Flowers

3D flowers drawn only with points and thin lines in raw WebGL. No libraries, no build step: every flower is one self-contained HTML file.

| Flower | File | Scene |
|---|---|---|
| Sunflower | `sunflower.html` | 3 open, 1 nodding, 1 bud |
| Rose | `rose.html` | 5 open, 1 nodding |
| Lotus | `lotus.html` | 5 open, 1 nodding, 3 lily pads |

## Controls

- Move the mouse to look around
- Press `Space` to pause

## Run locally

Open `index.html` in any modern browser, or serve the folder:

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Project structure

```
.
├── index.html       # gallery with links to every flower
├── sunflower.html
├── rose.html
├── lotus.html
└── README.md
```

## Publish on GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Open `https://<username>.github.io/<repo>/`.

## How it works

- Every petal is a parametric surface `pos(u, v)`: `u` runs along the petal, `v` across it.
- The surface is sampled into thousands of coloured points and lit with a fixed light.
- Sunflower and rose petals sit on the golden-angle spiral, so natural spiral patterns appear by themselves.
- Lotus petals are built in four rings, with petals that bulge outward and fold back at the tips.
- Stems, leaves, thorns, lily pads and stamens use the same point sampling.
- A vertex shader adds a slow breathing wobble, so nothing is a mesh.

## Tweak a flower

| What | Where |
|---|---|
| Colours | the `C` object at the top of each file |
| Petal shape | `RG` array in `lotus.html`, `addRose` in `rose.html` |
| Number and position of flowers | the `F` array in `buildScene` |
| Flower size | `Rd` inside each `F` entry |
| Which way a flower faces | `a` inside each `F` entry |
| Wobble strength | the `flow` lines in the vertex shader `VS` |
| Point size | the `uPs` value inside `loop` |

## Add the next flower

1. Copy `lotus.html` to a new file, for example `tulip.html`.
2. Change the colours in `C`, the petal parameters and the layout in `buildScene`.
3. Add one link line to `index.html`.

## Roadmap

- [x] Sunflower
- [x] Rose
- [x] Lotus
- [ ] Tulip
- [ ] Cherry blossom
- [ ] Marigold

## License

MIT

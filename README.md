# Lotus Point-Lines

A 3D lotus pond drawn only with points and thin lines in raw WebGL. No libraries, no build step: the whole thing is one self-contained `index.html`.

**Scene:** 5 open lotuses, 1 nodding lotus on a tall bristly stem, and 3 lily pads.

## Controls

- Move the mouse to look around
- Press `Space` to pause

## Run locally

Open `index.html` in any modern browser, or serve the folder:

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Publish on GitHub Pages

1. Put `index.html` and `README.md` in the root of the repo.
2. Go to **Settings → Pages**.
3. Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Open `https://<username>.github.io/<repo>/` after a minute or two.

## How it works

- Each petal is a parametric surface `pos(u, v)`: `u` runs along the petal, `v` across it.
- The surface is sampled into thousands of coloured points and lit with a soft wrap light.
- Petals are built in four rings. They start upright, bulge outward and fold back at the tips, which gives the goblet shape of a half-open lotus.
- Colour runs from cream at the base to pink at the tip.
- The seed pod, stamens, stems, bristles and lily pads use the same point sampling.
- A vertex shader adds a slow breathing wobble, so nothing is a mesh.

## Tweak it

| What | Where |
|---|---|
| Petal colours | `C` object (`base`, `mid`, `tip`) |
| Petal shape and rings | `RG` array in `addLotus` |
| Number and position of flowers | `F` array in `buildScene` |
| Flower size | `Rd` in each `F` entry |
| Which way a flower faces | `a` in each `F` entry |
| Background threads | `made < 0` in `buildScene` (use `made < 2500` to turn on) |
| Wobble strength | `flow` lines in the vertex shader `VS` |
| Point size | `uPs` value in `loop` |

## License

MIT

# Stellar streams in evolving models

An interactive 3D visualization of globular-cluster stellar streams. It compares two
host galaxies. One is a time-evolving asymmetric host with many perturbations, so its
streams are morphologically messy. The other is a static symmetric host, so its streams
stay thin and smooth. The comparison is about morphology, so both models use the same
per-stream colors.

Science context: Arora et al. 2026 (https://arxiv.org/abs/2605.16200).

## View it

The site is fully static. A browser cannot open it over `file://` because of module and
fetch restrictions, so serve it over HTTP. From the project root:

    python -m http.server 8000

Then open http://localhost:8000 in a browser.

## Controls

- Left-drag to rotate. Scroll to zoom.
- View: switch between Toggle and Side-by-side.
    - Toggle crossfades between the evolving and static models in one shared view.
    - Side-by-side shows both models at once with a single synchronized camera.
- Camera: auto-rotate, rotation speed, and reset.
- Scene: point size, disk brightness, and a subtle starfield toggle.

## Layout

    index.html          entry point
    style.css           styling
    main.js             Three.js scene, loading, and controls
    assets/mw_disk.jpg  Milky Way disk image
    data/evolving.bin   evolving-model positions, float32 (N*M, 3)
    data/static.bin     static-model positions, float32 (N*M, 3)
    data/manifest.json  point counts, bounds, seed, units

Each `.bin` is a flat little-endian float32 array of xyz positions in galactocentric
kpc, C-order. Stream `i` occupies points `[i*M, (i+1)*M)`, which lets the app color each
stream with no extra metadata.

## Embedding

Every default is overridable with a URL query parameter, so each host page can pin the
view it wants without a code change.

    <iframe src="https://YOUR-HOST/evolving-streams-viz/?embed=1"
            width="100%" height="640"
            style="border:0; background:#000;"
            allowfullscreen loading="lazy"
            title="Stellar streams in evolving models"></iframe>

### Presets

A preset is one short, stable URL to hand to a third party who pastes an iframe once and
cannot be asked to edit it later. Individual parameters still override it.

| Preset | View |
| --- | --- |
| `?embed=1` | Side-by-side with the control panel hidden, auto-rotating. Fullscreen restores the gear. |
| `?preset=press` | Single evolving pane, no overlay text, no eye button. Gear and fullscreen stay visible, and fullscreen keeps the same minimal look, so the gear is how a reader explores. Switching to a side-by-side view there brings back the pane labels. |

### Parameters

| Parameter | Values | Default | Effect |
| --- | --- | --- | --- |
| `model` | `evolving`, `static`, `both` | `both` | Which model fills the frame. `both` is side-by-side; the others are a single pane. |
| `streams` | `1`-`200` | `100` | Number of streams drawn. |
| `size` | `0.05`-`0.5` | `0.25` | Point size. |
| `disk` | `0`-`2` | `1` | Milky Way disk brightness. |
| `rotate` | `1`, `0` | `1` | Auto-rotate on load. |
| `speed` | `0.05`-`2` | `0.25` | Auto-rotate speed. |
| `text` | `1`, `0` | `1` | Title, source line, interaction hint, and credits. |
| `labels` | `on`, `off`, `side` | follows `text` | The per-pane model names. `side` shows them only in a side-by-side view, where they are the only way to tell the two models apart. |
| `gear` | `1`, `0` | `1` (`0` with `embed=1`) | The controls gear. |
| `eye` | `1`, `0` | `1` (`0` when `text=0`) | The hide-text button. It has nothing to toggle without overlay text, so it follows `text` unless set explicitly. |
| `fs` | `1`, `0` | `1` | The fullscreen button. |
| `fsmodel` | `evolving`, `static`, `both`, `keep` | `keep` | View to switch to when entering fullscreen. Exiting restores the previous view. |
| `fschrome` | `1`, `0` | `1` | Whether fullscreen restores the chrome this embed hid. `0` keeps the embed's own look at full size. |

Booleans also accept `true`/`false`, `yes`/`no`, `on`/`off`. An unparseable or
out-of-range value falls back to the default, so a typo in someone else's iframe
degrades to the standard view rather than a blank page.

The gear panel is always wired, even where it is hidden, so any embed can be promoted to
the full experience without a reload. Sliders open on the values their embed was given,
and each reset button returns to them.

One thing to watch: `text=0` hides the credits footer, and with `fschrome=0` it stays
hidden in fullscreen too, so such an embed carries no on-canvas attribution. Add
`&text=1`, or rely on the host page's caption, where credit needs to be visible.

`?export=1` is separate and unrelated to embedding: it is a headless capture hook for
the offline GIF pipeline, which lives on the `gif-export` branch.

## Credits

Visualization by Arpit Arora (https://arpitarora.space/) and Adrian Price-Whelan (https://adrian.pw).

Milky Way image credit: Stefan Payne-Wardenaar (http://stefanpw.myportfolio.com/).

Rendering uses Three.js (https://threejs.org).

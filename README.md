# skmesh-skworld-io

The static landing page for [skmesh.skworld.io](https://skmesh.skworld.io), served via GitHub Pages
directly from this repository's `index.html` and `CNAME`.

skmesh is the skstacks service for a self-hosted NetBird and WireGuard mesh with your own control
plane. The site's headline is the **HA estate links** pattern: two separate meshes joined by two
self-healing WireGuard bridges behind one NetBird HA route, measured to deliver 600 of 600 pings
while the live link was withdrawn, in both directions. See the
[smilinTux/skstacks](https://github.com/smilinTux/skstacks) repository (the optional `skmesh` role)
for the implementation this site is grounded in.

Built on [NetBird](https://github.com/netbirdio/netbird) (BSD-3-Clause, with AGPL-3.0 management,
signal and relay) and [WireGuard](https://www.wireguard.com/). "WireGuard" is a registered trademark
of Jason A. Donenfeld.

## What is on the page

| Section | Source |
|---|---|
| Failover chart (animated, hover to read any ping) | `data/failover-demo.json`, the measured drill, plotted in vanilla JS and SVG |
| Heal comparison (56.8 s vs 2.6 s) | `heal[]` in the same file |
| Topology with failure scenarios | inline SVG in `index.html` |
| Failure matrix, bonding, security model, drill | the pattern doc in skstacks |

Every number on the page comes from `data/failover-demo.json` or the pattern doc. The data uses
placeholder names (site-a, site-b, gw-a1, gw-a2, gw-b1, gw-b2) and documentation address ranges.

## Diagrams

`diagrams/skmesh.architecture.json` is the [Archify](https://github.com/tt-a1i/archify) source of the
topology diagram, built to the standalone `diagrams/skmesh.architecture.html`:

```bash
node bin/archify.mjs finalize architecture diagrams/skmesh.architecture.json \
  diagrams/skmesh.architecture.html --quality showcase
```

The built file is committed by hand (no archify CI job here): the house style forbids long
typographic dashes, so they are normalised to hyphens in the built HTML after each rebuild.

## Social image

`og.png` (1200x630) is rendered from `og.html` with headless Chrome:

```bash
python3 -m http.server 8000 &
google-chrome --headless --window-size=1200,630 --screenshot=og.png http://localhost:8000/og.html
```

## Docs viewer

`docs.html` renders `smilinTux/skstacks` at `v1/ansible/optional/skmesh/docs/*.md` live from the
GitHub Contents API, with `docs-manifest.json` as a committed offline fallback and a daily
self-healing GitHub Action (`.github/workflows/refresh-docs-manifest.yml`) to keep it in sync.

This site is part of the [SKWorld](https://skworld.io) sovereign AI ecosystem. Related:
[SKStacks](https://skstacks.skworld.io), [sknet](https://sknet.skworld.io),
[sksec](https://sksec.skworld.io).

## License

MIT License, see [LICENSE](./LICENSE). NetBird and WireGuard keep their own licenses.

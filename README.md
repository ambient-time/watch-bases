# watch-bases

Private lab for Apple Watch / instrument **base** specimens — case geometries,
desk atmosphere, bezel metals/woods, and plate materials — before faces are
dropped into a chassis.

Currently ships **Face Base** (`faces.html`), also published live under
[`datapoems.io/clocks/bases/`](https://datapoems.io/clocks/bases/).

## Scope

Face / Material + Watch / Chassis only. Tarot decks and gear mechanisms are
separate kit families in the clocks repo (`shared/kits.json`) — not here.
Finish tokens: clocks `shared/materials/`.

## Preview

Internal links in the clocks gallery are root-relative under `/clocks/`. For a
standalone preview of this repo:

```bash
cd /home/coolhand/html/watch-bases
python3 -m http.server 8765
# → http://localhost:8765/faces.html
```

## License

MIT — Luke Steuber. See the copyright banners in each HTML file.

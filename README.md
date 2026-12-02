# watch-bases

I use this static HTML lab to study watch chassis, desk atmosphere, bezel
finishes, and face plate materials before assembling faces. Face Base
(`faces.html`) is the specimen lab; `index.html` is its landing page.

The companion gallery lives at
[`datapoems.io/clocks/bases/`](https://datapoems.io/clocks/bases/).

## Preview

From the checkout directory, run:

```bash
python3 -m http.server 8765
```

Open `http://localhost:8765/` for the landing page or
`http://localhost:8765/faces.html` for the lab. There is no build step or
package installation. Stop the server with Ctrl+C.

The specimen, its local links, and the bundled chassis stylesheet work without
the clocks gallery. Dev hub, Face Concepts, and Home links lead to the public
gallery. Google Fonts and GoatCounter analytics load remotely; offline,
the lab uses system font fallbacks and analytics is unavailable.

## Lab controls

- Click the specimen or use the Watches strip to try curated arrangements.
  The Case, Rim, Dial, and Dress strips change individual parts.
- Click **Lab** or press **C** to open or close the controls. Escape closes
  the lab.
- Select the Case, Plate, Dress, or Scene station to change its type and
  material finish. Keys **1** through **4** select those stations.
- Click a dock key to arm a dimension, then use its step buttons, Left/Right,
  or the dock's scroll wheel to step values. Up/Down changes the armed key.
  **T** cycles the station's type; **P** or Space cycles finishes;
  **[** and **]** cycle material kinds. **R** randomizes an arrangement.
- Expand **Layer recipe** for the construction notes and **CSS tokens** for
  selectable custom properties. Copy those values manually into a CSS rule
  such as `:root { ... }`. Tokens include scene colors (`--bg`), bezel tones
  (`--bezel-hi`, `--bezel-mid`, `--bezel-lo`), and plate colors (`--face`,
  `--face-mid`, `--face-hi`). The HTML's styles supply the geometry and layers.

## Shared styles and limits

`shared/watch-chassis.css` supplies wearable chassis rules shared with the
clocks gallery's Face Concepts board. I included a local copy from
[`lukeslp/clocks`, revision `98156ea8bf6c63f89b93b1196282d1b346e205aa`](https://github.com/lukeslp/clocks/blob/98156ea8bf6c63f89b93b1196282d1b346e205aa/shared/watch-chassis.css),
whose root license is MIT, copyright 2026 Luke Steuber. The original rules
are preserved with a copyright notice added and comment punctuation normalized.
The copy is not automatically synchronized with the gallery.

This is a construction and material reference, not an installable watch face
or a functioning clock. The clocks gallery's other kits and
`shared/materials/` library are outside this checkout. CSS tokens describe
colors and the selected assembly; they do not export a complete face.
The lab stores selections in browser local storage and its open state in
session storage. A modern browser with CSS custom properties, `color-mix()`,
and dynamic viewport units is needed.

## Maintenance check, 2026-12-02

I added the MIT license, bundled the shared chassis rules, made specimen
navigation local, replaced the missing poster with a CSS fallback, and removed
unused helpers and the duplicate C shortcut. I checked inline JavaScript
syntax, local resource paths, and shortcut behavior offline. This repository
has no test or build configuration; visual browser behavior and the live
gallery remain unchecked. To undo this cleanup, revert its commit; the gallery
source is independent of this copy.

I replaced em dashes in four bundled stylesheet comments and checked that the
CSS outside comments is unchanged. This follow-up is local to this checkout;
I can undo it by restoring the comment punctuation and this README note from
the preceding commit.

## License

[MIT](LICENSE). Copyright (c) 2026 Luke Steuber. Externally loaded fonts and
analytics retain their own licenses.

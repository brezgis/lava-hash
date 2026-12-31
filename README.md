<div align="center">

# Lava Hash

**Watch it at [hash.brezgis.com](https://hash.brezgis.com).**

<img src="screenshots/demo.webp" alt="A wall of twelve glowing lava lamps with hashes scrolling along the sign below" width="100%">

</div>

This is a wall of twelve lava lamps that makes hashes, a small cousin of the hundred-lamp wall in Cloudflare's
lobby. The wax in each lamp is a simplicial complex, and persistent homology draws a barcode under every lamp.
A camera photographs the wall every half second, and the photo is stirred into a SHA-256 pool whose output
scrolls across an LED sign.

<table>
<tr>
<td width="50%" align="center" valign="top">

<img src="screenshots/heat.webp" alt="A lamp being clicked, after which its wax rises" width="100%">

Click a lamp to heat it, and its wax rises.

</td>
<td width="50%" align="center" valign="top">

<img src="screenshots/scale.webp" alt="The scale slider being dragged while the counts and the hash change" width="100%">

Drag the ε slider to change which beads of wax are connected.

</td>
</tr>
</table>

Click a lamp to heat it. The ε slider sets the scale at which beads of wax count as connected, *Breathe* lets
that scale drift slowly, and *Skeleton* draws the triangles inside the wax.

## How it works

**The wax.** Each lamp holds 30 beads. The bulb heats beads near the bottom of the glass, and everything else
cools, the top fastest. Warm wax is buoyant and cool wax sinks. Beads repel when they overlap and pull together
when they are close and at a similar temperature, so a warm clump can break off and rise while a cool pool stays
behind.

**The complex.** Two beads that overlap are joined by an edge, and three that all overlap fill a triangle. That
is the Vietoris–Rips complex of the bead positions at scale ε.

**The barcode.** For every lamp, persistent homology follows each connected component and each hole across all
scales up to a fixed extent. Dim bars are components (β₀), bright bars are holes (β₁), and a tick marks the
current ε. The Betti numbers at ε are printed under the barcode and summed for the whole wall in the panel.

**The camera.** Every half second a 96 by 54 pixel camera photographs the shelves, never the sign. The photo,
every lamp's barcode, frame timings and pointer movements go into a byte sink. The sink and the previous pool
state are hashed with SHA-256 to make the new pool state, and a second hash of the pool plus a counter is what
scrolls across the sign.

This is a toy, not a CSPRNG. The pool is seeded from `crypto.getRandomValues`, which already makes the
output unpredictable on its own, and the lamps are decoration around that fact.

## Run it

It is one HTML file with no dependencies, so you can open `index.html` in a browser, even from a `file://` URL.

```sh
git clone https://github.com/brezgis/lava-hash.git
cd lava-hash
./build.sh           # after editing src.html, wraps it into index.html
node test/test.js    # runs the tests
```

`src.html` is the source, and it has no doctype or `<head>` because it started life as a Claude artifact. The
build script adds them. The goo look of the wax and the glow of the lamps use the canvas `filter` property, and
browsers without it draw the wax as plain circles.

The tests pull the SHA-256 and persistence code out of `src.html`. They check the hash against Node's
implementation, and the Betti numbers against a brute-force rank computation over GF(2) for sixty random lamps at
six scales each. The persistence code itself uses union-find for dimension 0 and column reduction of the triangle
boundary matrix over GF(2) for dimension 1.

## Credits

The idea comes from Cloudflare's lava lamp wall and, before it, [Lavarand](https://en.wikipedia.org/wiki/Lavarand).

## Licence

The code is [MIT licensed](LICENSE).

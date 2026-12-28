# TODO

- **A panel held out of the scene for a frame is lost.** A Pending with
  `again` takes its content out while its fallback shows: `present` closes a
  panel in it (`release`), and `place` takes the closed surface again when the
  content comes back, so its group stands empty. `place` should make a new
  surface where the item's is closed (`src/index.js`).
- **What opens over a page shorter or taller than the canvas is out of
  place.** A Portal's primitives join the overlay's page (`layer` is the
  scene, and `place` puts them in the overlay's `root`), as high as its
  content; on Skia they lie in a layer as high as the canvas. Over a shorter
  page rui-core's Modal, Drawer and ActionBar are not painted, and a
  Popover, a Tooltip or a Menu opened there stands too high; over a taller
  one they are placed in the page. They belong in the overlay's own
  `overlay`, with their place among the Portals' other nodes kept.

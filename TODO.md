# TODO

- **A panel held out of the scene for a frame is lost.** A Pending with
  `again` takes its content out while its fallback shows: `present` closes a
  panel in it (`release`), and `place` takes the closed surface again when the
  content comes back, so its group stands empty. `place` should make a new
  surface where the item's is closed (`src/index.js`).
- **What opens against a trigger in a panel stands away from it.** A
  panel's items have their boxes and points in its own pixels, and rui-core
  places a Select's options, a Menu, a Popover, a Tooltip or a ContextMenu by
  them in the overlay, as if they were the canvas's. A surface should tell
  where a box of its own shows on the canvas (`project` in `src/index.js`).
- **A press on a blank part of the overlay reaches the scene behind it.** On
  a card's background or on a text that hears no press, a mesh behind hears
  the pointer's down, its click and its context menu, though a move and a
  wheel stop at the card (`input` in `src/index.js`).
- **A wheel over a gap in the page does not scroll it.** Where a page taller
  than the canvas paints nothing (it has no background), the wheel goes to
  the scene alone; on the DOM and on Skia the page scrolls (`input` in
  `src/index.js`).
- **The keyboard stays on one surface.** Tab goes round the surface it is
  on, never to the overlay's items from a panel's or the other way, into a
  Popover opened from a panel neither; and a Modal opened from a panel does
  not give the focus back as it closes (`activeElement` is each surface's
  own, `src/surface.js`).

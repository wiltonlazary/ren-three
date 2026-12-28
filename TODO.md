# TODO

- **A panel held out of the scene for a frame is lost.** A Pending with
  `again` takes its content out while its fallback shows: `present` closes a
  panel in it (`release`), and `place` takes the closed surface again when the
  content comes back, so its group stands empty. `place` should make a new
  surface where the item's is closed (`src/index.js`).

This document is a ~~hot mess~~ non-definitive list of differences between this project and real WebTV.

## Visual differences
- Everything is entirely redone in HD (obviously).
- Some effects, like beveled edges, aren't perfect (they're hard to recreate in CSS).
- This project is mainly built for widescreen displays (while real WebTV was built for then-standard 4:3 televisions).
- Gradients are smoother than they were on real WebTV (due to its limited color output).
- Sidebars take up 15% of the page width rather than real WebTV's 25% (which is too much for widescreen).
- The selection box doesn't show inner shadows (at least for now), causing it to look strange. The white shine is also implemented weirdly (because it's hard to recreate).
- The Monaco font currently isn't included, so fixed-width text doesn't quite look WebTV-accurate (at least if you don't have it installed).
- The overall look is not (and probably never will be) 100% accurate to its source material.
- Possibly more that I can't recall off the top of my head.

## Functional differences
- A lot of WebTV functionality, like moving the selection box and opening the options panel, isn't implemented yet.
- The page loading indicator is impossible to implement for now (until I move to that "master page with iframe and status bar" model I've been meaning to do for a while).
- Inline MIDI playback is impossible to reimplement on modern browsers - I'd also have to reimplement the Beatnik audio engine, which would be another impossible task.
- Audioscopes are a higher framerate than real WebTV (which looks really nice, especially because this is an HD recreation).
- A lot more I can't name off the top of my head.
This document is a ~~hot mess~~ non-definitive list of differences between this project and real WebTV.

## Visual differences
- Everything is entirely redone in HD (obviously).
- Some effects, like beveled edges, aren't perfect (they're hard to recreate in CSS and SVG).
- This project is mainly built for widescreen displays and mobile devices (while real WebTV was built for then-standard 4:3 televisions).
- Gradients are smoother than they were on real WebTV (due to its limited color output).
- Sidebars take up 15% of the page width (45% on mobile) rather than real WebTV's 25% (which is too much for widescreen).
- The selection box's white shine is implemented weirdly (because it's hard to recreate).
- The overall look is not (and probably never will be) 100% accurate to its source material.
- Possibly more that I can't recall off the top of my head.

## Functional differences
- A lot of WebTV functionality, like moving the selection box via arrow keys and opening the options panel, isn't implemented yet.
- The page loading indicator is impossible to implement for now (until I move to that "master page with iframe and status bar" model I've been meaning to do for a while).
- Inline MIDI playback is impossible to reimplement on modern browsers - I'd also have to reimplement the Beatnik audio engine, which would be another impossible task.
- Audioscopes are a higher framerate than real WebTV (which looks really nice, especially because this is an HD recreation).
- There's mouse support. WebTV didn't have mouse support, but I'm not going to remove it since it's nice to have. The cursor is the one WebTV used for image maps that had clickable areas.
- A lot more I can't name off the top of my head.
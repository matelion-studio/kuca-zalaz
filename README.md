# Kuća Zalaz

![The house seen from the pool at sunset](assets/og-image.jpg)

**Concept site for a holiday house in Istria: the visitor surfaces from the pool and walks through the whole house by scrolling, up to the sea view.**

- **Live demo:** [matelion-studio.github.io/kuca-zalaz](https://matelion-studio.github.io/kuca-zalaz/)
- **Status:** Concept. The house, the footage and all details are invented.
- **Built by:** [Matelion Studio](https://matelionstudio.com)

## The goal

Photos show rooms, but not how they connect. A guest choosing a house wants to know what it is like to be there: how far the pool is from the door, what you see from the table, where the bedroom leads.

## What was built

- **A walk driven by scroll:** 445 frames, spaced by how far the camera really moves, so every bit of scroll is an equal step
- **Calm motion:** the camera eases in and out and always settles on one sharp frame
- **A lighter version for phones:** a vertical crop, about a third of the desktop size
- **Works while it loads:** a small preview sheet lets you walk at once, sharp frames follow from where you stand
- **Room menu:** jump to the pool, terrace, kitchen or bedroom in one click
- **Respects reduced motion:** no easing or fades when the visitor's system asks for less movement

## Tech

HTML · CSS · JavaScript and a canvas, with no libraries and self-hosted fonts. No build step: open `index.html` through any static server.

---

**HR:** Konceptna stranica kuće za odmor u Istri: gost izroni iz bazena i skrolanjem prođe cijelu kuću do pogleda na more. Kuća, snimka i svi podaci su izmišljeni.

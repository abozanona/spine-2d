# Spine2D

**From a sentence to a rigged, animated 2D character, in minutes.**

[spine2d.com](https://spine2d.com) · [Discord](https://discord.gg/pJV3wyQR9)

<table>
  <tr>
    <td><img src="docs/people.gif" alt="A person waving, rigged and animated by Spine2D" width="200"></td>
    <td><img src="docs/animals.gif" alt="A cat walking with a swishing tail" width="200"></td>
    <td><img src="docs/creatures.gif" alt="A dragon flapping its wings" width="200"></td>
    <td><img src="docs/machines.gif" alt="A little car driving, its antenna bouncing" width="200"></td>
  </tr>
  <tr>
    <td align="center">People</td>
    <td align="center">Animals</td>
    <td align="center">Creatures</td>
    <td align="center">Machines</td>
  </tr>
</table>

Rigging a 2D character for animation usually means hours of work: cutting the drawing into parts, redrawing what
hides behind each limb, placing joints, weighting meshes, and only then animating. Spine2D does all of that from a
description, a layered PSD or an existing Spine project. You then animate the character by writing what it should
do: *"waves, then jumps for joy"*.

The result downloads as a **Spine project**, a **GIF** or a **sprite sheet**, ready for a game engine.

---

## What it does

- **Describe it and it gets built.** It draws a reference picture for you to approve, plans the parts (limbs split
  at every bending joint, eyes and mouth as separate parts), redraws the subject as separated pieces, cuts them out,
  puts them back together and rigs them.
- **Import your own art.** PSD layers become parts. Spine projects (meshes, skins and animations) are converted in
  the browser.
- **Animate in plain language.** Every animation is a chat: write a prompt, get a version, refine it. Adjust its
  strength, length and looping.
- **Fine-tune the rig.** Drag joints, add or remove them by cutting or merging parts, set how soft each joint bends,
  reorder layers, recut a part's outline, erase, or fill hidden areas.
- **Skins.** Repaint the same rig in another style.
- **Many kinds of characters.** Bipeds, quadrupeds, insects, spiders, winged creatures, fish, serpents, blobs and
  objects, seen from the side, front, three-quarter, back or top-down.
- **Explore.** Share figures, rate them, comment on them, and remix other people's work.

<!-- Screenshots: Build · Adjust · Animate · Export -->

## How it works

```
 Browser ──▶ Website (Nuxt 4 / Vue 3) ──▶ API (Go) ──▶ Lab (Python)
                                           │             │
                                       Database      Figure files, rigs, meshes
                                       accounts,     image & vision models,
                                       credit,       animation, exports
                                       Stripe
```

Building a figure from a description takes nine steps:

| # | Step | How |
|---|---|---|
| 1 | Reference picture, approved by the user | image model |
| 2 | Part plan: parts, parents, draw order, view, body type | vision model |
| 3 | Parts sheet: the subject redrawn as separated parts | image model |
| 4 | Cut the sheet into pieces | computer vision |
| 5 | Name each piece and find each part on the picture | vision model |
| 6 | Place the pieces back on the picture and score the match | computer vision |
| 7 | Joints from overlaps, soft (mesh-weighted) joints | geometry |
| 8 | Repaint the parts from the original so it reads as one drawing | image processing |
| 9 | A first animation | language model |

Animations are written by a language model in a compact motion format. They are guided by animation best practices
(timings, arcs, gaits) and support IK reach, physics on secondary parts (hair, capes, tails) and events. Each one is
checked automatically before it's shown.

## Pricing philosophy

It's pay as you go and priced as close to cost as possible. A figure with its animations costs about $1, almost all
of it AI and server costs.

## Author

Built by **[@abozanona](https://github.com/abozanona)**: design, frontend, backend and the rigging pipeline.

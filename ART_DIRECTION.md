# Driftbound — Art Direction

**Document status:** Approved foundation  
**Version:** 0.1  
**Platform priority:** Mobile browser first; desktop supported  
**Visual target:** Detailed, readable pixel art in an elevated hybrid 2.5D presentation

This document defines the visual rules for Driftbound. New art, animation, environments, UI and visual effects should follow it. If an implementation choice conflicts with this document, preserve the established direction and update this document only when the design is intentionally changed.

---

## 1. Visual identity

Driftbound is a humorous, mysterious ocean-colony survival game. Its world should feel like a tiny, tangible community afloat in a vast and sometimes unsettling ocean.

The visual contrast is central to the identity:

- Warm, lived-in wood, painted metal, lantern light and expressive residents.
- Cool, expansive ocean water, distant fog, strange silhouettes and unexplained phenomena.
- Charming character acting and environmental details alongside occasional eerie discoveries.
- A sense of scrappy improvisation: the starting vessel is patched together, and later structures visibly evolve from it.

The game should feel inviting and characterful without becoming visually childish or losing the mystery of its setting.

## 2. Art style and pixel standards

Use detailed, carefully authored pixel art.

- Crisp pixel edges; no blurry scaling, bilinear smearing or accidental subpixel rendering.
- Establish and maintain a consistent logical pixel scale across characters, buildings, props, effects and UI illustrations.
- Use nearest-neighbor scaling for pixel-art assets.
- Do not stretch sprites non-uniformly to fill space.
- Avoid mixing assets with visibly different pixel densities, outlines, palettes or levels of detail.
- Design assets to read clearly at normal mobile zoom as well as close inspection.
- Important objects must have distinct silhouettes and readable visual states.
- Avoid noisy texture that obscures object boundaries or makes the deck look like a puzzle of unrelated tiles.

Temporary prototype art is acceptable only when clearly treated as temporary. It must not silently become the final visual standard.

## 3. Camera and world presentation

**Approved perspective:** Hybrid elevated three-quarter view, using a 2D/2.5D presentation.

The camera should reveal:
- The top surfaces of decks and platforms.
- The front and side faces of structures to establish depth.
- Residents moving through walkable spaces.
- Furniture, workstations and equipment as physical objects.
- The relationship between attached modules and the hull.

Use an orthographic-style projection without perspective distortion. The world should remain legible and easy to interact with on a phone.

### Camera controls

- One-finger drag pans the camera when not interacting with a selectable object or UI control.
- Pinch gestures zoom.
- Tapping selects residents, modules and interactable objects.
- Selection outlines should closely trace the selected object's actual footprint or silhouette.
- Do not add on-screen zoom buttons; pinch-to-zoom is the intended control.
- Camera movement and zoom must not interfere with construction placement or resident selection.

### Multi-deck presentation

The ship is one connected, persistent world, not a collection of unrelated floor scenes.

The planned deck layers are:
1. **Lower deck:** engine, machinery, storage and enclosed facilities.
2. **Main deck:** primary workspaces, housing, galley and open deck.
3. **Upper deck:** lookout, navigation, elevated housing and outdoor equipment.

Players can switch the displayed deck. Upper structures should be hidden or selectively faded when they obstruct the selected lower deck. Ladders and staircases visually and functionally connect levels. Preserve the same ship layout, residents, objects and simulation state when switching decks.

The exact rendering and floor-visibility implementation may evolve, but must preserve this single-world model.

## 4. Ship and construction art

The vessel is the game's central visual subject. It should feel like a physical place that gradually becomes home to a community.

### Starting vessel: The Drifter

The initial boat is a small, ramshackle wooden fishing vessel. Its visible components include:
- Wooden hull with patched or repaired areas.
- Small motor.
- Steering wheel and captain's operating position.
- Small storage crate.
- Limited open deck space.
- Clear waterline and visible surrounding ocean.

The starting boat must feel humble and functional, not like a miniature version of a finished luxury ship. Its limited space should make expansion visually meaningful.

### Modular construction

Modules are physical structures attached to the existing vessel.

- Horizontal expansion attaches platforms and modules to valid ship connection points.
- Vertical expansion adds decks and structures while preserving clear access between levels.
- Modules must align cleanly with the hull and neighboring modules.
- Attachment points, walkable areas, doors, ladders and stairs must be visually understandable.
- Construction should show a recognizable progression from blueprint/material delivery to completed structure.
- New modules must not replace or regenerate the existing ship.

Buildings should have readable roofs, walls, floors, doors and interiors. When an interior needs to be visible, use a deliberate cutaway, roof-removal or deck-visibility treatment rather than a muddy transparent overlay.

## 5. Characters and animation

Residents are visible actors in the world, not icons representing statistics.

Characters should have:
- Distinct silhouettes, clothing and color accents.
- Readable idle, walk and job-specific animations.
- Clear facing directions and consistent feet/ground contact.
- Animations that match the scale and pixel density of the environment.

The captain is present from the beginning and has visible steering, idle, walking and resting behavior.

Job animations should communicate the task. For example, a fisher walks to the fishing platform, casts a line, waits, reacts to a bite, reels in the catch and carries it to storage.

Animations should be purposeful and readable. Avoid repetitive pasted effects, identical-looking damage marks or decorative motion that obscures gameplay.

## 6. Ocean and environment

The ocean should feel expansive and alive without competing with the ship.

- Use layered, looping pixel-art water animation.
- Keep water motion calm and readable during ordinary sailing.
- The vessel should gently bob and respond to the water.
- Use restrained foam, wake and splash effects where appropriate.
- Distant fog, silhouettes, abandoned vessels, islands and unusual lights can support exploration and mystery.
- Weather and ocean effects should remain performant on mobile Safari.

The world palette should contrast deep and muted ocean blues with warm wood, aged paint, rust, canvas and lantern light. Reserve unusual luminous colors for discoveries and special phenomena so they remain meaningful.

## 7. UI visual direction

The interface should support the physical world rather than dominate it.

- Keep the playable ship visible as much as possible.
- Use compact resource displays and expandable panels.
- Menus should feel nautical, practical and readable.
- Use clear typography and strong contrast at phone sizes.
- Touch targets must be comfortably sized.
- Use custom in-game scrolling where needed; avoid exposing browser scrollbars as part of the game presentation.
- Selection, construction previews, blocked placements and confirmations must be visually distinct.
- Do not permanently cover important ship areas with oversized panels.

## 8. Mobile rendering requirements

iPhone Safari is the primary target.

- Preserve crisp pixel-art rendering at varying device pixel ratios.
- Avoid unnecessary full-screen redraw work and excessive particle counts.
- Keep camera gestures reliable and prevent browser page gestures from hijacking game interaction where appropriate.
- Respect safe areas and changing mobile viewport dimensions.
- Support portrait-oriented mobile layouts unless a deliberate design decision establishes otherwise.
- Desktop browser support is desirable, but must not compromise mobile controls.

## 9. Visual quality checklist

Before considering an asset or visual feature complete, verify:

- It matches the project's pixel scale and palette.
- It remains crisp at intended zoom levels.
- Its silhouette and function are immediately recognizable.
- It aligns correctly with the hybrid camera and deck grid.
- Its animation is anchored to the object or character that owns it.
- It does not obscure walkable areas, residents or selection feedback.
- It works at mobile screen sizes.
- It does not introduce unwanted blur, stretching, seams or inconsistent outlines.

---

## 10. Scope note

This document establishes the visual foundation, not a requirement to implement every planned visual feature immediately. The first playable milestone focuses on the animated ocean, The Drifter, hybrid camera, camera gestures, basic sailing motion and captain. Additional decks, modules, residents and environmental effects should be introduced incrementally while preserving this direction.

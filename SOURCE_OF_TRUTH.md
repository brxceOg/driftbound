# Driftbound — Source of Truth

**Document status:** Approved project foundation  
**Version:** 0.1  
**Project:** Driftbound  
**Primary platform:** Mobile web browsers (iPhone Safari first), with desktop support  
**Initial framework direction:** Phaser 3 with JavaScript  
**Initial rendering direction:** 2D pixel art with a hybrid elevated 2.5D presentation

This is the authoritative design and implementation reference for Driftbound. Read it before making gameplay, architecture, save-data, control or progression changes. Read `ART_DIRECTION.md` before making or replacing visual assets or changing rendering presentation.

When a decision changes, update this document in the same focused change that implements the decision. Do not silently contradict it.

---

## 1. Game overview

**Driftbound** is a humorous, mysterious ocean-colony survival and management game.

The player begins with a tiny, barely functional boat and one captain. By sailing, earning money, gathering materials, recruiting residents and constructing physical modules, the player gradually transforms the vessel into a floating community.

The boat is the player's home, workplace, business, transportation and persistent game world.

The central experience is watching a small vessel become a thriving settlement while its residents physically live and work aboard it, and while the player explores the mysteries of an enormous ocean.

### Core pillars

1. **A living physical ship:** The ship is an explorable, persistent world. Modules, residents, furniture and equipment exist as visible objects.
2. **Resident-driven survival:** Crew members have needs, skills, jobs and routines. They move through the ship and perform visible work.
3. **Meaningful expansion:** The player physically attaches modules, expands horizontally and eventually builds vertically across connected decks.
4. **Hybrid sailing economy:** Sailing generates periodic passive income, while trading, contracts, salvage and production provide active economic opportunities.
5. **Mysterious exploration with humor:** The ocean contains strange locations, discoveries and encounters. Characters respond with personality and occasional absurdity.

## 2. Established design decisions

| Category | Decision |
|---|---|
| Working title | Driftbound |
| Genre | Ocean colony survival / management |
| World | Mysterious ocean; the cause and history of the Great Drift are unknown |
| Atmosphere | Humorous, strange and occasionally unsettling |
| Art style | Detailed, crisp pixel art |
| Camera | Hybrid elevated three-quarter 2.5D presentation |
| Platform priority | Mobile browser first; iPhone Safari is the primary test target |
| Desktop | Supported where practical |
| Sailing | Hybrid: automatic sailing with player-selected destinations and stops |
| Economy | Hybrid: passive sailing income plus active earning methods |
| Starting vessel | The Drifter |
| Starting crew | One captain |
| Initial progression | Earn, buy a module, recruit a resident, establish production and survive |
| Technical direction | Phaser 3 and JavaScript, subject to validating the initial project setup |

## 3. World and narrative premise

Civilization is scattered across a seemingly endless ocean. Nobody knows exactly what caused the Great Drift or whether the ocean has an edge.

The player begins aboard a small vessel and gradually encounters:
- Abandoned ships and ports.
- Islands and floating salvage.
- Strange radio transmissions.
- Unusual merchants and travelers.
- Unexplained ocean phenomena.
- Clues about the world before the Great Drift.

The mystery should unfold through exploration and discoveries rather than lengthy exposition. Humor comes primarily from resident personalities, dialogue and unexpected situations. The setting should remain mysterious even when characters are funny.

The detailed central storyline is intentionally open for future design.

## 4. The starting vessel — The Drifter

The player begins with a small, patched wooden fishing vessel.

### Starting components

- Wooden hull.
- Small motor.
- Steering wheel and captain's operating position.
- Small storage crate.
- Limited open deck space.
- Visible surrounding ocean and waterline.

### Starting crew

One captain. The captain is a special starting resident who operates the vessel, contributes to sailing performance, participates in navigation and has individual needs and personality.

### Proposed starting resources

These are initial balancing proposals and may change during playtesting:
- Money: $150.
- Food: 5 portions.
- Fuel: 20 units.
- Crew: 1 captain.

The first major progression goal is to earn enough to add housing and recruit another resident.

## 5. Ship world, decks and camera

The ship is one connected, persistent world. It must not be regenerated or replaced when the player constructs modules, changes decks, opens menus or travels.

### Camera

Use an elevated three-quarter hybrid perspective with orthographic-style projection. The view should show deck surfaces, visible structure sides, residents and equipment while remaining legible on a phone.

### Deck model

The planned deck layers are:
- Lower deck: engines, machinery, storage and enclosed facilities.
- Main deck: primary workspaces, housing, galley and open deck.
- Upper deck: lookout, navigation, elevated housing and outdoor equipment.

Players can change the displayed deck. Occluding upper structures should be hidden or selectively faded when viewing lower decks. Stairs and ladders connect floors. Deck switching must preserve the same underlying ship, entities and simulation state.

### Camera input

- One-finger drag: pan.
- Pinch: zoom.
- Tap: select a resident, module or interactable.
- No on-screen zoom buttons; pinch-to-zoom is the intended interaction.
- Camera gestures must coexist reliably with selection and construction placement.

### Construction

Modules are purchased or unlocked, attached to valid connection points and physically added to the existing vessel. Horizontal expansion adds platforms and modules to the sides. Vertical expansion adds connected decks.

Ship stability and weight distribution are planned systems, but should not block the first playable milestone.

## 6. Sailing and navigation

Sailing uses a hybrid model:
- The ship can sail automatically.
- The player can choose destinations and stop or change course.
- Residents continue their routines while the vessel is sailing.
- Sailing consumes fuel and can create operating costs.
- Destinations, encounters and discoveries provide reasons to explore.

The initial prototype only needs basic automatic sailing, simple destination selection and a clear sailing/stopped state. A fully procedural ocean map is not required for the first milestone.

## 7. Economy and resources

The economy combines passive and active methods.

### Passive voyage income

While sailing, the vessel earns money at regular intervals. The initial proposed interval is every 10 seconds.

Income can eventually be influenced by:
- Captain skills.
- Engine upgrades.
- Ship condition.
- Contracts.
- Trade routes and discoveries.

### Active income

Planned methods include:
- Trading goods.
- Completing delivery contracts.
- Selling salvage.
- Selling manufactured products.
- Recovering rare discoveries.

### Resources and operating costs

Money purchases or unlocks modules and services. Construction also requires materials such as wood and metal. Residents consume food; sailing consumes fuel; machinery requires maintenance.

The first prototype should implement money, a small inventory and periodic sailing income. Avoid building a complex economy before the core loop is playable.

## 8. Residents and simulation

Residents are physical characters in the world, not menu-only statistics.

Planned resident data:
- Name and appearance.
- Occupation and assigned workplace.
- Skills and experience.
- Personality traits.
- Hunger, energy, happiness and health.
- Relationships and individual quirks.

Planned occupations include captain, fisher, cook, mechanic, lookout, salvager, trader and medic.

Residents should walk to jobs, perform visible work, satisfy needs and interact with their environment. Pathfinding must respect walls, obstacles, doors, deck connections and valid walkable areas as those systems are introduced.

### Simulation architecture

Separate simulation logic from visual rendering and animation. For example, the fishing system decides when a catch occurs and updates inventory; the fisher's character controller and animation system display the physical action.

Use a consistent simulation clock. Rendering frame rate must not change production rates, needs decay or voyage income.

Proposed initial timing:
- Continuous: rendering, movement and animation.
- Every second: needs and resource updates.
- Every 10 seconds: voyage income.
- Production: based on defined job timers or simulation intervals.

Exact timings are balancing values, not immutable design rules.

## 9. Fishing and food loop

Fishing is the first complete resident production job.

The intended routine:
1. Fisher walks to the fishing platform.
2. Fisher casts a line.
3. A visible line and bobber extend into the water.
4. Bobber idles and reacts to a bite.
5. Fisher reels in the catch.
6. Fish is carried to storage.
7. Inventory and food supplies update.

The fishing system owns catch timing and inventory changes. The animation system visualizes the action. Do not make successful catches depend on an animation completing or a character remaining visible.

Food is stored and consumed by residents. Hunger should create meaningful pressure to produce food, without making the initial game unnecessarily punishing.

## 10. Interface and mobile requirements

The game is mobile-first, with iPhone Safari as the primary target.

- Keep the ship visible as much as possible.
- Use compact resource HUD elements and expandable menus.
- Support touch selection, camera pan and pinch zoom.
- Use custom in-game scrolling where appropriate.
- Respect safe areas and changing mobile viewport dimensions.
- Avoid browser page scrolling and browser scrollbars as part of the game experience.
- Use readable touch targets and clear selection/placement feedback.
- Desktop support is desirable but must not compromise mobile interaction.

## 11. Saving and persistence

The initial version should support local persistent saves.

Requirements:
- Automatic saves after important changes.
- Periodic background saves.
- Manual save support where appropriate.
- Versioned save data and migration strategy.
- Defensive handling of missing or malformed save fields.
- Offline progression based on elapsed time, introduced carefully.
- Existing ship layout, residents, inventory, money, construction and voyage state must survive reloads.

Offline progression must account for operating costs and should have sensible limits. Never assume that browser tabs remain active or that timers continue while the browser is suspended.

Do not make breaking changes to save data without a migration path.

## 12. Technical architecture direction

Initial framework direction: Phaser 3 with JavaScript. Confirm the dependency and project setup before implementing the game loop.

Keep responsibilities separated:
- Scenes and rendering.
- World and ship state.
- Decks, modules and attachment rules.
- Resident entities and movement.
- Needs and job simulation.
- Economy and inventory.
- Sailing and navigation.
- Construction.
- UI and input.
- Save/load and migrations.

Simulation state is authoritative. Visual sprites and animations reflect that state; they should not be the only source of gameplay truth.

Avoid putting all game logic in one scene or one large file. Prefer small, focused modules with clear interfaces.

## 13. First playable implementation roadmap

### Milestone 1 — Ocean and vessel foundation

- Animated ocean.
- Hybrid camera and depth sorting.
- The Drifter as a selectable physical vessel.
- Pan and pinch-to-zoom controls.
- Basic sailing motion and boat bobbing.
- Captain character with initial animations.
- Mobile-safe viewport and rendering.

**Acceptance goal:** The player can load into a convincing ocean scene, see and inspect the starting boat, move the camera and watch the vessel and captain animate.

### Milestone 2 — Sailing and economy

- Automatic sailing and stopped state.
- Basic destination selection.
- Voyage income every 10 seconds while sailing.
- Basic fuel consumption.
- Money/resource HUD.
- Initial persistent save.

**Acceptance goal:** The player can sail, earn money, stop and resume, and retain progress after reloading.

### Milestone 3 — Construction

- Module catalog.
- Valid ship attachment points.
- Horizontal expansion.
- First housing module.
- Construction state and visual completion.
- Initial ship stability data model.

**Acceptance goal:** A purchased module is physically attached to the existing ship and remains there after reload.

### Milestone 4 — First resident

- Recruitment.
- Resident data and appearance.
- Movement and basic pathfinding.
- Housing assignment.
- Hunger and energy.
- Job assignment.

**Acceptance goal:** A recruited resident exists physically, can navigate the ship and responds to basic needs.

### Milestone 5 — Fishing and survival

- Fishing platform.
- Fishing job logic.
- Line and bobber animations.
- Catch and inventory updates.
- Food storage and consumption.

**Acceptance goal:** A fisher completes a visible fishing routine that reliably produces food used by the crew.

### Milestone 6 — First exploration

- Simple navigation map.
- First island or destination.
- Salvage.
- Basic encounter.
- Initial trading.

**Acceptance goal:** The player has a meaningful reason to travel beyond passive income.

## 14. Development and quality rules

1. Inspect the existing implementation before making changes.
2. Read this document and `ART_DIRECTION.md` before relevant work.
3. Preserve working mechanics, save data and approved art.
4. Make focused changes; avoid unrelated rewrites.
5. Do not replace working systems with placeholders.
6. Test on iPhone Safari or a representative mobile browser when possible.
7. Verify desktop behavior where practical.
8. Do not claim visual, browser or device testing unless it was actually performed.
9. Verify the latest commit and deployment before presenting a live playable link.
10. Update these documents when an approved design or architecture decision changes.

## 15. Explicitly deferred features

Do not let these features delay the first playable foundation:
- Combat and large-scale threats.
- Complex weather simulation.
- Multiple player-owned vessels and fleets.
- Fully procedural world generation.
- Deep faction and relationship simulation.
- The complete central mystery storyline.
- Advanced ship stability and naval engineering.
- Large-scale multiplayer or server-dependent systems.

They are potential future expansions, not requirements for Milestone 1.

---

## 16. Current project status

At the time this document was established, the repository is being prepared as a new project. No playable game implementation is assumed to exist.

**Current phase:** Design foundation and project setup.  
**Next implementation target:** Milestone 1 — Ocean and vessel foundation.

Do not begin later milestones until the earlier milestone is playable, its acceptance goal has been checked, and the source of truth is updated if implementation reveals a necessary design change.

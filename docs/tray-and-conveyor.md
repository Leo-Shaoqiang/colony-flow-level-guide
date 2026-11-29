# Tray and conveyor mechanics (Colony Flow!)

Colony Flow! is a colour-sorting puzzle: ants carry coloured cubes off a pixel-art picture, and the player routes numbered stacks into a tray with five slots. Two constraints decide whether a level is winnable at a given moment:

- **Tray capacity** — five slots. Once all five are filled, further taps do not advance the picture until a slot empties.
- **Conveyor supply** — the ants deliver cubes in the order the stacks are released, so a colour family released early can block the tray while a later family is still needed.

## Why the order of colour families matters

If you open two colour families at once, each one occupies tray space while the other waits for its partner cubes to arrive. Playing one family to completion keeps at most one family resident in the tray, which is what makes a five-slot tray workable on longer levels.

## Recognising a full tray

The tray state is visible on screen; the safe rule is to read it before every tap rather than after the tap fails. On Level 701 of the game as recorded in build v1.0.58, the tray fills at **0:31** and again at **2:45**, and both moments require waiting rather than tapping.

## Where the per-level detail lives

This repository documents mechanism and verification policy. Timestamped per-level routes, with the starting board for each level, are published on the [Colony Flow Level Guide](https://colonyflowhelper.com/). The [Level 701 walkthrough](https://colonyflowhelper.com/level/701/) is the reference example of a route written around tray pacing.

---

## Related Verified Level Guides (Closed-Loop Network)

### 1. Official Walkthrough Direct Deep Links
- **Level 701**: [Colony Flow level 701 strategy](https://colonyflowhelper.com/level/701/)
- **Level 740**: [Colony Flow level 740 walkthrough](https://colonyflowhelper.com/level/740/)
- **Level 310**: [Colony Flow level 310 walkthrough](https://colonyflowhelper.com/level/310/)
- **Level 517**: [Colony Flow level 517 walkthrough](https://colonyflowhelper.com/level/517/)
- **All Levels**: [Colony Flow level directory](https://colonyflowhelper.com/levels/)

### 2. Multi-Platform Companion Guides
- **GitBook Docs Space**:
  - [Level 701 Guide](https://flopkit.gitbook.io/colony-flow-level-guide/colony-flow-level-guide-1)
  - [Level 740 Walkthrough](https://flopkit.gitbook.io/colony-flow-level-guide/colony-flow-level-740-walkthrough)
  - [Level 310 Walkthrough](https://flopkit.gitbook.io/colony-flow-level-guide/colony-flow-level-310-walkthrough)
- **DEV Community**:
  - [Level 740 Guide](https://dev.to/colonyflownotes/colony-flow-level-740-why-the-tray-stalls-at-102-and-how-to-get-past-it-5f6f)
  - [Level 517 Guide](https://dev.to/colonyflownotes/colony-flow-level-517-walkthrough-why-the-tray-fills-with-3-orange-stacks-4a3n)
- **Substack Column**:
  - [Level 701 Guide](https://colonyflowguide.substack.com/p/mastering-colony-flow-level-701-the)
  - [Timestamp Analysis](https://colonyflowguide.substack.com/p/colony-flow-timestamps-explained)

### 3. Repository Docs
- [Level Index & Verified Registry](level-index.md)
- [Pre-Clear Pacing Checklist](pacing-checklist.md)
- [Repository README](../README.md)

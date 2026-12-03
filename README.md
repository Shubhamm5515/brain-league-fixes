# Brain League Game Fixes

Fixed games for Brain League review. Each folder contains the edited game files.

## Games

| Game | Status | Changes |
|------|--------|---------|
| twin-sparks | Fixed | Frame-rate independent rotation/scoring, progressive difficulty, gap checking |
| bamboo-bridges | Fixed | Progressive difficulty (narrower platforms, wider gaps), combo streak bonus, moving platforms after 25 |
| sprout-stack | Fixed | Frame-rate independent movement, random side/speed per block, perfect-drop snap + streak bonus + width restore, speed boost at milestones |
| willow-archery | Fixed | Frame-rate independent arrow physics, progressive difficulty (faster spawns + bird speed), SDK start signal |
| number-garden | Fixed | Removed start button (auto-start), canvas clear fix, progressive difficulty (larger numbers), SDK start signal |
| orchard-slice | Fixed | SDK start signal |
| number-pop | Fixed | SDK start signal, progressive difficulty (faster enemies in level 4), score/lives HUD |
| number-nest | Fixed | SDK start signal, frame-rate independent movement, progressive difficulty (faster targets over time) |
| sum-sprint | Fixed | SDK start signal, score init fix, progressive difficulty (shrinking timer) |
| porcelain-2048 | Fixed | SDK start signal |

## Structure

```
brain-league-fixes/
  twin-sparks/
    game/
      index.html    <- edited file
  next-game/
    game/
      index.html
```

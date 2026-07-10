# Taco Chase · Phase 1 — Build the Chase

### @diffs true

## Introduction @unplugged
**Recruit — the Director needs a prototype by end of shift.**

A hungry hero. A runaway taco. Sixty seconds on the clock. In this build you'll
create your hero, wire up the controller and drop in the taco.

Remember the studio rule: **sequence matters** — the machine runs your blocks top to
bottom, no imagination, no mercy.

Press the arrow to begin.

## Step 1 — Create your hero
Every game needs a hero. Make your **player sprite** so it appears the moment the
game boots up. Once it's in, click the grey square to draw your own hero.

```blocks
let hero = sprites.create(img`
. . 2 2 2 2 . .
. 2 2 2 2 2 2 .
2 2 1 2 2 1 2 2
2 2 2 2 2 2 2 2
2 2 2 4 4 2 2 2
2 2 2 2 2 2 2 2
. 2 2 2 2 2 2 .
. . 2 2 2 2 . .
`, SpriteKind.Player)
```

## Step 2 — Take control
A sprite that can't move is just a painting. Wire the **controller** to your hero so
the arrow keys drive it.

```blocks
let hero = sprites.create(img`
. . 2 2 2 2 . .
. 2 2 2 2 2 2 .
2 2 1 2 2 1 2 2
2 2 2 2 2 2 2 2
2 2 2 4 4 2 2 2
2 2 2 2 2 2 2 2
. 2 2 2 2 2 2 .
. . 2 2 2 2 . .
`, SpriteKind.Player)
controller.moveSprite(hero)
```

## Step 3 — Stay on screen
Right now your hero can run off the edge and vanish. Keep it **on screen**.

```blocks
let hero = sprites.create(img`
. . 2 2 2 2 . .
. 2 2 2 2 2 2 .
2 2 1 2 2 1 2 2
2 2 2 2 2 2 2 2
2 2 2 4 4 2 2 2
2 2 2 2 2 2 2 2
. 2 2 2 2 2 2 .
. . 2 2 2 2 . .
`, SpriteKind.Player)
controller.moveSprite(hero)
hero.setStayInScreen(true)
```

## Step 4 — Add the taco
Time for the prize. Add the **taco** — a second sprite, this one of kind `Food`.

```blocks
let hero = sprites.create(img`
. . 2 2 2 2 . .
. 2 2 2 2 2 2 .
2 2 1 2 2 1 2 2
2 2 2 2 2 2 2 2
2 2 2 4 4 2 2 2
2 2 2 2 2 2 2 2
. 2 2 2 2 2 2 .
. . 2 2 2 2 . .
`, SpriteKind.Player)
controller.moveSprite(hero)
hero.setStayInScreen(true)
let taco = sprites.create(img`
. 4 4 4 4 4 4 .
4 5 5 5 5 5 5 4
4 5 7 5 7 5 7 4
5 5 5 5 5 5 5 5
. e e e e e e .
`, SpriteKind.Food)
```

## Step 5 — Drop it somewhere random
A taco that spawns in the same spot every time is boring. Drop it somewhere
**random** on the 160 × 120 screen.

```blocks
let hero = sprites.create(img`
. . 2 2 2 2 . .
. 2 2 2 2 2 2 .
2 2 1 2 2 1 2 2
2 2 2 2 2 2 2 2
2 2 2 4 4 2 2 2
2 2 2 2 2 2 2 2
. 2 2 2 2 2 2 .
. . 2 2 2 2 . .
`, SpriteKind.Player)
controller.moveSprite(hero)
hero.setStayInScreen(true)
let taco = sprites.create(img`
. 4 4 4 4 4 4 .
4 5 5 5 5 5 5 4
4 5 7 5 7 5 7 4
5 5 5 5 5 5 5 5
. e e e e e e .
`, SpriteKind.Food)
taco.setPosition(randint(10, 150), randint(10, 110))
```

## Step 6 — Phase 1 shipped @showdialog
**Nice work, recruit.** Your hero moves, stays on screen, and there's a taco to chase.

But notice — *nothing happens* when you touch the taco yet. Your game can't make
**decisions**. That comes in World 2, down in the Logic Mines.

Now switch to your **Logbook** and log this build.

# First Sprite — Press Start

### @diffs true

## Introduction @unplugged
**Welcome to the studio, recruit.**

Every game starts with one thing on screen. Today you make your first **sprite** — any
object in your game world: heroes, enemies, tacos, lasers.

Press the arrow to begin.

## Step 1 — Make your hero
Create your **player sprite** so it appears the moment the game starts. Once the block is
in, click the grey square to draw your own hero in the pixel editor.

```blocks
let mySprite = sprites.create(img`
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

## Step 2 — Set the scene
A plain black screen is boring. Give your world a **background colour**.

```blocks
let mySprite = sprites.create(img`
. . 2 2 2 2 . .
. 2 2 2 2 2 2 .
2 2 1 2 2 1 2 2
2 2 2 2 2 2 2 2
2 2 2 4 4 2 2 2
2 2 2 2 2 2 2 2
. 2 2 2 2 2 2 .
. . 2 2 2 2 . .
`, SpriteKind.Player)
scene.setBackgroundColor(9)
```

## Step 3 — You just used an event @showdialog
That `on start` block your code sits inside is an **event** — a "when this happens, do
that" trigger. `on start` fires once, the moment your game boots up.

You've made your first sprite. Head to your **Logbook** and record it.

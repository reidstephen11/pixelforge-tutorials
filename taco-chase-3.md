# Taco Chase · Phase 3 — Release the Seagulls

### @diffs true

```template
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
info.startCountdown(60)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.UntilDone)
})
game.onUpdate(function () {
    if (info.score() >= 10) {
        game.over(true)
    }
})
```

## Introduction @unplugged
**Back to Taco Chase, recruit.**

Your Phase 2 build is already loaded — score, countdown and win check included.

A chase with no danger is a stroll. Add a seagull swarm that never stops coming — using
**iteration**, the third and final control structure.

Press the arrow to begin.

## Step 1 — Endless seagulls
Spawn a new enemy on a **timer**, forever. `on game update every 2000 ms` repeats this all
by itself — that is iteration.

```blocks
game.onUpdateInterval(2000, function () {
    let gull = sprites.create(img`
. . 1 . 1 . .
. 1 1 1 1 1 .
1 1 1 1 1 1 1
. 1 1 1 1 1 .
. . 1 1 1 . .
`, SpriteKind.Enemy)
    gull.setPosition(randint(0, 160), 0)
    gull.setVelocity(0, randint(30, 70))
})
```

## Step 2 — Make them hurt
Right now the gulls are harmless. Add an **overlap** so touching one costs a life and
removes that gull.

```blocks
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.destroy()
})
```

## Step 3 — Set your lives
Give the player **3 lives** — this goes in `on start`. Zero lives = automatic game over.

```blocks
info.setLife(3)
```

## Step 4 — Tune the chaos
That `every 2000 ms` is your **difficulty dial**: 2000 = relaxed, 800 = panic. Playtest
until it sits right on the edge, then write your final value in your Logbook.

## Step 5 — Boss Check 1 @showdialog
You now hold all three: **sequence, selection, iteration**. That makes you dangerous.

Demo Taco Chase to your Director for **Boss Check 1**, and log the build.

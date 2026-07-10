# Taco Chase · Phase 2 — Make It Count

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
```

## Introduction @unplugged
**Reopen Taco Chase, recruit.**

Your Phase 1 build is already loaded — hero, taco and all.

Right now catching the taco does *nothing*. Time to give your game a brain: **selection** —
IF this, THEN that.

Press the arrow to begin.

## Step 1 — Score the catch
Add an **overlap event**: when your hero touches the taco, score a point, send the taco
somewhere new, and play a sound.

```blocks
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.UntilDone)
})
```

## Step 2 — Start the clock
A game needs pressure. Add a 60-second **countdown** — this one goes in `on start`.

```blocks
info.startCountdown(60)
```

## Step 3 — Make it winnable
Now the **selection**. Every frame, check IF the score has hit 10 — and if it has, win.

```blocks
game.onUpdate(function () {
    if (info.score() >= 10) {
        game.over(true)
    }
})
```

## Step 4 — Selection unlocked @showdialog
Your game can now be **won** (10 tacos) and **lost** (the timer hits zero). That IF check
is *selection* — the second of the three control structures.

Log it in your Logbook. Next stop: the boss of the Logic Mines — **iteration**.

---
title: W.W.Elf
description: A secret elf fight club on the third day of christmas
hidden: false
tags:
- Unity
- C#
- 3D
- Shader Graph
- Game Jam
links:
- name: GitHub
  href: "https://github.com/ferrondw/wwelf"
  icon: "github"
- name: Itch.io
  href: "https://yakanashe.itch.io/wwelf"
  icon: "itch"
- name: HJGJ
  href: "https://itch.io/jam/hku-holly-jolly-game-jam"
  icon: "itch"
---

# Introduction

[W.W.Elf](https://yakanashe.itch.io/wwelf) is an entry for the [Holly Jolly Game Jam!](https://itch.io/jam/hku-holly-jolly-game-jam) A jam organised by me and 6 other classmates with 'secret third day of christmas' as the theme. Ultimately 9 games were submitted, from both solo developers and teams.

On the third day of christmas, there is an underground secret elf fight club to determine who is fit to make the presents for next years celebration

The gameplay is based on Wii Sports Boxing, Punch Out, amongst other boxing games

A lot of work was done by the artists, so I will try to mainly talk about the creative proces and the decisions I made

# Movement

![Fight pov](/assets/images/projects/wwelf/melftt-fight-pov.gif)

The player and opponent can move forwards/backwards relative to the opponent, in code this is a LookAt and a transform.Translate relative to Space.Self

![Movement visualized](/assets/images/projects/wwelf/movement.png)

Moving left/right is also relative to Space.Self, and because of the LookAt, you move around the opponent rather then simply left/right in world space

![Fight topdown](/assets/images/projects/wwelf/melftt-fight-topdown.gif)

## Player Movement

If the player gets too close to the opponent, they spin out and move back relative to the opponent, this was a VERY last minute addition, with the push to GitHub happening only an hour from the deadline of the jam.

The player also has a hard set hit cooldown of 0.4 seconds. The punch animation will always play, but the hit (and its sound) will only play if the distance between the player and the opponent is smaller then 1.8f

## Opponent Movement

The opponent movement is a long and very poorly written chain of if statements, that check the distance between the player, or do something by random chance

![Characters](/assets/images/projects/wwelf/opponent-range.png)

Sections are explained using the distance between the player and the opponent based on the grid, the visualization uses GILLgamesh's stats

1. `distance < 1.2` Push the player (the spin animation, temporary stun)
2. `distance > 1.2 and < 1.8` Does... nothing, one of the bugs still left in the game, you can corner the opponent and win easily
3. `distance > 1.8 and < 2.3` Try to punch the player, fails if on cooldown, otherwise instantly punches random using either the left or right fist
4. `distance > 1.8 and < 3.5` Using the `lungeChance`, randomly moves forwards or backwards, this changes every 0.5 seconds which is also hard coded
5. `distance > 3.5` Move towards the player

The opponent moves left, idles, or moves right randomly, and this changes every `randomHorizontalCycleSpeed` seconds, which is 2 for GILLgamesh

# Characters

![Characters](/assets/images/projects/wwelf/characters.png)

There are 5 characters, Krampus, Dark Krampus, GILLgamesh, Melftt, and Nickey Chestnut. Every opponent has its own stats in game, all in one, very big, Enemy script... Which in hindsight was maybe not the best way to implement it, but hey it's a game jam, who cares

| | Dark Krampus | GILLgamesh | Melftt | Nickey Chestnut |
| - | - | - | - | - |
| Speed | 4 | 4 | 3 | 2.5 |
| Horizontal Cycle Speed | 1 | 2 | 2 | 3 |
| Min Target Distance | 1.8 | 1.8 | 1.8 | 2 |
| Max Target Distance | 3.5 | 3.5 | 3.5 | 4 |
| Hit Distance | 2.3 | 2.3 | 2.3 | 2.5 |
| Max Health | 65 | 30 | 50 | 30 |
| Sidestep Speed | 2.2 | 5 | 2.2 | 0.7 |
| Lunge Speed | 1.3 | 1.6 | 1 | 0.6 |
| Lunge Chance | 0.5 | 0.3 | 0.5 | 0.5 |
| Hit Chance | 0.7 | 0.3 | 0.55 | 0.4 |
| Hit Cooldown | 2 | 0.4 | 1.5 | 1.3 |

# Shaders & Art

We were quick to establish a PS1/Y2K like style, with vertex snapping, pixelation, and bitcrushed sound effects. I made the shader for vertex snapping, which was based on the original implementation of a skin in [Hedge Runner](https://fdw.fyi/project/hedge-runner/)

Because of the way the vertex snapping was implemented, we needed to make all materials derive from the shader, which certainly made a mess haha, alas it's a game jam and we weren't worried about how clean it was

![Vertex Snapping](/assets/images/projects/wwelf/vertex-snapping.gif)
![Vertex Snapping Shader](/assets/images/projects/wwelf/vertex-snapping-shader.png)

And not to forget! The scene itself, set in a basement of all places, last minute the artists made an audience of elves, a trash bin, and a punching bag to decorate the scene, because only half a day before the deadline the scene was empty except the computer and the boxing ring itself
![Scene in engine](/assets/images/projects/wwelf/scene.png)

# Fun Facts

W.W.Elf doesn't use a single rigidbody! I want to say also no colliders, but technically there is one single collider in the game, it's used to clamp the player and the opponent positions in the bounds of the boxing ring
![Proof of single collider](/assets/images/projects/wwelf/single-collider.png)

The complete game is made in a single scene, with a single camera that has a little script to move it to some pivot points. It caused a lot of cross-referencing in almost all scripts near the end of development.

# Funny Screenshots

When we were first messing with the vertex snapping settings, I pushed it too high and this came out
![Super Pixelated Krampus](/assets/images/projects/wwelf/super-pixelated-krampus.png)

When I was first testing the enemy movement, I put the values the wrong way around, and the opponent just... left
![Opponent Leaving](/assets/images/projects/wwelf/opponent-leaving.gif)

And finally, model testing with Nickey Chestnut mixed with the barebones punching and movement of the player
![Nickey Chestnut Movement Test](/assets/images/projects/wwelf/nc-movement-test.gif)
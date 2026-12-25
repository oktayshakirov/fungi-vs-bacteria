# Fungi vs Bacteria

![Fungi vs Bacteria](https://oktayshakirov.com/assets/images/projects/fungi-vs-bacteria.webp)

A 3D tower defense game for iOS and Android. The bacteria are coming, and only your mushrooms stand in the way.

[App Store](https://apps.apple.com/us/app/fungi-vs-bacteria/id6815334040) · [Google Play](https://play.google.com/store/apps/details?id=com.shadev.fungivsbacteria) · [About the game](https://oktayshakirov.com/projects/fungi-vs-bacteria/)

| | | |
|---|---|---|
| ![Defend your colony](Screenshots/google-play/01-defend-your-colony.png) | ![Outsmart every wave](Screenshots/google-play/03-outsmart-every-wave.png) | ![Brace for the boss](Screenshots/google-play/04-brace-for-the-boss.png) |

## The game

- **Eight mushroom towers.** Fast ones, freezing ones, poison, fire, a sniper, and two that help their neighbors.
- **Bacteria with tricks.** Swarms, shields, healers, ones that split when they die, and bosses.
- **Seven worlds, 70 levels,** from a green meadow to tundra and lava.
- **Boosters** for the moment when it goes wrong: a bomb, a frost wave or a shield.

## How it is built

- **Unity 6 and C#.** Game code is in `Assets/Scripts`, editor tools in `Assets/Editor`.
- **Worlds drawn by code.** Islands, clouds and grounds are generated, so each world gets its own look without its own set of models. Bases and nests come from Blender.
- **A balance simulator.** Nobody can replay 70 levels by hand after every small change. `Assets/Editor/BalanceSim.cs` plays all of them in seconds and writes down how each one went. In the editor: `Tools > Balance > Simulate All Levels`.

## Running it

1. Install Unity 6000.2.9f1 with the iOS or Android module.
2. Clone the repository and open the folder in Unity Hub.

`LevelProgress.UnlockAll` is on in the editor and in Development Builds, so every level is open while you test.

## More

- [GUIDELINES.md](GUIDELINES.md): the original design plan for the first version
- [UNITY_MERGE.md](UNITY_MERGE.md): setting up Git to merge Unity scenes and prefabs

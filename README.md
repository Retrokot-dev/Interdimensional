[English](README.md) | [Русский](README.ru.md)

# Interdimensional

***This project is no longer maintained. Bugs are possible.***

- **Type:** team project (game jam "Where We Are Not")
- **My role:** overall narrative design (together with the team), development of the "Impossible Space" level, bug fixing
- **Tech stack:** Unity 2022.3.9f1, Blender, Krita
- **Platform:** Windows

## Description

A game demo developed during the "Where We Are Not" game jam. The main character is a tester of a technology for ultra-long-distance travel between worlds. However, during the test the technology fails and the portal closes, leaving the tester in another world. The hero needs to return to their own world using a portal-opening device built into their suit, at places of "thin edges" between worlds.

This is the first project with the team's new lineup, and also an experiment with portal mechanics.

## Controls

- Mouse - Camera
- WASD – Move
- E – Interact
- Space – Jump
- Hold F – Open a portal

## Demo

<a href="https://www.youtube.com/watch?v=-G4i_CI-kco">
  <img src="img/watch-demo.svg" width="220" alt="Watch demo">
</a>

## Screenshots

| ![Main menu](img/menu.png) | ![World 1](img/world-1.png) |
|---|---|
| Main menu | World 1 - Unstable Gravity |
| ![World 2](img/world-2.png) | ![World 3](img/world-3.png) |
| World 2 - Dream Forest | World 3 - Burning World |
| ![World 4](img/world-4.png) | ![World 4.1](img/world-41.png) |
| World 4 - Impossible Space (Looped Staircase) | World 4 - Impossible Space (Chaotic) |
| ![World 5](img/world-5.png) | ![World 6](img/world-6.png) |
| World 5 - Frozen World | World 6 - Stockpile World |

## What I worked on

- **Narrative design (together with the team):** the team was new, so the main goal of the project was to get used to each other and bring newcomers into the work. To do this, each participant made their own level, and the story had to connect worlds of varying quality of execution and take into account one member's wish to work with the portal mechanic. Together with several team members, I worked on the narrative design.
- **"Impossible Space" level:** the jam was experimental for the team, and portals became the main mechanic, so I decided to work with "illusions": looped movement, changes of perspective. The reference was M. C. Escher's work "Relativity": first the player arrives at an infinite flight of stairs, and then at an impossible space. The result was a level with an infinite staircase and several "chaotic" staircases, but I could not fully develop the level (see the retrospective).
- **Bug fixing:** helping the team fix bugs.

## Retrospective

- The main shortcoming of my part is the unfinished "Impossible Space" level. Because of how the portals were implemented, the virtual cameras could not see through the level's geometry, so the staircases had to be placed far from each other. As a result, this part of the level looks empty and unfinished. Today this could probably be solved with an oblique camera projection aligned to the portal frame, but at the time we did not have a solution. Also, plain staircases alone look dull, and after the infinite flight of stairs, the second part of the level is just a very long trek from one portal to another. The level would have been better with more variety, using planes and arches to build a maze, or with a stronger focus on perspective tricks: for example, a break in the path that, from the player's point of view, initially looks like a solid passage.
- The demo ends on the sixth level without an ending, because the player cannot make the required jump.
- The demo turned out controversial: most levels are just a "walk" through the created map. Many ideas were not implemented due to lack of experience and changes during development. Nevertheless, the team considered the project successful in terms of its original goals: participants tried different aspects of game creation and chose roles and areas of interest for future projects.

## Assets and credits

This project is non-commercial. Rights to third-party materials belong to their authors.

- ProBuilder – Unity Technologies
- [Translucent Crystals](https://assetstore.unity.com/packages/3d/environments/fantasy/translucent-crystals-106274) – SineVFX
- [Stylized Wood Textures](https://assetstore.unity.com/packages/2d/textures-materials/wood/stylized-wood-textures-213607) – Camisado Studios
- [Free Sci-Fi Office Pack](https://assetstore.unity.com/packages/3d/environments/sci-fi/free-sci-fi-office-pack-195067) – Terresquall
- [Old Water Well](https://assetstore.unity.com/packages/3d/environments/old-water-well-138903) – Miling
- [Hand Painted Nature Kit LITE](https://assetstore.unity.com/packages/3d/environments/hand-painted-nature-kit-lite-69220) – Silver Cats
- [Particle Pack | Starter Assets](https://assetstore.unity.com/packages/vfx/particles/particle-pack-starter-assets-127325) – Unity Technologies
- [Sci Fi Space Soldier PolygonR](https://assetstore.unity.com/packages/3d/characters/humanoids/sci-fi/sci-fi-space-soldier-polygonr-66384) – PolygonR
- [Nature Pack – Low Poly Trees & Bushes](https://assetstore.unity.com/packages/3d/vegetation/nature-pack-low-poly-trees-bushes-210184) – Downtown Game Studio
- [Abandoned House](https://sketchfab.com/3d-models/abandoned-house-a0c01ce35a474545b805c0739806aace) – Sengchor, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [Blue whale](https://sketchfab.com/3d-models/blue-whale-98f39ec637474e5fae8c4fc38869ea44) – misaooo, [CC BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/)
- [Sci-fi Door Loops](https://sketchfab.com/3d-models/sci-fi-door-loops-1fe448392407438dbfdc7b92030bdd5e) – maxwelle1023 (на основе модели «SciFi Door 5» автора TooManyDemons), [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [Old kerosene / oil lamp](https://sketchfab.com/3d-models/old-kerosene-oil-lamp-free-for-download-ed58301fd5854d9ab6341f9c86c97008) – Scritta, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [Paper debris v2](https://sketchfab.com/3d-models/paper-debris-v2-00e6bacc8029415fb970f03651d5ee2d) – Sousinho, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [European Beech 3D Model](https://www.cgtrader.com/free-3d-models/plant/leaf/european-beech-3d-model) – Gugurun

The list of assets may be incomplete.

If you are the author of any asset and would like to clarify the attribution or have the material removed from the build, please contact me via Issues in this repository.

## Running the game

Download the archive from the Releases section of this repository, unpack it and run the game's executable. A Windows PC is required.
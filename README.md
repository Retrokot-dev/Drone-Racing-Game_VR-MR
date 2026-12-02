[English](README.md) | [Русский](README.ru.md)

# Drone Project

- **Type:** Team project
- **My role:** Team lead, developer, technical artist
- **Tech stack:** Unity 6000.0.58f2, Blender, Krita
- **Platform:** VR (first-person view) and MR (third-person view). Target device: Meta Quest 3

## Description

A drone racing game with two modes: first-person VR, viewed through an in-game tablet, and third-person MR. The player pilots a drone through a course of checkpoint rings against the clock. In MR mode, players can add and remove rings to build their own course. The game also features a local leaderboard and settings for sound and control sensitivity.

## Demo

<a href="https://youtu.be/TbtRcgpbA5o">
    <img src="img/watch-demo.svg" width="220" alt="Watch the demo">
</a>

## Screenshots

| ![Режим MR](img/mr.png) |
|---|---|
| Режим MR | 
| ![Режим VR](img/vr.png)  |
| Режим VR |

## What I Worked On

- **Team leadership:** I served as team lead, responsible for task distribution and team communication.
- **Drone:** The controls are arcade-style and the drone can't flip over, so anyone can play. Movement and turns retain inertia, which makes flight feel a bit more realistic. The player controls engine power for altitude, horizontal flight, yaw rotation, and camera tilt in VR mode. For personalization, I added adjustable control sensitivity. For deeper immersion, I added drone tilt (roll and pitch), propeller animations, a drone sound that depends on engine power, and a wind sound in VR that changes with altitude.
- **Map boundary:** A "signal" mechanic. If the player leaves the allowed area, interference appears on the screen, and if they stay out of bounds, they are sent back to the start.
- **Checkpoint rings:** The ring model and logic, along with the system that manages them. The timer starts when the player passes through the first ring. For MR mode, I adapted the system so players can add and remove rings and build their own course.
- **Tech art:** Once the modules were finished, I set up the scene's lighting and fog, smoke VFX for the chimneys, object instancing and LODs, and added a few billboards to fill empty gaps and make the map look more realistic.

## Retrospective

- Due to lack of time, the lighting and skybox are somewhat unfinished and look rather washed out. The grayness suits the map stylistically (an abandoned factory and quarry), but I think a slightly more contrasty image would be more pleasing for the player.
- Because of my inexperience as a team lead, there were minor shortcomings in task distribution and deadlines, though they were all resolved quickly.
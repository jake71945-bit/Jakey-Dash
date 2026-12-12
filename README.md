# Jakey Dash

A small 2D platformer prototype built in **Unity 6 (C#)** for Sandy Studios Ltd. The player runs and jumps through a short level, collects coins, avoids hazards and reaches the goal flag to win. The project was planned, developed and evaluated using **test-driven development (TDD)**.

> **Author:** Jake Clarke
> **Module:** cross-platform programing 
> **Repository:** https://github.com/jake71945-bit/Jakey-dash-2026-12-09_03-38-11.git
---
## How to play

| Action | Keys |
|---|---|
| Move left / right | `A` / `D` or the left / right arrow keys |
| Jump | `Space` (only while standing on the ground) |

**Goal:** collect the required number of coins (shown in the HUD as `Coins: x/y`) and then touch the green goal flag.

**Hazards:** the red squares cost you 1 health each time you touch them. You start with 3 health. At 0 health the game is lost.

**Menu:**
- **Play** starts the level.
- **Quit** closes the game.

**End screens:**
- **YOU WIN!** appears when you reach the flag with enough coins.
- **GAME OVER** appears when your health reaches 0.
- Both screens let you play again or return to the main menu.

---

## Features

1. **Movement**: left and right running.
2. **Jumping** with a ground check, so you cannot jump in mid-air.
3. **Collectible coins** that add to the score.
4. **Hazards** that reduce health.
5. **Goal flag** that wins the game when enough coins have been collected.
6. **HUD** showing coins collected and current health.
7. **Win and Game Over screens** with restart and menu buttons.
8. **Main menu** with two buttons (Play and Quit).
9. **Offline high score** saved on the device between sessions *(remove this line if you did not build it)*.

---

## Requirements

- **Unity Hub** and **Unity 6.6 (6000.6.6f1)**. Other versions may work but are untested.
- Windows, macOS or Linux (any platform Unity supports).
- Git (or GitHub Desktop) to clone the project.

---

## Getting started

1. Clone the repository:
   ```
   git clone https://github.com/jake71945-bit/Jakey-dash-2026-12-09_03-38-11.git
   ```
2. Open **Unity Hub** and choose **Add → Add project from disk**, then select the cloned folder.
3. Open it with **Unity 6.6 (6000.6.6f1)**. The first import can take a few minutes.
4. In the Project window, open `Assets/Scenes/MainMenu`.
5. Press **Play**.

> If Unity asks about **TMP Essentials**, click **Import TMP Essentials**.  
> If the keyboard does not respond, check **Edit → Project Settings → Player → Other Settings → Active Input Handling** is set to **Both**.

---

## Running the tests

The project uses the **Unity Test Framework** (NUnit).

1. Open **Window → General → Test Runner**.
2. Select the **EditMode** tab and click **Run All**. These are the unit tests for the game logic.
3. Select the **PlayMode** tab and click **Run All**. These test movement, collisions, the menu and the end screens in a running scene.

All tests should pass.

---

## Test-driven development approach

Every feature followed the same cycle:

1. **Red:** write a failing test first.
2. **Green:** write the minimum code to make it pass.
3. **Refactor and re-run:** tidy the code and re-run every test (this is the regression check).

The commit history shows this rhythm, for example `Add failing unit tests for ScoreManager (TC1)` followed by `Implement ScoreManager, TC1 passing`.

### Test cases

| ID | Area | Type | What it checks |
|---|---|---|---|
| TC1 | `ScoreManager` | Unit (EditMode) | Coins add to the score, reset works, best score is kept |
| TC2 | `HealthSystem` | Unit (EditMode) | Damage reduces health, health never goes below 0, the death event fires once, negative damage is ignored |
| TC3 | `GameStateManager` | Unit (EditMode) | State changes between Menu, Playing, Won and Lost, and invalid changes are rejected |
| TC4 | `PlayerController` movement | Play Mode | Moving right increases the player's X position |
| TC5 | `PlayerController` jump | Play Mode | Jumping works when grounded and is ignored in mid-air |
| TC6 | Whole suite | Regression | All tests re-run after each new feature |
| TC7 | Main menu | Acceptance | The Play button loads the level |
| TC8 | Full game loop | Acceptance | Menu → play → win or lose → return to menu |
| TC10 | `Coin` | Play Mode | Player pickup adds to the score and removes the coin; other objects are ignored |
| TC11 | `Hazard` | Play Mode | Player contact reduces health; fatal damage loses the game |
| TC12 | `HudFormatter` | Unit (EditMode) | HUD text is formatted correctly and clamps invalid values |
| TC13 | `EndScreenController` | Play Mode | Only the correct panel appears for a win or a loss |
| TC14 | `GoalFlag` | Play Mode | The flag wins only when enough coins are collected |
| TC15 | `HighScoreRepository` | Unit (EditMode) | The best score is saved, loaded, ignores lower or negative values and survives corrupt data *(remove if not built)* |

---

## Project structure

```
Assets/
├── Scenes/            MainMenu and Level1
├── Prefabs/           Coin and Hazard prefabs
├── Scripts/           Game code (GameScripts assembly)
│   ├── ScoreManager.cs
│   ├── HealthSystem.cs
│   ├── GameStateManager.cs
│   ├── GameManager.cs
│   ├── PlayerController.cs
│   ├── Coin.cs
│   ├── Hazard.cs
│   ├── GoalFlag.cs
│   ├── HudFormatter.cs
│   ├── HudController.cs
│   ├── EndScreenController.cs
│   └── MenuController.cs
└── Tests/
    ├── EditMode/      Unit tests (EditModeTests assembly)
    └── PlayMode/      Play Mode tests (PlayModeTests assembly)
```

### Design notes

- **Object-oriented design:** the game rules live in plain C# classes (`ScoreManager`, `HealthSystem`, `GameStateManager`). Unity components such as `Coin`, `Hazard` and `GoalFlag` are thin wrappers that report to a central `GameManager`.
- **Separation for testability:** keeping logic out of `MonoBehaviour` classes lets it be unit tested quickly without loading a scene.
- **Assembly definitions:** game code and test code are separate assemblies, so the tests can reference the game without the game depending on the tests.

---

## Secure development practices

- **Input validation:** score, health and damage values are clamped or rejected when invalid (for example negative damage is ignored, and health can never go below zero). Each of these rules has a test.
- **State protection:** `GameStateManager` rejects invalid transitions, such as winning before the game has started or dying after a win.
- **Defensive coding:** components check for missing references before use, and event subscriptions are removed when objects are destroyed.
- **Safe data loading:** the saved high score is parsed defensively, and corrupt or negative data falls back to 0.
- **Version control hygiene:** a Unity `.gitignore` keeps generated folders (`Library`, `Temp`, `Logs`) and local files out of the repository, and no secrets or keys are stored in the project.

---

## Version control

The project is developed on GitHub using small, descriptive commits that follow the TDD cycle. The commit history is intended as evidence of the red, green and refactor process.

---

## Known limitations and future work

- The online leaderboard extension (syncing scores to a central service through an API) was scoped out because of time. The offline high score is the only persistence in this prototype.
- The level is a single short scene with fixed hazards and coins.
- The art is placeholder shapes. There is no audio.
- The camera is fixed. A follow camera would be needed for a longer level.

---

## Acknowledgements

- Built with [Unity](https://unity.com) and the Unity Test Framework (NUnit).
- Movement and jumping started from Pandemonium's *Unity 2D Platformer for Complete Beginners* tutorial series on YouTube.

---

## Author

Jake Clarke
[Module / course]  
[Date]

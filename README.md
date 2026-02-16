# Unity 2D Platformer Tutorial Project

Small learning project for core 2D platformer mechanics in Unity.

## Environment

- Unity Editor: `6000.3.8f1` (Unity 6)
- Main playable scene: `Assets/Scenes/GameScene.unity`
- Build Settings scene: `Assets/Scenes/GameScene.unity`

## What Is Implemented

### Player (`Assets/Scripts/Player.cs`)

- Horizontal movement via `Input.GetAxis("Horizontal")`
- Jump + one extra air jump (`extraJumpsValue = 1`)
- Ground check with `Physics2D.OverlapCircle`
- Animation switching: idle/run/jump/fall
- Damage handling from objects tagged `Damage`
- On zero health: reloads `GameScene`

### Moving Platform (`Assets/Scripts/MovingPlatform.cs`)

- Moves between waypoint transforms (`points[]`)
- Parents player while standing on platform
- Unparents player when leaving platform

### Enemy Patrol Script (`Assets/Scripts/Enemy.cs`)

- Waypoint-based movement and sprite flipping logic
- Script exists in project; not currently attached in `GameScene`

## Controls

- Move: `A/D` or `Left/Right Arrow`
- Jump: `Space`

## Project Structure (Relevant Folders)

- `Assets/Scenes` - playable scene(s)
- `Assets/Scripts` - gameplay scripts
- `Assets/Animations` - animation clips/controllers
- `Assets/Settings` - input + URP settings assets
- `Assets/Simple 2D Platformer BE2` - imported tutorial/art pack content
- `Packages/manifest.json` - Unity package dependencies
- `ProjectSettings` - editor/project configuration

## Setup

1. Open project in Unity `6000.3.8f1`.
2. Open `Assets/Scenes/GameScene.unity`.
3. Press Play.

## Input System Note

This project includes the new Input System package and an input actions asset (`Assets/Settings/InputSystem_Actions.inputactions`), while `Player.cs` currently uses legacy `Input.*` APIs.

Use `Active Input Handling = Both` (Project Settings > Player) if needed for compatibility.

## Main Dependencies

From `Packages/manifest.json`:

- `com.unity.render-pipelines.universal`
- `com.unity.inputsystem`
- `com.unity.2d.*` packages (animation, spriteshape, tilemap, tooling)

## Known Gaps / Next Tutorial Steps

- Attach/configure an enemy object that uses `Enemy.cs` in `GameScene`
- Add UI for health and game-over state
- Add checkpoints/spawn points instead of full scene reload on death
- Optionally migrate player input to full Input System actions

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
- Damage handling from objects tagged `Damage` (25 damage per hit)
- Visual feedback: sprite flashes red when taking damage
- Health bar UI display (Image component with fillAmount)
- Coin collection system (tracks collected coins)
- On zero health: reloads `GameScene`

### Moving Platform (`Assets/Scripts/MovingPlatform.cs`)

- Moves between waypoint transforms (`points[]`)
- Parents player while standing on platform
- Unparents player when leaving platform

### Enemy (`Assets/Scripts/Enemy.cs`)

- Waypoint-based patrol movement
- Sprite flipping based on movement direction
- Tagged as `Damage` - deals 25 damage to player on collision
- Enemy prefab (`Assets/Enemy.prefab`) configured with animations
- Enemy animations: run cycle with `ActualEnemy.controller`

### Coin Collection System (`Assets/Scripts/Coin.cs`)

- Collectible coins (Bronze, Silver, Gold variants)
- Increments player's coin count on collection
- Coins destroyed upon collection
- Coin prefabs with spin animations available

### Win Condition (`Assets/Scripts/Flag.cs`)

- Flag object triggers win state when player touches it
- Pauses game (`Time.timeScale = 0`)
- Activates win UI panel

### Game Restart (`Assets/Scripts/RestartGame.cs`)

- Button script to restart the game
- Resets time scale and reloads `GameScene`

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

## Game Features

- **Health System**: Player starts with 100 health, takes 25 damage from enemies
- **Coin Collection**: Collect coins throughout the level
- **Win Condition**: Reach the flag to win
- **Enemy Encounters**: Avoid or defeat patrolling enemies
- **Visual Feedback**: Health bar and damage flash effects

## Known Gaps / Next Tutorial Steps

- Add checkpoints/spawn points instead of full scene reload on death
- Add coin counter UI display
- Optionally migrate player input to full Input System actions
- Add sound effects for coin collection, damage, and win condition

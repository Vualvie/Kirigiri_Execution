# Kirigiri_Execution - Assignment 1 (Media Technology)

**Author:** Alihan (MT-2404 Group)
**Project:** A Danganronpa-inspired runner with procedural generation.

### 🎮 About the game
The player controls a character (Kirigiri) who moves along an endless conveyor.
- **Goal:** Collect 5 Monomi to open the exit.
- **Controls:** Left/right arrows (or A/D) to change lanes.

### ⚙️ Technical features
1. **Spawn System:** 9 game lanes. Spawn chances: 
   - Monokuma (Obstacle): 40%
   - Monomi (Collect): 10%
   - Board (2-lane obstacle): 20%
   - Void: 30%
2. **Win/Fail Logic:** - Victory upon reaching the Exit Gate with 5 items.
   - Death upon colliding with Monokuma, the Board, or the bottom of the hammer (Press).
3. **Hammer System:** The `HammerPress` script synchronizes the fall animation, the impact sound, and the camera shake (`CameraShake`).

### 📂 Folder Structure
- `/Scripts` - All C# scripts (LevelManager, SpawnManager, etc.)
- `/Prefabs` - Custom objects with colliders and tags.
- `/Audio` - Impact sounds and background music.

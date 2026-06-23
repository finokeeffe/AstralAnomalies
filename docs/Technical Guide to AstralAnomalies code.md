# Technical Guide to AstralAnomalies Code

> **Purpose:** A visual, drill-down reference for understanding how AstralAnomalies is wired together — scripts, scenes, prefabs, audio, and graphics — so you can troubleshoot bugs and implement new features quickly.

---

## Table of Contents

1. [At a Glance](#1-at-a-glance)
2. [Project Layout](#2-project-layout)
3. [The Big Picture — How Everything Connects](#3-the-big-picture--how-everything-connects)
4. [Scene Architecture (MainScene)](#4-scene-architecture-mainscene)
5. [C# Class Map & Inheritance](#5-c-class-map--inheritance)
6. [Dependency Graph — Who Calls Whom](#6-dependency-graph--who-calls-whom)
7. [Events & Communication](#7-events--communication)
8. [Runtime Flow Diagrams](#8-runtime-flow-diagrams)
9. [Prefabs — Composition & Scripts](#9-prefabs--composition--scripts)
10. [Assets — Graphics, Audio & Animation](#10-assets--graphics-audio--animation)
11. [Physics, Tags & Layers](#11-physics-tags--layers)
12. [Script Reference (Drill-Down)](#12-script-reference-drill-down)
13. [Troubleshooting Guide](#13-troubleshooting-guide)
14. [Where to Hook New Features](#14-where-to-hook-new-features)

---

## 1. At a Glance

| Property | Value |
|----------|-------|
| **Engine** | Unity 6000.0.60f1 |
| **Render pipeline** | Universal Render Pipeline (URP) — 2D |
| **Genre** | Top-down 2D space shooter |
| **Scenes** | Single scene: `Assets/Scenes/MainScene.unity` |
| **Custom scripts** | 20 C# `MonoBehaviour` classes in `Assets/Scripts/` |
| **Namespaces** | None — all classes are in the global namespace |
| **Assemblies** | Default `Assembly-CSharp` (no `.asmdef` files) |
| **Entry point** | Scene load → `WaveManager.Start()` kicks off wave 1 |

### Architectural style (in one sentence)

There is **no central GameManager**. Gameplay is driven by a **distributed set of managers** (singletons + scene objects), with **`Health.OnDeath`** as the primary event bus for death handling, and **direct singleton calls** for score and audio.

```mermaid
mindmap
  root((AstralAnomalies))
    Scene
      MainScene only
      Player in-scene
      GameSystems hub
    Managers
      AudioManager singleton
      ScoreManager singleton
      WaveManager coroutines
      GameOverManager UI
    Combat
      Health component
      Bullet triggers
      EnemyDamage triggers
    Enemies
      Enemy abstract base
      Drone Chaser Asteroid
    Assets
      4 gameplay prefabs
      Sprites Animations Audio
      Tilemap backgrounds
```

---

## 2. Project Layout

```
AstralAnomalies/
├── Assets/
│   ├── Audio/                  ← SFX clips (.wav, .mp3)
│   ├── Graphics/
│   │   ├── Animations/         ← Animator controllers + clips
│   │   ├── Fonts/              ← PressStart2P TMP font
│   │   └── Sprites/            ← Spritesheets, tiles, tile palette
│   ├── Prefabs/                ← EnemyDrone, Asteroid, EnemyChaser, PlayerBullet
│   ├── Scenes/
│   │   └── MainScene.unity     ← Entire game (only build scene)
│   ├── Scripts/                ← All 20 custom C# scripts
│   ├── Settings/               ← URP + Renderer2D assets
│   └── TextMesh Pro/           ← TMP package resources
├── Packages/manifest.json
└── ProjectSettings/
```

### Script inventory (quick lookup)

| Category | Scripts |
|----------|---------|
| **Managers** | `AudioManager`, `ScoreManager`, `WaveManager`, `EnemySpawner`, `GameOverManager` |
| **Player** | `PlayerController`, `WeaponController`, `PlayerHealth`, `CameraFollow` |
| **Combat** | `Health`, `Bullet`, `EnemyDamage` |
| **Enemies** | `Enemy` (abstract), `DroneEnemy`, `ChaserEnemy`, `AsteroidEnemy` |
| **UI** | `HealthUI`, `ScoreUI` |
| **Environment** | `ParallaxBackground`, `TilemapLooper` *(orphaned — not in scene)* |

---

## 3. The Big Picture — How Everything Connects

This diagram shows the **logical systems** and their primary relationships. Solid arrows = direct calls or serialized references. Dashed arrows = event subscriptions.

```mermaid
flowchart TB
    subgraph ENTRY["🚀 Entry & Loop"]
        WM[WaveManager]
        ES[EnemySpawner]
        WM -->|"SpawnEnemy()"| ES
        ES -->|"Instantiate"| EP[Enemy Prefabs]
    end

    subgraph PLAYER["🎮 Player"]
        PC[PlayerController]
        WC[WeaponController]
        PH[PlayerHealth]
        HP[Health on Player]
        PC --- HP
        WC -->|"Instantiate"| BP[PlayerBullet Prefab]
        PH -->|"subscribes OnDeath"| HP
    end

    subgraph COMBAT["⚔️ Combat"]
        BUL[Bullet]
        ED[EnemyDamage]
        HE[Health on Enemies]
        BUL -->|"OnTriggerEnter2D → TakeDamage"| HE
        ED -->|"OnTriggerEnter2D → TakeDamage"| HP
        EP --> HE
        EP --> ED
    end

    subgraph MGR["📦 Singleton Managers"]
        AM[AudioManager]
        SM[ScoreManager]
        GOM[GameOverManager]
    end

    subgraph UI["🖥️ UI"]
        HUI[HealthUI]
        SUI[ScoreUI]
        GOP[GameOverPanel]
    end

    WC --> AM
    BUL --> HE
    HE -->|"OnDeath → Die()"| SM
    HE -->|"OnDeath → Die()"| AM
    ED --> AM
    HP -->|"OnDeath → HandleDeath()"| GOM
    PH --> AM
    GOM --> SM
    GOM --> GOP
    HUI -->|"polls GetCurrentHealth()"| HP
    SUI -->|"polls GetScore()"| SM

    EP -->|"Move() chases"| PC
    CF[CameraFollow] --> PC
    PB[ParallaxBackground] --> PC

    style AM fill:#4a90d9,color:#fff
    style SM fill:#4a90d9,color:#fff
    style HP fill:#e74c3c,color:#fff
    style HE fill:#e74c3c,color:#fff
```

### Game state lifecycle

```mermaid
stateDiagram-v2
    [*] --> SceneLoad: App starts
    SceneLoad --> Gameplay: Awake/Start complete
    Gameplay --> Gameplay: Waves spawn, combat runs
    Gameplay --> GameOver: Player Health reaches 0
    GameOver --> Gameplay: Restart button reloads scene
    note right of Gameplay
        Time.timeScale = 1
        Player active
        Waves loop forever
    end note
    note right of GameOver
        Time.timeScale = 0
        Player hidden
        Final score shown
    end note
```

---

## 4. Scene Architecture (MainScene)

Everything lives in one scene. There is **no main menu** and **no additive scene loading**.

### Scene hierarchy

```mermaid
graph TD
    ROOT[MainScene Root Objects]

    ROOT --> CAM[Main Camera<br/>+ CameraFollow]
    ROOT --> LIGHT[Global Light 2D]
    ROOT --> GRID[Grid]
    ROOT --> PLAYER[Player]
    ROOT --> GS[GameSystems]
    ROOT --> SP[SpawnPoints]
    ROOT --> CANVAS[Canvas]
    ROOT --> EV[EventSystem]

    GRID --> BORDER[Border Tilemap<br/>+ ParallaxBackground<br/>+ TilemapCollider2D]
    GRID --> NEBULA[Nebula Tilemap<br/>+ ParallaxBackground]

    GS --> AM[AudioManager]
    GS --> SM[ScoreManager]
    GS --> ES[EnemySpawner]
    GS --> WM[WaveManager]
    GS --> UI[UIManager<br/>HealthUI + ScoreUI]
    GS --> GO[GameOverManager]

    SP --> TOP[TopSpawn]
    SP --> LEFT[LeftSpawn]
    SP --> RIGHT[RightSpawn]

    PLAYER --> FP[Firepoint child]

    CANVAS --> HI[HealthImage]
    CANVAS --> ST[ScoreText]
    CANVAS --> GOP[GameOverPanel]
    GOP --> RB[RestartButton]
    GOP --> FST[FinalScoreText]
    GOP --> GOT[GameOverText]

    style GS fill:#2ecc71,color:#fff
    style PLAYER fill:#3498db,color:#fff
    style CANVAS fill:#9b59b6,color:#fff
```

### Scene flow (player journey)

```mermaid
flowchart LR
    A[Launch] --> B[Load MainScene]
    B --> C[Wave 1 begins]
    C --> D[Player moves & shoots]
    D --> E[Enemies spawn & collide]
    E --> F{Player alive?}
    F -->|Yes| C
    F -->|No| G[Game Over panel]
    G --> H[Restart clicked]
    H --> B

    click B "Assets/Scenes/MainScene.unity"
```

### Player GameObject components (scene-placed, not a prefab)

| Component | Role |
|-----------|------|
| `SpriteRenderer` | Spaceship sprite |
| `Rigidbody2D` | Physics movement |
| `BoxCollider2D` | Player collision body |
| `Animator` | Idle / move animation |
| `AudioSource` | Looping thruster (`engine_thrust2.mp3`) |
| `PlayerController` | WASD / arrow movement |
| `WeaponController` | Space-bar shooting |
| `Health` | HP pool (max 5 in scene) |
| `PlayerHealth` | Death → game over |
| **Tag:** `Player` · **Layer:** `Player` (6) | Used by `ChaserEnemy` and `EnemyDamage` |

### GameSystems wiring (Inspector references)

| Object | Key serialized references |
|--------|---------------------------|
| `WaveManager` | `enemySpawner`, `timeBetweenWaves=9`, `spawnDelay=0.8` |
| `EnemySpawner` | 3 enemy prefabs, 3 spawn point transforms |
| `PlayerHealth` | `GameOverManager` reference |
| `HealthUI` | Player `Health`, heart sprites, `Image` |
| `GameOverManager` | `gameOverPanel`, `finalScoreText` |
| `CameraFollow` | Player transform, offset |
| `ParallaxBackground` (×2) | Player transform, parallax amount |

---

## 5. C# Class Map & Inheritance

### Inheritance tree

```mermaid
classDiagram
    direction TB

    class MonoBehaviour {
        <<Unity>>
    }

    class Enemy {
        <<abstract>>
        #Health health
        #Rigidbody2D rb
        -int scoreValue
        -float moveSpeed
        -float lifeTime
        #SetupComponents()
        #abstract Move()
        #Die()
        #GetMoveSpeed() float
    }

    class DroneEnemy {
        +Move() down
    }

    class ChaserEnemy {
        -Transform player
        +Move() homing
        -FindPlayer()
    }

    class AsteroidEnemy {
        -float horizontalDirection
        +Move() diagonal + rotate
        -ChooseRandomDirection()
        -RotateAsteroid()
    }

    class Health {
        -int maxHealth
        -int currentHealth
        +event Action OnDeath
        +TakeDamage(int)
        +GetCurrentHealth() int
        +GetMaxHealth() int
    }

    class AudioManager {
        +static Instance
        +PlayShootSound()
        +PlayEnemyDeathSound()
        +PlayGameOverSound()
        +PlayPlayerDamageSound()
    }

    class ScoreManager {
        +static Instance
        +AddScore(int)
        +GetScore() int
    }

    MonoBehaviour <|-- Enemy
    Enemy <|-- DroneEnemy
    Enemy <|-- ChaserEnemy
    Enemy <|-- AsteroidEnemy
    MonoBehaviour <|-- Health
    MonoBehaviour <|-- AudioManager
    MonoBehaviour <|-- ScoreManager

    Enemy --> Health : GetComponent
    Enemy --> ScoreManager : Die()
    Enemy --> AudioManager : Die()
    ChaserEnemy ..> "Tag: Player" : FindGameObjectWithTag
```

### All classes by responsibility

```mermaid
block-beta
    columns 4

    block:Managers:2
        columns 2
        AudioManager["AudioManager\n(singleton)"]
        ScoreManager["ScoreManager\n(singleton)"]
        WaveManager["WaveManager"]
        EnemySpawner["EnemySpawner"]
        GameOverManager["GameOverManager"]
    end

    block:Player:2
        columns 2
        PlayerController["PlayerController"]
        WeaponController["WeaponController"]
        PlayerHealth["PlayerHealth"]
        CameraFollow["CameraFollow"]
    end

    block:Combat:2
        columns 2
        Health["Health"]
        Bullet["Bullet"]
        EnemyDamage["EnemyDamage"]
        Enemy["Enemy (abstract)"]
    end

    block:Enemies:2
        columns 3
        DroneEnemy["DroneEnemy"]
        ChaserEnemy["ChaserEnemy"]
        AsteroidEnemy["AsteroidEnemy"]
    end

    block:UI:2
        columns 2
        HealthUI["HealthUI"]
        ScoreUI["ScoreUI"]
    end

    block:Env:2
        columns 2
        ParallaxBackground["ParallaxBackground"]
        TilemapLooper["TilemapLooper\n(unused)"]
    end
```

---

## 6. Dependency Graph — Who Calls Whom

### Full class-to-class dependency matrix

| Class | Depends on | Connection type |
|-------|------------|-----------------|
| `WaveManager` | `EnemySpawner` | `[SerializeField]` |
| `EnemySpawner` | Enemy prefabs, spawn `Transform`s | `[SerializeField]` |
| `Enemy` | `Health`, `Rigidbody2D`, `ScoreManager`, `AudioManager` | Component + singleton |
| `ChaserEnemy` | `Enemy`, Player tag | Inheritance + `FindGameObjectWithTag` |
| `DroneEnemy` | `Enemy` | Inheritance |
| `AsteroidEnemy` | `Enemy` | Inheritance |
| `Bullet` | `Health` | `OnTriggerEnter2D` collision |
| `EnemyDamage` | `Health`, `AudioManager`, `"Player"` tag | Trigger + singleton |
| `WeaponController` | Bullet prefab, `AudioManager` | Instantiate + singleton |
| `PlayerController` | `Rigidbody2D`, `Animator`, `AudioSource` | `GetComponent` / serialized |
| `PlayerHealth` | `Health`, `GameOverManager`, `AudioManager` | Event + serialized + singleton |
| `Health` | *(none)* | Leaf component |
| `HealthUI` | `Health`, UI `Image`, sprites | Serialized + polling |
| `ScoreUI` | `ScoreManager`, `TMP_Text` | Singleton + polling |
| `GameOverManager` | `ScoreManager`, UI, `SceneManager` | Singleton + serialized |
| `CameraFollow` | Player `Transform` | Serialized |
| `ParallaxBackground` | Player `Transform` | Public field |
| `TilemapLooper` | Player `Transform` | Public field *(unused)* |

### Dependency graph (classes as nodes)

```mermaid
graph LR
    subgraph Core["Core Components"]
        Health
    end

    subgraph Singletons["Singletons"]
        AudioManager
        ScoreManager
    end

    subgraph Spawning["Spawning Chain"]
        WaveManager --> EnemySpawner
        EnemySpawner --> DroneEnemy
        EnemySpawner --> ChaserEnemy
        EnemySpawner --> AsteroidEnemy
    end

    subgraph EnemyHierarchy["Enemy Hierarchy"]
        Enemy --> DroneEnemy
        Enemy --> ChaserEnemy
        Enemy --> AsteroidEnemy
        Enemy --> Health
        Enemy --> ScoreManager
        Enemy --> AudioManager
    end

    subgraph PlayerChain["Player Chain"]
        WeaponController --> Bullet
        WeaponController --> AudioManager
        Bullet --> Health
        EnemyDamage --> Health
        EnemyDamage --> AudioManager
        PlayerHealth --> Health
        PlayerHealth --> GameOverManager
        PlayerHealth --> AudioManager
    end

    subgraph UIChain["UI Chain"]
        HealthUI --> Health
        ScoreUI --> ScoreManager
        GameOverManager --> ScoreManager
    end

    ChaserEnemy -.->|"FindGameObjectWithTag"| PlayerController
```

---

## 7. Events & Communication

AstralAnomalies uses **three communication patterns**. Understanding which pattern applies where is key to debugging.

```mermaid
flowchart TB
    subgraph P1["① C# Events (decoupled)"]
        H[Health.OnDeath]
        H --> E_DIE[Enemy.Die]
        H --> P_DIE[PlayerHealth.HandleDeath]
    end

    subgraph P2["② Singleton calls (imperative)"]
        WC[WeaponController] --> AM[AudioManager]
        EN[Enemy.Die] --> SM[ScoreManager]
        EN --> AM
        ED[EnemyDamage] --> AM
        PH[PlayerHealth] --> AM
    end

    subgraph P3["③ Unity UI Events"]
        BTN[RestartButton.onClick] --> GOM[GameOverManager.RestartGame]
    end

    subgraph P4["④ Polling (every frame)"]
        HUI[HealthUI.Update] --> H2[Health.GetCurrentHealth]
        SUI[ScoreUI.Update] --> SM2[ScoreManager.GetScore]
    end

    style P1 fill:#27ae60,color:#fff
    style P2 fill:#2980b9,color:#fff
    style P3 fill:#8e44ad,color:#fff
    style P4 fill:#d35400,color:#fff
```

### Event reference table

| Source | Mechanism | Listeners / Targets | When fired |
|--------|-----------|---------------------|------------|
| `Health.OnDeath` | `event Action` | `Enemy.Die`, `PlayerHealth.HandleDeath` | `currentHealth <= 0` |
| `RestartButton` | `Button.onClick` | `GameOverManager.RestartGame()` | Player clicks restart |
| `AudioManager.Instance.*` | Direct call | Various callers | Shoot, hit, death, game over |
| `ScoreManager.Instance.*` | Direct call | `Enemy.Die`, UI readers | Enemy killed / UI update |

> **Not used:** ScriptableObject event channels, message buses, `UnityEvent` fields on custom scripts, observer pattern on `ScoreManager`.

---

## 8. Runtime Flow Diagrams

### 8.1 Unity lifecycle — what runs when

```mermaid
sequenceDiagram
    autonumber
    participant Unity
    participant Singletons as AudioManager + ScoreManager
    participant WM as WaveManager
    participant Player as Player scripts
    participant Enemies as Spawned enemies

    Unity->>Singletons: Awake() — register Instance
    Unity->>Player: Awake/Start — subscribe Health.OnDeath
    Unity->>WM: Start() — StartNextWave()
    WM->>WM: StartCoroutine(SpawnWave)

    loop Every frame (Update)
        Player->>Player: Input, shooting, animator, thruster audio
        Note over Player: HealthUI & ScoreUI poll state
    end

    loop Every physics tick (FixedUpdate)
        Player->>Player: Apply velocity
        Enemies->>Enemies: Enemy.Move()
    end
```

### 8.2 Wave spawning loop

```mermaid
flowchart TD
    START[WaveManager.Start] --> CORO[StartCoroutine SpawnWave]
    CORO --> CALC["enemiesToSpawn = currentWave + 2"]
    CALC --> LOOP{For each enemy}
    LOOP --> SPAWN[EnemySpawner.SpawnEnemy]
    SPAWN --> RAND["Random prefab + random spawn point"]
    RAND --> INST[Instantiate enemy prefab]
    INST --> WAIT1[Wait spawnDelay 0.8s]
    WAIT1 --> LOOP
    LOOP -->|Done| INC[currentWave++]
    INC --> WAIT2[Wait timeBetweenWaves 9s]
    WAIT2 --> CORO

    style CALC fill:#f39c12,color:#000
```

**Wave size progression:** Wave 1 → 3 enemies, Wave 2 → 4, Wave 3 → 5, … (linear `wave + 2`).

### 8.3 Combat — bullet hits enemy

```mermaid
sequenceDiagram
    participant Player
    participant WC as WeaponController
    participant AM as AudioManager
    participant Bullet
    participant Enemy
    participant Health
    participant SM as ScoreManager

    Player->>WC: Hold Space
    WC->>Bullet: Instantiate at Firepoint
    WC->>AM: PlayShootSound()
    Bullet->>Enemy: OnTriggerEnter2D
    Bullet->>Health: TakeDamage(damage)
    Health->>Health: currentHealth -= damage
    alt HP <= 0
        Health->>Enemy: OnDeath event
        Enemy->>SM: AddScore(scoreValue)
        Enemy->>AM: PlayEnemyDeathSound()
        Enemy->>Enemy: Destroy(gameObject)
    end
    Bullet->>Bullet: Destroy(self)
```

### 8.4 Combat — enemy hits player

```mermaid
sequenceDiagram
    participant Enemy
    participant ED as EnemyDamage
    participant PH as Player Health
    participant AM as AudioManager
    participant PHealth as PlayerHealth
    participant GOM as GameOverManager

    Enemy->>ED: OnTriggerEnter2D (Player tag)
    ED->>PH: TakeDamage(damage)
    ED->>AM: PlayPlayerDamageSound()
    ED->>Enemy: Destroy(enemy)
    alt Player HP <= 0
        PH->>PHealth: OnDeath event
        PHealth->>AM: PlayGameOverSound()
        PHealth->>GOM: ShowGameOver()
        GOM->>GOM: Time.timeScale = 0
        PHealth->>Player: SetActive(false)
    end
```

### 8.5 Game over & restart

```mermaid
sequenceDiagram
    participant BTN as Restart Button
    participant GOM as GameOverManager
    participant SM as ScoreManager
    participant Unity as SceneManager

    Note over GOM: ShowGameOver already ran
    GOM->>SM: GetScore() for final display
    BTN->>GOM: RestartGame()
    GOM->>GOM: Time.timeScale = 1
    GOM->>Unity: LoadScene(active buildIndex)
    Note over Unity: Full scene reload resets all state
```

---

## 9. Prefabs — Composition & Scripts

All gameplay prefabs live in `Assets/Prefabs/`.

### Prefab overview diagram

```mermaid
graph TB
    subgraph PREFABS["Assets/Prefabs/"]
        DRONE[EnemyDrone.prefab]
        AST[Asteroid.prefab]
        CHASER[EnemyChaser.prefab]
        BUL[PlayerBullet.prefab]
    end

    subgraph DRONE_COMP["EnemyDrone components"]
        D1[DroneEnemy]
        D2[Health maxHP=3]
        D3[EnemyDamage dmg=1]
        D4[SpriteRenderer + Animator]
        D5[Rigidbody2D + CircleCollider2D trigger]
    end

    subgraph AST_COMP["Asteroid components"]
        A1[AsteroidEnemy]
        A2[Health maxHP=4]
        A3[EnemyDamage dmg=1]
        A4[SpriteRenderer]
        A5[Rigidbody2D + CircleCollider2D trigger]
    end

    subgraph CHASER_COMP["EnemyChaser components"]
        C1[ChaserEnemy]
        C2[Health maxHP=2]
        C3[EnemyDamage dmg=1]
        C4[SpriteRenderer + Animator]
        C5[Rigidbody2D + CircleCollider2D trigger]
    end

    subgraph BUL_COMP["PlayerBullet components"]
        B1[Bullet speed=8 lifetime=3 dmg=1]
        B2[SpriteRenderer]
        B3[Rigidbody2D + CircleCollider2D trigger]
    end

    DRONE --> DRONE_COMP
    AST --> AST_COMP
    CHASER --> CHASER_COMP
    BUL --> BUL_COMP

    ES[EnemySpawner] -->|"random pick"| DRONE
    ES --> AST
    ES --> CHASER
    WC[WeaponController] -->|"Instantiate"| BUL
```

### Prefab stat table

| Prefab | Script | Score | Speed | Max HP | Damage | Layer |
|--------|--------|-------|-------|--------|--------|-------|
| `EnemyDrone.prefab` | `DroneEnemy` | 100 | 2.5 | 3 | 1 | Enemy (7) |
| `Asteroid.prefab` | `AsteroidEnemy` | 50 | 3.5 | 4 | 1 | Enemy (7) |
| `EnemyChaser.prefab` | `ChaserEnemy` | 150 | 4.5 | 2 | 1 | Enemy (7) |
| `PlayerBullet.prefab` | `Bullet` | — | 8 | — | 1 | PlayerBullet (8) |

### Shared enemy prefab pattern

Every enemy prefab follows the same **component recipe**:

```
GameObject (Layer: Enemy)
├── [EnemyType]Enemy script     ← movement behaviour (Template Method)
├── Health                        ← shared HP + OnDeath event
├── EnemyDamage                   ← contact damage to player; destroys self on hit
├── SpriteRenderer                ← visual
├── Rigidbody2D                   ← physics movement
└── CircleCollider2D (Is Trigger) ← trigger-based collision
```

---

## 10. Assets — Graphics, Audio & Animation

### Asset → script reference map

```mermaid
flowchart LR
    subgraph AUDIO["Assets/Audio/"]
        LASER[lazer_shot.wav]
        EDIE[enemy_die.wav]
        GO[game_Over.mp3]
        PHIT[player_hit.mp3]
        THR2[engine_thrust2.mp3]
        THR1[engine_thrust.mp3]
        BEEP[beep.wav]
    end

    subgraph GFX["Assets/Graphics/"]
        SS[SpaceshipSpritesheet]
        ALIEN[AlienSpritesheet]
        CHASER_S[ChaserSpritesheet]
        AST_S[AsteroidSpritesheet]
        HEARTS[HealthUISpritesheet]
        TILES[Border + Nebula tiles]
        ANIMS[Animator controllers]
        FONT[PressStart2P SDF]
    end

    AM[AudioManager] --> LASER
    AM --> EDIE
    AM --> GO
    AM --> PHIT

    PLAYER[Player AudioSource] --> THR2

    PLAYER_SR[Player SpriteRenderer] --> SS
    DRONE_SR[Drone SpriteRenderer] --> ALIEN
    CHASER_SR[Chaser SpriteRenderer] --> CHASER_S
    AST_SR[Asteroid SpriteRenderer] --> AST_S
    BUL_SR[Bullet SpriteRenderer] --> CHASER_S

    HUI[HealthUI] --> HEARTS
    BORDER_TM[Border Tilemap] --> TILES
    NEBULA_TM[Nebula Tilemap] --> TILES
    UI_TEXT[ScoreText / GameOverText] --> FONT

    THR1 -.->|"unused"| X1[—]
    BEEP -.->|"unused"| X2[—]

    style THR1 stroke-dasharray: 5 5
    style BEEP stroke-dasharray: 5 5
```

### Audio reference table

| File | Used by | Trigger |
|------|---------|---------|
| `lazer_shot.wav` | `AudioManager.shootSound` | Player shoots |
| `enemy_die.wav` | `AudioManager.enemyDeathSound` | Enemy killed |
| `game_Over.mp3` | `AudioManager.gameOverSound` | Player dies |
| `player_hit.mp3` | `AudioManager.playerDamageSound` | Enemy touches player |
| `engine_thrust2.mp3` | Player `AudioSource` (loop) | Player moving |
| `engine_thrust.mp3` | — | **Not wired** |
| `beep.wav` | — | **Not wired** |

> **Pattern:** All audio is assigned via **Inspector serialization**. No `Resources.Load` or Addressables.

### Graphics folder structure

| Path | Contents | Referenced by |
|------|----------|---------------|
| `Graphics/Sprites/SpaceshipSpritesheet.png` | Player ship | Player `SpriteRenderer` |
| `Graphics/Sprites/AlienSpritesheet.png` | Drone alien | `EnemyDrone` prefab |
| `Graphics/Sprites/ChaserSpritesheet.png` | Chaser + bullet | `EnemyChaser` + `PlayerBullet` |
| `Graphics/Sprites/AsteroidSpritesheet.png` | Asteroid | `Asteroid` prefab |
| `Graphics/Sprites/HealthUISpritesheet.png` | 6 heart states | `HealthUI` serialized sprites |
| `Graphics/Sprites/Border*.png`, `Nebula*.png` | Tile sources | Border/Nebula tilemaps |
| `Graphics/Animations/*.controller` | Animator controllers | Player, Drone, Chaser, Asteroid |
| `Graphics/Fonts/PressStart2P-Regular SDF.asset` | Retro pixel font | All TMP UI text |

### Animation controllers

| Controller | Clips | Driven by |
|------------|-------|-----------|
| `PlayerAnimator.controller` | `Player_Idle`, `Player_Move` | `PlayerController` sets `isMoving` bool |
| `DroneAnimator.controller` | `Drone_Move` | Auto-plays on drone |
| `ChaserAnimator.controller` | `Chaser_Move` | Auto-plays on chaser |
| `AsteroidAnimator.controller` | `Asteroid_Move` | Auto-plays on asteroid |

---

## 11. Physics, Tags & Layers

Collision behaviour depends on **layers** and **trigger colliders**. Use this table when hits aren't registering.

```mermaid
flowchart LR
    subgraph Layers
        L6[Layer 6: Player]
        L7[Layer 7: Enemy]
        L8[Layer 8: PlayerBullet]
        L9[Layer 9: Boundary]
    end

    BUL[PlayerBullet<br/>Layer 8] -->|"trigger"| ENEM[Enemy<br/>Layer 7]
    ENEM -->|"EnemyDamage trigger"| PLAY[Player<br/>Layer 6]
    PLAY -->|"solid collider"| BOUND[Border Tilemap<br/>Layer 9]

    style BUL fill:#3498db,color:#fff
    style ENEM fill:#e74c3c,color:#fff
    style PLAY fill:#2ecc71,color:#fff
```

| Layer | Index | Objects | Collider type |
|-------|-------|---------|---------------|
| `Player` | 6 | Player GameObject | Solid (`BoxCollider2D`) |
| `Enemy` | 7 | All enemy prefabs | Trigger (`CircleCollider2D`) |
| `PlayerBullet` | 8 | `PlayerBullet` prefab | Trigger (`CircleCollider2D`) |
| `Boundary` | 9 | Border tilemap | Solid (`TilemapCollider2D`) |

| Tag | Used by |
|-----|---------|
| `Player` | `EnemyDamage` (filter), `ChaserEnemy.FindPlayer()` |

---

## 12. Script Reference (Drill-Down)

Click a script path in your IDE to jump to source. Below is a one-line summary plus key relationships for each file.

### Managers & systems

| Script | Path | Summary |
|--------|------|---------|
| **AudioManager** | `Assets/Scripts/AudioManager.cs` | Singleton SFX service. One `AudioSource`, four clips. Called from weapon, enemies, player damage/death. |
| **ScoreManager** | `Assets/Scripts/ScoreManager.cs` | Singleton score counter. `AddScore()` on enemy death; `GetScore()` polled by UI. |
| **WaveManager** | `Assets/Scripts/WaveManager.cs` | Coroutine loop: spawn `wave+2` enemies, wait, repeat. Entry point for enemy flow. |
| **EnemySpawner** | `Assets/Scripts/EnemySpawner.cs` | Picks random prefab + random spawn point, `Instantiate`s. |
| **GameOverManager** | `Assets/Scripts/GameOverManager.cs` | Shows panel, freezes time, displays final score. `RestartGame()` reloads scene. |

### Player

| Script | Path | Summary |
|--------|------|---------|
| **PlayerController** | `Assets/Scripts/PlayerController.cs` | Legacy Input axes → `Rigidbody2D` velocity. Drives animator + thruster audio. |
| **WeaponController** | `Assets/Scripts/WeaponController.cs` | Space key → instantiate bullet at `Firepoint`. Rate-limited by `fireRate`. |
| **PlayerHealth** | `Assets/Scripts/PlayerHealth.cs` | Subscribes to `Health.OnDeath` → game over sound + panel + hide player. |
| **CameraFollow** | `Assets/Scripts/CameraFollow.cs` | `LateUpdate` snap camera to player + offset. |

### Combat

| Script | Path | Summary |
|--------|------|---------|
| **Health** | `Assets/Scripts/Health.cs` | Shared HP component. Fires `OnDeath` when HP ≤ 0. **Central to all death logic.** |
| **Bullet** | `Assets/Scripts/Bullet.cs` | Moves upward via `Rigidbody2D`. Trigger hit → `Health.TakeDamage()` → self-destruct. |
| **EnemyDamage** | `Assets/Scripts/EnemyDamage.cs` | Enemy trigger touches `Player` tag → damage player → play hit SFX → destroy enemy. |

### Enemies

| Script | Path | Summary |
|--------|------|---------|
| **Enemy** | `Assets/Scripts/Enemy.cs` | Abstract base. Template Method: `FixedUpdate` → `Move()`. Death → score + SFX. Auto-destroy after `lifeTime`. |
| **DroneEnemy** | `Assets/Scripts/DroneEnemy.cs` | Moves straight down. Simplest enemy. |
| **ChaserEnemy** | `Assets/Scripts/ChaserEnemy.cs` | Finds player by tag, homing movement each `FixedUpdate`. |
| **AsteroidEnemy** | `Assets/Scripts/AsteroidEnemy.cs` | Diagonal drift + continuous rotation. |

### UI

| Script | Path | Summary |
|--------|------|---------|
| **HealthUI** | `Assets/Scripts/HealthUI.cs` | Polls player `Health` every frame, swaps heart sprite (5→0). |
| **ScoreUI** | `Assets/Scripts/ScoreUI.cs` | Polls `ScoreManager` every frame, updates TMP label. |

### Environment

| Script | Path | Summary |
|--------|------|---------|
| **ParallaxBackground** | `Assets/Scripts/ParallaxBackground.cs` | Scrolls tilemap slower than player for depth effect. On Border + Nebula. |
| **TilemapLooper** | `Assets/Scripts/TilemapLooper.cs` | Infinite tile wrap logic. **Exists but not attached in MainScene.** |

---

## 13. Troubleshooting Guide

Use this decision tree when something isn't working.

```mermaid
flowchart TD
    ISSUE[Something broken?]

    ISSUE --> Q1{No sound?}
    Q1 -->|Yes| A1[Check AudioManager in GameSystems has clips assigned]
    A1 --> A1b[Check AudioManager.Instance is not null — duplicate singleton destroys extras]

    ISSUE --> Q2{Bullets don't damage enemies?}
    Q2 -->|Yes| A2[Enemy needs Health component]
    A2 --> A2b[Bullet + Enemy colliders must be Is Trigger]
    A2b --> A2c[Check Physics 2D layer collision matrix]

    ISSUE --> Q3{Enemies don't damage player?}
    Q3 -->|Yes| A3[Player must have tag Player]
    A3 --> A3b[Enemy needs EnemyDamage script]
    A3b --> A3c[Enemy collider must be trigger]

    ISSUE --> Q4{Score not updating?}
    Q4 -->|Yes| A4[ScoreManager must exist in GameSystems]
    A4 --> A4b[Enemy death goes through Health.OnDeath → Enemy.Die → AddScore]

    ISSUE --> Q5{Game over not showing?}
    Q5 -->|Yes| A5[PlayerHealth needs GameOverManager ref]
    A5 --> A5b[Health.OnDeath must fire — check maxHealth > 0]

    ISSUE --> Q6{No enemies spawning?}
    Q6 -->|Yes| A6[WaveManager needs EnemySpawner ref]
    A6 --> A6b[EnemySpawner needs prefabs + spawn points assigned]

    ISSUE --> Q7{Chaser doesn't chase?}
    Q7 -->|Yes| A7[Player tag must be set]
    A7 --> A7b[ChaserEnemy.FindPlayer runs in Start — player must exist then]

    ISSUE --> Q8{Restart doesn't work?}
    Q8 -->|Yes| A8[RestartButton onClick → GameOverManager.RestartGame]
    A8 --> A8b[MainScene must be in Build Settings index 0]
```

### Common null reference sources

| Symptom | Likely cause | Fix location |
|---------|--------------|--------------|
| `NullReferenceException` on shoot | `AudioManager.Instance` missing | Ensure `AudioManager` GameObject in scene |
| `NullReferenceException` on enemy death | `ScoreManager.Instance` missing | Ensure `ScoreManager` in `GameSystems` |
| Health UI stuck | `playerHealth` not assigned | `UIManager` → `HealthUI` Inspector |
| Game over panel blank score | `ScoreManager` destroyed or missing | Check singleton in scene |
| Bullet hits nothing | Target lacks `Health` component | Add `Health` to hit target |

---

## 14. Where to Hook New Features

Quick map of **extension points** by feature type.

```mermaid
flowchart TB
    subgraph Feature["I want to add…"]
        F1[New enemy type]
        F2[New weapon]
        F3[Power-ups]
        F4[Main menu]
        F5[Difficulty scaling]
        F6[Pooled objects]
        F7[New UI element]
        F8[New sound]
    end

    F1 --> S1["Extend Enemy, override Move()<br/>Create prefab with Health + EnemyDamage<br/>Add to EnemySpawner.enemyPrefabs"]
    F2 --> S2["New script on Player or modify WeaponController<br/>New bullet prefab if needed"]
    F3 --> S3["New prefab + trigger script<br/>Modify Health.TakeDamage or add buff system"]
    F4 --> S4["New scene + Build Settings<br/>Load MainScene from menu button"]
    F5 --> S5["Modify WaveManager.CalculateEnemiesForWave<br/>Or add ScriptableObject wave configs"]
    F6 --> S6["Replace Instantiate/Destroy in<br/>WeaponController, EnemySpawner, Bullet"]
    F7 --> S7["Add Canvas element<br/>New script polling singleton or Health"]
    F8 --> S8["Add clip to Assets/Audio<br/>Wire in AudioManager + new Play method"]

    style F1 fill:#3498db,color:#fff
    style F2 fill:#3498db,color:#fff
    style F3 fill:#3498db,color:#fff
    style F4 fill:#3498db,color:#fff
    style F5 fill:#3498db,color:#fff
    style F6 fill:#3498db,color:#fff
    style F7 fill:#3498db,color:#fff
    style F8 fill:#3498db,color:#fff
```

### Recommended patterns for growth

| Current limitation | Suggested improvement |
|--------------------|----------------------|
| No central game state | Introduce a `GameManager` enum state (`Playing`, `GameOver`, `Paused`) |
| UI polls every frame | Subscribe to score/health change events instead of `Update()` polling |
| `FindGameObjectWithTag` in Chaser | Serialize player reference or use a shared `PlayerRegistry` |
| No object pooling | Pool bullets and enemies to reduce GC spikes |
| Linear wave formula only | ScriptableObject wave definitions per level |
| `TilemapLooper` unused | Attach to Grid tilemaps or remove to avoid confusion |
| Input System package installed but unused | Migrate from legacy `Input` to `InputAction` assets |

---

## Appendix: Patterns Used

| Pattern | Where | Purpose |
|---------|-------|---------|
| **Singleton** | `AudioManager`, `ScoreManager` | Global access without scene references |
| **Template Method** | `Enemy` → subclasses | Shared lifecycle, custom `Move()` |
| **Composition** | `Health` on player & enemies | Reusable HP without inheritance |
| **Observer (C# event)** | `Health.OnDeath` | Decouple death from consequences |
| **Coroutine state loop** | `WaveManager` | Timed wave spawning without Update clutter |
| **Polling** | `HealthUI`, `ScoreUI` | Simple UI updates (could be improved) |

---

*Document generated from codebase analysis of AstralAnomalies. All script paths relative to project root `Assets/Scripts/`.*

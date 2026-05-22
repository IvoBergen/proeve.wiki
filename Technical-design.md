# 7. Technical Design

---

## 7.1. Clipboard System

### 7.1.1 Technical Summary

| Feature | Clipboard |
|--------|----------|
| Author | Akari Le |
| Branch | feature/clipboard |
| User Story | As a player I want to review collected clues in my Clipboard so that I can determine the type of ship I’m up against. |
| Status | ✅ Completed |

**Technical Description:**  
The Clipboard System is responsible for showing all collected clues in a clipboard UI. The clipboard is also used so the player can open and close the clipboard with `[TAB]`. The content updates automatically whenever new clues are added.

The system is connected to `ClueManager` for clue data, `GameStateManager` for open/close game-state updates, and `DialogueManager` to block opening while dialogue is active.

---

### 7.1.2 System Architecture

The Clipboard System is built around one main script: **Clipboard**.  
This script handles three core tasks: toggling the UI, updating clue text, and communicating open/close state to the rest of the game.

`ClueManager` acts as the central clue storage. When clues are added, it sends an `OnCluesChanged` event.  
`Clipboard` listens to this event and refreshes the text output directly.

The visual output is handled through a `TextMeshPro` reference set in the Unity Inspector. The script shows or hides the clipboard visuals by enabling/disabling child objects or the root UI object.

Before opening, the system checks `DialogueManager.Active`. If dialogue is active, opening is blocked. When the clipboard state changes, `Clipboard` calls `GameStateManager.OpenClipboard()` or `CloseClipboard()` so global game flow stays in sync.

**Main Components:**
- Clipboard (main controller)
- ClueManager (clue storage + events)
- TextMeshProUGUI (UI rendering)
- GameStateManager (global state updates)
- DialogueManager (interaction blocking)
- Clipboard UI objects

---

### 7.1.3 Logic Flow

- `Awake()` resolves references
- `OnEnable()` subscribes to `OnCluesChanged`
- `Start()` applies initial clipboard state
- `Update()` listens for `[TAB]`
- Opening is blocked if `DialogueManager.Active == true`
- `SetClipboardState()` toggles UI + updates GameStateManager
- `AddClue()` triggers `OnCluesChanged`
- `RefreshText()` rebuilds clue UI
- `OnDisable()` unsubscribes events

---

### 7.1.4 Script Responsibilities

- **Clipboard** → UI, input, state, rendering
- **ClueManager** → stores clues + events
- **Clue** → data model
- **ClueHolder** → adds clues from world
- **GameStateManager** → global gameplay state
- **DialogueManager** → prevents interaction conflicts

---

### 7.1.5 Data Structure

- `List<Clue>` → source of truth
- `OnCluesChanged` → event system
- `Clue`:
  - `clueName`
  - `clueType`
  - `clueText`

UI rendering:
- `Clipboard.RefreshText()` builds multiline string output

---

### 7.1.6 Dependencies

- Clipboard → ClueManager
- Clipboard → TextMeshProUGUI
- Clipboard → GameStateManager
- Clipboard → DialogueManager
- ClueHolder → ClueManager

---

### 7.1.7 Fail States

- Missing ClueManager → no updates
- Missing TextMeshPro → no UI output
- Missing GameStateManager → no global sync
- Missing DialogueManager → UI conflicts
- Duplicate clues → repeated entries
- Empty list → expected empty UI

---

### 7.1.8 Debug/Testing

- `[TAB]` toggle test
- Dialogue blocking test
- Event update test
- Start-state validation
- Lifecycle unsubscribe test
- Order consistency test

---

### 7.1.9 Reflection

Strong separation between data and UI. Event-driven system reduces coupling. Improvements: duplicate prevention, sorting by type, stronger reference validation.

---

## 7.2. Interaction System

### 7.2.1 Technical Summary

| Feature | Interaction System |
|--------|-------------------|
| Author | Owen Stas & Akari Le |
| Branch | Feature/InteractionSystem |
| User Story | As a player I want to interact with my surroundings so I can make progress in the game. |
| Status | ✅ Completed |

Raycast-based interaction system for world objects.

---

### 7.2.2 System Architecture

- Player casts forward raycast
- Detects interactable object
- Shows “Press E” UI
- On input → calls interaction function
- Interactables define behavior (dialogue, clues, etc.)

**Components:**
- InteractionRaycast
- Interactable
- UIHolder

---

### 7.2.3 Logic Flow

- Raycast forward
- Detect interactable
- Show UI prompt
- Press E → trigger interaction
- Execute object-specific logic

---

### 7.2.4 Script Responsibilities

- InteractionRaycast → detection + triggering
- Interactable → behavior definition

---

### 7.2.5 Data Structure

- `float InteractionRange = 3f`
- interaction event
- UI GameObject

---

### 7.2.6 Dependencies

- UI system only (interaction prompt)

---

### 7.2.7 Fail States

- Broken object → no interaction
- Movement continues during interaction
- Multi-action objects may fail if not implemented properly

---

### 7.2.8 Debug/Testing

- Range test
- Input test (E key)
- Movement bug fixed via velocity reset

---

### 7.2.9 Reflection

Works well for simple interactions. Needs better handling for multi-outcome interactions and movement locking.

---

## 7.3 Dialogue System

### 7.3.1 Technical Summary

| Feature | Dialogue System |
|--------|----------------|
| Author | Ivo Bergen |
| Branch | Feature/DialogueSystem |
| User Story | As a player I want to talk to NPCs so I can learn more about my surroundings. |
| Status | ✅ Completed |

Core system for NPC conversations, clues, and minigame triggers.

---

### 7.3.2 System Architecture

- DialogueManager controls flow
- DialogueTrigger starts dialogue
- NPC holds both components
- Dialogue content defined in inspector

---

### 7.3.3 Logic Flow

- Awake() initializes queue + UI
- Player interacts NPC
- BeginDialogue() starts conversation
- ShowNextLine() progresses dialogue
- EndDialogue() finishes session

---

### 7.3.4 Script Responsibilities

- DialogueManager → flow control
- Dialogue → data container
- DialogueTrigger → interaction starter

---

### 7.3.5 Data Structure

- List of sound effects:
  - name
  - AudioClip

Functions:
- Play()
- PlayLoop()
- StopLoop()

---

### 7.3.6 Dependencies

- Gameplay scripts → SoundManager
- Unity Events → SoundManager
- InteractionSystem → DialogueTrigger

---

### 7.3.7 Fail States

- Missing SoundManager → no audio
- Invalid sound name → no playback
- Missing clip → failure
- Loop not stopped → infinite audio

---

### 7.3.8 Debug/Testing

- Direct playback tests
- Unity Event integration
- Loop testing
- Stress testing multiple triggers

---

### 7.3.9 Reflection

Dialogue system successfully connects storytelling with gameplay and clue progression.

## 7.4 Movement System

| Feature | PlayerMovement |
|--------|---------------|
| Author | Christiaan Oostwouder |
| Branch | Feature/PlayerMovement |
| User Story | As a player I want to be able to walk so I can play the game |
| Status | ✅ Completed |

The player locomotion is handled via `PlayerMovement.cs`. This system uses Rigidbody physics instead of direct transform movement to ensure proper interaction with the environment.

---

### 7.4.1 Core Features

**Physics-Driven Movement**  
Movement is applied using `AddForce` inside `FixedUpdate()`. This keeps physics stable and prevents clipping through objects at high speed.

**Directional Orientation**  
Movement is calculated relative to an `_orientation` Transform so that “forward” always matches where the player is looking.

**Slope Handling**  
A raycast checks the ground angle. If a slope is detected:
- Movement is projected onto the surface using `Vector3.ProjectOnPlane`
- Gravity is disabled on slopes to reduce unwanted sliding

**Movement Control Toggle**  
`movementdisabled` can freeze player input and velocity, useful for cutscenes or UI states.

---

### 7.4.2 Overview

A responsive first-person controller built on physics. The goal is smooth movement on flat terrain and stable behaviour on slopes and stairs.

---

### 7.4.3 User Stories

- Move using WASD to navigate the world  
- Look around with mouse input  
- Maintain stable movement on slopes without floating or bouncing  

---

### 7.4.4 Technical Breakdown

**Rigidbody Movement**
- Uses physics instead of `Transform.Translate`
- Ensures collisions and gravity behave naturally

**Orientation-Based Input**
- WASD input is converted relative to `_orientation`
- Camera direction defines movement direction

**Slope Logic**
- Raycast detects surface normal
- Movement is projected onto slope plane

**Mouse Look Integration**
- X-axis rotates player body
- Y-axis rotates camera with clamping to prevent flipping

---

### 7.4.5 Components & Setup

Required Unity components:

- Rigidbody  
  - Freeze Rotation X and Z
- Capsule Collider  
- Orientation Transform (empty GameObject for forward direction)

---

### 7.4.6 Variables

- `_moveSpeed` → movement speed
- `_maxSlopeAngle` → maximum climbable slope
- `movementdisabled` → disables all movement input

---

### 7.4.7 Controls

- WASD / Arrow Keys → movement  
- Mouse → camera look  
- Alpha 0 → debug reset (GameReset trigger)

---

### 7.4.8 Next Steps

- Sprint system  
- Footstep audio based on movement speed  
- Improved friction/drag tuning for stopping behaviour  

---

---

## 7.5 PlayerCam

| Feature | PlayerCam |
|--------|----------|
| Author | Christiaan Oostwouder |
| Branch | Feature/PlayerMovement |
| User Story | As a player I want to look around with the mouse without camera clipping issues |
| Status | ✅ Completed |

Handles first-person camera rotation and prevents clipping into geometry.

---

### 7.5.1 Overview

`PlayerCam.cs` manages mouse-based camera rotation and maintains a stable visual experience using collision handling and near-clip adjustments.

It works together with `PlayerMovement.cs` by driving the `_orientation` transform.

---

### 7.5.2 Core Features

**Separated Axis Control**
- Yaw (X mouse axis) rotates player body
- Pitch (Y mouse axis) rotates camera only
- Prevents full rotation flipping

**Camera Collision Prevention**
Uses a `SphereCast` from player to camera target:

- Detects obstacles between player and camera
- Pulls camera forward when collision occurs
- Maintains smooth camera transition

**Near Clip Protection**
- Adjusts `nearClipPlane` dynamically
- Prevents mesh slicing in tight spaces

**Input Locking**
- `_movementDisabled` disables camera input during cutscenes or dialogue

---

### 7.5.3 Technical Breakdown

**Rotation System**
- Mouse input is sampled in `Update()`
- Yaw updates `_orientation`
- Pitch is clamped to prevent over-rotation

**Camera Collision Logic**
- SphereCast checks path between player and camera anchor
- If hit detected:
  - Camera position is shortened
  - Padding is applied to avoid clipping

---

### 7.5.4 Components & Setup

- Main Camera → attach `PlayerCam`
- `_orientation` → player body reference
- `_cameraAnchor` → desired camera position (optional)

---

### 7.5.5 Inspector Variables

- `_movementDisabled` → disables camera input
- `sensX` / `sensY` → mouse sensitivity
- `_cameraCollisionMask` → collision layers
- `_cameraProbeRadius` → SphereCast radius
- `_wallPadding` → distance from walls
- `_targetNearClip` → forced near clip value

---

### 7.5.6 Controls

- Mouse X → rotate player
- Mouse Y → tilt camera
- Cursor locked at game start

---

---

## 7.6 Clues System

| Feature | Clues System |
|--------|-------------|
| Author | Akari Le |
| Status | ✅ Completed |

System responsible for storing and displaying collected clues.

---

### 7.6.1 Overview

Players collect clues in the world, which are stored centrally and displayed in the clipboard UI.

---

### 7.6.2 System Architecture

| Component | Responsibility |
|-----------|--------------|
| ClueManager | Stores all clues |
| ClueHolder | World interaction object |
| Clue | Data model |

**Flow:**
1. Player interacts with ClueHolder  
2. ClueHolder checks `_collected`  
3. Clue is sent to ClueManager  
4. ClueManager stores it in list  
5. `OnCluesChanged` triggers  
6. Clipboard updates automatically  

---

### 7.6.3 Logic Flow

- Clue exists in scene via `ClueHolder`
- Player interacts through Interaction System
- `Interact()` → `AddClueToManager()`
- Duplicate prevention via `_collected`
- Clue added to `ClueManager`
- Event triggers UI refresh

---

### 7.6.4 Script Responsibilities

**ClueManager**
- Stores clues
- Provides access methods
- Triggers update events

Key methods:
- `AddClue()`
- `GetAllClues()`
- `GetClueByName()`

**ClueHolder**
- Holds scene clue data
- Handles interaction
- Prevents duplicates

**Clue**
- Data container:
  - name
  - type
  - text

---

### 7.6.5 Data Structure

**Clue Fields**

| Field | Type | Description |
|------|------|------------|
| clueName | string | Identifier |
| clueType | ClueType | Category |
| clueText | string | Display text |

**ClueType Enum**
- Letter → written clues  
- Photo → visual clues  
- NPC → dialogue clues  

**Storage**
- `List<Clue>` inside ClueManager

---

### 7.6.6 Dependencies

- Interaction System → triggers ClueHolder
- Clipboard → reads ClueManager
- Event system → `OnCluesChanged`

---

### 7.6.7 Fail States

- Missing ClueManager → no storage
- Duplicate collection → repeated entries
- Missing clue data → broken UI entries
- No event listener → UI not updating

---

### 7.6.8 Debug/Testing

- Interaction validation
- Clipboard update checks
- Duplicate prevention testing
- Scene transition persistence tests
- UI refresh verification

Debug tools:
- `Debug.Log(clues.Count)`
- `Debug.Log(clue.clueName)`

---

### 7.6.9 Reflection

The system is lightweight and scalable. Centralizing storage in `ClueManager` and using event-driven updates improved performance and reduced coupling.

Future improvements:
- Save/load system for persistence
- Unique ID system instead of name-based matching
- Better scalability for larger clue sets

## 7.7 Boat Guess System

| Feature | Guess System |
|--------|--------------|
| Author | Owen Stas |
| Status | ✅ Completed |

### Overview
Final gameplay system where player guesses enemy ship.

---

### Flow
Clipboard → ShipManager → GuessSystem → Win/Lose UI

---

### Data
ShipInfo:
- CurrentShipName
- isEnemy

ShipManager:
- AllNames[]

GuessUI:
- active
- TMP text
- yes/no pointers

---

### Edge Cases
- Missing names break UI
- Misaligned arrays cause incorrect assignment
- Too many/few names cause logic errors

---

### Debug
- Debug logs for ship validation
- Clipboard integration testing

---

## 7.8 Timer System

| Feature | Timer |
|--------|------|
| Author | Owen Stas |

### Overview
Countdown timer to add pressure to gameplay.

---

### Data
- isPaused
- currentTime
- startTime (120)
- TMP timer text
- timeOver event

---

### Notes
Requires correct scene setup.

---

## 7.9 NPC Movement

Basic NPC movement system for environmental life.
(No additional documentation provided)

---

## 7.10 Electricity Puzzle

| Feature | Energy Puzzle |
|--------|----------------|

### Overview
Grid-based circuit puzzle to activate ship radar.

---

### Flow
Radar off → Puzzle → Solve → Radar on

---

### Architecture
- EnergyPuzzleModule
- PuzzleTile
- LightController

---

### Data
- Grid size (5x5)
- Tile spacing (0.1)
- PuzzleSolved event

---

### Logic
- Procedural generation
- Path validation (A*)
- Connectivity check

---

### Fail States
- Timer loss only

---

### Reflection
Stable generation system, occasional rotation edge cases.

---

## 7.11 Chef Minigame

| Feature | Chef Minigame |
|--------|---------------|

### Overview
Timing-based minigame where player cuts vegetables with SPACE.

---

### Flow
NPC → Start → Arrow moves → Hit timing → Progress → Finish

---

### Architecture
- MinigameTriggerer
- HitCounter
- GenerateCutSpots
- HitCutSpots
- ArrowMover

---

### Logic
- Awake(): setup
- OnEnable(): listeners
- Start(): init values
- Update(): movement + checks
- Completion triggers event

---

### Data
- Sound effects system:
  - name
  - clip
  - Play / Loop / Stop

---

### Dependencies
- SoundManager
- Unity Events

---

### Fail States
- Missing audio system
- Invalid sound keys
- Loop bugs

---

### Reflection
Modular and clean minigame structure with strong event-driven flow.

# 7.12 Sound System

## 7.12.1 Technical Summary

| Feature | Sound System |
|--------|--------------|
| Author | Owen Stas |
| Branch | Feature/SoundManager & Feature/Soundeffects |
| User Story | As a player, I want sounds to give impact to my actions so the game feels more fun |
| Status | ✅ Completed |

### Technical Description
The Sound System handles all audio playback in the game. Each sound is stored as an `AudioClip` with a string identifier.

Sounds can be:
- Played once
- Played in a loop
- Stopped if looping

This system is primarily driven by Unity Events for easy integration across gameplay scripts.

---

## 7.12.2 System Architecture

The system is built around the Unity Event System. This allows any gameplay script to trigger sounds without direct dependencies.

**Main Component:**
- SoundManager → stores and manages all sound effects in the scene

Flow:
Gameplay Script → Unity Event → SoundManager → Play Audio

---

## 7.12.3 Logic Flow

1. SoundManager is configured in the scene with all sound effects
2. A Unity Event is created in a gameplay script
3. The event calls:
   - `SoundManager.Play("soundName")`
4. Sound plays based on matching identifier

For looping sounds:
- `SoundManager.PlayLoop("soundName")` starts audio
- `SoundManager.StopLoop("soundName")` stops audio after use

---

## 7.12.4 Script Responsibilities

The SoundManager is responsible for:

- Storing audio clips with identifiers
- Playing requested sounds
- Managing looping audio
- Stopping looping audio
- Providing a simple event-based interface

---

## 7.12.5 Data Structure

The system uses a list of SoundEffect objects:

Each SoundEffect contains:
- `string name` → identifier
- `AudioClip clip` → audio data

Functions:
- `Play(string name)`
- `PlayLoop(string name)`
- `StopLoop(string name)`

---

## 7.12.6 Dependencies / Connections

- Gameplay Scripts → SoundManager (via Unity Events)
- Unity Event System → SoundManager (audio triggering system)

---

## 7.12.7 Fail States

- Missing SoundManager → no audio plays
- Invalid sound name → sound is ignored
- Missing AudioClip → playback fails
- Loop not stopped → sound continues indefinitely

---

## 7.12.8 Debugging & Testing

- Tested direct function calls for playback
- Verified Unity Event integration
- Tested loop start/stop behavior
- Stress tested multiple rapid sound triggers

---

## 7.12.9 Reflection

The Sound System centralizes all audio logic, improving maintainability and scalability. The use of string-based identifiers makes it flexible, but requires careful naming to avoid errors.

Overall, it provides a clean and reusable audio framework.

---

# 7.13 MiniGameTriggerer

## 7.13.1 Technical Summary

| Feature | MiniGameTriggerer |
|--------|-------------------|
| Author | Owen Stas |
| Branch | Feature/elektriciteit minigame && integration/Minigames |
| User Story | As a player I want a fun minigame to get closer to my goal |
| Status | ✅ Completed |

### Technical Description
The MiniGameTriggerer is responsible for starting and controlling transitions into minigames.

It:
- Switches camera from player view to minigame view
- Disables player camera/control
- Invokes Unity Events to start minigames
- Can trigger sounds and NPC actions

---

## 7.13.2 System Architecture

This system relies on:
- Camera system (player + minigame cameras)
- Unity Event system
- SoundManager integration

Flow:
Trigger → Pre-events → Camera switch → Start minigame event

---

## 7.13.3 Logic Flow

1. Setup cameras in inspector
2. Assign Unity Events (start/end minigame)
3. TriggerMiniGame() is called by NPC or interaction
4. Pre-events are invoked:
   - sound effects
   - NPC actions
5. Player camera is disabled
6. Minigame camera is enabled
7. Minigame start event is triggered
8. On completion:
   - Minigame camera disabled
   - Player camera re-enabled

---

## 7.13.4 Script Responsibilities

MiniGameTriggerer is responsible for:

- Switching cameras
- Disabling player view
- Triggering Unity Events
- Starting minigames
- Coordinating audio and NPC behavior

---

## 7.13.5 Data Structure

- Player Camera → main gameplay view
- Minigame Camera → focused minigame view

Unity Events:
- OnMiniGameStart
- OnMiniGameEnd (optional)

Function:
- TriggerMiniGame()

---

## 7.13.6 Dependencies / Connections

- Camera System → view switching
- Unity Events → logic execution
- SoundManager → audio feedback
- Minigame systems → gameplay activation

---

## 7.13.7 Fail States

- Missing camera references → transition fails
- Incorrect camera placement → visual errors
- Missing event assignment → minigame does not start
- Player camera not disabled → overlapping views
- Minigame not listening → no activation

---

## 7.13.8 Debugging & Testing

- Manual trigger testing in scene
- Unity Event validation
- SoundManager integration checks
- Multi-object reuse testing

---

## 7.13.9 Reflection

The system is flexible and reusable due to Unity Events. It cleanly separates gameplay from minigame logic.

Main weakness is reliance on correct editor setup, where missing references can break the flow.

Overall, it is a scalable and designer-friendly system.

# 7.14 Binoculars

## 7.14.1 Technical Summary

| Feature | Binoculars |
|--------|-------------|
| Author | Christiaan Oosterwouder en Owen Stas |
| Branch | Feature/Binoculairs and feature/BinoculairsIntergration |
| User Story | As a player I want to see the ships so I have something to visualize the enemy |
| Status | ✅ Completed |

---

## 7.14.2 Overview

The Binocular System is a point-of-interest mechanic that allows the player to inspect their surroundings in four distinct cardinal directions (North, East, South, and West).  
It uses a dedicated UI display overlay that updates with specific 2D environmental sprites based on the active direction selected by the user.

---

## 7.14.3 System Architecture

The system relies on `BinocularSystem.cs`, which manages the current viewing state using a state enum.

### Core architecture:
- **Direction Enumeration**  
  A state machine tracking four directions: North, East, South, West.

- **Target View Update**  
  When a direction changes, the system swaps the active UI image sprite.

- **Anchor Re-centering**  
  Each time a new view is applied, the `RectTransform` is reset to `(0,0,0)` to maintain alignment.

---

## 7.14.4 Script Variables & Component Setup

### UI References

- `_displayArea (Image)` → UI Image used to display the environment view  
- `_photoRect (RectTransform)` → Container that resets position when switching views  

### Cardinal Direction Sprites

- `_northSprite (Sprite)` → View when looking North  
- `_eastSprite (Sprite)` → View when looking East  
- `_southSprite (Sprite)` → View when looking South  
- `_westSprite (Sprite)` → View when looking West  

---

## 7.14.5 Fail States & Handling

- **Missing Display Area Reference**  
  If `_displayArea` is not assigned, `ApplyView()` exits early and no image is shown.

- **Unassigned Sprites**  
  Missing direction sprites result in an empty UI view for that direction.

- **Null Photo Rect Reference**  
  If `_photoRect` is missing, position reset is skipped but system still functions.

---

## 7.14.6 Debugging & Testing Protocol

- Verified UI button calls (`SetNorth`, `SetEast`, `SetSouth`, `SetWest`)
- Checked `_photoRect` resets to `(0,0,0)` at runtime
- Tested full cycling through all directions for visual stability
- Ensured sprite swapping does not cause visual glitches

---

# 7.15 NoteUI

## Feature

| Feature | NoteUI |
|--------|--------|
| Author | Christiaan Oostwouder |
| Branch | HintPaper |
| User Story | As a player I want to have a small minigame, so I can get my first clue |
| Status | Complete |

---

## 7.15.1 Technical Summary

The `NoteUI` class manages the UI, progression, and state of a note-collection quest.

- Tracks collected notes
- Updates UI using TextMeshPro
- Displays normal or final clue images
- Pauses gameplay when viewing notes
- Resumes gameplay on input
- Fires UnityEvent on completion

---

## 7.15.2 System Architecture

- **NoteUI** → Main quest controller  
- **TextMeshPro** → Progress display  
- **Preview UI** → Image display overlay  
- **Notes Object** → Data source for each collectible  
- **UnityEvent** → Completion trigger system  

---

## 7.15.3 Logic Flow

1. UI initializes hidden
2. `StartQuest()` activates tracking
3. `OnPaperCollected()` increments counter
4. UI updates progress text
5. Correct image (normal or final) is selected
6. `OpenPhoto()` pauses game + shows image
7. Input closes photo (`ClosePhoto()`)
8. If complete → object destroyed + event fired

---

## 7.15.4 Script Structure

- Tracks quest state and collected items  
- Updates UI text  
- Manages preview visibility  
- Handles pause/unpause logic  
- Controls cursor state  
- Triggers completion event  

---

## 7.15.5 Data Structure

### UI References
- Counter Parent → UI container  
- Counter Text → progress display  
- Preview Panel → full screen UI  
- Preview Display → image renderer  

### State Variables
- Total Papers → required amount  
- Papers Found → current progress  
- Is Quest Active → quest state  
- Is Viewing Photo → UI state  

### External
- Notes → data container  
- Finished → UnityEvent  

---

## 7.15.6 Dependencies

- TextMeshPro → UI text updates  
- Notes Script → image + object data  
- Unity Event System → completion handling  
- Input System → interaction detection  
- Time & Cursor API → pause system  

---

## 7.15.7 Fail States

- Missing UI references → broken UI behaviour  
- Missing images → blank preview  
- TimeScale not reset → frozen game  
- Missing event → no completion trigger  

---

## 7.15.8 Debugging & Testing

- Playtest feedback used to reposition notes  
- Verified collection flow end-to-end  
- Checked UI visibility transitions  

---

## 7.15.9 Reflection

The system was fun to develop and test. Feedback helped improve placement and readability of notes.

---

# 7.16 Keycard Minigame

## 7.16.1 Technical Summary

| Feature | Keycard Minigame |
|--------|------------------|
| Author | Akari Le |
| Branch | feature/keycard |
| User Story | As a player I want to swipe a keycard through a scanner so I can unlock a door |
| Status | ✅ Completed |

---

## Technical Description

The player drags a physical keycard through a scanner.  
Correct order:

1. StartZone  
2. EndZone  

If successful:
- Light turns green
- UI closes
- Door opens
- UnityEvent triggers

---

## 7.16.2 System Architecture

### Main Scripts

- **KeycardScanner**
  - Controls minigame state
  - Validates swipe order
  - Manages UI + feedback
  - Triggers door

- **KeycardDrag**
  - Handles card movement
  - Scroll distance control
  - Collision-safe dragging

- **Door**
  - Moves to open position via coroutine

### Supporting Systems

- PlayerInteraction
- UnityEvent system
- UI overlay
- Trigger zones (Start/End)

---

## 7.16.3 Logic Flow

1. Scanner initializes (red light, UI hidden)
2. Player interacts (E key)
3. Card becomes active
4. Player drags card through scanner
5. StartZone → EndZone validation
6. If valid:
   - Event triggers
   - Door opens
   - UI closes
7. If invalid:
   - No completion

---

## 7.16.4 Responsibilities

### Scanner
- State control
- Validation
- UI handling
- Door trigger

### Drag
- Input handling
- Movement system
- Collision checks

### Door
- Smooth opening animation

---

## 7.16.5 Data Structure

- `_interactionActive`
- `_completed`
- `_startZoneVisited`
- `_statusLightRenderer`
- `_keycardUI`
- `_door`
- `_FinishedEvent`

---

## 7.16.6 Dependencies

- PlayerInteraction → Scanner  
- Scanner → Drag  
- Scanner → Door  
- Scanner → UnityEvent  
- Drag → Zone triggers  

---

## 7.16.7 Fail States

- Missing camera → no dragging  
- Missing zones → cannot validate swipe  
- Wrong order → no completion  
- Missing door → no progression  
- Missing UI → unclear feedback  

---

## 7.16.8 Debugging & Testing

- Interaction trigger tested  
- Swipe order validated  
- Collision system verified  
- Door animation checked  
- Reset functionality tested  

---

## 7.16.9 Reflection

Clear separation between logic, movement, and output makes the system easy to expand and maintain.

---

# 7.17 Notes

## 7.17.1 Technical Summary

The Notes script is a collectible data container.

- Stores note name
- Stores normal + clue image
- Uses interaction interface
- Sends data to NoteUI system

---

## 7.17.2 Overview

Collectible system where players gather notes to unlock clues via UI.

---

## 7.17.3 System Architecture

- Notes Script → holds data  
- IInterface → interaction system  
- NoteUI → manager system  

---

## 7.17.4 Setup

- noteName (string)  
- normalImage (sprite)  
- clueImage (sprite)  

---

## 7.17.5 Fail States

- Missing NoteUI → no collection  
- Quest inactive → no pickup  
- Missing sprites → blank UI  
# 8. Functional Design

---
# Table of Contents

## 8. Functional Design

- [8.1 Clipboard System](#81-clipboard-system)  
- [8.2 Interaction System](#82-interaction-system)  
- [8.3 Dialogue System](#83-dialogue-system)  
- [8.4 Movement System](#84-movement-system)  
- [8.5 Clues System](#85-clues-system)  
- [8.6 Timer](#86-timer)  
- [8.7 Guess System](#87-guess-system)  
- [8.8 NPC Movement](#88-npc-movement)  
- [8.9 Start Menu](#89-start-menu)  
- [8.10 GameStateManager](#810-gamestatemanager)  
- [8.11 Chef Minigame](#811-chef-minigame)  
- [8.12 Electricity Puzzle Minigame](#812-electricity-puzzle-minigame)  
- [8.13 Sound Manager](#813-sound-manager)  
- [8.14 Binoculars](#814-binoculars)  
- [8.15 Sticky Notes Minigame](#815-sticky-notes-minigame)  
- [8.16 PlayerCam](#816-playercam)

# 8.1 Clipboard System

## 8.1.1 Summary

| Field | Value |
|---|---|
| **Feature** | Clipboard |
| **Author** | Akari Le |
| **Branch** | `feature/clipboard` |
| **User Story** | As a player I want to review collected clues in my Clipboard so that I can determine the type of ship I’m up against. |
| **Status** | ✅ Completed |

---

## 8.1.2 Player Experience

| Category | Description |
|---|---|
| **How is it used?** | By pressing **[TAB]**, the player opens the clipboard and reviews collected clues. |
| **When does the player use this mechanic?** | The player uses the Clipboard after discovering new clues and while determining the type of ship they’re facing. |
| **Limitations** | - The Clipboard only contains clues that the player has discovered.<br>- Information may be incomplete, requiring the player to guess if they can’t find all clues.<br>- The player can’t write anything down on the clipboard. |
| **Game feel / intention** | The clipboard encourages players to investigate, allowing them to piece together information and feel rewarded for paying attention to detail. |
| **How should it feel?** | It should feel thoughtful and rewarding. Reviewing clues should feel quick and accessible, but the conclusions drawn from them should bring potential risk. |

---

## 8.1.3 Core Logic & Rules

The Clipboard is one of the main mechanics in the game. The player interacts with various clues (see **“Clues System”**) which are automatically saved in the clipboard.

By pressing **[TAB]**, the player opens the clipboard and reviews collected clues. As long as all clues aren’t found yet, there will be a counter showing how many clues are left to be found.

---

## 8.1.4 Variables

| Type | Name | Value |
|---|---|---|
| Clue | `_clue` |  |
| ClueManager | `_clueManager` |  |
| TMP_Pro | `_text` |  |
| GameStateManager | `_gameStateManager` |  |
| DialogueManager | `_dialogueManager` |  |
| KeyCode | `_toggleKey` | `KeyCode.Tab` |
| bool | `_startOpen` | `false` |
| Transform | `_cameraTransform` | `MainCamera` |
| LayerMask | `_collisionLayerMask` | `0` |
| float | `_probeRadius` | `0.08f` |
| float | `_wallPadding` | `0.02f` |
| float | `_positionSmoothing` | `18f` |
| float | `_hideIfCloser` | `0.1f` |
| bool | `_debugWallHideTransitions` | `true` |
| GameObject | `_clipboardVisualRoot` |  |
| GameObject | `_clipboardVisual` |  |
| GameObject | `_differentClipboardUI` |  |
| UnityEvent | `guessSystemActive` |  |
| UnityEvent | `guessSystemDeactivated` |  |

---

## 8.1.5 Interaction & Dependencies

| Systems Involved / Dependencies |
|---|
| Interaction System |
| Audio Manager |
| Movement |
| Guess System |

---

## 8.1.6 Debug / Testing

| Test Area | Description |
|---|---|
| Debug Toggle | `_debugWallHideTransitions` was used to log clipboard visibility changes due to camera obstruction or distance checks. |
| Inspector Monitoring | Unity’s Inspector was used to monitor runtime values such as `_startOpen`, clue count, and UI activation states. |
| Debug Logs | Temporary debug logs were added for opening/closing the clipboard, adding clues, and triggering guess system events. |
| Functionality Testing | Verified that pressing TAB consistently opens and closes the clipboard without interfering with movement or other systems. |

---

## 8.1.7 Reflection

The Clipboard system successfully supports the core gameplay loop of investigation and deduction. It reinforces the player’s role as an observer and decision-maker rather than relying on explicit guidance.

One key insight during development was the importance of clarity over complexity. Initially, the system risked becoming too UI-heavy, but simplifying it to a clean, readable overview of clues improved usability significantly.

A technical challenge was integrating the clipboard smoothly with the camera system. Preventing clipping and ensuring natural positioning required careful tuning of variables such as `_probeRadius`, `_wallPadding`, and `_positionSmoothing`.

Another important learning point was system communication. The Clipboard depends on several other systems (`ClueManager`, Guess System, Interaction System), and ensuring these connections remained stable required clear event-driven design. Using `UnityEvents` (`guessSystemActive`, `guessSystemDeactivated`) proved effective in decoupling logic and keeping the system modular.

From a player experience perspective, the Clipboard achieves its goal: it encourages players to think, connect information, and sometimes take risks based on incomplete data.

---

# 8.2 Interaction System

## 8.2.1 Summary

| Field | Value |
|---|---|
| **Feature** | Interaction System |
| **Author** | Owen Stas |
| **Branch** | `feature/InterAction` |
| **User Story** | As a player I want to trigger functions so can interact with the environment |
| **Status** | 📝 Concept / 🔨 In ontwikkeling / ✅ Afgerond |

---

## 8.2.2 Player Experience

| Category | Description |
|---|---|
| **How is it used?** | When the player wants to interact with objects. |
| **When does the player use this mechanic?** | When the player wants to choose, look at, pick up, or interact with an object in the scene. |
| **Limitations** | Multiple nearby interactable objects require proper mouse sensitivity tuning. |
| **Game feel / intention** | A simple system that is smooth and reliable. |
| **How should it feel?** | Intuitive. |

---

## 8.2.3 Core Logic & Rules

The Interaction System connects player input to interactable events in the game world.

The player uses a raycast attached to the camera/head movement. When the player looks at an interactable object within range, a prompt such as:

> “Press E to interact”

appears on screen.

The raycast range must be tuned carefully to avoid interacting with objects outside the player’s intended field of view.

---

## 8.2.4 Variables

| Type | Name | Value |
|---|---|---|
| float | `interactionRange` | `3f` |
| Event | `interactionEvent` | `None` |
| GameObject | `UIHolder` | `Interaction UI` |
| GameStateManager | `gameStateManager` | `GameStateManager` |

---

## 8.2.5 Interaction & Dependencies

| System | Usage |
|---|---|
| Clue System | Used for clue collection and reviewing clues in the clipboard. |
| Dialogue System | Used to trigger dialogue interactions. |
| Guess System | Uses dialogue interaction mechanics. |
| GameStateManager | Handles player movement state changes during interaction. |

### Dependencies

The Interaction System itself is not dependent on any specific script.

---

## 8.2.6 Debug / Testing

| Test Area | Description |
|---|---|
| Interactable Detection | `Debug.Log` was used to verify when the player was looking at an interactable object. |
| Multiple Interactions | Tested objects with multiple interactable scripts attached. |
| Bug Fix | Initially only the highest hierarchy script triggered. This was fixed by collecting all scripts implementing the interaction interface. |

---

## 8.2.7 Reflection

During development of the Interaction System, it became clear that simplicity and clarity are extremely important for player experience.

One challenge was tuning the raycast range correctly. If the range is too large, players can interact with unrealistic objects. If it is too small, the system feels unreliable.

Clear feedback such as:

> “Press E to interact”

greatly improved usability and player understanding.

---

# 8.3 Dialogue System

## 8.3.1 Summary

| Field | Value |
|---|---|
| **Feature** | Dialogue System |
| **Author** | Ivo Bergen |
| **Branch** | `feature/dialogue-system` |
| **User Story** | As a player I want to have a dialogue system so I can gather clues from other NPCs |
| **Status** | 📝 Concept / 🔨 In ontwikkeling / ✅ Afgerond |

---

## 8.3.2 Player Experience

| Category | Description |
|---|---|
| **How is it used?** | When the player wants to talk with NPCs to gather clues. |
| **When does the player use this mechanic?** | When the player stands in front of an NPC they can start a conversation. |
| **Limitations** | Players may click through dialogue too quickly and miss important information. |
| **Game feel / intention** | Text appears gradually while voice sound effects make NPCs feel more alive. |
| **How should it feel?** | Rewarding and in-depth. |

---

## 8.3.3 Core Logic & Rules

The Dialogue System is a core gameplay feature that allows players to gather clues by talking with crew members (NPCs).

Through dialogue, players collect information that helps them solve the main objective of the game.

---

## 8.3.4 Variables

| Type | Name | Value |
|---|---|---|
| float | `textSpeed` | `0.3f` |
| string[] | `textLines` | depends |
| int | `index` | `0` |
| bool |  |  |

---

## 8.3.5 Interaction & Dependencies

| Systems Involved |
|---|
| Dialogue System |
| Audio Manager |

### Dependencies

| Dependency |
|---|
| Interaction System |

---

## 8.3.6 Debug / Testing

| Test Area | Description |
|---|---|
| Dialogue Testing | `Debug.Log` was used to test dialogue progression and clicking through text. |
| UI Testing | Default Unity UI assets were used to verify scrolling text functionality. |

---

## 8.3.7 Reflection

The Dialogue System started as a relatively simple script but quickly became more advanced and in-depth during development.

Creating the system provided valuable experience with dialogue flow, UI timing, and player communication mechanics.
## 8.4 Movement System

## 8.4.1 Summary

| Field | Value |
|---|---|
| **Feature** | Movement System |
| **Author** | Christiaan Oostwouder |
| **Branch** | `feature/PlayerMovement` |
| **User Story** | As a player I want to be able to move in all directions so I can move around. |
| **Status** | 📝 Concept / 🔨 In ontwikkeling / ✅ Afgerond |

---

## 8.4.2 Player Experience

| Category | Description |
|---|---|
| **How is it used?** | The player uses **WASD** to move around. A for left, D for right, W for forward, and S for backwards. The player uses the mouse to look around. |
| **When does the player use this mechanic?** | When exploring the environment, looking through windows, or completing tasks. |
| **Limitations** | - The player cannot move through walls or objects.<br>- Movement speed is limited. |
| **Game feel / intention** | The movement is designed to feel responsive and precise. Navigation should feel intuitive and smooth. |
| **How should it feel?** | Responsive and smooth. |

---

## 8.4.3 Core Logic & Rules

The Movement System is one of the core gameplay systems in Galactic Ricochet. It allows the player to freely explore the ship environment, investigate clues, and interact with gameplay elements.

The player movement is based on directional input using the keyboard, while the camera rotation is controlled with the mouse. Collision systems prevent the player from walking through walls or objects, keeping the movement realistic and grounded within the environment.

The movement system also communicates with systems such as dialogue and minigames. During interactions where player control should be limited, movement and camera rotation can temporarily be disabled by the `GameStateManager`.

---

## 8.4.4 Variables

| Type | Name | Value |
|---|---|---|
| float | `moveSpeed` |  |
| float | `mouseSensitivity` |  |
| bool | `movementDisabled` |  |

---

## 8.4.5 Interaction & Dependencies

| Systems Involved |
|---|
| GameStateManager |

### Interaction Details

When entering dialogue or another restricted state, the movement system is disabled.

---

## 8.4.6 Debug / Testing

| Test Area | Description |
|---|---|
| Movement Testing | Tested movement responsiveness and collision handling. |
| Input Testing | Verified keyboard and mouse inputs correctly controlled movement and rotation. |
| State Testing | Tested disabling movement during dialogue and UI interactions. |

---

## 8.4.7 Reflection

The Movement System provides a stable and reliable foundation for the rest of the gameplay systems. Because movement is constantly used throughout the game, responsiveness and simplicity were very important during development.

One challenge was ensuring movement remained smooth while also correctly interacting with collisions and gameplay states. Integrating the system with the `GameStateManager` made it easier to disable controls during dialogue and interactions.

Overall, the movement system successfully creates an intuitive exploration experience.

---

# 8.5 Clues System

## 8.5.1 Summary

| Field | Value |
|---|---|
| **Feature** | Clues System |
| **Author** | Akari Le |
| **Branch** | `feature/clues` |
| **User Story** | As a player I want to find clues so that I can determine the type of ship I’m up against. |
| **Status** | ✅ Completed |

---

## 8.5.2 Player Experience

| Category | Description |
|---|---|
| **How is it used?** | The player interacts with clues which are automatically saved inside the clipboard. |
| **When does the player use this mechanic?** | After discovering clues and while investigating ship identities. |
| **Limitations** | - Only discovered clues are visible.<br>- Information may be incomplete.<br>- Players may miss clues. |
| **Game feel / intention** | Encourages investigation and observation. |
| **How should it feel?** | Rewarding and investigative. |

---

## 8.5.3 Core Logic & Rules

The Clues System is one of the main investigative mechanics of the game. Players collect information throughout the ship by interacting with objects, NPCs, and gameplay events.

Whenever a clue is discovered, it is automatically stored inside the Clipboard System. The player can later review all gathered information to determine which ship is the enemy.

The system rewards exploration and careful observation by allowing players to slowly build understanding through collected evidence.

---

## 8.5.4 Variables

| Type | Name | Value |
|---|---|---|
| GameObject | `_ship` |  |
| GameObject | `_blip` |  |
| Vector2 | `_pos` | `_ship.position` |
| List<_ship, _pos> | `_locatedShips` |  |

---

## 8.5.5 Interaction & Dependencies

| Systems Involved / Dependencies |
|---|
| Interaction System |
| Audio Manager |
| Movement |

---

## 8.5.6 Debug / Testing

| Test Area | Description |
|---|---|
| Clue Collection | Verified clues were correctly stored after interaction. |
| Clipboard Integration | Tested if collected clues appeared correctly inside the clipboard. |
| Data Persistence | Checked if clue data remained accessible throughout gameplay. |

---

## 8.5.7 Reflection

The Clues System plays an important role in encouraging players to explore and pay attention to details. It helps connect multiple gameplay systems together and reinforces the investigative gameplay loop.

One important lesson during development was keeping clue information clear and readable. Too much information at once became overwhelming, so keeping clues concise improved the overall player experience.

---

# 8.6 Timer

## 8.6.1 Summary

| Field | Value |
|---|---|
| **Feature** | Timer |
| **Author** | Owen Stas |
| **Branch** | `feature/Timer` |
| **User Story** | As a player I need some more motivation to hurry up and deliver a fun experience. |
| **Status** | 📝 Concept / 🔨 In ontwikkeling / ✅ Afgerond |

---

## 8.6.2 Player Experience

| Category | Description |
|---|---|
| **How is it used?** | The timer is always active during gameplay. |
| **When does the player use this mechanic?** | It starts after the opening cutscene. |
| **Limitations** | The timer resets between scenes, though the game only uses one scene. |
| **Game feel / intention** | Adds pressure and urgency. |
| **How should it feel?** | Stressful and motivating. |

---

## 8.6.3 Core Logic & Rules

The Timer System counts down from a predefined amount of time and displays the remaining time in a minutes-and-seconds format.

As the timer gets closer to zero, visual feedback becomes more intense to create pressure and encourage players to take risks and make decisions faster.

When the timer reaches zero, the `timeOver` event is triggered.

---

## 8.6.4 Variables

| Type | Name | Value |
|---|---|---|
| bool | `_isPaused` | `false` |
| int | `_currentTime` | `none` |
| int | `_startTime` | `120` |
| Event | `timeOver` | `GameManager` |
| TMP_Text | `_timerText` | `none` |

---

## 8.6.5 Interaction & Dependencies

| Systems Involved |
|---|
| GameStateManager |
| GameOverUI |
| SoundManager |

---

## 8.6.6 Debug / Testing

| Test Area | Description |
|---|---|
| Timer Countdown | Verified timer counted down correctly. |
| Event Triggering | Tested `timeOver` event activation. |
| UI Testing | Verified correct text formatting and animations. |

---

## 8.6.7 Reflection

The Timer System became a reliable and low-complexity feature that effectively supports the gameplay loop.

Using events (`timeOver`) made the system easy to expand and integrate with other gameplay systems.

---

# 8.7 Guess System

## 8.7.1 Summary

| Field | Value |
|---|---|
| **Feature** | Guess System |
| **Author** | Owen Stas |
| **Branch** | `Feature/guesssystem` |
| **User Story** | As a player I want the ability to know what ship I’m guessing. |
| **Status** | 📝 Concept / 🔨 In ontwikkeling / ✅ Afgerond |

---

## 8.7.2 Player Experience

| Category | Description |
|---|---|
| **How is it used?** | The player selects which ship they believe is the enemy. |
| **When does the player use this mechanic?** | At the end of the gameplay loop or whenever they decide to make a guess. |
| **Limitations** | Depends on ship data and clipboard integration. |
| **Game feel / intention** | Simple but impactful decision-making. |
| **How should it feel?** | Fast and important. |

---

## 8.7.3 Core Logic & Rules

The Guess System allows the player to make a final decision regarding which ship they believe is the enemy.

When activated, the player enters a restricted gameplay state where movement and camera controls are disabled. The player can navigate between ship options and confirm their guess.

Correct guesses trigger a win condition, while incorrect guesses trigger a loss state.

---

## 8.7.4 Variables

| Type | Name | Value |
|---|---|---|
| GameStateManager | `gameStateManager` | Scene reference |
| Event | `inDialogue` | `None` |
| TMP_Pro | `shipNames` |  |
| int | `shipNumber` |  |
| string | `shipName` |  |
| bool | `isEnemy` |  |

---

## 8.7.5 Interaction & Dependencies

| Systems Involved |
|---|
| Ship Info System |
| GameStateManager |
| Guess UI |
| Clipboard |

---

## 8.7.6 Debug / Testing

| Test Area | Description |
|---|---|
| Guess Validation | Tested correct and incorrect guesses. |
| UI Navigation | Verified arrow-key navigation worked correctly. |
| State Changes | Tested entering and leaving restricted states. |

---

## 8.7.7 Reflection

The Guess System became one of the most important gameplay systems because it directly controls the game ending.

Integrating the feature into the Clipboard System improved the overall user experience and made the gameplay loop feel more connected.

---

# 8.8 NPC Movement

## 8.8.1 Summary

| Field | Value |
|---|---|
| **Feature** | NPC Movement |
| **Author** | Ivo Bergen |
| **Branch** | `Feature/NPC-Movement` |
| **User Story** | As a player I want to see NPCs moving around to make the game feel more alive. |
| **Status** | 📝 Concept / 🔨 In ontwikkeling / ✅ Afgerond |

---

## 8.8.2 Player Experience

| Category | Description |
|---|---|
| **How is it used?** | NPCs move around the ship to create life in the environment. |
| **When does the player use this mechanic?** | The player observes it during gameplay. |
| **Limitations** | NPC rotation may occasionally cause movement delays. |
| **Game feel / intention** | Makes the ship feel alive and active. |
| **How should it feel?** | Natural and immersive. |

---

## 8.8.3 Core Logic & Rules

NPCs move between predefined points while rotating toward their target direction before moving.

The system uses a simple state machine with states such as:
- Moving
- Rotating
- Waiting

This ensures smooth transitions and believable movement.

---

## 8.8.4 Variables

| Type | Name | Value |
|---|---|---|
| Enum | `NPCState` | Moving, Rotating, Waiting |
| Rigidbody | `_rb` | `None` |
| float | `_movementSpeed` | `15f` |
| float | `_waitTime` | `2f` |
| Transform[] | `points` | List of movement points |
| int | `_point` | `1` |
| int | `_direction` | `0` |
| Transform | `_target` | `None` |

---

## 8.8.5 Interaction & Dependencies

| Systems Involved |
|---|
| NPCMovement |
| NPCRotation |

### Dependencies

None.

---

## 8.8.6 Debug / Testing

| Test Area | Description |
|---|---|
| Build Testing | NPC behavior tested in a build environment. |
| Rotation Testing | Verified NPC rotation before movement. |
| Path Testing | Tested movement between points. |

---

## 8.8.7 Reflection

The NPC Movement System improved the atmosphere of the game significantly.

Adding rotation logic and a state machine made NPC movement appear much smoother and more believable.

---
# 8.9 Start Menu

## 8.9.1 Summary

| Field | Value |
|---|---|
| **Feature** | Start Menu |
| **Author** | Ivo Bergen |
| **Branch** | `feature/start-menu` |
| **User Story** | As a player I want to have a start menu so I can change my settings and start my game. |
| **Status** | 📝 Concept / 🔨 In ontwikkeling / ✅ Afgerond |

---

## 8.9.2 Player Experience

| Category | Description |
|---|---|
| **How is it used?** | When the player starts the game, they first see the start menu containing the buttons: Start, Settings, Controls, and Exit. |
| **When does the player use this mechanic?** | Immediately after booting up the game. |
| **Limitations** | Incorrect button setup could prevent the game from starting or trap the player inside a menu. |
| **Game feel / intention** | Makes the game feel more complete and polished before gameplay begins. |
| **How should it feel?** | Simple, easy to use, and visually inviting. |

---

## 8.9.3 Core Logic & Rules

The Start Menu system is controlled entirely through button interactions. Each button activates a public function such as:
- Starting the game
- Opening the settings menu
- Opening the controls menu
- Exiting the application

The menu acts as the first interaction point between the player and the game.

---

## 8.9.4 Variables

| Type | Name | Value |
|---|---|---|
| GameObject | `_settingsMenu` | In Inspector |
| GameObject | `_mainMenu` | In Inspector |
| GameObject | `_controlsMenu` | In Inspector |

---

## 8.9.5 Interaction & Dependencies

| Systems Involved |
|---|
| StartMenu |
| SettingsMenu |
| ControlsMenu |

### Dependencies

None.

---

## 8.9.6 Debug / Testing

| Test Area | Description |
|---|---|
| Button Testing | `Debug.Log` was used to verify all buttons triggered correctly. |
| UI Testing | Tested menu switching between settings and controls menus. |
| Slider Testing | Tested sensitivity slider functionality inside the Inspector. |

---

## 8.9.7 Reflection

The Start Menu is the first thing the player sees, making it important for the game’s first impression.

Creating a simple and clean layout helped make the game feel more polished and accessible.

---

# 8.10 GameStateManager

## 8.10.1 Summary

| Field | Value |
|---|---|
| **Feature** | GameStateManager |
| **Author** | Owen Stas |
| **Branch** | `Feature/GameStateManager` |
| **User Story** | As a developer I want one script to handle all dialogue states and work accordingly. |
| **Status** | 📝 Concept / 🔨 In ontwikkeling / ✅ Afgerond |

---

## 8.10.2 Player Experience

| Category | Description |
|---|---|
| **How is it used?** | Used whenever gameplay enters another state such as dialogue, guessing, or pausing. |
| **When does the player use this mechanic?** | Whenever input restrictions or UI states become active. |
| **Limitations** | Requires communication with multiple gameplay systems. |
| **Game feel / intention** | Keeps transitions smooth and organized. |
| **How should it feel?** | Smooth and seamless. |

---

## 8.10.3 Core Logic & Rules

The `GameStateManager` acts as a central hub for gameplay flow and state control.

Whenever the player enters a special state such as:
- Dialogue
- Guessing
- Pause menu
- Clipboard interaction

the manager updates the game state and disables or enables systems such as movement and camera control accordingly.

This keeps gameplay systems synchronized without direct dependencies between every script.

---

## 8.10.4 Variables

| Type | Name | Value |
|---|---|---|
| GameObject | `gameOverUI` |  |
| GameObject | `winUI` |  |
| PlayerCam | `playerCam` |  |
| PlayerMovement | `playerMovement` |  |
| bool | `isClipboardOpen` |  |
| LevelTimer | `levelTimer` |  |

---

## 8.10.5 Interaction & Dependencies

| Systems Involved |
|---|
| PlayerMovement |
| PlayerCam |
| LevelTimer |
| Dialogue System |
| Guess System |
| Pause Menu |

### Interaction Details

The `GameStateManager` allows these systems to communicate indirectly by acting as a centralized control point for game flow and player restrictions.

---

## 8.10.6 Debug / Testing

| Test Area | Description |
|---|---|
| State Switching | Used `Debug.Log` to verify state transitions. |
| UI Testing | Tested state transitions between gameplay and UI screens. |
| Gameplay Restrictions | Verified movement and camera locking worked correctly. |

---

## 8.10.7 Reflection

The `GameStateManager` became one of the most important technical systems in the project because it keeps multiple gameplay systems synchronized.

Centralizing gameplay states improved organization and reduced script dependencies significantly.

---

# 8.11 Chef Minigame

## 8.11.1 Summary

| Field | Value |
|---|---|
| **Feature** | Chef Minigame |
| **Author** | Ivo Bergen |
| **Branch** | `Feature/chef-minigame` |
| **User Story** | As a player, I want to help the chef in a simple minigame to get a reward. |
| **Status** | 📝 Concept / 🔨 In ontwikkeling / ✅ Afgerond |

---

## 8.11.2 Player Experience

| Category | Description |
|---|---|
| **How is it used?** | The player presses the spacebar at the correct timing to cut food items. |
| **When does the player use this mechanic?** | During interaction with the chef in the canteen. |
| **Limitations** | Depends on UI elements and game state conditions. |
| **Game feel / intention** | Adds gameplay variety and breaks up the normal loop. |
| **How should it feel?** | Fast and rewarding. |

---

## 8.11.3 Core Logic & Rules

The Chef Minigame is a short timing-based challenge integrated into the main gameplay loop.

Players assist the chef by correctly timing button presses. Completing the minigame rewards the player with a new clue.

The system is designed to remain simple and accessible while still providing interaction variety.

---

## 8.11.4 Variables

| Type | Name | Value |
|---|---|---|
| GameObject | `_minigameHolder` | Holds the minigame parent object |
| float | `_requiredClicks` | Dependent |
| float | `_currentClicks` | Dependent |
| float | `_arrowSpeed` | `5f` |

---

## 8.11.5 Interaction & Dependencies

| Systems Used |
|---|
| TimingClicker |
| MiniGameStarter |

### Dependencies

None.

---

## 8.11.6 Debug / Testing

| Test Area | Description |
|---|---|
| User Testing | Players tested gameplay flow and enjoyment. |
| Timing Testing | Verified timing windows functioned correctly. |
| Reward Testing | Checked clue rewards triggered properly. |

---

## 8.11.7 Reflection

The Chef Minigame adds variety and pacing to the gameplay loop.

Adding small gameplay challenges between investigation moments helped make the overall experience more engaging.

---

# 8.12 Electricity Puzzle Minigame

## 8.12.1 Summary

| Field | Value |
|---|---|
| **Feature** | Electricity Puzzle Minigame |
| **Author** | Owen Stas |
| **Branch** | `Feature/electricity puzzle minigame` |
| **User Story** | As a player, I want a fun minigame to progress through the game loop. |
| **Status** | 📝 Concept / 🔨 In ontwikkeling / ✅ Afgerond |

---

## 8.12.2 Player Experience

| Category | Description |
|---|---|
| **How is it used?** | Players rotate puzzle pieces using the left mouse button. |
| **When does the player use this mechanic?** | When activating the radar system. |
| **Limitations** | Depends on procedural puzzle generation systems. |
| **Game feel / intention** | Adds challenge and problem-solving gameplay. |
| **How should it feel?** | Fast, rewarding, and engaging. |

---

## 8.12.3 Core Logic & Rules

The Electricity Puzzle Minigame is used to activate the radar system.

Players must rotate puzzle pieces to complete electrical connections. Once completed, the radar becomes active and reveals important gameplay information.

The system is designed to be simple enough to solve while still feeling satisfying and rewarding.

---

## 8.12.4 Variables

| Type | Name | Value |
|---|---|---|
| Script | `puzzleSpawner` | `None` |
| GameObject | `_minigameHolder` | Holds the minigame parent object |
| int | `width` | Dependent |
| int | `height` | Dependent |
| Script | `puzzlePiece` | `None` |
| bool | `north/west/south/east` | Depends on puzzle piece |

---

## 8.12.5 Interaction & Dependencies

| Systems Used |
|---|
| MiniGameStarter |
| Radar System |

### Dependencies

| Dependency |
|---|
| Player Interaction |
| Sonar |

---

## 8.12.6 Debug / Testing

| Test Area | Description |
|---|---|
| Puzzle Validation | Tested puzzle solvability. |
| User Testing | Gathered player feedback on difficulty and enjoyment. |
| Random Generation | Tested procedural generation using A* logic. |

---

## 8.12.7 Reflection

The Electricity Puzzle Minigame became a fun addition to the gameplay loop and added more gameplay variety.

Creating procedural puzzle generation was technically challenging but rewarding.

---
# 8.13 Sound Manager

## 8.13.1 Summary

| Field | Value |
|---|---|
| **Feature** | SoundManager |
| **Author** | Owen Stas |
| **Branch** | `Feature/SoundManager & feature/SoundFX` |
| **User Story** | As a player, I want sounds to give some impact to my actions so that the game feels more fun. |
| **Status** | ✅ Afgerond |

---

## 8.13.2 Player Experience

| Category | Description |
|---|---|
| **How is it used?** | Sounds are stored inside the SoundManager and called through events whenever gameplay requires audio feedback. |
| **When does the player use this mechanic?** | During gameplay events such as movement, dialogue, and minigames. |
| **Limitations** | Depends on Unity Events and editor-configured sound references. |
| **Game feel / intention** | Adds immersion and rewarding feedback to player actions. |
| **How should it feel?** | Fast and rewarding. |

---

## 8.13.3 Core Logic & Rules

The `SoundManager` acts as a centralized audio system for the game.

It uses a singleton pattern so only one active instance exists during gameplay. Audio clips are stored in a list and converted into a dictionary at runtime for fast lookup using string names.

One-shot sound effects are played through a global `AudioSource`, while looping sounds create separate `AudioSource` instances that can later be stopped independently.

This system allows gameplay scripts to trigger sounds without needing direct references to audio clips.

---

## 8.13.4 Variables

| Type | Name | Value |
|---|---|---|
| Script | `SoundManager` | `None` |
| SoundManager | `soundManager` | Singleton |
| Struct | `soundEffect` | Dependent |
| string | `name` |  |
| AudioClip | `clip` |  |
| AudioSource | `audioSource` |  |

---

## 8.13.5 Interaction & Dependencies

| Systems Used |
|---|
| SoundManager |
| Unity AudioSource System |

### Dependencies

| Dependency |
|---|
| Gameplay systems that trigger sound events |

### Interaction Details

Systems such as:
- Player Interaction
- UI
- Minigames
- Dialogue

can trigger sounds by calling:
- `Play()`
- `PlayLoop()`

using string identifiers.

---

## 8.13.6 Debug / Testing

| Test Area | Description |
|---|---|
| Audio Playback | Verified sounds triggered correctly. |
| Loop Testing | Tested looping audio playback and stopping functionality. |
| Event Testing | Used `Debug.Log` to confirm sound events were triggered correctly. |

---

## 8.13.7 Reflection

The SoundManager became an important system for improving immersion and game feel.

Adding audio feedback to interactions made gameplay actions feel more impactful and satisfying.

The centralized structure also made audio management much easier during development.

---

# 8.14 Binoculars

## 8.14.1 Summary

| Field | Value |
|---|---|
| **Feature** | Binoculars |
| **Author** | Christiaan Oostwouder |
| **Branch** | `feature/Verrekijker` |
| **User Story** | As a player I want to be able to find a ship so I can find clues about it. |
| **Status** | ✅ Afgerond |

---

## 8.14.2 Overview

The Binocular System is a reconnaissance mechanic that allows players to scan the environment for ships and distant clues.

Instead of rendering a fully open 3D world, the system uses layered 2D visual perspectives to simulate a large ocean environment efficiently.

Players can switch between viewing directions and explore the environment using controlled mouse movement.

---

## 8.14.3 Player Experience

| Category | Description |
|---|---|
| **How is it used?** | Players switch perspectives and pan around using the mouse. |
| **When does the player use this mechanic?** | During investigative moments requiring long-range observation. |
| **Limitations** | Camera movement is restricted to image boundaries. |
| **Game feel / intention** | Immersive observation mechanic with optical weight and focus. |
| **How should it feel?** | Focused, immersive, and smooth. |

---

## 8.14.4 Architecture & Core Logic

The system uses directional states:
- North
- East
- South
- West

Switching directions changes the displayed image and resets camera offsets.

Mouse input updates the position of the image container while boundary checks prevent the camera from moving outside the visible image frame.

Sensitivity values are dynamically reduced while using the binoculars to simulate high magnification.

---

## 8.14.5 Variables

| Type | Name | Value |
|---|---|---|
| Enum | `Direction` | North, East, South, West |
| Direction | `_currentDirection` | Active direction |
| bool | `_movementDisabled` | Freezes movement |
| float | `sensX` | Sensitivity multiplier |
| float | `sensY` | Sensitivity multiplier |
| RectTransform | `_photoRect` | Image movement container |
| Image | `_displayArea` | Display renderer |

---

## 8.14.6 Interaction & Dependencies

| Systems Involved |
|---|
| GameStateManager |
| Dialogue System |
| Player Movement |

### Interaction Details

- Activating binoculars disables player movement.
- Dialogue interrupts binocular controls.
- Sensitivity values are reduced while using the system.
- Discovering ships can unlock dialogue progression.

---

## 8.14.7 Debug / Testing

| Test Area | Description |
|---|---|
| State Validation | Verified direction switching worked correctly. |
| Boundary Testing | Ensured camera movement stayed inside image boundaries. |
| Sensitivity Testing | Tested dampened movement responsiveness. |

---

## 8.14.8 Reflection

The Binocular System successfully creates the feeling of scanning a large ocean environment without requiring expensive 3D rendering.

Using enum-based direction systems made the mechanic modular and scalable for future expansion.

---

# 8.15 Sticky Notes Minigame

## 8.15.1 Summary

| Field | Value |
|---|---|
| **Feature** | Sticky Notes |
| **Author** | Christiaan Oostwouder |
| **Branch** | `feature/HintPaper` |
| **User Story** | As a player I want to have a small minigame so I can get my first clue. |
| **Status** | ✅ Afgerond |

---

## 8.15.2 Overview

The Sticky Notes Minigame is an exploration-based collection mechanic.

Players must search the environment for hidden notes after activating the quest through dialogue with the Captain NPC.

Collecting all notes unlocks progression and rewards the player with important clues.

---

## 8.15.3 Player Experience

| Category | Description |
|---|---|
| **How is it used?** | Players search the map and collect hidden notes using the interaction key. |
| **When does the player use this mechanic?** | After completing the card-swiping objective and speaking with the Captain. |
| **Limitations** | Progression remains locked until all notes are collected. |
| **Game feel / intention** | Encourages exploration and discovery. |
| **How should it feel?** | Relaxed, rewarding, and investigative. |

---

## 8.15.4 Architecture & Core Logic

The feature consists of:
- Physical note objects in the world
- A UI controller system (`NoteUI`)

When a note is collected:
1. The note checks if the quest is active.
2. The UI updates the note counter.
3. Preview images are displayed.
4. Completion events trigger when all notes are found.

The final note unlocks a high-value clue image and progression event.

---

## 8.15.5 Variables

| Type | Name | Value |
|---|---|---|
| string | `identifier` | `"Briefje"` |
| Sprite | `previewSprite` | Note preview |
| Sprite | `finalClueSprite` | Final clue image |
| int | `requiredNotes` | `4` |
| int | `foundNotes` | Runtime counter |
| bool | `questActive` | Runtime state |
| UnityEvent | `onFinished` | Completion event |

---

## 8.15.6 Interaction & Dependencies

| Systems Involved |
|---|
| GameStateManager |
| Dialogue System |
| Interaction System |

### Interaction Details

- Dialogue activates the quest.
- Viewing notes pauses gameplay using time scale control.
- Completing the objective unlocks new dialogue options.

---

## 8.15.7 Debug / Testing

| Test Area | Description |
|---|---|
| Collection Testing | Verified notes updated counters correctly. |
| Cleanup Testing | Tested object destruction and memory cleanup. |
| Event Testing | Confirmed completion events triggered correctly. |

---

## 8.15.8 Reflection

The Sticky Notes Minigame became a strong introduction to the investigative gameplay loop.

Providing visual rewards after each collected note helped make exploration feel satisfying and meaningful.

---

# 8.16 PlayerCam

## 8.16.1 Summary

| Field | Value |
|---|---|
| **Feature** | PlayerCam |
| **Author** | Christiaan Oostwouder |
| **Branch** | `movement` |
| **User Story** | As a player I want to look around in a natural way for a realistic look-around feel. |
| **Status** | ✅ Afgerond |

---

## 8.16.2 Overview

The `PlayerCam` system manages player camera movement and viewing direction.

The system supports:
- Smooth mouse look
- Player rotation synchronization
- Cursor locking
- Camera collision prevention

It ensures players can look around naturally without camera clipping issues.

---

## 8.16.3 Player Experience

| Category | Description |
|---|---|
| **How is it used?** | Players use the mouse to look around the environment. |
| **When does the player use this mechanic?** | Constantly during gameplay. |
| **Limitations** | Rotation can be disabled during certain gameplay states. |
| **Game feel / intention** | Smooth and immersive first-person camera movement. |
| **How should it feel?** | Responsive and natural. |

---

## 8.16.4 Core Logic & Rules

The system processes mouse input every frame to rotate the camera.

Vertical rotation is clamped between:
- `-90°`
- `90°`

to prevent flipping.

The player body automatically rotates with horizontal camera movement.

The system also performs collision checks between the player and the camera to prevent clipping through walls.

---

## 8.16.5 Variables

| Type | Name | Value |
|---|---|---|
| Transform | `_orientation` | Player body reference |
| float | `sensX` | `100f` |
| float | `sensY` | `100f` |
| bool | `_movementDisabled` | Runtime toggle |

---

## 8.16.6 Debug / Testing

| Test Area | Description |
|---|---|
| User Testing | Players reported camera lag and requested sensitivity controls. |
| Sensitivity Testing | Added dynamic sensitivity adjustment support. |
| Performance Testing | Fixed lag issues through collaborative debugging. |

---

## 8.16.7 Reflection

User testing proved extremely important for improving the PlayerCam system.

Adding sensitivity customization and resolving camera lag significantly improved gameplay feel and player comfort.
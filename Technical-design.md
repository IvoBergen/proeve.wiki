# 8. Functional Design

---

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
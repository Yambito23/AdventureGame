# GDD Traceability Matrix — AdventureGame

## Lesson 1: Room Movement

### GDD Requirements

| GDD Reference | Required Behavior / Constraint | Lesson Contribution |
| :--- | :--- | :--- |
| AGB-FR-001 | The dungeon contains multiple interconnected rooms. | Construct *Entrance*, *Gallery*, and *Archive* and connect them using room references. |
| AGB-FR-002 | Describe a visible room when entered or inspected. | Display the destination room's description after movement and the current room when the player enters `LOOK`. |
| AGB-FR-003 | Move through an available exit using `GO <direction>`. | Follow an existing neighbor reference to move the player between rooms. |
| AGB-FR-004 | Reject unavailable movement and retain the current room. | Report missing exits and preserve the player's current room reference. |
| AGB-NFR-001–003 | Provide a text interface, clear feedback, and robust input handling. | Process accepted, malformed, and unsupported commands without crashing. |
| AGB-RULE-003 | World state persists until an action changes it. | Retain the player's new location and established room connections across commands. |

### Lesson-Level Acceptance Contract

Starting at *Entrance*, the `GO` command navigates to existing rooms. `LOOK` displays the current location. Unavailable movement leaves the player in the same room, and `QUIT` closes the session. The three room objects and their descriptions remain persistent throughout the session.

### Verification and Validation Evidence

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| :--- | :--- | :--- | :--- | :--- |
| AGB-FR-001 | `Room` constructor and `Connect` method; three-room dungeon graph in `Program.cs`. | `RoomTests` and `RoomConnectionTests`; all related automated tests passed. | VERIFIED | Three-room dungeon slice successfully created with reciprocal room connections. |
| AGB-FR-002 | `ShowRoom(player.CurrentRoom)` after movement and `LOOK` command handling in `Program.cs`. | Manual verification confirmed that Entrance, Gallery, and Archive descriptions appear when entered or inspected. | VERIFIED | Visible-room description and inspection behavior verified. |
| AGB-FR-003 | `Player.TryMove` and `GO` command dispatch in `Program.cs`. | `PlayerTests` round-trip movement test and manual verification of `GO EAST`, `GO NORTH`, `GO SOUTH`, and `GO WEST`. | VERIFIED | Movement follows existing room references. Full-game movement requirements remain outside this lesson's scope. |
| AGB-FR-004 | Missing-neighbor and unsupported-direction handling in `Player.TryMove`. | Automated rejected-movement tests and manual verification of `GO NORTH`, `GO UP`, and `LOOK`. | VERIFIED | Rejected movement preserves the player's current room. |
| AGB-NFR-001–003 | Interactive console interface, `NormalizeInput`, command validation, and feedback in `Program.cs`. | `InputTests`; manual verification of letter case, whitespace, blank input, malformed commands, unsupported commands, and end-of-input handling. | VERIFIED | Introductory command set provides text feedback and robust input handling. |
| AGB-RULE-003 | Persistent `Player.CurrentRoom` reference and reciprocal room connections. | Automated room-identity and player-location tests; manual movement, inspection, and round-trip verification. | VERIFIED | Room connections and player location persist until movement changes the player's location. |

### Automated Verification Results

| Verification Command | Result |
| :--- | :--- |
| `dotnet build` | PASSED |
| `dotnet test` | PASSED — 21 tests, 0 failed, 0 skipped |
| Total Automated Tests | 21 |
| Build Errors | 0 |
| Test Failures | 0 |

### Manual Verification Results

| Scenario | Inputs | Expected Result | Actual Result |
| :--- | :--- | :--- | :--- |
| Letter case handling | `go east` | Moves to Gallery and displays its description. | PASSED |
| Whitespace handling | `   GO EAST   ` | Moves to Gallery and displays its description. | PASSED |
| All connections | `GO EAST`, `GO NORTH`, `GO SOUTH`, `GO WEST` | Displays Gallery, Archive, Gallery, and Entrance in sequence. | PASSED |
| Missing exit | `GO NORTH`, then `LOOK` | Reports no northern exit and retains Entrance as the current room. | PASSED |
| Unsupported direction | `GO UP`, then `LOOK` | Reports an unsupported direction and retains Entrance as the current room. | PASSED |
| Command grammar | Blank input, `GO`, `GO NORTH NOW`, `LOOK NOW`, and `JUMP` | Displays usage or unknown-command feedback without changing the location. | PASSED |
| Quit | `QUIT` | Ends the session and displays `You leave the dungeon.` | PASSED |
| Input end — piped input | `echo GO EAST \| dotnet run --project src/AdventureGame` | Moves to Gallery, reaches end-of-input, prints the exit message once, and exits. | PASSED |
| Input end — empty input | `dotnet run --project src/AdventureGame < NUL` | Starts, detects end-of-input, prints the exit message, and exits normally. | PASSED |

### Acceptance Summary

Lesson 1 successfully implements and verifies the introductory room movement system.

- The project builds successfully.
- All 21 automated tests pass.
- All manual scenarios pass.
- End-of-input handling exits normally.
- All listed Lesson 1 GDD requirements have been verified within the scope of this lesson.

**Overall Lesson 1 Status: VERIFIED**

---

## Lesson 2: Items and Inventory

### GDD Requirements

| GDD Reference | Required Behavior / Constraint | Lesson Contribution |
| :--- | :--- | :--- |
| AGB-FR-008 | A room contains zero or more collectible objects. | Add room-controlled item storage, read-only item inspection, item placement, removal, and name-based lookup. |
| AGB-FR-009 | The player can collect an item from the current room. | Implement `Player.TryTake` and the `TAKE` command to transfer an existing item into inventory. |
| AGB-FR-010 | The player can carry and inspect multiple items. | Add player inventory and the `INVENTORY` command to display carried items and their descriptions. |
| AGB-FR-011 | The player can drop an item into the current room. | Implement `Player.TryDrop` and the `DROP` command to return an existing item to the room. |
| AGB-RULE-001 | Items have unique initial placement in the dungeon. | Establish initial item placement in Gallery and Archive. |
| AGB-RULE-002 | Item transfers preserve the identity of the selected object. | Move the same item reference between room collections and player inventory without constructing replacement objects. |
| AGB-RULE-003 | World state persists until an action changes it. | Preserve item placement and inventory changes across movement, collection, and drop operations. |
| AGB-FR-001 | The dungeon contains multiple interconnected rooms. | Preserve the existing three-room dungeon and its connections. |
| AGB-FR-002 | Describe a visible room when entered or inspected. | Extend `ShowRoom` to display the items present in the current room. |
| AGB-FR-003 | Move through an available exit using `GO <direction>`. | Preserve existing room movement while carrying items. |
| AGB-FR-004 | Reject unavailable movement and retain the current room. | Preserve existing invalid-direction and missing-exit handling. |
| AGB-NFR-001–003 | Provide a text interface, clear feedback, and robust input handling. | Extend the command interface with item operations, multiword item names, and informative feedback. |

### Lesson-Level Acceptance Contract

The dungeon begins with two collectible items in *Gallery* and one in *Archive*. The player starts in *Entrance* with an empty inventory.

The `TAKE` command transfers an item from the current room into the player's inventory. The `DROP` command transfers a carried item into the current room. The `INVENTORY` command displays all carried items and their descriptions. `LOOK` displays the current room's exits and available items.

Item transfers preserve the original object reference. An unavailable item or malformed command is rejected without changing the player's location, inventory, or room contents. Item placement and inventory changes remain persistent as the player moves between rooms.

### Verification and Validation Evidence

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| :--- | :--- | :--- | :--- | :--- |
| AGB-FR-008 | `Room.Items`, `PlaceItem`, `RemoveItem`, `FindItem`, and `ShowRoom`. | Room-collection tests; Gallery LOOK. | VERIFIED | Rooms support multiple collectible items and read-only inspection. |
| AGB-FR-009 | `Player.TryTake` and TAKE command branch. | Transfer and rejection tests; manual TAKE scenarios. | VERIFIED | Items are selected from the player's current room. |
| AGB-FR-010 | `Player.Inventory` and `ShowInventory`. | Multi-item tests; empty and populated INVENTORY scenarios. | VERIFIED | Supports multiple carried items and displays their descriptions. |
| AGB-FR-011 | `Player.TryDrop`, `Room.PlaceItem`, and DROP command branch. | Drop/retake tests; manual drop and retake scenario. | VERIFIED | Items return to the player's current room. |
| AGB-RULE-001 | Initial item placement in `Program.cs`. | Source/destination membership checks and manual room inspection. | PARTIAL | Sample items occupy their intended initial locations; cross-room duplicate placement is not prevented by the current implementation. |
| AGB-RULE-002 | `Player.TryTake` and `Player.TryDrop`. | Transfer and rejection tests; manual collection and drop scenarios. | VERIFIED | Successful operations move the original item reference. |
| AGB-RULE-003 | Persistent room item collections and player inventory. | Travel, drop, and retake tests; manual route. | VERIFIED | Item changes persist throughout the lesson's game session. |
| AGB-FR-002 | Extended `ShowRoom`. | LOOK in Entrance, Gallery, and Archive. | PARTIAL | Room contents are displayed; dark-room visibility is not implemented. |
| AGB-FR-001 | Inherited `Room.Connect`. | Room-connection regression tests. | VERIFIED | The three interconnected rooms remain available. |
| AGB-FR-003 | Inherited `Player.TryMove` and GO command. | Movement regression tests and manual route. | PARTIAL | Ordinary exits work; closed-door blocking is not implemented. |
| AGB-FR-004 | Inherited `Player.TryMove` and GO command. | Invalid-direction and absent-exit tests. | PARTIAL | Ordinary invalid moves reject; doors and other blockers are not modeled. |
| AGB-NFR-001 | Console command loop. | Manual command scenarios. | VERIFIED | The inventory features use the existing text interface. |
| AGB-NFR-002 | `TryTake`, `TryDrop`, and console messages. | Successful and rejected item-operation scenarios. | VERIFIED | Supported commands provide explanatory feedback. |
| AGB-NFR-003 | Input normalization, command validation, and target checks. | Inherited input tests and malformed-command scenarios. | VERIFIED | Supported invalid commands and item targets are handled. |

### Automated Verification Results

| Verification Command | Result |
| :--- | :--- |
| `dotnet build` | PASSED |
| `dotnet test` | PASSED — all automated tests succeeded |
| Build Errors | 0 |
| Test Failures | 0 |

### Manual Verification Results

| Scenario | Prerequisites, Inputs, and Steps | Expected Result and Evidence | Actual Result |
| :--- | :--- | :--- | :--- |
| Empty and visible contents | Fresh game in *Entrance*; `INVENTORY`, `LOOK`, `GO EAST`, `LOOK`. | Inventory is empty; *Entrance* is empty; *Gallery* displays *Old Coin* and *Copper Ring*. | PASSED |
| Carry multiple items | Continue previous scenario: `TAKE Old Coin`, `LOOK`, `GO NORTH`, `TAKE Brass Token`, `LOOK`. | Both items appear in take order; original rooms no longer show taken items. | PASSED |
| Drop, travel, and retake | Continue previous scenario: `DROP Old Coin`, `LOOK`, `GO SOUTH`, `GO NORTH`, `TAKE Old Coin`, `INVENTORY`. | Coin appears in *Archive* after the drop; retake leaves *Archive* empty and moves coin to the end of inventory. | PASSED |
| Rejected item and command requests | Fresh game; `TAKE Old Coin`, `DROP Old Coin`, `TAKE`, `DROP`, `INVENTORY NOW`, `GO UP`, `LOOK NOW`; then `LOOK`. | Informative rejection; location and room items remain unchanged. | PASSED |
| Case-insensitive multiword names | Fresh game; `go east`, `take old coin`, `inventory`, `drop OLD coin`, `look`. | The coin moves from Gallery into inventory and back; the final LOOK lists both Gallery items. | PASSED |

### Acceptance Summary

Lesson 2 successfully implements and verifies room item collections, player inventory, and item transfers.

- The project builds successfully.
- All automated tests pass.
- All five manual scenarios pass.
- Items can be collected, carried, dropped, and collected again.
- Multiword item names and case-insensitive item selection work.
- Successful transfers preserve the original item references.
- Rejected item operations do not change room contents or inventory.
- Existing room movement and Lesson 1 functionality remain operational.

**Overall Lesson 2 Status: VERIFIED**

---

## Overall Project Status

- Lesson 1: VERIFIED
- Lesson 2: VERIFIED
- Previously implemented room movement functionality remains operational.
- Item collection, inventory, and drop functionality have been implemented and tested.
- Requirements marked PARTIAL remain subject to future lesson implementation.

## Lesson 3: Darkness and Grue

### GDD Requirements

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| :--- | :--- | :--- | :--- | :--- |
| AGB-FR-005 | `Room.IsLit` and guarded `Program.ShowRoom` | Dark entry and direct helper inspection | PARTIAL | Visibility without a Lamp is implemented; active illumination is deferred. |
| AGB-FR-006 | `Player.ReturnDirection` and Grue hazard phase in `Program.Main` | `GrueCommandTests`, manual retreat and wrong-way GO scenarios | PARTIAL | No-Lamp hazard behavior is implemented; Lamp exceptions and light-loss cases remain. |
| AGB-FR-003–004 | Existing `Player.TryMove` with return-direction tracking | Movement tests, lit-room failure and dark-room retreat scenarios | PARTIAL | Current room graph works; doors and blocked passages remain later requirements. |
| AGB-FR-024 | Grue defeat terminates the command loop | `GrueCommandTests` fatal movement and TAKE paths; manual fatal encounter scenarios | PARTIAL | Grue defeat is implemented; other causes of defeat are not introduced here. |
| AGB-FR-002 | Lit-room `ShowRoom` and guarded dark-room displays | Dark Archive entry, LOOK in Gallery, and manual retreat scenario | PARTIAL | Full visibility behavior will include active light sources. |
| AGB-NFR-006 | `DescribeGrueEncounter` with command-sensitive narration | GO, DROP, INVENTORY, TAKE, and LOOK encounter scenarios | VERIFIED | Encounter narration was implemented and manually verified. |

### Lesson-Level Acceptance Contract

- Rooms preserve their ordinary lighting state through construction.
- Entrance and Gallery are lit by default; Archive is normally dark.
- Unlit rooms do not reveal their descriptions, exits, or item contents.
- Items remain in their original rooms when hidden by darkness.
- Successful movement records the reciprocal return direction.
- Failed movement does not change the player's location or remembered return direction.
- Command syntax is validated before the Grue hazard is evaluated.
- The Grue evaluates well-formed attempted actions before normal domain operations.
- Only QUIT and movement through the remembered return direction are safe in darkness.
- Fatal Grue encounters terminate the command loop.
- Normal command behavior remains available in lit rooms.

### Verification and Validation Evidence

| Verification | Evidence | Result |
| :--- | :--- | :--- |
| Automated build | `dotnet build` | PASSED |
| Automated tests | `dotnet test` | PASSED — all automated tests succeeded |
| Dark entry and safe retreat | Enter Archive, return to Gallery, use LOOK | PASSED |
| Wrong or unsupported direction | Attempt GO WEST and GO UP in Archive | PASSED |
| Missing or uncarried item | Attempt TAKE MICROPHONE and DROP MICROPHONE in Archive | PASSED |
| LOOK and INVENTORY | Attempt both commands in Archive | PASSED |
| Safe input rejection | Try FLY NORTH, GO, and LOOK EXTRA, then GO SOUTH | PASSED |
| Quit and end-of-input | Test QUIT and EOF in Archive | PASSED |
| Item reference preservation | Inspect `archive.Items` and `player.Inventory` before fatal termination | PASSED |

### Acceptance Summary

**Overall Lesson 3 Status: VERIFIED**

All Lesson 3 automated tests passed. All required manual scenarios passed, including dark-room entry, safe retreat, fatal Grue encounters, command validation, item preservation, QUIT, and end-of-input handling.

The Lesson 3 implementation satisfies its current acceptance contract. Broader GDD requirements remain PARTIAL where additional features, such as Lamps, doors, and other defeat conditions, are still deferred.


---

## Lesson 4: Interface-Based Command Dispatch

### GDD Requirements

| Requirement / Reference | Implementation / Artifact | Lesson Contribution |
| :--- | :--- | :--- |
| AGB-FR-006 | Centralized darkness hazard check in `Program.Main` and `ICommand` implementations. | Dispatch accepted commands through interface references and preserve the Grue interruption behavior. |
| AGB-FR-008–011 | `TakeCommand`, `DropCommand`, and `InventoryCommand`. | Preserve existing item collection, inventory inspection, and item transfer behavior through command objects. |
| AGB-FR-024 | Grue defeat handling in `Program.Main`. | Terminate the game when an unsafe accepted command is interrupted by the Grue. |
| AGB-FR-025 | `QUIT` handling in `Program.Main`. | Preserve voluntary game termination, including while the player is in darkness. |
| AGB-NFR-001–003 | `ICommand`, command lookup, and command-specific argument validation. | Use a consistent interface for command dispatch, syntax validation, and player feedback. |
| AGB-NFR-006 | `ICommand.DescribeInterruptedAttempt` implementations. | Provide command-specific narration when the Grue interrupts an attempted action. |
| AGB-NFR-005 | Existing C# application and xUnit test solution. | Preserve project buildability and verify the implementation through automated and manual testing. |

### Lesson-Level Acceptance Contract

- Gameplay commands are represented by classes implementing `ICommand`.
- `Program.Main` stores the supported command objects in an `IReadOnlyList<ICommand>`.
- `FindCommand` locates a command using its verb and returns an interface reference.
- Command-specific argument validation occurs before the darkness hazard is evaluated.
- Unknown commands and malformed commands are rejected without triggering the Grue.
- The centralized hazard check interrupts accepted gameplay commands when the player is in an unlit dark room.
- The only safe actions in darkness remain `QUIT` and movement through the remembered return direction.
- Interrupted commands display their own narration through `DescribeInterruptedAttempt`.
- Normal command execution does not occur after a fatal Grue interruption.
- Existing movement, inventory, item transfer, and room behavior remain operational.

### Verification and Validation Evidence

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| :--- | :--- | :--- | :--- | :--- |
| AGB-FR-006 | Centralized darkness check and `ICommand.DescribeInterruptedAttempt`. | `GrueCommandTests`; fatal movement, TAKE, and INVENTORY scenarios. | PARTIAL | Command interruption and safe retreat are implemented; Lamp-related exceptions remain deferred. |
| AGB-FR-008–011 | `TakeCommand`, `DropCommand`, and `InventoryCommand`. | `CommandDispatchTests`, item identity tests, and manual item transfer scenario. | VERIFIED | Existing inventory and item transfer behavior is preserved. |
| AGB-FR-024 | Grue defeat branch in `Program.Main`. | Fatal GO, TAKE, and INVENTORY automated and manual scenarios. | PARTIAL | Grue defeat is implemented; other defeat conditions remain outside this lesson. |
| AGB-FR-025 | `QUIT` handling before command lookup and hazard evaluation. | Manual QUIT scenario in darkness and existing quit tests. | VERIFIED | Voluntary termination remains available in darkness. |
| AGB-NFR-001–003 | `ICommand`, `FindCommand`, `HasValidArguments`, and command execution. | Automated command tests; malformed input, unknown verbs, and normal command scenarios. | VERIFIED | Supported commands use interface-based dispatch and provide appropriate feedback. |
| AGB-NFR-006 | `DescribeInterruptedAttempt` in the five gameplay command classes. | `GrueCommandTests` narration assertions and manual fatal encounter scenarios. | VERIFIED | Each interrupted command provides its own narration; normal command effects are skipped. |
| AGB-NFR-005 | Existing C# application and xUnit solution. | `dotnet build` and `dotnet test`. | VERIFIED | Build succeeded and all 39 automated tests passed. |

### Automated Verification Results

| Verification Command | Result |
| :--- | :--- |
| `dotnet build` | PASSED |
| `dotnet test` | PASSED — 39 tests, 0 failed, 0 skipped |
| Total Automated Tests | 39 |
| Build Errors | 0 |
| Test Failures | 0 |

### Manual Verification Results

| Scenario | Inputs and Steps | Expected Result and Evidence | Actual Result |
| :--- | :--- | :--- | :--- |
| Ordinary movement and item transfer | Fresh game: `GO EAST`, `TAKE OLD COIN`, `INVENTORY`, `DROP OLD COIN`, `LOOK`. | Movement and item transfers work normally; the original coin returns to Gallery. | PASSED |
| Normal movement failure | In Entrance: `GO NORTH`, `GO UP`. | Missing exits and unsupported directions produce normal error messages; the player remains in Entrance. | PASSED |
| Safe syntax rejection and retreat | `GO EAST`, `GO NORTH`, `LOOK EXTRA`, `FLY NORTH`, `GO SOUTH`, `QUIT`. | Malformed and unknown commands are rejected without triggering the Grue; SOUTH safely returns to Gallery. | PASSED |
| Fatal unsupported movement | `GO EAST`, `GO NORTH`, `GO UP`. | The Grue interrupts the movement attempt with command-specific narration and defeats the player; normal direction validation does not execute. | PASSED |
| Fatal TAKE attempt | `GO EAST`, `GO NORTH`, `TAKE BRASS TOKEN`. | The Grue interrupts TAKE; the normal item transfer does not occur. | PASSED |
| Fatal INVENTORY attempt | `GO EAST`, `GO NORTH`, `INVENTORY`. | The Grue interrupts INVENTORY; the normal inventory display does not occur. | PASSED |
| Quit in darkness | `GO EAST`, `GO NORTH`, `QUIT`. | The game displays `You leave the dungeon.` and exits without a Grue encounter. | PASSED |
| Direct dark-room display | Temporarily call `Program.ShowRoom(archive)` after room construction and item placement. | Only the darkness warning appears; the Archive description and Brass Token remain hidden. | PASSED |
| Interrupted TAKE state preservation | Set breakpoints on the interrupted-attempt narration and the hazard branch's `break`; execute `GO EAST`, `GO NORTH`, `TAKE BRASS TOKEN`. | At both breakpoints, the player remains in Archive, the original Brass Token remains in `archive.Items`, and `player.Inventory.Count` remains zero. | PASSED |

### Acceptance Summary

Lesson 4 successfully implements interface-based command dispatch while preserving the existing gameplay and Grue hazard behavior.

- The project builds successfully.
- All 39 automated tests pass.
- All manual verification scenarios pass.
- Gameplay commands are located and executed through `ICommand` references.
- Command-specific syntax validation occurs before hazard evaluation.
- Unknown and malformed commands do not trigger the Grue.
- Interrupted commands display their own narration and skip normal effects.
- Safe retreat and `QUIT` remain available in darkness.
- Existing movement, inventory, and item identity behavior remain operational.
- Debugger inspection confirms that fatal interruption does not transfer the original Brass Token.

**Overall Lesson 4 Status: VERIFIED**

The Lesson 4 implementation satisfies its current acceptance contract. Broader GDD requirements remain PARTIAL where additional features, such as Lamps, doors, and other defeat conditions, have not yet been implemented.

## Lesson 5: Inheritance and Lamp

### Manual Verification Results

| Scenario | Prerequisites, inputs, and steps | Expected result and evidence | Actual result |
| :--- | :--- | :--- | :--- |
| Ordinary *Lamp* use | Fresh start: `GO EAST`, `USE LAMP`, `TAKE LAMP`, `USE LAMP`. | Uncarried use fails normally; taking succeeds; carried *Lamp* switches on. | PASSED |
| Illuminated *Archive* | Fresh start: `GO EAST`, `TAKE LAMP`, `USE LAMP`, `GO NORTH`, `LOOK`. | *Archive* description and Brass Token appear; no *Grue* defeat. | PASSED |
| Safe reactivation | Fresh start: `GO EAST`, `TAKE LAMP`, `USE LAMP`, `GO NORTH`, `USE LAMP`, `USE LAMP`, `LOOK`. | First USE turns light off and reports darkness; second safely restores light without redisplay; LOOK displays *Archive*. | PASSED |
| Drop and recover active *Lamp* | Fresh start: `GO EAST`, `TAKE LAMP`, `USE LAMP`, `GO NORTH`, `DROP LAMP`, `LOOK`, `TAKE LAMP`. | DROP preserves illumination, LOOK reveals *Lamp* in *Archive*, and TAKE recovers it safely. | PASSED |
| Unsupported use in lit room | Fresh start: `GO EAST`, `TAKE OLD COIN`, `USE OLD COIN`. | `You cannot use the Old Coin.`; the coin stays in inventory. | PASSED |
| Well-formed unsafe USE: uncarried item | Fresh start: `GO EAST`, `GO NORTH`, `USE OLD COIN`. | *Grue* narration and defeat precede item lookup; no ordinary missing-item message. | PASSED |
| Well-formed unsafe USE: nonexistent item | Fresh start: `GO EAST`, `GO NORTH`, `USE MICROPHONE`. | *Grue* defeat precedes the normal `You are not carrying MICROPHONE.` response. | PASSED |
| Safe retreat after switching off the *Lamp* | Fresh start: `GO EAST`, `TAKE LAMP`, `USE LAMP`, `GO NORTH`, `USE LAMP`, `GO SOUTH`, `QUIT`. | *Lamp* switches off and *Archive* becomes dark; SOUTH returns to Gallery without a *Grue* attack; QUIT ends normally. | PASSED |
| Safe retreat after dropping the *Lamp* | Fresh start: `GO EAST`, `TAKE LAMP`, `USE LAMP`, `GO NORTH`, `DROP LAMP`, `GO SOUTH`, `QUIT`. | DROP leaves *Archive* illuminated; SOUTH returns to Gallery without a *Grue* attack; QUIT ends normally. | PASSED |
| Missing USE argument and safe retreat | Fresh start: `GO EAST`, `GO NORTH`, `USE`, `GO SOUTH`, `QUIT`. | USE syntax error is safe; SOUTH retreats; QUIT ends normally. | PASSED |
| Earlier behavior regression | Fresh start: `GO NORTH`, `GO EAST`, `TAKE COPPER RING`, `INVENTORY`, `DROP COPPER RING`, `LOOK`. | Failed GO retains the current room, and the same Ring reference is transferred and displayed normally. | PASSED |

### Object Identity and State Inspection

- Inspected `Lamp.Toggle` with a breakpoint and verified the current Lamp instance, `player.Inventory`, and `IsOn` during successful USE.
- Inspected `DropCommand.Execute` after `Player.TryDrop` returned. Verified that the same switched-on *Lamp* was present in *Archive*'s `Items` and `Program.HasLight(player)` remained true.
- Verified that TAKE recovered the original Lamp reference.
- Tested fatal TAKE in a separate unlit-*Archive* session without a carried *Lamp*. Verified that the Grue branch intercepted the action before `selected.Execute`.

### GDD Traceability Matrix Update with Evidence

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| :--- | :--- | :--- | :--- | :--- |
| AGB-FR-002, AGB-FR-005 | `HasLight`, `ShowRoom(Player)`, GO/LOOK display calls | Manual Archive inspection with carried and dropped active *Lamp*; automated tests. | VERIFIED | Both inventory and current-room *Lamps* contribute illumination. |
| AGB-FR-006 | Inline reactivation exception and centralized Grue branch | Reactivation with LOOK, unsafe USE, malformed USE, and SOUTH retreat after switching off; automated tests. | VERIFIED | Light is checked before exceptional action handling. |
| AGB-FR-007 | `Lamp.Toggle`, `Player.FindItem`, `UseCommand` | On/off behavior, dropped-*Lamp* illumination, and recovery scenarios; automated tests. | VERIFIED | *Lamp* must be carried to toggle, but not to emit light. |
| AGB-FR-008–011; AGB-RULE-001–003 | Inherited transfer methods and one `Lamp` instance | TAKE/DROP scenarios and reference-identity inspection; automated tests. | VERIFIED | Transfers preserve *Lamp* identity and switch state. |
| AGB-FR-012–013; AGB-RULE-004–005 | USE grammar and *Lamp*-specific operation | Unsupported USE, uncarried-target, and absent-target scenarios; automated tests. | PARTIAL | Potion and Weapon use effects remain outside this lesson. |
| AGB-NFR-002–003, AGB-NFR-006 | USE feedback and `DescribeInterruptedAttempt` | Input validation, encounter narration, and action-precedence scenarios; automated and manual tests. | VERIFIED | Implemented command feedback and Grue interruption behavior passed verification. |
| AGB-NFR-005 | Existing application and test solution | `dotnet build` and `dotnet test`. | VERIFIED | Build and automated test suite passed. |

### Automated Verification Results

| Verification Command | Result |
| :--- | :--- |
| `dotnet build` | PASSED |
| `dotnet test` | PASSED — all automated tests succeeded |
| Build Errors | 0 |
| Test Failures | 0 |

### Acceptance Summary

Lesson 5 successfully implements and verifies inheritance-based Lamp behavior and dynamic illumination.

- The project builds successfully.
- All automated tests pass.
- All manual scenarios pass.
- A carried, switched-on *Lamp* illuminates the current room.
- A switched-on *Lamp* dropped in a normally dark room continues to illuminate it.
- The player can safely reactivate a carried *Lamp* in darkness.
- Room descriptions and contents remain hidden until the player explicitly uses LOOK after reactivation.
- Dropping and recovering a *Lamp* preserves its original object reference and switch state.
- Unsafe USE attempts in darkness are intercepted by the Grue before normal command execution.
- Existing movement, inventory, item transfer, and Grue behavior remain operational.

**Overall Lesson 5 Status: VERIFIED**

Requirements marked PARTIAL remain subject to implementation in future lessons.

---



### Manual Verification Results

| Scenario | Prerequisites, inputs, and steps | Expected result and evidence | Actual result |
| :--- | :--- | :--- | :--- |
| Blocked passage without Key | Fresh start: `GO EAST`, `GO EAST`, `OPEN IRON DOOR`. | The second movement fails and retains Gallery; OPEN reports that the Iron Door is locked; Door state remains unchanged. | PASSED |
| Obtain Key and open Door | Fresh start: `GO EAST`, `TAKE LAMP`, `USE LAMP`, `GO NORTH`, `TAKE IRON KEY`, `GO SOUTH`, `OPEN IRON DOOR`, `INVENTORY`. | Key is collected from Archive; Door unlocks and opens; inventory still contains the Iron Key. | PASSED |
| Reciprocal traversal | Continue the successful unlocking sequence with `GO EAST`, `LOOK`, `GO WEST`, `OPEN IRON DOOR`. | Storage can be entered and left; the same Door remains open; repeated OPEN reports that it is already open. | PASSED |
| Missing and malformed OPEN | Fresh start in Gallery: `OPEN MICROPHONE`, `OPEN`. | The first command reports that the target is unavailable; the second reports the required object-name syntax; neither changes Door state. | PASSED |
| Grue precedence | Fresh start: `GO EAST`, `GO NORTH`, `OPEN IRON DOOR`. | A well-formed OPEN causes Grue defeat before Door lookup; no normal missing-Door or locked-Door message appears. | PASSED |
| Safe syntax and retreat | Fresh start: `GO EAST`, `GO NORTH`, `OPEN`, `GO SOUTH`, `QUIT`. | OPEN is rejected safely; SOUTH retreats; QUIT ends normally. | PASSED |
| Darkness and item regression | Fresh start: `GO EAST`, `TAKE LAMP`, `USE LAMP`, `GO NORTH`, `LOOK`, `TAKE BRASS TOKEN`, `GO SOUTH`, `INVENTORY`. | Active carried Lamp exposes Archive and its items; Brass Token is transferred; inherited commands continue working. | PASSED |
| Illumination regression | Direct test/debugger call: `Program.ShowRoom(new Player(archive))`. | Archive and its Iron Key remain hidden without an active Lamp. | PASSED |

### Door State and Object Identity Inspection

- Inspected `Door.TryOpen` after the Key check and verified `_requiredKey`, `player.Inventory`, `IsLocked`, and `IsOpen`.
- Inspected the closed-Door return in `Player.TryMove` and verified that `CurrentRoom` and `ReturnDirection` remain unchanged.
- Inspected the Door references after successful opening and confirmed that both connected Rooms refer to the same Door object.
- Verified that the Iron Key remains in the player's inventory after unlocking the Door.
- Verified that the Door remains open after reciprocal traversal and repeated OPEN commands.

### GDD Traceability Matrix Update with Evidence

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| :--- | :--- | :--- | :--- | :--- |
| AGB-FR-001–004 | Storage connection, Door association, `Player.TryMove` | Automated tests and manual blocked/allowed movement and reciprocal traversal scenarios. | VERIFIED | Room graph remains reciprocal; movement is blocked while the Door is closed and permitted after opening. |
| AGB-FR-014 | `Door.IsLocked`, `Door.IsOpen`, guarded `TryOpen` | Locked-Door tests and manual locked-door attempt. | PARTIAL | Locked Door implemented and verified; the required treasure chest is not yet present. |
| AGB-FR-015 | Compatible Item reference, `Door.TryOpen`, `OpenCommand` | Exact-Key, Key-preservation, and unlocking tests; successful manual unlocking. | PARTIAL | Door supports inventory checking and unlocking; the final treasure chest is not yet implemented. |
| AGB-FR-016 | Unlocked and repeated Door opening | Unlocked-Door and repeated-OPEN assertions; reciprocal traversal scenario. | PARTIAL | Door opening and repeated OPEN are verified; other openable objects are not yet implemented. |
| AGB-FR-005–007 | Existing `HasLight`, Lamp, and command-start hazard | Archive visibility, illumination regression, and OPEN-in-darkness scenarios. | VERIFIED | Inherited illumination and Grue behavior are preserved. |
| AGB-RULE-001–003 | Existing item transfers, shared Door instance, guarded state | Identity and state-persistence tests; manual Key and Door scenarios. | VERIFIED | Key remains carried, and Door state persists without duplicated Door objects. |
| AGB-RULE-004 | `OpenCommand` target lookup and Door failures | Missing-target, locked-Door, and Grue-precedence tests and manual scenarios. | PARTIAL | OPEN handles unsupported targets and Door failures; additional final-game capabilities remain. |
| AGB-NFR-002–003, AGB-NFR-006 | OPEN feedback, grammar, and interrupted-attempt narration | Automated command and Grue tests; malformed OPEN and Grue-precedence scenarios. | VERIFIED | OPEN syntax, feedback, and interruption behavior passed verification. |
| AGB-NFR-005 | Existing source and test projects | `dotnet build` and `dotnet test`. | VERIFIED | Build succeeded and all 57 automated tests passed. |

### Automated Verification Results

| Verification Command | Result |
| :--- | :--- |
| `dotnet build` | PASSED |
| `dotnet test` | PASSED — 57 tests, 0 failed, 0 skipped |
| Total Automated Tests | 57 |
| Build Errors | 0 |
| Test Failures | 0 |

### Acceptance Summary

Lesson 6 successfully implements and verifies the Doors and Keys functionality.

- The project builds successfully.
- All 57 automated tests pass.
- All manual verification scenarios pass.
- Storage is connected to Gallery through a reciprocal passage.
- A closed Door prevents movement through its passage.
- The Iron Door requires the correct Iron Key to unlock.
- The original Iron Key remains in the player's inventory after unlocking.
- Both connected Rooms reference the same Door instance.
- The Door remains open after reciprocal traversal.
- Repeated OPEN commands correctly report that the Door is already open.
- Malformed OPEN commands are rejected before the Grue hazard is evaluated.
- Well-formed OPEN attempts in darkness are intercepted by the Grue before normal Door lookup.
- Existing lighting, inventory, movement, and Grue behavior remain operational.

**Overall Lesson 6 Status: VERIFIED**

Requirements marked PARTIAL remain subject to implementation in future lessons, including the treasure chest and other openable objects.

## Lesson 7: Levers and World State

## Manual

Run each scenario from a fresh start unless it explicitly continues the preceding sequence. Use the established path to Storage when necessary: `GO EAST`, `TAKE LAMP`, `USE LAMP`, `GO NORTH`, `TAKE IRON KEY`, `GO SOUTH`, `OPEN IRON DOOR`, `GO EAST`.

| Scenario | Prerequisites, inputs, and steps | Verified result and evidence |
| :--- | :--- | :--- |
| Passage initially unavailable | Reach Storage; enter `LOOK`, `GO NORTH`. | Storage NORTH reads `(none)`; normal GO failure leaves the Player in Storage. **PASSED** |
| Activate and traverse | In Storage, enter `INTERACT LEVER`, `LOOK`, `GO NORTH`, `LOOK`, `GO SOUTH`. | Lever activation announces the passage; Storage NORTH names Workshop; movement succeeds in both directions. **PASSED** |
| Repeat without additional effect | After returning to Storage, enter `INTERACT LEVER`, `LOOK`. | Already-activated feedback; reciprocal links and activated status persist. **PASSED** |
| Unsupported local target | In lit Gallery, enter `INTERACT IRON DOOR`; then in lit Storage enter `INTERACT MICROPHONE`. | Each gives normal unsupported-interaction feedback; neither affects Door or passage state. **PASSED** |
| Noncollectible Lever | In lit Storage, enter `TAKE LEVER`, `INVENTORY`. | TAKE reports that no such collectible item is present; Lever does not appear in inventory. **PASSED** |
| Syntax and safe retreat | Fresh start: `GO EAST`, `GO NORTH`, `INTERACT`, `GO SOUTH`, `QUIT`. | Missing argument is safely rejected; actual retreat succeeds; no Grue defeat. **PASSED** |
| Grue precedence | Fresh start: `GO EAST`, `GO NORTH`, `INTERACT LEVER`. | Grue defeat interrupts before local-object lookup or interaction. **PASSED** |
| Door and Key after Lever activation | After activating the Lever and returning to Storage, enter `GO WEST`, `INVENTORY`, `GO EAST`. | GO WEST reaches Gallery; INVENTORY lists Iron Key; GO EAST returns to Storage through the still-open Iron Door without another OPEN. **PASSED** |

In a debugger, inspect `storage.Levers`, `storage.North`, `workshop.South`, `lever.IsActivated`, `player.CurrentRoom`, and `player.ReturnDirection` before and after interaction. Placement registers the Lever without changing the exits; activation changes two Room references, not Player location or inventory. GO then changes Player location in the established way.

**Manual verification:** All Lesson 7 manual scenarios passed.

**Automated verification:** `dotnet test` — 65 passed, 0 failed, 0 skipped. Build succeeded.

## GDD traceability matrix update with evidence

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| :--- | :--- | :--- | :--- | :--- |
| AGB-FR-017 | Lever, `Room.PlaceLever`, `InteractCommand` | Automated tests and console activation/repetition scenarios passed. | IMPLEMENTED—VERIFIED | The Lever slice enables a previously unavailable passage; other interactive objects remain outside this lesson. |
| AGB-FR-001–004 | Workshop, validated reciprocal `Room.Connect`, inherited `TryMove` | Automated tests and manual initial-null, reciprocal traversal, before/after GO, and post-interaction Door travel scenarios passed. | IMPLEMENTED—VERIFIED | Connection creation is delegated to Room; existing movement and Door checks remain. |
| AGB-FR-002; AGB-FR-005 | Guarded `ShowRoom(Player)` with Lever status | Automated tests and visible Storage and inherited dark Archive scenarios passed. | IMPLEMENTED—VERIFIED | Every local Lever appears only through visible-room formatting. |
| AGB-FR-006; AGB-NFR-006 | Inherited central hazard and new interrupted INTERACT narration | Automated tests and dark-Archive, malformed-command, and Grue-precedence scenarios passed. | IMPLEMENTED—VERIFIED | INTERACT is unsafe in unlit darkness unless general established exceptions apply. |
| AGB-RULE-001; AGB-RULE-003 | Lever placement guard, derived `IsActivated`, persistent Room links | Automated tests and manual local interaction, activation, repeated-interaction, and persistence scenarios passed. | IMPLEMENTED—VERIFIED | Workshop is not recreated; connected Room identities persist. |
| AGB-RULE-004; AGB-NFR-002–003 | INTERACT syntax and unsupported-target feedback | Automated tests and manual missing-argument, unsupported-target, and normal-failure scenarios passed. | PARTIAL | The Lesson 7 interaction behavior is verified; additional capabilities of the completed game remain unfinished. |
| AGB-NFR-005 | Existing source project, tests, and run instructions | `dotnet build` succeeded; `dotnet test` passed all 65 tests; manual application scenarios passed. | PARTIAL | Final-repository delivery is a course-end requirement. |

**Lesson 7 verification summary:** All manual scenarios passed. The automated test suite passed 65/65 tests with no failures or skips, and the build succeeded.

## Lesson 8: Goblins

## Manual

Run each fatal scenario in a **fresh** game session. To reach Workshop, first retrieve Iron Key using the Lamp, open Iron Door, enter Storage, and activate Lever:

```text
GO EAST
TAKE LAMP
USE LAMP
GO NORTH
TAKE IRON KEY
GO SOUTH
OPEN IRON DOOR
GO EAST
INTERACT LEVER
GO NORTH
```

| Scenario | Prerequisites, inputs, and steps | Expected result and evidence |
| :--- | :--- | :--- |
| First encounter | Follow the Workshop path; `LOOK`, then `GO EAST` once. | Goblin appears in visible Workshop; GO fails, Player becomes Wounded, remains in Workshop, and ReturnDirection stays SOUTH. |
| Public encounter placement | In a domain test, construct Workshop, its EAST neighbor, Goblin, and Player; call `TryBlockPassage` before and after placing the Goblin. | The unplaced Goblin cannot attack; after placement the same Goblin wounds a Healthy Player on EAST. |
| Hidden Goblin display | In a domain test, place a Goblin in a normally dark Room with an EAST exit; inspect `Program.ShowRoom(new Player(darkRoom))` without a Lamp. | The Player-based view conceals the creature and Room contents while the Goblin remains registered. |
| Terminal encounter | Fresh run; reach Workshop; `GO EAST` twice, then attempt `QUIT`. | First attempt wounds; second prints Goblin defeat; input after fatal defeat is not processed. |
| Wounded retreat | Fresh run; reach Workshop; `GO EAST`, `GO SOUTH`, `LOOK`, `QUIT`. | Wounded player enters Storage; room and return direction update normally; session remains active. |
| Other commands | Fresh run; reach Workshop; `LOOK`, `INVENTORY`, `GO SOUTH`. | Neither LOOK nor INVENTORY causes a Goblin attack; SOUTH succeeds. |
| Darkness and previous features | Fresh run; enter Archive without a Lamp and attempt a well-formed unsafe GO; separately test safe retreat and normal Door/Lever operation. | Grue still acts at command start; previous Lamp, Door, Lever, item-transfer, and QUIT behavior remains as established. |

Inspect `CurrentRoom`, `ReturnDirection`, `Health`, and `IsDefeated` in `Player.TryMove` around the Goblin check. During blocked attempts the first two remain unchanged; during successful SOUTH retreat, `ReturnDirection` becomes NORTH. Inspect `Goblin.TryBlockPassage` when testing an unplaced creature to confirm registration prevents an attack.

## GDD traceability matrix update with evidence

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| :--- | :--- | :--- | :--- | :--- |
| AGB-FR-018 | `Room.Goblins`, `PlaceGoblin`, Workshop Goblin | Placement, unplaced direct-call, and visibility tests; manual creature visibility and placement checks. | PARTIAL | Current slice stores Goblins; broader creature variety remains. |
| AGB-FR-019 | `Goblin.GuardedDirection`, `FindGuard` | Registered, unplaced, remote, and unguarded cases; guarded movement tests. | PARTIAL | Grue remains distinct; Goblin removal follows with Weapon. |
| AGB-FR-020 | `Player.ReceiveGoblinAttack`, `Goblin.TryBlockPassage` | First and repeated `GO EAST`, state assertions, wounded retreat, and terminal encounter tests. | IMPLEMENTED—VERIFIED | Wounding and defeat implemented; defeated-Goblin passage behavior is deferred. |
| AGB-FR-003–004 | Door-aware, Goblin-aware `Player.TryMove` | Blocked location and direction; post-retreat NORTH assertions; successful retreat manual test. | IMPLEMENTED—VERIFIED | Current lesson's movement slice only. |
| AGB-FR-024 | `Player.IsDefeated`, Program post-command termination | Fatal Goblin console test and inherited Grue tests; manual confirmation that input after defeat is not processed. | IMPLEMENTED—VERIFIED | Fatal Goblin path and existing Grue path end play. |
| AGB-FR-005–006; AGB-NFR-006 | Guarded room display; existing command-start Grue logic | Player-based dark-room display, creature visibility, and Grue regression tests. | IMPLEMENTED—VERIFIED | Creature details remain concealed without illumination. |
| AGB-RULE-003; AGB-NFR-002–003 | Player condition and clear encounter messages | Wounded retreat, malformed-command regressions, and encounter message checks. | PARTIAL | Persistent Player condition is added; full-game rules remain in progress. |
| AGB-NFR-005 | Existing source project, test project, and run instructions | `dotnet build` PASSED; `dotnet test` PASSED — 76 tests, 0 failed, 0 skipped. Manual scenarios PASSED. | PARTIAL | Final repository delivery remains a later course requirement. |

### Automated Verification

- `dotnet build` — **PASSED**
- `dotnet test` — **PASSED**
- Total tests: **76**
- Failed: **0**
- Skipped: **0**

### Manual Verification

All listed manual scenarios PASSED, including:
- Goblin placement and visibility.
- First attack and Wounded state.
- Second attack and terminal defeat.
- Safe retreat after being wounded.
- LOOK and INVENTORY without triggering an attack.
- Darkness, Grue, Lamp, Door, Lever, and previous gameplay regression checks.

### Overall Lesson 8 Status

**VERIFIED — All automated and manual tests passed.**

---

## Lesson 9: Specialized Item Use

### GDD Requirements

| GDD Reference | Required Behavior / Constraint | Lesson Contribution |
| :--- | :--- | :--- |
| AGB-FR-012 | The player can use carried Items through a common interaction mechanism. | Add virtual `Item.TryUse` and delegate USE operations through the selected carried Item. |
| AGB-FR-013 | Items provide their own specialized behavior when used. | Override `TryUse` in `Lamp`, `Potion`, and `Weapon` to provide item-specific behavior. |
| AGB-FR-020 | Defeating a Goblin removes its guarded passage restriction. | Allow `Weapon.TryUse` to defeat a Goblin in the current Room and remove it from that Room. |
| AGB-FR-006–007 | Preserve darkness, illumination, and Lamp behavior. | Retain the safe Lamp reactivation exception and ensure the Grue interrupts unsafe well-formed USE attempts before normal item lookup. |
| AGB-FR-009–011 | Preserve item collection, inventory, and item transfer behavior. | Use the existing Player inventory and Room item collections to locate, consume, and retain the original Item objects. |
| AGB-RULE-001–002 | Item placement and transfers preserve object identity. | Consume the actual Potion instance on successful healing and retain the Weapon after use. |
| AGB-RULE-003–005 | World state and specialized item behavior persist consistently. | Preserve Player health, Goblin removal, Lamp state, and inventory changes across subsequent commands. |
| AGB-NFR-002–004 | Provide clear feedback and handle valid, invalid, and interrupted commands. | Validate targeted USE syntax and provide item-specific success, rejection, and interruption messages. |
| AGB-NFR-005 | Maintain a buildable application and verifiable test suite. | Verify the cumulative project with `dotnet build`, `dotnet test`, and manual gameplay scenarios. |

### Lesson-Level Acceptance Contract

- `Item` provides a virtual `TryUse` method that derived Item classes can override.
- `UseCommand` selects an Item from the Player's inventory and delegates the operation to that Item's implementation.
- USE supports an optional target using the syntax `USE <object> [ON <target>]`.
- The parser supports multiword Item and target names and rejects malformed syntax, including missing names and repeated `ON` separators.
- `Lamp` retains its existing toggle behavior and rejects targeted use.
- `Potion` can heal a Wounded Player and is consumed only when recovery succeeds.
- Using a Potion while Healthy does not consume it.
- `Weapon` can defeat a matching Goblin in the Player's current Room.
- Defeating a Goblin removes that Goblin from the Room, allowing the previously guarded passage to become traversable.
- Weapon use does not consume the Weapon or change Player health.
- A missing or unavailable Goblin target does not consume the Weapon.
- The Grue check remains ahead of ordinary USE execution for unsafe, well-formed attempts in darkness.
- Malformed USE syntax is rejected before the Grue hazard is evaluated.
- Safe Lamp reactivation remains possible in darkness.
- Existing movement, inventory, Door, Lever, Lamp, and Goblin behavior remains operational.

### Implementation and Project Files

| File | Lesson 9 Contribution |
| :--- | :--- |
| `src/AdventureGame/Item.cs` | Adds virtual `TryUse(Player player, string? target, out string message)` as the base implementation for Item use. |
| `src/AdventureGame/Lamp.cs` | Overrides `TryUse` while preserving the existing Lamp toggle behavior. |
| `src/AdventureGame/UseCommand.cs` | Parses targeted USE syntax, selects the carried Item, and delegates to its `TryUse` implementation. |
| `src/AdventureGame/Player.cs` | Adds `Carries` and `TryRecoverWithPotion` for inventory identity checks and Potion recovery. |
| `src/AdventureGame/Potion.cs` | Adds specialized Potion use, including target rejection and Player recovery. |
| `src/AdventureGame/Room.cs` | Adds `RemoveGoblin` to remove a defeated Goblin from its Room. |
| `src/AdventureGame/Weapon.cs` | Adds specialized Weapon use to find and defeat a Goblin in the current Room. |
| `src/AdventureGame/Program.cs` | Places the Weapon in Storage and Potion in Workshop, updates the game title, and preserves safe Lamp reactivation and Grue precedence. |
| `tests/AdventureGame.Tests/GrueCommandTests.cs` | Extends the existing console integration tests with four specialized Item-use tests. |

### Manual Verification Results

Run the fatal encounter scenarios in a fresh game session. To reach Storage, retrieve the Iron Key using the Lamp, open the Iron Door, and enter Storage:

```text
GO EAST
TAKE LAMP
USE LAMP
GO NORTH
TAKE IRON KEY
GO SOUTH
OPEN IRON DOOR
GO EAST
```

To reach Workshop, collect the Weapon, activate the Lever, and enter Workshop:

```text
TAKE WEAPON
INTERACT LEVER
GO NORTH
```

| Scenario | Prerequisites, inputs, and steps | Expected result and evidence | Actual Result |
| :--- | :--- | :--- | :--- |
| Wound, heal, defeat | Reach Workshop, `GO EAST`, `GO EAST`, `TAKE POTION`, `USE POTION`, `USE WEAPON ON GOBLIN`, `GO EAST`. | The first attempted EAST move wounds without relocating; Potion restores Healthy and is consumed; Weapon defeats Goblin; EAST then enters Inner Hall. | PASSED |
| Healthy Potion | Fresh game; reach Workshop without attempting EAST, `TAKE POTION`, `USE POTION`, `INVENTORY`. | Recovery is unnecessary; Potion remains listed in inventory and Player remains Healthy. | PASSED |
| Weapon without target | Reach Storage, `TAKE WEAPON`, `USE WEAPON ON GOBLIN`, `INVENTORY`. | No Goblin is present; nothing happens; Weapon remains carried. | PASSED |
| Repeat Weapon use | Reach Workshop with Weapon, `USE WEAPON ON GOBLIN` twice, then `LOOK`. | First use defeats Goblin; second reports no effect; room display no longer lists the Goblin. | PASSED |
| Ordinary and missing Items | In lit Gallery, `TAKE OLD COIN`, `USE OLD COIN`, `USE MICROPHONE`. | Old Coin reports unsupported use; missing Microphone reports that it is not carried. | PASSED |
| Lamp and Grue regression | In fresh runs, activate Lamp before Archive and toggle it off/on there; separately enter Archive without light and attempt `USE POTION`. | Carried off Lamp can safely restore light; unsupported or unavailable well-formed USE in darkness triggers the Grue before lookup. | PASSED |
| Door, Lever, and movement regression | Travel through the Iron Door and Lever passage, then through Workshop EAST after Weapon use. | Original Door/key/Lever behavior persists; previously guarded exit becomes traversable without changes to movement code. | PASSED |

### Object Identity and State Inspection

- In `Player.TryRecoverWithPotion`, inspect the specific `potion` reference before and after removal from inventory. Successful recovery removes that Potion instance and changes Player health to Healthy.
- In `Weapon.TryUse`, inspect the selected Goblin and `player.CurrentRoom.Goblins` before and after removal. The matching Goblin is removed from the current Room.
- In `UseCommand.Execute`, inspect the static type of `selectedItem` and the concrete Item object supplying the virtual `TryUse` implementation.
- Verify that using a Weapon does not remove it from Player inventory.
- Verify that an unsuccessful Potion recovery does not remove the Potion.
- Verify that a defeated Goblin remains absent from the Room and no longer blocks the guarded passage.

### GDD Traceability Matrix Update with Evidence

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| :--- | :--- | :--- | :--- | :--- |
| AGB-FR-012 | `Item.TryUse`, `UseCommand.Execute`, Player inventory selection | Targeted and untargeted USE scenarios; automated tests. | VERIFIED | A well-formed USE delegates to the selected carried Item through virtual dispatch. |
| AGB-FR-013 | `Lamp.TryUse`, `Potion.TryUse`, `Weapon.TryUse`, `Player.TryRecoverWithPotion` | Lamp, healthy/wounded Potion, and Weapon scenarios; manual and automated tests. | VERIFIED | Each specialized Item supplies its own behavior. Healing consumes Potion only on success. |
| AGB-FR-020 | `Weapon.TryUse`, `Room.RemoveGoblin`, existing `FindGuard`, `Player.TryMove` | Goblin defeat, unavailable target, repeat-use, and post-defeat movement scenarios. | VERIFIED | Removing the Goblin makes the previously guarded exit traversable. |
| AGB-FR-006–007 | Existing Grue check, Lamp reactivation exception, `Lamp.TryUse` | Dark unsafe USE, malformed USE, and Lamp toggle regression scenarios. | VERIFIED | Grue evaluation remains before normal USE execution; safe Lamp reactivation remains available. |
| AGB-FR-009–011; AGB-RULE-001–002 | Room item placement, Player inventory, `Player.TryRecoverWithPotion`, Weapon retention | Potion consumption, healthy Potion retention, and Weapon inventory scenarios. | VERIFIED | The consumed Potion leaves inventory; unsuccessful use and Weapon use preserve their respective Item references. |
| AGB-RULE-003–005 | Player health transitions, Goblin removal, base `Item.TryUse`, specialized overrides | Healing, Goblin defeat, repeat-use, and persistent state scenarios. | VERIFIED | Different Items respond differently to USE, and successful world-state changes persist. |
| AGB-NFR-002–004 | USE feedback, `UseCommand.TryParseArguments`, automated and manual scenarios | Normal, rejected, malformed, and interrupted USE outcomes. | VERIFIED | Target syntax and Item-specific feedback are verified; Grue interruption takes precedence over normal effects. |
| AGB-NFR-005 | Cumulative source files and xUnit test project | `dotnet build` succeeded; `dotnet test` passed all 87 tests. | VERIFIED | The cumulative Lesson 9 project builds and passes its automated test suite. |

### Automated Verification Results

| Verification Command | Result |
| :--- | :--- |
| `dotnet build` | PASSED |
| `dotnet test` | PASSED — 87 tests, 0 failed, 0 skipped |
| Total Automated Tests | 87 |
| Build Errors | 0 |
| Test Failures | 0 |
| Skipped Tests | 0 |

### Acceptance Summary

Lesson 9 successfully implements and verifies specialized Item use through virtual dispatch.

- The project builds successfully.
- All 87 automated tests pass.
- All manual Lesson 9 scenarios pass.
- Item use is delegated through the base `Item.TryUse` method and specialized overrides.
- Targeted USE syntax supports multiword Item and target names.
- Potion restores a Wounded Player and is consumed only after successful recovery.
- A Healthy Player retains an unused Potion.
- Weapon defeats a Goblin in the current Room and removes it from the Room's Goblin collection.
- Weapon remains in Player inventory after use.
- The previously guarded Workshop exit becomes traversable after Goblin removal.
- Malformed USE commands are rejected before Grue evaluation.
- Unsafe, well-formed USE attempts in darkness are intercepted by the Grue before ordinary Item lookup or effects.
- Safe Lamp reactivation, Door, Lever, movement, and inventory behavior remain operational.

**Overall Lesson 9 Status: VERIFIED**

All 87 automated tests passed, the build succeeded, and all listed manual scenarios passed.

## Lesson 10: Victory

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| :--- | :--- | :--- | :--- | :--- |
| AGB-FR-021 | `TreasureChest`, `Room.PlaceChest`, Inner Hall setup | Automated tests and manual gameplay confirmed initial containment and locked state | VERIFIED | Chest contains Treasure before release. |
| AGB-FR-022 | `TreasureChest.TryOpen`, `Room.PlaceItem`, inherited TAKE | Automated tests and manual gameplay confirmed locked rejection, single release, and Treasure transfer | VERIFIED | Treasure is inaccessible to TAKE until release. |
| AGB-FR-023 | `Player.Carries(treasure)` in `Program.Main` | Automated victory and no-premature-win tests; manual victory sequence | VERIFIED | Victory uses designated object identity. |
| AGB-FR-014, AGB-FR-015, AGB-FR-016 | `IOpenable`, Door, TreasureChest, OpenCommand | Automated and manual tests confirmed key requirements, repeat OPEN behavior, and Door regression behavior | VERIFIED | Door behavior is preserved; Chest Key is not consumed. |
| AGB-FR-009–011 | `Room.Items`, `Player.TryTake`, `Player.Inventory` | Automated and manual tests confirmed Treasure transfer and noncollectible Chest behavior | VERIFIED | Uses inherited Item-transfer operations. |
| AGB-RULE-001–003 | Contained reference, Room collection, Player inventory | Automated and manual tests confirmed Treasure identity and transfer between locations | VERIFIED | Same Treasure instance persists across locations. |
| AGB-RULE-004–005 | `IOpenable` shared capability with distinct implementations | Automated and manual tests confirmed interface lookup and supported/unsupported actions | VERIFIED | Objects differ in applicable actions and effects. |
| AGB-FR-005–006 | Existing Grue check and guarded `ShowRoom(Player)` | Automated regression tests and manual darkness scenarios | VERIFIED | Inherited behavior receives targeted regression checks. |
| AGB-FR-020; AGB-FR-024 | Inherited Goblin and Program defeat path | Automated and manual Goblin encounter scenarios | VERIFIED | No new movement or Goblin code required. |
| AGB-FR-025 | Existing QUIT branch | Manual QUIT scenario and victory-flow verification | VERIFIED | QUIT remains normal game control. |
| AGB-NFR-002–003 | OPEN error and success feedback | Automated and manual console/domain rejection scenarios | VERIFIED | Recognized but unavailable targets do not cause ordinary crashes. |
| AGB-NFR-004 | Full winning route and separate Grue/Goblin/QUIT paths | All manual gameplay scenarios executed successfully | VERIFIED | Demonstration paths were executed and verified. |
| AGB-NFR-005 | Existing solution plus build/run commands | `dotnet build` succeeded; `dotnet test` passed 98/98 tests; `dotnet run` gameplay manually verified | VERIFIED | Final Git commit and repository submission remain. |

**Evidence context:** The Lesson 10 implementation was built successfully, all 98 automated tests passed with zero failures, and all manual gameplay scenarios were executed successfully. These results represent observed verification evidence.
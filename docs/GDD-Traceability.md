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
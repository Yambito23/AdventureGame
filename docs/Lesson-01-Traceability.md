:::writing{variant="document" id="73184"}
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
:::
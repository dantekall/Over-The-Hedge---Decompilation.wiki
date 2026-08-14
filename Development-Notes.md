This guide has information for decompiling the game.
### Step 1: Navigating Symbols and Locating Core Strings

Open `SLUS_213.00` in Ghidra. First, map out the binary’s identity—look at Defined Strings and Symbol Tree windows.

Find important global string identifiers like `RJ`, `Verne`, `Player1Character`, and `Player2Character`, pointing to our character entity classes.

---

### Step 2: Identifying Object Creation, Vtables, and Serialization

On the PS2, the game depends on interface definitions, base classes, and serialization schemas to move data from disk to memory.

 `EStorable` shows the base interface for objects that can be saved to memory cards or serialized. `ERessource` and `ERDataset` are the main classes that load assets from the `ENGLISH/` folder we discussed.


---

### Step 3: Creating Allocation Hooks and Debug Utilities

ProDG enforces rules for heap allocation and exception handling.

Write wrapper hooks in the decompiled code to intercept these calls. If a memory block doesn’t allocate, a `std::bad_alloc` exception should be safely thrown, preventing a console crash.

---

### Step 4: Finding Character Initialization, State Transitions, and UI Modals

The game requires a clean state machine to navigate playing levels, pausing, watching cutscenes, or showing UI menus.

A group of strings (`INVALID`, `SYSTEM`, `DEBUGMENU2`, `HUDMODAL_PAUSEMENU`, `MODAL`, `HUDMODAL`, `CINEMATIC`, `GAME`) shows the global game state enumeration.
Track how the engine initializes Verne, Hammy, or RJ when moving from the `GAME` state into a playable level loop.





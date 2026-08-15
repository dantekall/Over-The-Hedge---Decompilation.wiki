## What We Know About the Resource System So Far

Before diving into the tutorial, let's summarize our foundational knowledge of the Over The Hedge resource system:

* **Container Archives:** Game assets are neatly packaged inside `.ARC` files located in the `ENGLISH` directory (`AUDIOSTR.ARC`, `DATASETS.ARC`, `LEVELS.ARC`, `MOVIES.ARC`, `SAMPLES.ARC`), mapped rapidly via `INDEX.IND`.
* **Asynchronous Design:** The engine avoids stuttering during gameplay by utilizing a background `ResourceLoader` that handles block-aligned stream buffering.
* **Hardware Adaptation:** The resource system dynamically scales its timing and alarms based on the console's video mode (NTSC vs. PAL).

---

## Decompiling the Resource & Texture Loaders

Let's examine the raw decompiled functions provided from Ghidra to understand how the system wakes up and manages its tasks.

### 1. The Resource Loader (`FUN_00268248`)


void FUN_00268248(undefined8 param_1) {
  int *piVar1;
  undefined8 uVar2;
  int iVar3;
  
  iVar3 = (int)param_1;
  FUN_002679b8();
  FUN_00316ae0(iVar3 + 0x50, 0x20, 0);
  *(char **)(iVar3 + 0x18) = "Resource Loader";
  FUN_0030b310(iVar3 + 4, 0x60, 0x8000, 0);
  FUN_0030b720(iVar3 + 4);
  piVar1 = (int *)FUN_00134250();
  uVar2 = 0x80;
  if (*piVar1 != 1) {
    uVar2 = 0x78;
  }
  SetAlarm(uVar2, 0x2680a0, param_1);
  *(undefined4 *)(iVar3 + 0x30) = 1;
  return;
}

```

* **What it does:** It registers itself with the descriptive string `"Resource Loader"`, sets up memory pools (`0x8000` block allocations via `FUN_0030b310`), and configures periodic system alarms (`SetAlarm`) whose tick rates adapt depending on whether the system is running NTSC (`0x80`) or PAL (`0x78`).






### 2. The Texture Loader (`FUN_002ce678`)

```c
undefined4 FUN_002ce678(undefined8 param_1) {
  undefined4 uVar1;
  long lVar2;
  
  lVar2 = FUN_00316ae0((int)param_1 + 0x24, 0x400, 0);
  if (lVar2 == 0) {
    uVar1 = 0;
  }
  else {
    *(char **)((int)param_1 + 0x14) = "Texture Loader";
    lVar2 = FUN_0030b310(param_1, 0x5b, 0x1000, 0);
    uVar1 = 0;
    if (lVar2 != 0) {
      uVar1 = 0x1;
    }
  }
  return uVar1;
}

```

* **What it does:** It allocates memory specifically for handling textures, labels the context as `"Texture Loader"`, sets up a dedicated streaming buffer (`0x1000`), and returns a success status flag (`1` or `0`).

---

## How the Resource System Handles Specific Assets

The resource system acts as an organized pipeline, translating raw file container blocks into active game objects through distinct channels:

| Asset Type | Storage Container | Processing & Runtime Pipeline |
| --- | --- | --- |
| **Models** | `LEVELS.ARC` / `DATASETS.ARC` | Parsed into hierarchical `ModelObject` structures containing multi-material `SubMesh` blocks and packed vertex layouts. |
| **Textures** | `DATASETS.ARC` | Processed by the `Texture Loader`, decompressed or unpacked into memory blocks, and pushed directly to the PS2 Graphics Synthesizer (GS) VRAM. |
| **Animations** | `DATASETS.ARC` | Managed by curves, splines, and keyframe data streams evaluated dynamically by the animation subsystem. |
| **Audio** | `AUDIOSTR.ARC` / `SAMPLES.ARC` | Routed through IOP sound drivers; long streams are buffered from disc, while short sound effects are held in quick-access memory. |

---

## Step-by-Step Tutorial: Experimenting in Ghidra & Testing in PCSX2

This hands-on walkthrough bridges static analysis with live emulation testing. Follow these steps to modify a resource parameter and observe its effect.

### Step 1: Locate and Prepare in Ghidra

1. Open your project containing SLUS_213.00 in **Ghidra**.
2. Navigate to the symbol tree and search for `FUN_00268248` (the Resource Loader function we analyzed above).
3. Locate the string reference `"Resource Loader"` stored at offset `iVar3 + 0x18`.

### Step 2: Make a Controlled Modification

1. Right-click the string pointer or data bytes, and select **Patch Instruction** and write nop.
2. Export the modified ELF or patch your game image workspace.

### Step 3: Set Up Your Emulation Environment in PCSX2

1. Launch **PCSX2** and point your game list to your working *Over The Hedge* ISO directory containing your patched files.
2. Go to **Settings > Console** and enable **Console Log** output (or open the GS/System log window). This allows you to catch debug strings and initialization logs printed by the engine.

### Step 4: Boot and Test the Impact

1. Start the game emulation in PCSX2.
2. Watch the console log window during the initialization phase where `FUN_00268248` executes.
3. Verify that the engine logs the modified string name during startup, confirming that your code patch successfully runs inside the live PS2 virtual environment without crashing the memory allocation hooks.




Chapter 6 - Asset Container Formats

## Overview of the *Over The Hedge* Asset System

The asset system in *Over The Hedge* on the PlayStation 2 is designed to bridge the gap between compressed, mass-storage archive files on the optical disc and the high-speed memory constraints of the Emotion Engine and Graphics Synthesizer. Because optical disc read speeds on the PS2 are relatively slow, the game cannot afford to search and load files on the fly haphazardly. Instead, it relies on a centralized, highly optimized packaging and indexing pipeline.

---

## Core Components of the Asset System

The asset architecture is built upon a few key files and mechanisms located primarily inside the `ENGLISH` directory:

### 1. The Index Master (`INDEX.IND`)

* **Purpose:** Acts as the map for the entire asset repository.
* **Mechanism:** Instead of parsing file names character-by-character from disk (which is slow), the engine queries `INDEX.IND` to find exact byte offsets, file sizes, and flags for any requested asset across the various `.ARC` containers. It maps IDs or hashes directly to physical memory locations within the archives.

### 2. Archive Containers (`.ARC` Files)

Game assets are grouped into logical container files to minimize fragmentation and seek times on the disc:

* **`LEVELS.ARC`:** Contains level-specific layout data, collision meshes, lighting parameters, and spawn points.
* **`DATASETS.ARC`:** Stores general gameplay resources, global configurations, actor definitions, and interface elements.
* **`AUDIOSTR.ARC` & `SAMPLES.ARC`:** Hold streaming audio tracks and short sound effects managed by the IOP sound drivers.
* **`MOVIES.ARC`:** Stores compressed video container formats used for pre-rendered cutscenes.

---

## The Asset Lifecycle: From Disk to Screen

The asset system processes files through a tightly controlled, multi-stage runtime pipeline:

| Stage | Process | Hardware Interaction |
| --- | --- | --- |
| **1. Request** | Game logic or script requests an asset (e.g., loading a new level or character model). | Main CPU (`Emotion Engine`) triggers a load event. |
| **2. Index Lookup** | The `ResourceLoader` checks `INDEX.IND` to retrieve the target archive name, offset, and length. | Memory lookup using cached index tables. |
| **3. Stream Buffer Allocation** | A block-aligned buffer is allocated in RAM (typically managed by low-level IOP file-stream helpers). | Data is read from the disc via DMA (Direct Memory Access). |
| **4. Decompression & Parsing** | Raw binary blocks are parsed into engine-native structures (e.g., `ModelObject` hierarchies, texture headers). | CPU processes the chunks and builds run-time object instances. |
| **5. Hardware Upload** | Textures are pushed to VRAM; geometry buffers are prepared for the Graphics Synthesizer. | `Graphics Synthesizer` (GS) renders the assets on screen. |


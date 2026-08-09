EOR Engine is a game development framework for Over The Hedge. This engine serves as the foundational bridge between the game's high-level logic and the unique, highly constrained hardware architecture of the PlayStation 2.

At its core, the EOR Engine provides a comprehensive suite of low-level runtime services:

    Hardware Bootstrapping & OS Integration: Manages console startup procedures through custom entry routines, hardware cache flushing, and MIPS CPU synchronization macros.

    Subsystem Initialization: Establishes memory allocation hooks, global state tracking, and semaphore signaling required to coordinate the main CPU core with the Input/Output Processor.

    Driver Management: Orchestrates critical IOP modules including controller input, serial communication, sound streaming, and file stream helpers.


EOR Engine has concrete architectural resources:

    Predictable Thread Safety & Priority Control: The engine enforces strict rules regarding thread priorities, particularly between main execution loops and background callback threads. This prevents race conditions and ensures smooth multi-threaded execution on the PlayStation 2's distinct processor setup.

    Resilient Resource Management: By implementing robust memory allocation wrappers, the engine promises graceful failure states when heap memory is constrained.

    Modular Extensibility: It provides a clean, component-based layout where subsystem features—ranging from rendering pipelines to AI entity parameter dispatchers—can be plugged in without destabilizing the core operating loop.


The engine has a a rich, highly modular feature set tailored for 3D platforming and action mechanics:

    Asynchronous Resource Streaming (ResourceLoader): Incorporates a dedicated resource manager equipped with 32KB block-aligned streaming buffers, active control blocks, and periodic background alarms scaled dynamically to system video modes.

    Graphics Synthesizer (GS) Pipeline Integration: Features low-level graphics packet generation that directly formats and pushes vertex data, primitives, and display registers straight to the PS2's Graphics Synthesizer DMA pipeline.

    Complex Geometry & Mesh Architecture: Supports hierarchical ModelObject structures containing multi-material SubMesh components, packed vertex attributes.

    Character Subsystem Framework: Contains unified initialization routines designed to seamlessly handle playable animal characters through centralized entity parameter routing.



Decompiling the game follows a structured, pipeline-driven architecture. You extract assets from packaged container formats, which are ingested at runtime by the engine's asynchronous background streaming protocols.

The workflow transitions from low-level OS bootstrapping to engine instance allocation, followed by dynamic entity routing. You decompile behaviors and interactions through clean separation of data and rendering systems.

Beyond standard gameplay code, EOR Engine includes powerful built-in diagnostic and telemetry tools designed to aid debugging:

    Interactive Debug Menu System: A fully realized in-engine UI overlay capable of toggling visibility, managing item lists, handling highlights, and displaying live runtime numerical values.

    Memory & Performance Telemetry: Utilizes diagnostic print functions and memory usage reporting routines to track IOP-system buffer states in real-time.

    Disc Streaming Helpers: Specialized utilities embedded in IOP modules to debug asset streaming directly from optical media or disk images, ensuring assertions and error traces are clearly piped to output streams when memory or file operations fail.


Leveraging EOR Engine yields significant operational and technical benefits for the Over The Hedge codebase:
 
    Data Integrity via Robust Save Management: Features bulletproof save-file structuring utilizing magic headers (OTHSAVE), level-name tracking, and rigorous CRC32 checksum generation. By writing a 1:1 copy of the header to both the start and end of save files, data corruption is actively prevented.

    Maximum Hardware Utilization: Because the engine was built from the ground up for the PS2, it squeezes optimal performance out of the Emotion Engine and GS without unnecessary overhead.

    Streamlined Debugging Cycle: Integrated hook systems, exception catchers, and runtime performance monitors drastically shorten the time required to trace memory leaks, synchronization bugs, and asset loading failures.
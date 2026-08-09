The game's folder structure contains PS2 boot and runtime components and IOP module files in the root, plus a folder that holds the packaged game assets. The root contains the program code that the PS2 boots and the IOP runtime modules. The ENGLISH folder contains the game’s data archives, usually packed in simple container formats which the game’s code opens at runtime.


2) ARTSEND.ELF is the main payload. This contains the asset code, logic, and runtime helpers.


3) The files named IRX are IOP modules. IRX modules run on the IOP and provide services like controller input, memory card access, serial IOP, and streaming drivers, and other low-level device or middleware support. IOPRP300.IMG is required so the game can use the PS2's IOP and it can start correctly.


4) SLUS_213.00 is the game's executable. SYSTEM.CNF is the small text manifest that tells the PS2 which executable to boot and can include other simple boot parameters; that file sits at the root to be read by the bootloader.


5) Inside ENGLISH there's AUDIOSTR.ARC, DATASETS.ARC, INDEX.IND, LEVELS.ARC, MOVIES.ARC and SAMPLES.ARC. Those are data archive containers: AUDIOSTR holds streamed audio (music, long dialog tracks), SAMPLES holds short sound effects or compressed samples, MOVIES stores cutscene assets, LEVELS contains level geometry and level-specific data, DATASETS contains general game resources and INDEX.IND is an index used by the game to locate files inside the archives quickly. These containers are often simple concatenation formats with an index table and can be extracted once the archive format is identified.


6) ARTSEND.ELF has strings like bad_alloc, Storable, Observer and many type-like names — and THAT is very informative. Seeing bad_alloc means the binary includes C++ exception/allocator-related strings, and the multitude of names that look like class/interface identifiers show RTTI, symbol names, or an embedded type registry. 


7) The game's engine has modular subsystems: resource/serialization, event/observer patterns, level/actor systems, character interaction interfaces, rendering/shader elements, and a fairly sophisticated particle/curve/spline system for animation and VFX. This means the engine has resource loaders, level loaders, and the particle/animation subsystems are all present and labeled.


8) The EORPS2IO.IRX file has an IOP streaming module that prints diagnostic and assert output, reports IOP system memory usage, and implements file-stream helper utilities (fstrmhelp). In practice this IRX  handles streaming assets from the disc, buffering, and exposing IOP managed memory to the code while emitting traces and assertions useful for debugging.

### 03_Splat_Configuration.md

The `splat.yaml` file tells Splat how to interpret and split the target PlayStation 2 executable. It defines the input binary and describes the regions of the file that correspond to code and data. Splat uses this information to produce organized assembly and data files for the decompilation workflow. <citation src="1"></citation>

**Segments and ranges:** A segment describes a region of the executable, typically with a start and end address or offset, and identifies what kind of content it contains—for example, executable code, read-only data, initialized data, or uninitialized data. These boundaries help keep the split output organized. Use the actual addresses and segment names in this project’s `splat.yaml`; do not infer or change ranges without checking them against the target executable.

**Symbols:** Symbol entries give meaningful names to addresses or locations in a segment, such as functions, global variables, and data objects. Correct symbols make generated assembly easier to navigate and help connect reverse-engineering notes and reconstructed C++ code to the binary. Add or adjust names only when their locations have been identified reliably.

**ROM-to-RAM mappings:** The executable’s file offsets (ROM addresses) indicate where bytes are stored in the binary, while RAM addresses indicate where those bytes are loaded or referenced at runtime. A mapping connects the two address spaces so Splat can associate file contents with their in-memory locations. Keep these mappings consistent with the executable’s load layout and the project’s memory map.

When updating `splat.yaml`, preserve established ranges and mappings unless you have evidence for a change. After editing, run the project’s normal build or split workflow and inspect the generated output for missing regions, misplaced data, or unexpected changes.
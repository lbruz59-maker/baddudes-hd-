# Original arcade engine — revised direction

Supersedes the reconstruction approach in DESIGN.md. Keep the original game program, timing, collision logic, audio, levels and two-player behavior through a browser-compatible MAME-derived emulator. The supplied baddudes.zip contains 22 ROM files totaling 1,212,416 bytes. Load the ROM locally; do not commit it to the public repository.

Implement replacement graphics at the decoded tile/sprite draw stage, before compositing: identify graphics region, tile code, palette, flip, position and priority. Map these to HD atlas regions with original logical dimensions and transparency. Preserve scrolling, clipping, priority and animation timing. Use WebGL2 for the replacement renderer. A framebuffer upscale alone is insufficient.

Online multiplayer remains an additional transport layer: synchronize inputs and emulator state, not rewritten gameplay. Verify deterministic behavior and latency. The existing index.html is only a legacy prototype and does not emulate the ROM. No emulator or HD replacement implementation is complete yet.

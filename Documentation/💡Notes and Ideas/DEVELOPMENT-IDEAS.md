# Development ideas — SPOG

← [Wiki home](../README.md)

These are design ideas that the code shows. They are not a plan. Roadmap items live only in the monorepo `roadmap.htm`.

- **Schedule drives scope.** The README describes roles that come from booked crew. Today the gates are per editor. The timeline already reports staffing clashes.
- **The bus as a retained projection.** A console is a view of retained state, so a late console catches up (`src/platform/mqtt/types.ts`).
- **Devices describe themselves.** A manifest of inputs, outputs and groups gives a universal surface (`src/platform/device/`).
- **The library decides what a device is.** Meters and ports come from the BIM library, not from SPOG (`discovered-meters.ts`).
- **The simulator exercises the facility.** Every item in `Routes/` is a live simulated device, and real hardware is never simulated (`src/platform/sim/`).
- **Unit gate from a shared contract.** SPOG writes to instruments through the rule in `contracts`, not its own rule (ROAD-3558).
- **Wire versions can coexist.** v3 is the default and v2 stays as a switch (ROAD-3451).
- **Small files as a ratchet.** The allow list only shrinks (`SETUP/check-file-size.mjs`).

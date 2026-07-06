# TubeMiter Pro
> From raw Columbus tubing to finished geometry, every cut accounted for.

TubeMiter Pro is an early-stage workflow tool for independent custom bicycle framebuilders. It covers the full production arc — from customer fit consultation and tube selection through miter geometry, weld logging, and delivery — so builders can run a serious shop without relying on scattered notes and memory. This is a concept prototype currently being developed and refined.

## Features
- **Fit-to-geometry pipeline** — record customer fit data and carry it forward into tube selection and miter calculations
- **Miter geometry calculator** — computes cut angles and chainstay clearances based on frame geometry inputs
- **Tube inventory tracking** — logs stock by heat lot number so material traceability is built in from the start
- **Weld and inspection log** — records each weld pass and inspection event against a specific frame build
- **Paint shop handoff queue** — surfaces frames ready for paint in a dedicated queue to smooth shop handoffs
- **Customer-facing progress updates** — keeps customers informed on build status without requiring builder intervention for every check-in

## Integrations
None yet.

## Architecture
The project is structured as a single application handling framebuilding workflow state — fit data, inventory, build events, and delivery status — within a unified codebase. There is no external database or service infrastructure wired up at this stage; persistence and integration points are areas for future development as the concept matures.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT
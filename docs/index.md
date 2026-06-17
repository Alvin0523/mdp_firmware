# mdp_firmware

Zephyr-based firmware for the Wheeltec C30D (STM32F407) car.

## Docs

- [quickstart.md](quickstart.md) — clone → init → build → flash. Start here.
- [architecture.md](architecture.md) — software (workspace layout, Zephyr/modules/overlay) and hardware (C30D pin mapping).
- [west.md](west.md) — `west.yml` manifest, plus how devicetree overlays and Kconfig work, in depth.
- [references/](references/) — vendor schematics and board docs (PDF).

Feature status (WHEELTEC stock firmware vs. what this project implements) lives in the repo [README](https://github.com/Alvin0523/mdp_firmware/blob/main/README.md).

```bash
zensical serve   # browse these docs in a browser
```

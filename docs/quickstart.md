# Quickstart

Start here. Do steps **in order** — run the commands yourself.

More detail: [West docs](https://docs.zephyrproject.org/latest/develop/west/index.html) · [Getting started](https://docs.zephyrproject.org/latest/develop/getting_started/index.html)

For what each piece (Zephyr, modules, `west.yml`, the overlay) actually is, see [architecture.md](architecture.md) — this page is just the commands.

---

## 0. (Optional) VSCode extensions

- **nRF DeviceTree** (`nordic-semiconductor`) — syntax highlighting and pinctrl/binding awareness for `.overlay`/`.dts`/`.dtsi` files.
- **IDE for Zephyr** (`mylonics`) — Zephyr project/build/debug integration for VSCode.

---

## 1. Clone

```bash
mkdir mdp_mcu
git clone <repo-url> mdp_mcu/mdp_firmware
cd mdp_mcu/mdp_firmware
```

`mdp_mcu/` is the **workspace** — `west` will fetch Zephyr and the modules as siblings of `mdp_firmware/` inside it (next step).

---

## 2. `west init -l .`

```bash
west init -l .
```

Initializes the workspace from this repo's `west.yml`. Why `-l .` and not plain `west init`, and what this creates: [architecture.md](architecture.md).

Check it worked:

```bash
west topdir          # prints mdp_mcu/
```

---

## 3. `pixi run setup`

```bash
pixi run setup
```

Installs deps, fetches Zephyr + modules, and installs the ARM toolchain. What runs and in what order: [architecture.md](architecture.md).

---

## 4. Hardware check

Board on, ST-LINK USB plugged in. From project folder (`pixi shell` or `pixi run`):

```bash
pixi run probe     # should show STM32F407VETx
```

If probe fails, stop here (USB, power, cable). West will not fix that.

---

## 5. Patch board.cmake for pyocd flashing

`stm32f4_disco`'s `board.cmake` (in `zephyr/`, West-managed) only registers
`stm32cubeprogrammer`, `jlink`, and `openocd` as flash runners — not `pyocd`,
even though `pyocd` itself supports this chip (same tool as `pixi run probe`).

> **Note**: `zephyr/` is fetched by `west update`, not part of `mdp_firmware/`.
> This edit is **local only** — if `zephyr/` is ever re-cloned/reset, redo this step.

Edit `mdp_mcu/zephyr/boards/st/stm32f4_disco/board.cmake`, add these 2 lines (don't touch the existing ones):

```diff
 board_runner_args(stm32cubeprogrammer "--port=swd" "--reset-mode=hw")
 board_runner_args(jlink "--device=STM32F407VG" "--speed=4000")
+board_runner_args(pyocd "--target=stm32f407vetx")

 include(${ZEPHYR_BASE}/boards/common/stm32cubeprogrammer.board.cmake)
 include(${ZEPHYR_BASE}/boards/common/openocd.board.cmake)
 include(${ZEPHYR_BASE}/boards/common/jlink.board.cmake)
+include(${ZEPHYR_BASE}/boards/common/pyocd.board.cmake)
```

(`--target=stm32f407vetx` matches the chip pack from `pixi run pack`.)

---

## 6. Build and flash

```bash
pixi run build     # west build -b stm32f4_disco app
pixi run flash     # west flash -r pyocd
```

Both run from `mdp_firmware/` (where `pixi.toml` lives) — West finds the
workspace topdir automatically.

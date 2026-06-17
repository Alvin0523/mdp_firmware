# Architecture

What lives where, what each piece is, and where it comes from. Read this once to orient yourself; it's reference, not steps — for the actual setup commands see [quickstart.md](quickstart.md).

---

## Software

### 1. The workspace vs. this repo

West (Zephyr's meta-tool) works with a **workspace**: a parent folder containing this repo plus everything West fetches for it. Cloning this repo only gives you the left column below — the rest is fetched by `west update` (see [quickstart.md](quickstart.md)).

```text
mdp_mcu/                  ← workspace root (created by `west init -l .`, not part of this repo)
├── .west/                ← West's own config, points at mdp_firmware/
├── mdp_firmware/          ← THIS REPO (the "manifest repo")
│   ├── west.yml           ← declares which other repos/modules to fetch
│   ├── pixi.toml          ← task runner + Python/toolchain deps
│   ├── app/               ← the actual firmware application (source, overlay, prj.conf)
│   └── docs/               ← this documentation
├── zephyr/                ← fetched by `west update` — the RTOS itself
└── modules/                ← fetched by `west update` — HAL/lib dependencies
    ├── hal/stm32/
    ├── cmsis/
    ├── lib/picolibc/
    ├── debug/segger/
    └── lib/zenoh-pico/
```

You run `west build`, `west update`, `west flash`, etc. from inside `mdp_firmware/` — West walks up to find the workspace root (`mdp_mcu/`) automatically.

### 2. `west init` — why `-l .`

West has **three** init modes:

| Command | What it does |
|---------|----------------|
| `west init` | Clones **Zephyr's** upstream repo as the manifest. Ignores your `west.yml`. **Don't use.** |
| `west init -l <dir>` | Uses **your** local folder (with `west.yml`) as the manifest repo. This is what `quickstart.md` uses. |
| manual `.west/config` | Same end result as init, but you write the config yourself. |

From `west init --help`: with `-l`, `.west` is created **next to** the given directory, and `manifest.path` points at it. So running `west init -l .` from inside `mdp_firmware/` creates `mdp_mcu/.west` (one level up, not `mdp_firmware/.west`) — expected behavior, not a bug.

### 3. `pixi run setup` — what runs, in order

```bash
pixi run setup
```

is one task that depends on five others, run in this order:

| # | Task | What it does | Why this order |
|---|------|---------------|-----------------|
| 1 | `pixi-install` | `pixi install` — syncs the pixi env (`ninja` + Zephyr's west-extension Python deps: patool, requests, pyserial, pylink-square, etc.) | Everything after this needs `west` and its Python deps to exist |
| 2 | `pack` | `pyocd pack install stm32f407vetx` — STM32F407 flash/debug definitions | Independent of West; just needs pyocd from step 1 |
| 3 | `west-update` | `west update` — fetches `zephyr/` + the modules declared in `west.yml` | Needs `west init` to have already run (requires `.west/config`); needs step 1 for the `west` command itself |
| 4 | `west-export` | `west zephyr-export` — registers Zephyr's CMake package | Needs `zephyr/` to exist (step 3) before it can be registered |
| 5 | `west-sdk` | Installs **only** the ARM toolchain (`arm-zephyr-eabi`), skipped if already installed | Needs to know which Zephyr version (step 3) to match an SDK to |

Plain `west sdk install` downloads ALL ~24 architectures (several GB) — `west-sdk` avoids that by installing just `arm-zephyr-eabi`.

Each step is also its own task (`pixi run west-update`, etc.) if you need to re-run one individually.

### 4. What each piece is

| Piece | What it is | Where it comes from |
|---|---|---|
| **Zephyr** | The RTOS itself — kernel, drivers, subsystems, build system | Fetched into `zephyr/` by `west update`, pinned to `v4.0.0` in `west.yml` |
| **build/** | CMake/Ninja output for the app — generated devicetree, `.config`, the final `.elf`/`.bin` | Created by `west build`, inside `mdp_firmware/` |
| **modules** | External code Zephyr's build system knows how to wire in (HAL, C library, debug backend, etc.) | Listed individually in `west.yml`, fetched into `modules/` by `west update` |
| `hal_stm32` | ST's hardware abstraction layer — STM32F407 register-level drivers, pinctrl tables, clock config | `modules/hal/stm32/` |
| `cmsis` | ARM Cortex-M core headers (NVIC, core registers, intrinsics) | `modules/cmsis/` |
| `picolibc` | The C library Zephyr links against (`printf`, `malloc`, etc.) | `modules/lib/picolibc/` |
| `segger` | SEGGER RTT — debug print/log channel over the ST-LINK SWD connection, no UART needed | `modules/debug/segger/` |
| `zenoh-pico` | Zenoh pub/sub client — the messaging layer the car firmware uses to talk to other nodes/ROS | `modules/lib/zenoh-pico/`, separate top-level project (not a Zephyr "module") |
| **app/** | This project's actual firmware: `main.c`, `prj.conf` (Kconfig overrides), `boards/stm32f4_disco.overlay` (devicetree overrides) | Lives in this repo, not fetched |

### 5. The devicetree overlay, briefly

`app/boards/stm32f4_disco.overlay` is how this repo adapts the generic "STM32F4 Discovery" board definition (in `zephyr/`, West-managed) to the real C30D hardware — enabling peripherals, setting pins, naming GPIOs as LEDs/buttons — without touching West-managed files that would be overwritten on a re-fetch.

For the `west.yml` manifest and the full devicetree/Kconfig mechanics (merge order, syntax, how C code reads it, how to find Kconfig options), see [west.md](west.md).

---

## Hardware

Pin assignments for the Wheeltec C30D (STM32F407VET6) board, as implemented in
[`app/boards/stm32f4_disco.overlay`](../app/boards/stm32f4_disco.overlay).

Sources:
- [`references/STM32F407VET6(C30D-V2.1_V2.2)主板资源分配说明.pdf`](references/STM32F407VET6(C30D-V2.1_V2.2)主板资源分配说明.pdf) — pin resource allocation table
- [`references/STM32F407VET6控制器原理图（C30D_V2.2）.pdf`](references/STM32F407VET6控制器原理图（C30D_V2.2）.pdf) — full schematic (used to verify all entries below)
- WHEELTEC C30D V2.0 bare-metal example code (OLED / ADC / Servo examples) — used for OLED, ADC and servo pin confirmation

### 1. GPIO (LED / button / buzzer / switches)

| Pin  | Function                  | Devicetree alias | Notes |
|------|----------------------------|-------------------|-------|
| PE8  | Onboard user LED (blue)    | `led0`            | active-high |
| PE0  | User button                | `sw0`             | active-low, pull-up to 3V3 |
| PA8  | Buzzer enable              | `buzzer0`         | drives Q3 via R32 |
| PD3  | Motor-enable switch (SW3)  | `motor-en`        | physical switch, input |
| PB12 | IMU (ICM20948) interrupt   | `imu-irq`         | INT1, active-high |

### 2. OLED (128x64 SSD1306, bit-banged/software SPI)

| Pin  | Function          | Devicetree alias |
|------|-------------------|-------------------|
| PD11 | DC / RS           | `oled-dc`         |
| PD12 | RST               | `oled-rst`        |
| PD13 | SDIN / MOSI       | `oled-sdin`       |
| PD14 | SCLK              | `oled-sclk`       |

No hardware SPI peripheral is used — all 4 lines are plain GPIO outputs,
toggled in software (see WHEELTEC `bsp_oled.c`).

### 3. IMU (ICM20948, I2C2)

| Pin  | Function    |
|------|-------------|
| PB10 | I2C2 SCL    |
| PB11 | I2C2 SDA    |
| PB12 | INT1 (see GPIO table above) |

### 4. UARTs

| Peripheral | Pins          | Function                              | Speed   |
|------------|---------------|----------------------------------------|---------|
| USART1     | PA9 (TX), PA10 (RX) | CH9102F USB-serial #1 (USB Type-C) | 115200 |
| USART2     | PD5 (TX), PD6 (RX)  | Bluetooth module                   | 115200 |
| USART3     | PD8 (TX), PD9 (RX)  | CH9102F USB-serial #3 (USB Type-C) | 115200 |

> Note: `stm32f4_disco`'s default USART1 pinctrl is PB6/PB7, which conflicts
> with Motor C's encoder pins — the overlay disables and reassigns USART1 to
> PA9/PA10 to match the actual C30D wiring.

### 5. CAN

| Pin | Function |
|-----|----------|
| PD0 | CAN1 RX (via onboard transceiver) |
| PD1 | CAN1 TX (via onboard transceiver) |

### 6. ADC

| Pin | ADC Channel | Function                          | io-channel index |
|-----|-------------|------------------------------------|-------------------|
| PB0 | ADC1_IN8    | Battery voltage (via divider)      | `&adc1 8` |
| PB1 | ADC1_IN9    | Car-type select potentiometer      | `&adc1 9` |

### 7. Motors (PWM + quadrature encoders)

| Motor | PWM timer/pins                                | Encoder timer/pins              | PWM alias       | Encoder alias    |
|-------|-------------------------------------------------|-----------------------------------|-----------------|-------------------|
| A     | TIM10_CH1 (PB8), TIM11_CH1 (PB9)                | TIM2_CH1/CH2 (PA15/PB3)            | `pwm-motor-a1`, `pwm-motor-a2` | `qdec-motor-a` |
| B     | TIM9_CH1/CH2 (PE5/PE6)                          | TIM3_CH1/CH2 (PB4/PB5)             | `pwm-motor-b`   | `qdec-motor-b`    |
| C     | TIM1_CH1/CH2 (PE9/PE11)                         | TIM4_CH1/CH2 (PB6/PB7)             | `pwm-motor-cd` (CH1/CH2) | `qdec-motor-c` |
| D     | TIM1_CH3/CH4 (PE13/PE14)                        | TIM5_CH1/CH2 (PA0/PA1)             | `pwm-motor-cd` (CH3/CH4) | `qdec-motor-d` |

> Motor A uses two separate single-channel timers (TIM10, TIM11) for its
> two PWM lines, since the chip's TIM10/TIM11 each only have one channel.
>
> **TODO**: `st,counts-per-revolution` on all 4 qdec nodes is currently a
> placeholder (`1`). Replace with actual encoder PPR x gear ratio x4 (quadrature).

### 8. Servo

| Pin   | Function                              | Alias       |
|-------|------------------------------------------|-------------|
| PB15  | TIM12_CH2 - servo PWM (50Hz, 1-2ms pulse) | `pwm-servo` |

### 9. Not yet covered

| Pins             | Function                                  |
|------------------|---------------------------------------------|
| PA11/PA12        | USB device (USB OTG FS)                      |
| PC4, PA4, PA5    | CCD/ELE line-following sensor ADC inputs (reserved) |
| PC6-PC9          | TIM8 (extra servo/steering channels, Ackermann variant only) |
| PB2              | BOOT1 |

# West & Zephyr Configuration — How It All Works

Everything about configuring this West workspace and the firmware it builds: the `west.yml` manifest (what gets fetched), and the two configuration systems every Zephyr project uses (devicetree + Kconfig), using files from **this project** as examples.

---

## 0. `west.yml` — the manifest

`west.yml` (repo root) tells West which projects/modules to fetch and at which revisions. You don't write this — it already exists in the repo.

```yaml
manifest:
  remotes:
    - name: zephyrproject-rtos
      url-base: https://github.com/zephyrproject-rtos
    - name: eclipse-zenoh
      url-base: https://github.com/eclipse-zenoh

  projects:
    - name: zephyr
      remote: zephyrproject-rtos
      revision: v4.0.0
      import:
        name-allowlist:
          - cmsis        # ARM Cortex core headers (CPU defs, NVIC, etc.)
          - hal_stm32      # ST hardware abstraction — STM32F407 drivers/pinctrl/clock
          - picolibc       # Small C library (printf, malloc, etc.) used by Zephyr
          - segger         # SEGGER RTT — debug print over ST-LINK without UART
    - name: zenoh-pico
      remote: eclipse-zenoh
      revision: 1.8.0
      path: modules/lib/zenoh-pico

  self:
    path: mdp_firmware               # This repo is the West manifest + workspace root
```

Notes:

- `remotes` only declare base URLs — each project under `projects` still needs its own `name`/`revision`.
- Zephyr's own upstream manifest pulls in ~81 repos; the `name-allowlist` under the `zephyr` project trims that down to the 4 modules this board actually needs.
- `zenoh-pico` isn't part of Zephyr's module list, so it's a separate top-level project with its own remote and explicit `path`.
- `self.path: mdp_firmware` tells West this repo lives one level inside the workspace (`mdp_mcu/mdp_firmware/`), not at the workspace root itself.

For what each fetched piece (Zephyr, modules, `build/`) actually is, see [architecture.md](architecture.md).

---

## 1. The big picture

This doc covers two configuration systems every Zephyr project uses, beyond the manifest above.

Zephyr builds a firmware image from two *independent* descriptions:

| System | Answers | Files | Ends up as |
|---|---|---|---|
| **Devicetree (DT)** | "What hardware exists, and how is it wired?" | `.dts`, `.dtsi`, `.overlay` | `build/zephyr/zephyr.dts` + generated `devicetree_generated.h` |
| **Kconfig** | "What software (drivers/subsystems/features) is compiled in?" | `Kconfig`, `prj.conf` | `build/zephyr/.config` + generated `autoconf.h` |

Both get turned into C headers full of `#define`s that your code reads at
compile time. Neither one "knows" about the other directly — but a peripheral
only actually *works* if **both** sides agree it exists:

- DT says "I2C2 is enabled, pins PB10/PB11" → driver gets instantiated
- Kconfig says `CONFIG_I2C=y` → the I2C driver *code* is compiled in

If you do one without the other, the build usually still succeeds, but
`device_is_ready()` returns false / the device doesn't show up.

---

## 2. Devicetree: how to read it

### 2.1 Syntax basics

```c
node_label: node-name@address {
	compatible = "vendor,device";
	status = "okay";          /* or "disabled" */
	some-property = <0x1234>; /* cell (integer) value */
	another-prop = "string value";
	phandle-ref = <&other_node 8 0>;  /* reference to another node + args */
};
```

- `compatible` — tells Zephyr *which driver* binds to this node. Defined by a
  YAML "binding" file under `zephyr/dts/bindings/`.
- `status = "okay"` — the node is active; `"disabled"` — ignored by drivers.
- `&label { ... }` (outside `/{ }`) — this is **not a new node**, it's
  "go find the node with this label (defined elsewhere) and merge these
  properties into it."

### 2.2 The layers, in the order they're merged

For this project, building `west build -b stm32f4_disco app` merges, in order:

1. **`zephyr/dts/arm/st/f4/stm32f405.dtsi`**
   Defines *every* peripheral the STM32F407 chip physically has —
   `usart1`, `i2c2`, `timers1`...`timers12`, `adc1`, `can1`, etc.
   Almost everything starts as `status = "disabled"` because a generic chip
   file can't know what's wired up on any particular board.

   Example (`stm32f405.dtsi`):
   ```c
   timers12: timers@40001800 {
       compatible = "st,stm32-timers";
       reg = <0x40001800 0x400>;
       clocks = <&rcc STM32_CLOCK(APB1, 6U)>;
       status = "disabled";
       pwm {
           compatible = "st,stm32-pwm";
           status = "disabled";
           #pwm-cells = <3>;
       };
   };
   ```

2. **`zephyr/boards/st/stm32f4_disco/stm32f4_disco.dts`** — the **board file**.
   This is "what a genuine STM32F4 Discovery board has wired up": it flips
   specific peripherals to `status = "okay"`, sets their pins, and defines
   board-specific things like `aliases { led0 = ... }` pointing at the
   Discovery's actual LED (PD12).

3. **`app/boards/stm32f4_disco.overlay`** — **your file**, applied last.
   Anything here wins. This is how you adapt a "Discovery" board file to the
   real C30D hardware without touching the West-managed files above (which
   would be overwritten if `zephyr/` is ever re-cloned).

You can see the final merged result any time:

```bash
cat build/zephyr/zephyr.dts          # the fully merged devicetree
cat build/zephyr/include/generated/zephyr/devicetree_generated.h  # what your C code actually sees
```

### 2.3 The two patterns used in this overlay

**Pattern A — enable + configure an existing node** (most common):

```c
/* app/boards/stm32f4_disco.overlay */
&i2c2 {
	pinctrl-0 = <&i2c2_scl_pb10 &i2c2_sda_pb11>;
	pinctrl-names = "default";
	clock-frequency = <I2C_BITRATE_FAST>;
	status = "okay";
};
```

- `&i2c2` refers to the node already defined (disabled) in `stm32f405.dtsi`.
- `pinctrl-0 = <&i2c2_scl_pb10 &i2c2_sda_pb11>` — these names come from
  `modules/hal/stm32/dts/st/f4/stm32f407v(e-g)tx-pinctrl.dtsi`, a huge
  auto-generated lookup table of every valid "peripheral signal → GPIO pin"
  combination for this exact chip. You never hand-compute alternate function
  numbers — you just pick the pre-defined name for the pin you want.
- `status = "okay"` — turns the peripheral on.

**Pattern B — invent new nodes for "just a GPIO with a name"**

Things like an LED, button, or buzzer aren't separate hardware peripherals —
they're just a GPIO pin you want to refer to by name in C. You create a new
node under the root `/ { }`:

```c
/ {
	leds {
		compatible = "gpio-leds";
		c30d_led: led_0 {
			gpios = <&gpioe 8 GPIO_ACTIVE_HIGH>;
			label = "C30D LED (PE8)";
		};
	};

	aliases {
		led0 = &c30d_led;
	};
};
```

- `compatible = "gpio-leds"` is a generic Zephyr binding that just wraps a
  GPIO as a "LED device."
- `aliases { led0 = &c30d_led; }` is the important part: your C code does
  `DT_ALIAS(led0)` and gets *this* node — redirecting the standard `led0`
  alias from the Discovery's PD12 to the C30D's PE8, with zero app code
  changes needed.

### 2.4 How C code reads devicetree

```c
#define LED0_NODE DT_ALIAS(led0)
static const struct gpio_dt_spec led = GPIO_DT_SPEC_GET(LED0_NODE, gpios);
```

`DT_ALIAS(led0)` and `GPIO_DT_SPEC_GET(...)` are macros that expand to
references into `devicetree_generated.h` — at compile time, `led` gets
initialized with the actual GPIO port pointer + pin number + flags baked in
as constants. There's no runtime parsing of devicetree at all.

---

## 3. Kconfig: how to read/find options

### 3.1 What Kconfig is

Kconfig is the same configuration language the Linux kernel uses. Every
`Kconfig` file (no extension) in the Zephyr tree declares options like:

```kconfig
config ADC
	bool "ADC Driver"
	default n
	help
	  Enable ADC (Analog to Digital Converter) driver subsystem.
```

This declares `CONFIG_ADC` as a boolean, default `n` (off). Your `prj.conf`
overrides it to `y`.

`prj.conf` is **not** Kconfig syntax itself — it's a flat list of
`CONFIG_XXX=value` overrides that get layered on top of all the defaults
collected from every `Kconfig` file in the tree.

### 3.2 Where Kconfig options come from (the search space)

Roughly, for this project, Kconfig options come from:

- `zephyr/Kconfig` (root) — pulls in everything else via `source` statements
- `zephyr/drivers/*/Kconfig` — one per driver subsystem (`drivers/adc/Kconfig`,
  `drivers/gpio/Kconfig`, `drivers/serial/Kconfig`...)
- `zephyr/subsys/*/Kconfig` — logging, shell, bluetooth, etc.
- `zephyr/lib/libc/picolibc/Kconfig` — C library options (e.g. `PICOLIBC_IO_FLOAT`)
- `modules/hal_stm32/Kconfig` — STM32-specific HAL options
- `zephyr/boards/st/stm32f4_disco/Kconfig.defconfig` — defaults specific to
  this board

### 3.3 How to *find* what you can add

You don't memorize these — you search. Three good ways:

**a) `west build -t guiconfig` (or `menuconfig`)** — interactive UI, run from
the build directory:

```bash
cd build
west build -t menuconfig    # ncurses UI
# or
west build -t guiconfig     # graphical UI (needs a display)
```

This shows every option, its current value, help text, and dependencies —
searchable with `/`.

**b) grep the source tree** for the symbol name (without `CONFIG_`):

```bash
grep -rn "config PICOLIBC_IO_FLOAT" zephyr/
```

This is how we found `CONFIG_PICOLIBC_IO_FLOAT` for `%f` printf support —
search for the *feature* you want (e.g. "float printf"), find the `config`
block, read its `help` text and `depends on` line.

**c) Check what's already enabled** after a build:

```bash
grep CONFIG_ADC build/zephyr/.config
```

`.config` is the full resolved set of every option (thousands of lines) —
useful for confirming whether something you expect is actually on, including
options pulled in automatically as dependencies of things you *did* set.

### 3.4 prj.conf in this project, annotated

```conf
CONFIG_GPIO=y
# Compiles in the GPIO driver subsystem. Needed because main.c calls
# gpio_pin_configure_dt() / gpio_pin_set_dt() etc. Without this, those
# calls would fail to link (or the GPIO device wouldn't be ready).

CONFIG_ADC=y
# Compiles in the ADC driver subsystem (drivers/adc/Kconfig).
# Needed for adc_read_dt() in main.c. Pairs with the &adc1 node
# being status="okay" in the overlay — DT says "ADC1 exists and
# these channels are wired", Kconfig says "compile the code that
# can talk to it".

CONFIG_PICOLIBC_IO_FLOAT=y
# picolibc (the C library) ships in a few size variants. By default
# printf/snprintf don't support %f to save flash. This option pulls
# in the full float-capable printf, used by main.c's
# snprintf(line, sizeof(line), "Batt: %4.2fV ...", vbat).

CONFIG_USE_SEGGER_RTT=y
CONFIG_RTT_CONSOLE=y
CONFIG_CONSOLE=y
# Route the console (printk/printf output) over SEGGER RTT — a
# debug channel over the SWD/ST-LINK connection — instead of a UART.
# This is why `pyocd rtt` shows your printk() output without any
# UART wiring.

CONFIG_LOG=y
CONFIG_LOG_BACKEND_RTT=y
# Enable the logging subsystem and send log messages (LOG_INF etc.)
# over the same RTT channel.
```

### 3.5 Typical workflow when adding a new feature

1. You want to use some Zephyr API (e.g. `adc_read_dt()`).
2. Check its header (`zephyr/include/zephyr/drivers/adc.h`) — usually a
   comment or the driver's `Kconfig` tells you what to enable.
3. Add `CONFIG_<SUBSYSTEM>=y` to `prj.conf`.
4. Add/enable the matching devicetree node (overlay) so the driver has
   something to bind to.
5. Build. If something's missing, the error usually points at either:
   - a devicetree error (`devicetree error: ...` during CMake) → fix the overlay
   - a missing symbol at link time → missing `CONFIG_*`
   - `device_is_ready()` returning false at runtime → DT node disabled or
     wrong `compatible`

---

## 4. Quick reference: files in this project

| File | System | Role |
|---|---|---|
| `zephyr/dts/arm/st/f4/stm32f405.dtsi` | DT | Defines all STM32F407 peripherals (mostly disabled) |
| `zephyr/boards/st/stm32f4_disco/stm32f4_disco.dts` | DT | Genuine Discovery board wiring (West-managed, don't edit) |
| `app/boards/stm32f4_disco.overlay` | DT | **C30D-specific** pin/peripheral overrides (yours) |
| `modules/hal/stm32/dts/st/f4/stm32f407v(e-g)tx-pinctrl.dtsi` | DT | Lookup table of valid pin/peripheral combos (`tim2_ch1_pa15` etc.) |
| `zephyr/Kconfig` + driver/subsys `Kconfig` files | Kconfig | Declares every `CONFIG_*` option and its defaults |
| `app/prj.conf` | Kconfig | **Your** overrides — what's compiled into this app |
| `build/zephyr/zephyr.dts` | DT (generated) | Final merged devicetree, after build |
| `build/zephyr/.config` | Kconfig (generated) | Final resolved config, after build |

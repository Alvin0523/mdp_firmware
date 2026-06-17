# mdp_firmware

Zephyr-based firmware for the Wheeltec C30D (STM32F407) car.

Full docs: [docs/index.md](docs/index.md) — start with [setup/quickstart.md](docs/setup/quickstart.md) to build and flash.

---

## Features — What WHEELTEC Implements vs. What You Need

This is a survey of **everything WHEELTEC's stock C30D firmware does**
(from `docs/references/.../3.STM32底层源码讲解教程`, especially
`2_系统架构与概述.pdf` which describes the FreeRTOS task/program-flow diagram,
plus the numbered example projects 01-09).

Use this as a checklist — mark what you actually need for your project, then
we implement those pieces in Zephyr (this repo already covers some of them).

### 1. Overall architecture (stock firmware)

On boot/reset, stock firmware:
1. Reads the car-type select potentiometer (PB1, ADC channel 9) to decide
   robot type (diff-drive / Mecanum / Ackermann etc.) — affects which motor
   PWM/encoder config gets used.
2. If the user button is held during boot → enters a **self-check task**
   instead of normal motion control (factory test mode).
3. Otherwise creates 6 FreeRTOS tasks + 5 interrupt sources.

#### The 6 tasks

| # | Task | What it does | Status in this repo |
|---|------|--------------|----------------------|
| 1 | **Motion control (Balance/运动控制)** | Reads target velocity commands, runs PID loops on each motor (speed + position cascade), outputs PWM | ❌ not started |
| 2 | **IMU (MPU6050_task / ICM20948)** | Reads gyro/accel over I2C2, computes attitude (pitch/roll/yaw) | ❌ not started |
| 3 | **Display (show_task)** | Updates OLED, sends telemetry over USART2, monitors battery voltage, controls buzzer | ✅ OLED + ADC battery voltage done; buzzer/USART2 telemetry not done |
| 4 | **LED (led_task)** | Blinks status LED (heartbeat) | ✅ done (blink demo) |
| 5 | **PS2 controller (PSTWO_task)** | Reads a wired PS2 gamepad's control commands | ❌ not started (not in your overlay/hardware list either) |
| 6 | **Data/telemetry (DATA_task)** | Sends robot state + flags over USART1, USART3, and CAN | ❌ not started |

#### The 5 interrupt sources (control input channels)

| Interrupt | Source | Purpose |
|-----------|--------|---------|
| Timer1 | RC receiver (PWM input) | "航模控制" — hobby RC transmitter control |
| CAN | CAN bus | External controller commands via CAN |
| USART1 | Serial #1 (USB Type-C) | ROS host control commands |
| USART2 | Bluetooth | Phone APP control commands |
| USART3 | Serial #3 (USB Type-C) | ROS host control commands (redundant with USART1) |

So stock firmware supports **6 control input modes total**: RC, CAN, USART1,
USART2 (bluetooth APP), USART3, and PS2 gamepad.

### 2. Feature-by-feature breakdown (from numbered examples)

| # | Example | Hardware | Status here |
|---|---------|----------|-------------|
| 01 | OLED display | SSD1306 bit-banged SPI (PD11-14) | ✅ done — `app/src/oled.c`, shows battery voltage |
| 02 | IMU data + attitude (ICM20948) | I2C2 (PB10/11), INT on PB12 | ❌ DT node ready (`&i2c2`), no driver code yet |
| 03 | ADC: battery voltage + potentiometer | PB0 (CH8), PB1 (CH9) | ✅ battery voltage done; potentiometer (car-type select) not read |
| 04 | User button + buzzer | PE0 button, PA8 buzzer | ❌ DT nodes ready (`sw0`, `buzzer0`), no driver code yet |
| 05 | Motor driver (open-loop PWM) | 4x AT8236 drivers, PWM pins per motor | ❌ DT nodes ready (`pwm-motor-*`), no driver code yet |
| 06 | Encoder reading | 4x quadrature encoders (TIM2/3/4/5) | ❌ DT nodes ready (`qdec-motor-*`), counts-per-rev placeholder, no driver code yet |
| 07 | Closed-loop motor control (PID) | Motor PWM + encoder feedback | ❌ depends on 05 + 06 |
| 08 | Servo control | TIM12_CH2 (PB15) | ❌ DT node ready (`pwm-servo`), no driver code yet |
| 09 | Bluetooth APP control | USART2 (PD5/PD6), custom protocol (`单片机与APP通信协议.pdf`) | ❌ DT node ready, no driver/protocol code |
| 10 | PS2 gamepad control | Wired PS2 controller via gamepad header (PA11/PA12 area) | ❌ not in overlay (pins unaddressed) |
| — | CAN control | PD0/PD1 | ❌ DT node ready (`&can1`), no driver code |
| — | RC/hobby control (航模) | TIM8/TIM12 input capture | ❌ not in overlay |

### 3. Current state of `app/boards/stm32f4_disco.overlay`

Already wired in devicetree (ready to use, just needs driver code):

- `led0` (PE8), `sw0` (PE0 button), `buzzer0` (PA8), `motor-en` (PD3 switch), `imu-irq` (PB12)
- `oled-dc/rst/sdin/sclk` (PD11-14) — **driver written, in use**
- `&i2c2` for IMU (PB10/PB11)
- `&adc1` channels 8 (battery) and 9 (potentiometer) — **channel 8 in use**
- `pwm-motor-a1/a2/b/cd` + `qdec-motor-a/b/c/d` — 4 motors, PWM + encoders
- `pwm-servo` (PB15)
- `&can1` (PD0/PD1)
- `&usart1/2/3`

Not yet in the overlay: PS2 gamepad pins, RC/hobby receiver (TIM8/TIM12 input
capture), USB device (PA11/12), line-following ADC pins (PC4/PA4/PA5).

### 4. Your turn

Tell me which of the above you actually need for your project (MDP car), e.g.:
- Do you need bluetooth APP control, or will you drive it via USB-serial/ROS only?
- Do you need the IMU at all?
- PID closed-loop motor control — needed for autonomous driving, or open-loop ok for now?
- Servo — is your car using a steering servo (Ackermann) or differential drive only?
- PS2/RC/CAN — likely skippable unless your course requires them.

Once you mark these up I'll turn it into an implementation plan + task list.

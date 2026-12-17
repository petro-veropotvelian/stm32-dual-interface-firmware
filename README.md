# STM32 Dual-Interface Firmware (UART + SPI, Bare Metal)

Bare-metal firmware for the STM32F3DISCOVERY board built for an applied
"C++ for Military Tech" course, shared publicly with the course's
permission: it reports device status over UART and reads
angular rate from the onboard gyroscope (I3G4250D, pin-compatible with
L3GD20) via SPI. Core measurement runs on a timer interrupt (TIM6, no
busy-wait delays in the loop). A UART command changes the report period at
runtime, and a servo (bonus) can be driven over PWM (TIM2).

See [`docs/wiring_diagram.png`](./docs/wiring_diagram.png) for the external
servo power wiring (MB102 + 9V adapter).

## Hardware

- STM32F3DISCOVERY, connected to a PC via a single USB cable. The onboard
  ST-LINK provides both flashing/debugging and a Virtual COM Port for UART.
- UART settings: **115200 8N1**, no flow control.
- Onboard gyroscope (SPI1, `CS_I2C_SPI` pin) — no external wiring needed.
- Servo (bonus, optional): Tower Pro SG90, positional type. Requires an
  external 5V supply (e.g. MB102 module) — see wiring diagram. Signal on
  **PA1** (TIM2_CH2).

## Build & flash

1. Open the `homework_18/` folder in VS Code (native Windows install, not
   WSL2 — ST-LINK USB access needs the native OS) with the **STM32CubeIDE
   for Visual Studio Code** extension installed.
2. If prompted, run **"Set up STM32Cube project(s)"** from the STM32
   sidebar — this wires up the CMake presets and ARM toolchain.
3. Build via the CMake Tools status bar, or `Ctrl+Shift+P` →
   `CMake: Build`.
4. Flash & run: open **Run and Debug** (`Ctrl+Shift+D`) → select the
   generated launch configuration → `F5`. If execution pauses at entry,
   press **Continue** (`F5` again).
5. Open a serial terminal on the board's COM port at 115200 8N1 (e.g. the
   VS Code "Serial Monitor" / "Open Serial" extension, or PuTTY — see
   below).
6. For greater convenience, use the PuTTY program. In the settings, choose
   **Connection type: Serial**; in the **Serial line** field enter your
   board's COM port (e.g. `COM3` — check Device Manager, it may differ on
   your machine) and set **Speed** to `115200`. Also select the
   **Terminal** category and enable **Local echo: Force on**, so typed
   commands (`p 300`, `F`, `B`, `S`) are visible as you type them.

## Commands (sent over UART, terminated by Enter)

| Command  | Effect                                              | Response |
|----------|------------------------------------------------------|----------|
| `p <ms>` | Set report period in milliseconds. Range **1–2000**.  | `OK period=<ms>` or `err period must be 1..2000` |
| `F`      | Servo: rotate toward one mechanical limit, one step per report tick. | `OK F` |
| `B`      | Servo: rotate toward the other mechanical limit.      | `OK B` |
| `S`      | Servo: stop at current position.                      | `OK S` |
| *(anything else)* | Not recognized.                              | `err unknown command` |

Every command ends with either `OK ...` or `err ...` — there is no silent
path.

## Status report format

Printed once per period (default 1000 ms, `mode=slow`; `mode=fast` when
period ≤ 200 ms):

```
t=<ms since boot> ms gx=<x> gy=<y> gz=<z> mode=<fast|slow>
```

If the gyroscope's `WHO_AM_I` register doesn't match the expected value at
startup (e.g. SPI wiring issue), the sensor is never read, and every report
line instead shows an error in place of the axis values:

```
t=<ms> ms ERR sensor mode=<fast|slow>
```

## Sample serial log

```
WHO_AM_I=0xD3 OK
t=2 ms gx=0.06 gy=0.06 gz=0.18 mode=slow
t=1000 ms gx=0.07 gy=0.12 gz=0.34 mode=slow
t=2000 ms gx=0.05 gy=0.06 gz=0.00 mode=slow
p 300
OK period=300
t=2300 ms gx=0.05 gy=1.84 gz=-0.03 mode=fast
t=2600 ms gx=0.04 gy=0.91 gz=-0.02 mode=fast
p 0
err period must be 1..2000
zzz
err unknown command
F
OK F
S
OK S
```

## Known limitations

- Servo (`F`/`B`/`S`) was labeled by the seller as continuous-rotation
  (360°), but testing showed standard positional behavior (holds a fixed
  angle, ignores a repeated identical command). The firmware treats it as
  positional and sweeps it between calibrated limits rather than spinning
  it continuously.
- Servo pulse-width limits are hardcoded (`SERVO_MIN_US`/`SERVO_MAX_US`),
  tuned empirically for this specific servo unit by listening for
  stall/buzzing near the mechanical limits; a different unit may need
  different bounds.
- Servo step rate is coupled to the report period (`p <ms>`), not
  independently configurable.

## Note on commit history

This repository was migrated from a private repository. The commit dates
approximate the period of the actual work on the project (June-September 2026,
as part of the "C++ for Military Tech" course) and are not exact timestamps.
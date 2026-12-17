# 💡 Microcontroller-Based LED Blinker (ISR & Sensor Simulator)

[![Language](https://img.shields.io/badge/Language-C-00599C?style=for-the-badge&logo=c&logoColor=white)](./main_code.c)
[![Domain](https://img.shields.io/badge/Embedded-GPIO%20%7C%20ISR%20Simulation-0F766E?style=for-the-badge)](#architecture--state-flow)
[![Zero Hardware](https://img.shields.io/badge/Hardware-Not%20Required-4F46E5?style=for-the-badge)](#quick-start)

A hardware-free **Embedded C** simulation of a microcontroller-driven LED controller combining a **4-step boot-time GPIO toggle sequence**, **ambient lux threshold detection**, an **interrupt-service-style (`ISR`) button handler** to pause or resume blinking, and an in-memory **100-entry event telemetry logger**.

---

## Key Capabilities

- **Boot Sequence (`startup_animation`)** — Runs 4 sequential `toggle_led()` transitions (`ON -> OFF -> ON -> OFF`) with `1s` delays via `unistd.h` `sleep(1)` before accepting sensor input.
- **Ambient Light Controller (`read_light_sensor`)** — Reads ambient lux (`0–1000 Lux`): auto-enables blinking when dark (`lux < 300`) and disables blinking in bright conditions (`lux >= 300`), with safe validation on non-numeric input.
- **ISR-Style Button Handler (`button_interrupt_handler`)** — Flips the active `blinking` state flag dynamically at runtime without restarting the firmware loop.
- **Ring Telemetry Log (`add_log` / `print_log`)** — Records up to `100` timestamped/ordered state transitions (`LED ON/OFF`, `Startup animation`, `Ambient dark/light`, `Button pressed`, `System shut down`) inside `event_log[100][100]`.

---

## Architecture & State Flow

```text
  [Boot] startup_animation()
     └─► 4x toggle_led() + sleep(1) ──► add_log("Startup animation completed")
            │
            ▼
  read_light_sensor()  [Enter 0–1000 Lux]
     ├── lux < 300  ──► blinking = 1 ("Ambient dark detected: blinking started")
     └── lux >= 300 ──► blinking = 0 ("Ambient light detected: blinking stopped")
            │
            ▼
  Interactive ISR & GPIO Loop (scanf command: b / n / l / q)
     ├── 'b' ──► button_interrupt_handler() ──► blinking = !blinking + log
     ├── 'n' ──► if (blinking) toggle_led() else keep current LED state
     ├── 'l' ──► print_log() ──► dump all recorded events
     └── 'q' ──► add_log("System shut down") ──► exit(0)
```

---

## Repository Structure

```text
Microcontroller-Based-LED-Blinker-/
├── main_code.c     # Pure C embedded state machine, ISR handler, sensor & logger (123 lines)
├── README.md       # Documentation, architecture, controls, and build instructions
└── .gitignore      # Excludes compiled binaries and OS metadata
```

---

## Quick Start

### Option 1: Compile & Run Locally (`gcc` or `clang`)

```bash
git clone https://github.com/umashankar1735/Microcontroller-Based-LED-Blinker-.git
cd Microcontroller-Based-LED-Blinker-

gcc -Wall -Wextra -o led_blinker main_code.c
./led_blinker
```

> **Windows Note:** `main_code.c` uses `#include <unistd.h>` for `sleep(1)`. On native Windows without POSIX/MinGW, use WSL, MSYS2/MinGW, or run directly in OnlineGDB.

### Option 2: Run in Browser (OnlineGDB)

1. Open [OnlineGDB Online C Compiler](https://www.onlinegdb.com/online_c_compiler).
2. Paste the contents of [`main_code.c`](./main_code.c) into the editor.
3. Click **Run** and interact via standard input.

---

## Interactive Control Reference

| Command | Triggered Function | Firmware Behavior |
| :--- | :--- | :--- |
| `b` | `button_interrupt_handler()` | Simulates hardware button ISR; toggles `blinking` between `RESUMED` and `STOPPED` |
| `n` | `toggle_led()` | Advances one blink tick (`ON <-> OFF`) if `blinking == 1`; otherwise holds state |
| `l` | `print_log()` | Prints the numbered chronological event log (`event_log[0..log_index-1]`) |
| `q` | — | Logs `"System shut down"` and exits cleanly |

### Ambient Light Thresholds

| Lux Input (`0–1000`) | Condition | Initial Blinking State | Logged Event |
| :--- | :--- | :--- | :--- |
| `< 300` | Dark environment | `1` (Enabled) | `Ambient dark detected: blinking started` |
| `>= 300` | Bright environment | `0` (Disabled) | `Ambient light detected: blinking stopped` |

---

## Sample Verified CLI Session

```text
Simulated LED Blinker with Sensor, ISR & Log
============================================
System booting...
LED is now ON
LED is now OFF
LED is now ON
LED is now OFF
Boot sequence complete. Ready to operate.

Enter ambient light (0–1000 Lux): 150
→ It's dark. Auto-starting blinking.
Commands:
 b → simulate button press (pause/resume blinking)
 n → next blink step (if blinking is on)
 l → print event log
 q → quit program

Enter command (b/n/l/q): n
LED is now ON

Enter command (b/n/l/q): b
Button pressed → Blinking STOPPED

Enter command (b/n/l/q): l

Event Log:
----------
1. LED turned ON
2. LED turned OFF
3. LED turned ON
4. LED turned OFF
5. Startup animation completed
6. Ambient dark detected: blinking started
7. LED turned ON
8. Button pressed: blinking stopped

Enter command (b/n/l/q): q
Exiting program...
```

---

## Author

- **Kesireddi Sai Uma Shankar**
- GitHub: [@umashankar1735](https://github.com/umashankar1735)
- LinkedIn: [Sai Uma Shankar Kesireddi](https://www.linkedin.com/in/sai-uma-shankar-kesireddi-3b10a3259)
- Email: `ksaiumashankar@gmail.com`

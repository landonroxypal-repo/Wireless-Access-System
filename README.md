<div align="center">

# Wireless Access Control & Messaging System 🔐

### Landon Wardle, Robert Cromer
### TCES 430 Microprocessor System Design, Lab 6
### November, 2026

Two STM32F746G-DISCO boards talk to each other over HC-05 Bluetooth.
**Node A** reads PINs and quick-status keys from a 4×4 keypad and sends them wirelessly.
**Node B** checks the PIN, shows the result on a 16×2 LCD, sounds a buzzer, and replies so
Node A can flash its LED. Both boards receive UART data through interrupts, so neither one
ever blocks while it waits for a byte.

![Language](https://img.shields.io/badge/firmware-C%20%2F%20STM32%20HAL-00599C?style=for-the-badge&logo=c&logoColor=white)

![MCU](https://img.shields.io/badge/MCU-STM32F746G--DISCO-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)

![Radio](https://img.shields.io/badge/radio-HC--05%20Bluetooth-0082FC?style=for-the-badge&logo=bluetooth&logoColor=white)

![IDE](https://img.shields.io/badge/IDE-STM32CubeIDE-2b6cb0?style=for-the-badge)

</div>

---

## Table of Contents

1. [Overview](#overview)
2. [Repository Layout](#repository-layout)
3. [How It Works](#how-it-works)
4. [Hardware](#hardware)
5. [Pinout](#pinout)
6. [Bluetooth Setup](#bluetooth-setup)
7. [Message Protocol](#message-protocol)
8. [Interrupt-Driven UART Design](#interrupt-driven-uart-design)
9. [Node A Firmware (Master)](#node-a-firmware-master)
10. [Node B Firmware (Slave)](#node-b-firmware-slave)
11. [Building & Flashing](#building--flashing)
12. [Configuration](#configuration)
13. [Feedback Reference](#feedback-reference)
14. [Debugging](#debugging)
15. [Known Limitations](#known-limitations)

---

# Overview

This project is a two-node wireless access-control system. One board is a keypad terminal and
the other is a "door" controller. Someone types a 4-digit PIN on the keypad and presses `#`.
The PIN goes over Bluetooth to the controller, which compares it to a hardcoded passcode. The
controller then:

- shows **ACCESS GRANTED!** or **ACCESS DENIED!** on its LCD,
- plays a double-beep (granted) or a 1-second alarm (denied) on its buzzer,
- sends a one-byte status code back, so the keypad board can show the result on its own LED.

Besides PINs, the keypad can send a clear command (`*`) and four quick-status text messages
(`A`–`D`). The controller's blue user button works as a local override: it silences the
alarm, re-locks the system, and tells the keypad board.

Each board runs its main loop without blocking. Both boards receive bytes with
`HAL_UART_Receive_IT()` and `HAL_UART_RxCpltCallback()`, as the lab requires, and nothing in
either `while (1)` loop waits for UART data.

| Node | Role | Engineer | Sub-repository |
|:-----|:-----|:---------|:---------------|
| **Node A** | Master transmitter & keypad terminal | Robert Cromer | [`TCES_430_LAB_6`](https://github.com/pheonixfighter/TCES_430_LAB_6) |
| **Node B** | Slave receiver, LCD & buzzer controller | Landon Wardle | [`TCES-430-Lab-6`](https://github.com/landonroxypal-repo/TCES-430-Lab-6) |

# Repository Layout

This is the team submission repository. Each node's firmware is its own Git submodule:

```text
TCES-430-Lab-6-Team-Submission/
├── TCES_430_LAB_6/          # Node A (Master), Robert
│   ├── main.c               # PIN assembly, packet TX, status RX, LED patterns
│   ├── keypad.c / keypad.h  # Interrupt-driven 4x4 keypad driver
│   ├── stm32f7xx_it.c       # EXTI0 / EXTI9_5 / EXTI15_10 / USART6 IRQ handlers
│   └── stm32f7xx_hal_msp.c  # USART6 pin mux + NVIC setup
└── TCES-430-Lab-6/          # Node B (Slave), Landon
    ├── main.c               # Line RX, PIN check, LCD, buzzer, override button
    ├── stm32f7xx_it.c       # USART6 IRQ handler
    └── stm32f7xx_hal_msp.c  # USART6 + TIM3 PWM pin mux + NVIC setup
```

To clone everything at once:

```bash
git clone --recurse-submodules <this-repo-url>
# or, if you already cloned it:
git submodule update --init --recursive
```

# How It Works

| Step | What happens |
|:-----|:-------------|
| Pair | On power-up the two HC-05 modules connect automatically. The master is bound to the slave's MAC address (see [Bluetooth Setup](#bluetooth-setup)). |
| Type | A keypad press triggers an EXTI interrupt on Node A. The ISR scans the matrix and pushes the key into a small character buffer. |
| Send | Node A's main loop takes one key from the buffer per pass. Digits build the PIN, and `#` sends `P:dddd\n` over USART6. `*` and `A`–`D` send their own packets right away. |
| Receive | On Node B, every byte fires `HAL_UART_RxCpltCallback()`. The callback adds the byte to a line buffer. When it sees `\n`, it hands the whole line to the main loop and re-arms the receive. |
| Decide | Node B's main loop reads the packet type. A PIN is checked against the passcode. The LCD, buzzer and LED are updated, and `G` or `D` is sent back. |
| Feedback | Node A receives the reply through its own UART interrupt. `G` lights its green LED for 2 s, and `D` blinks it 3 times quickly. |
| Override | Pressing PI11 on Node B silences the buzzer, resets the LCD to **SYSTEM LOCKED**, turns the LED off, and sends `A` to Node A. |

```text
 ┌──────────── Node A (Master) ────────────┐          ┌──────────── Node B (Slave) ─────────────┐
 │                                         │          │                                         │
 │  4x4 Keypad ──EXTI──► keypad buffer     │  "P:1234\n" / "C\n" / "M:...\n"                    │
 │                         │               │ ───────────────────────────────►  USART6 RX IT     │
 │                         ▼               │          │                         │               │
 │                  decode_keypad_buffer() │          │                         ▼               │
 │                         │               │          │                  BT_HandleLine()        │
 │                     USART6 TX ── HC-05 ═╪═ BT ═════╪═ HC-05 ──┐       ├─► 16x2 LCD           │
 │                                         │          │          │       ├─► Buzzer (TIM3 PWM)  │
 │  PI1 LED ◄── LED pattern ◄── USART6 RX IT ◄────────────────── │       └─► PI1 LED            │
 │                                         │   'G' / 'D' / 'A'   USART6 TX ◄── PI11 override    │
 └─────────────────────────────────────────┘          └─────────────────────────────────────────┘
```

# Hardware

| Component | Qty | Used on | Purpose |
|:----------|:---:|:--------|:--------|
| STM32F746G-DISCO | 2 | A, B | Runs the firmware for each node |
| ZS-040 (HC-05) Bluetooth module | 2 | A, B | Wireless serial link on USART6, 9600 baud |
| 4×4 matrix keypad | 1 | A | PIN entry and command keys |
| HD44780-compatible 16×2 LCD | 1 | B | Status (line 1) and received data (line 2), 4-bit mode |
| Passive buzzer | 1 | B | Driven by a 4 kHz PWM tone from TIM3 CH1 |
| Onboard green LED (PI1 / LD1) | 2 | A, B | Access feedback |
| Onboard blue user button (PI11 / B1) | 1 | B | Local override |

> [!NOTE]
> Both boards run from the 16 MHz internal HSI oscillator with the PLL off. All timer and
> baud-rate math assumes a 16 MHz system clock.

# Pinout

Pin names use the STM32 port/pin plus the matching Arduino-header label on the DISCO board.

### Node A (Master)

| Function | STM32 Pin | Header | Function | STM32 Pin | Header |
|:---------|:---------:|:------:|:---------|:---------:|:------:|
| HC-05 TX → USART6 RX | PC7 | D0 | Keypad Row 0 (pin 8) | PF8 | A3 |
| HC-05 RX ← USART6 TX | PC6 | D1 | Keypad Row 1 (pin 7) | PF9 | A2 |
| Keypad Col 3 (pin 1) | PB4 | D3 | Keypad Row 2 (pin 6) | PF10 | A1 |
| Keypad Col 2 (pin 2) | PG7 | D4 | Keypad Row 3 (pin 5) | PA0 | A0 |
| Keypad Col 1 (pin 3) | PI0 | D5 | Green LED | PI1 | D13 / LD1 |
| Keypad Col 0 (pin 4) | PH6 | D6 | | | |

> [!NOTE]
> At idle the keypad **rows** are pull-up inputs with falling-edge EXTI interrupts, and the
> **columns** are driven low. During a scan the roles swap: columns become pull-up inputs, and
> the rows are driven low one at a time.

### Node B (Slave)

| Function | STM32 Pin | Header | Function | STM32 Pin | Header |
|:---------|:---------:|:------:|:---------|:---------:|:------:|
| HC-05 TX → USART6 RX | PC7 | D0 | LCD `D4` | PB15 | D11 |
| HC-05 RX ← USART6 TX | PC6 | D1 | LCD `D5` | PB14 | D12 |
| Buzzer (TIM3 CH1 PWM) | PB4 | D3 | LCD `D6` | PB9 | D14 |
| LCD `EN` | PA15 | D9 | LCD `D7` | PB8 | D15 |
| LCD `RS` | PA8 | D10 | Green LED | PI1 | D13 / LD1 |
| Override button | PI11 | B1 (onboard) | | | |

> [!WARNING]
> The HC-05 is a 3.3 V logic device, and so is the STM32. Cross the lines (module TX → board RX,
> module RX → board TX) and share a common ground between the module and the board.

# Bluetooth Setup

The firmware does not configure the HC-05 modules. Each module is set up once, by hand, in AT
command mode: hold the module's button while powering it, then talk to it at **38400 baud**
from a USB-serial adapter. After setup, both modules connect to each other automatically
whenever they power on.

**Slave module (Node B):**

```text
AT                      → OK
AT+ROLE=0               → OK          (slave)
AT+UART=9600,0,0        → OK          (matches the firmware's USART6 baud)
AT+ADDR?                → +ADDR:xxxx:xx:xxxxxx   ← write this down
```

**Master module (Node A):**

```text
AT                      → OK
AT+ROLE=1               → OK          (master)
AT+CMODE=0              → OK          (connect only to the bound address)
AT+BIND=xxxx,xx,xxxxxx  → OK          (slave address, colons replaced with commas)
AT+UART=9600,0,0        → OK
```

> [!NOTE]
> The lab report needs a screenshot of the `AT+ADDR?` and `AT+BIND` terminal output. When the
> modules are paired, their status LEDs change from fast blinking to a slow double-blink.

# Message Protocol

Every multi-byte packet starts with a type character and ends with `\n`. This framing lets the
receive interrupt find message boundaries and recover from a corrupted byte.

### Node A → Node B

| Key(s) | Packet | Meaning |
|:-------|:-------|:--------|
| `0`–`9` then `#` | `P:dddd\n` | 4-digit PIN entry (sent only when exactly 4 digits have been typed) |
| `*` | `C\n` | Reset / clear |
| `A` | `M:HELP\n` | Quick-status message |
| `B` | `M:READY\n` | Quick-status message |
| `C` | `M:Enter Password!\n` | Quick-status message |
| `D` | `M:Press '*' to clear!\n` | Quick-status message |

### Node B → Node A

| Byte | Meaning | Node A response |
|:----:|:--------|:----------------|
| `G` | Access granted | Green LED solid for 2 seconds |
| `D` | Access denied | Green LED blinks 3× (100 ms on / 100 ms off) |
| `A` | Override / emergency ack | Clears any partly typed PIN |

> [!NOTE]
> Node B's receiver ignores `\r`, so sending packets with CR+LF line endings from a phone or
> serial terminal also works.

# Interrupt-Driven UART Design

Both nodes use the same receive pattern. **The ISR only stores bytes. The main loop does all
the slow work.**

```c
// Armed once at startup, then re-armed inside the callback after every byte.
HAL_UART_Receive_IT(&huart6, &rx_byte, 1);

void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart) {
    if (rx_byte == '\n') { /* copy rx_build → rx_line, set line_ready = 1 */ }
    else if (rx_byte != '\r') { /* append to rx_build (or discard if too long) */ }
    HAL_UART_Receive_IT(&huart6, &rx_byte, 1);   // re-arm on every path
}
```

- **No polling.** `HAL_UART_Receive()` is never called. The CPU only hears about the UART when
  a byte has actually arrived, so the main loop keeps scanning keys, running LED and buzzer
  timers, and checking the button.
- **Single-slot handoff.** The ISR writes a finished line into `rx_line` and sets
  `volatile line_ready`. The main loop copies the line out first, then clears the flag. While
  the flag is set the ISR never touches `rx_line`, so the main loop never reads a half-written
  line.
- **Self-healing framing.** A line longer than `BT_LINE_MAX` (32) is thrown away up to the
  next `\n`, so one bad packet can't shift later packets out of alignment.
- **Error recovery.** HAL cancels the pending receive on an overrun or framing error.
  `HAL_UART_ErrorCallback()` re-arms it, so the board doesn't stop receiving for good after
  noise on the line.
- **Non-blocking outputs.** The LED patterns (Node A), buzzer patterns (Node B) and button
  debounce (Node B) are timer-based state machines driven by `HAL_GetTick()`. None of them use
  `HAL_Delay()`.

> [!IMPORTANT]
> Never call `HAL_Delay()`, LCD functions, or `HAL_UART_Transmit()` from inside the UART
> callback. On Node B, USART6 has a higher priority (0) than SysTick, so a `HAL_Delay()` inside
> the ISR would never return.

# Node A Firmware (Master)

**Files:** `TCES_430_LAB_6/main.c`, `keypad.c`, `keypad.h`

### Keypad driver

The keypad driver (`keypad.c`) runs on interrupts. It doesn't poll the matrix in the main loop.

1. **Idle.** Rows are pull-up EXTI inputs, and columns are driven low. A key press pulls one
   row low and fires EXTI0, EXTI9_5 or EXTI15_10.
2. **Scan.** `HAL_GPIO_EXTI_Callback()` masks the row interrupts, switches the pins to scan
   mode, drives each row low in turn, and reads the columns to find the key.
3. **Restore.** The pins go back to idle mode. Pending EXTI flags caused by the scan are
   cleared, and the row interrupts are unmasked.
4. **Buffer.** The decoded character goes into a 10-entry FIFO (`keypad_character_buffer`).
   `keypad_buffer_return()` pops from it with interrupts briefly disabled, so the ISR can't
   change the buffer halfway through a pop.

Key map:

```text
 1  2  3  A
 4  5  6  B
 7  8  9  C
 *  0  #  D
```

> [!NOTE]
> The settle delays inside the scan use a short `__NOP()` busy-wait instead of `HAL_Delay()`,
> because the scan runs inside an interrupt handler.

### Main loop

Each pass through `while (1)` does three independent, non-blocking jobs:

1. **Keypad → UART.** If the key buffer isn't empty, `decode_keypad_buffer()` handles one key.
   A digit is written into the `P:dddd\n` template (digits after the fourth are ignored). `#`
   sends the PIN once 4 digits are entered. `*` sends `C\n` and clears the entry. `A`–`D` send
   their quick-status messages.
2. **Status replies.** If `line_ready` is set, the reply is copied out and compared with `G`,
   `D` or `A`.
3. **LED pattern.** A small state machine steps through the PI1 pattern (pulse count, on-time,
   off-time) using `HAL_GetTick()`.

# Node B Firmware (Slave)

**File:** `TCES-430-Lab-6/main.c`

### Message handling

`BT_HandleLine()` routes each complete line by its prefix:

| Packet | Handler | LCD line 1 | LCD line 2 | Other actions |
|:-------|:--------|:-----------|:-----------|:--------------|
| `P:<pin>` (correct) | `On_PinMessage` | `ACCESS GRANTED!` | `RX PIN: <pin>` | LED **on**, double-beep, send `G` |
| `P:<pin>` (wrong) | `On_PinMessage` | `ACCESS DENIED!` | `RX PIN: <pin>` | LED **off**, 1 s alarm, send `D` |
| `C` | `On_ClearMessage` | `SYSTEM LOCKED` | `RX CLEAR` | LED off |
| `M:<text>` | `On_TextMessage` | *(unchanged)* | `RX MSG:<text>` | – |
| anything else | `On_UnknownMessage` | *(unchanged)* | `RX ???:<line>` | – |

### LCD

The LCD runs in HD44780 **4-bit mode**, and its pins are driven directly by GPIO bit-banging.
`LCD_DisplayString()` clears the screen, writes the current `system_status` on line 1, moves
to line 2 (`0xC0`), and writes the given text.

### Buzzer

The passive buzzer is driven by **TIM3 CH1 PWM** on PB4. The timer ticks at 1 MHz (16 MHz ÷ 16)
with a 250-tick period, which gives a **4 kHz** tone. To turn the sound on or off, the firmware
only changes the duty cycle (`CCR1 = 125` for 50% or `0` for silent). The timer itself keeps
running.

Sounds are played from duration arrays by a non-blocking pattern player (`Buzzer_Update()`).
Even entries are ON times and odd entries are OFF times:

| Pattern | Steps (ms) | Used for |
|:--------|:-----------|:---------|
| `BEEP_DOUBLE` | `100 on, 100 off, 100 on` | Access granted |
| `BEEP_ALARM` | `1000 on` | Access denied |

> [!NOTE]
> CubeMX generates TIM3 with `Period = 0`, which freezes the counter. `Buzzer_Init()` writes the
> real auto-reload value and then forces an update event (`EGR = UG`) so the new period takes
> effect right away.

### Override button

`Button_PressedEvent()` is a polled, non-blocking debouncer. PI11 has to hold a new level for
**30 ms** before the change is accepted, and the function returns `1` exactly once per press.
`On_OverrideButton()` then silences the buzzer, turns the LED off, sets the LCD to
**SYSTEM LOCKED**, and sends `A`.

# Building & Flashing

Both nodes are **STM32CubeIDE** projects that target the **STM32F746NGHx** (STM32F746G-DISCO).

1. In STM32CubeIDE or CubeMX, create (or open) a project for the STM32F746G-DISCO with:
   - **USART6**: asynchronous, 9600 baud, 8-N-1, **USART6 global interrupt enabled** in NVIC.
   - **Node A**: the keypad pins listed in [Pinout](#pinout), with EXTI0, EXTI9_5 and EXTI15_10
     enabled, and PI1 as an output.
   - **Node B**: **TIM3 CH1** as PWM Generation on PB4 (Prescaler `15`), the LCD pins and PI1 as
     outputs, and PI11 as an input.
2. Copy the node's `.c`/`.h` files from its submodule into `Core/Src` and `Core/Inc`.
3. Build, connect the board over its ST-LINK USB port, and click **Run** or **Debug**.
4. Flash the other board the same way, power both boards with their HC-05 modules, and wait for
   the modules to pair.

> [!NOTE]
> The submodules hold the hand-edited source files (`main.c`, `keypad.c/.h`, the IRQ and MSP
> files). They don't hold the full CubeIDE project (`.ioc`, `main.h`, HAL drivers, startup
> file, linker script). Those come from CubeMX code generation.

# Configuration

| Setting | Node | Location | Default |
|:--------|:----:|:---------|:--------|
| Passcode | B | `super_secret_awesome_code` | `"5678"` |
| PIN length | A | `PASSWORD_LENGTH` | `4` |
| Max line length | A, B | `BT_LINE_MAX` | `32` |
| UART baud rate | A, B | `MX_USART6_UART_Init()` | `9600` |
| Button debounce | B | `BTN_DEBOUNCE_MS` | `30 ms` |
| Buzzer tone | B | `BUZZER_PERIOD` | `250` → 4 kHz |
| Granted beep | B | `BEEP_DOUBLE[]` | `{100, 100, 100}` ms |
| Denied alarm | B | `BEEP_ALARM[]` | `{1000}` ms |
| Keypad FIFO size | A | `CHAR_BUFFER_SIZE` | `10` |
| Quick-status text | A | `decode_keypad_buffer()` | `HELP`, `READY`, `Enter Password!`, `Press '*' to clear!` |

# Feedback Reference

| Event | Node B LCD | Node B buzzer | Node B LED | Node A LED |
|:------|:-----------|:--------------|:-----------|:-----------|
| Power-on | `SYSTEM LOCKED` | Silent | Off | Off |
| Correct PIN | `ACCESS GRANTED!` / `RX PIN: ####` | Double-beep | On | On 2 s |
| Wrong PIN | `ACCESS DENIED!` / `RX PIN: ####` | 1 s alarm | Off | 3 quick blinks |
| `*` pressed | `SYSTEM LOCKED` / `RX CLEAR` | – | Off | – |
| `A`–`D` pressed | *(status)* / `RX MSG:<text>` | – | – | – |
| PI11 pressed | `SYSTEM LOCKED` | Silenced | Off | – (PIN entry cleared) |

# Debugging

Both nodes keep `volatile` counters that you can watch in STM32CubeIDE's **Live Expressions**
view while the board runs:

| Counter | Increments when |
|:--------|:----------------|
| `bt_lines_received` | A complete `\n`-terminated line is handed to the main loop |
| `bt_lines_dropped` | A line arrived while the main loop still had the previous one, or a line exceeded `BT_LINE_MAX` |
| `bt_uart_errors` | `HAL_UART_ErrorCallback()` ran (overrun, framing, or noise) |

If `bt_lines_received` stays at 0, check the TX/RX crossover, the baud rate, and whether the
HC-05 modules are actually paired.

# Known Limitations

- **Status replies have no `\n`.** Node B sends `G`, `D` and `A` as single bytes with no line
  ending. Node A's receive callback only finishes a line when it sees `\n`, so these replies
  never reach Node A's main loop. Fixing either side solves it: Node B can send `"G\n"`, or
  Node A can act on single status bytes directly.
- **LCD updates block Node B's main loop.** Each LCD nibble uses `HAL_Delay(2)` twice, so a
  full redraw takes about 200–250 ms. UART bytes still arrive through the interrupt during a
  redraw, but there is only one `rx_line` slot. A second line that finishes during a redraw is
  dropped (and counted in `bt_lines_dropped`).
- **Long quick-status messages overflow the LCD.** `RX MSG:Enter Password!` (22 characters) and
  `RX MSG:Press '*' to clear!` (26 characters) don't fit on a 16-character line.
- **The PIN is shown on the LCD.** Line 2 displays the received PIN in plain text, which is
  handy for the demo but not for real access control.
- **The keypad has no time-based debounce.** Node A masks the row interrupts during a scan and
  clears pending edges afterward, but it has no lockout time. A very bouncy key could still
  register twice.
- **The passcode is hardcoded.** It is set at compile time on Node B, and the link has no
  encryption beyond HC-05 pairing.
- **Text messages keep the old status line.** A `M:` message leaves LCD line 1 as it was
  (for example, `ACCESS GRANTED!`) instead of showing a "MSG RECEIVED:" header.

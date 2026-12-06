# Embedded Serial Command Center

A Python desktop application for communicating with embedded devices over a serial port. It provides a graphical interface for sending predefined hardware commands (ABC read, coder/encoder read, GPIO control, PWM output), typing arbitrary CLI commands, and monitoring incoming device logs in real time.

---

## What Has Been Done So Far

### 1. Project Architecture
The application is split cleanly into three modules separating startup, serial I/O, and the GUI:

| File | Responsibility |
| --- | --- |
| `main.py` | Application entry point. Initializes Tkinter, connects `SerialManager` to `MainApplicationWindow`, and ensures the serial port closes cleanly on window exit (`WM_DELETE_WINDOW`). |
| `serial_manager.py` | Thread-safe serial communication backend built on `pyserial`. Handles port discovery, connect/disconnect lifecycle, newline-terminated command transmission, and background log reception. |
| `gui.py` | Tkinter/ttk desktop interface (`850x680`, min `720x520`) with connection controls, hardware command widgets, a direct CLI bar, and a live log console. |

---

### 2. Backend Serial Layer (`serial_manager.py`)
Implemented in the `SerialManager` class:
- **Port Discovery**: Detects available serial/COM ports via `serial.tools.list_ports.comports()`.
- **Connection Management**: Opens a serial connection (default `115200` baud, `1 s` read timeout), safely disconnects any active session before reconnecting, and exposes `is_connected()`.
- **Threaded Receiving (`_read_worker`)**: Runs a background daemon thread that continuously reads incoming lines, decodes UTF-8 (`errors="replace"`), strips whitespace, and pushes non-empty lines into a thread-safe `queue.Queue`.
- **Non-blocking Polling (`read_message`)**: Allows the GUI to pull queued incoming messages without freezing the interface.
- **Command Transmission (`send`)**: Encodes ASCII/UTF-8 commands with a trailing newline (`\n`) and raises `ConnectionError` if no port is connected.

---

### 3. Desktop GUI (`gui.py`)
Implemented in the `MainApplicationWindow` class:

- **Serial Connection Panel**
  - Auto-populated COM port dropdown with a manual refresh (`⟳`) button.
  - Baud rate selector (`9600`, `19200`, `38400`, `57600`, `115200`; defaults to `115200`).
  - Connect / Disconnect toggle button with validation and error dialogs.
- **Hardware Controls Panel**
  - **Read ABC** button to trigger an ABC reading.
  - **Read Coder** button to request a coder/encoder reading.
  - **GPIO Control**: Numeric pin entry (defaults to pin `13`) with **Set GPIO 1** and **Set GPIO 0** buttons plus numeric input validation.
  - **PWM Control (0–255)**: Horizontal slider bidirectionally synced with a numeric entry box (with feedback-loop protection via `_updating_pwm`), supporting both the **Send PWM** button and the `Enter` key, with `0–255` range validation.
- **Direct Command Line Bar**
  - Free-text input box for sending any custom command string to the device via `Enter` or the **Send** button (auto-clears after sending).
- **Incoming Device Logs Terminal**
  - Dark-themed read-only console (`#1E1E1E` background, `#00FF66` monospace `Consolas` text) with auto-scroll and a **Clear Log** button.
  - Polls incoming serial messages every `50 ms` and tags output by source:
    - `[SYSTEM]` — Connection / disconnection events
    - `[TX] >` — Outgoing commands
    - `[RX]` — Incoming device logs

---

## Supported Serial Commands

All commands are sent as UTF-8 text terminated with `\n`:

| Action / Control | Command Sent | Example |
| --- | --- | --- |
| Read ABC | `READ ABC` | `READ ABC` |
| Read Coder | `CODER READ` | `CODER READ` |
| Set GPIO High / Low | `GPIO <pin> <0\|1>` | `GPIO 13 1` |
| Set PWM Duty (0–255) | `PWM <value>` | `PWM 128` |
| Direct Command Line | `<raw text>` | Any custom device command |

---

## Requirements & Running

- **Python 3** (with standard library `tkinter`)
- **pyserial**:
  ```bash
  pip install pyserial
  ```
- **Run the application**:
  ```bash
  python main.py
  ```

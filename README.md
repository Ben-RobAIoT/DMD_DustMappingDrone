# Dust Mapping Drone (`DMD_DustMappingDrone`)

An embedded Linux C application for UAV-based fine particulate matter (PM2.5) monitoring and spatial air quality mapping (originally built for Ho Chi Minh City). Running on an onboard companion computer (**Raspberry Pi** or **BeagleBone Black**), the application reads PM2.5 readings from a **PMS7003** sensor, extracts GPS coordinates and velocity from a **Pixhawk** flight controller via **MAVLink v2**, detects stable drone hovering, and streams JSON telemetry over **4G LTE (A7680C SIM module)** via **MQTT** (default) or **HTTP**.

---

## Key Features

- **PM2.5 & AQI Monitoring (`src/dust_sensor/`):**
  - Reads 32-byte data frames from the **PMS7003** laser dust sensor over UART (9600 bps).
  - Extracts PM2.5 concentration and computes the corresponding **Air Quality Index (AQI)** across 6 standard breakpoint levels (`0–500`).
- **Pixhawk MAVLink v2 GPS & Hover Detection (`src/gps/`):**
  - Parses MAVLink v2 messages from Pixhawk over UART (57600 bps) using the bundled `ext/mavlink/c_library_v2` headers.
  - Validates GPS quality via `GPS_RAW_INT` (`fix_type >= 2` and `satellites_visible >= 5`) and reads `lat`, `lon`, `relative_alt`, `vx`, `vy` from `GLOBAL_POSITION_INT`.
  - **Hover-gated sampling:** Only pushes telemetry when horizontal speed is below `HOVER_SPEED_THRESHOLD_CM_S` (`20.0 cm/s`) continuously for `HOVER_TIME_REQUIRED_SEC` (`4 s`) to ensure accurate point measurements.
- **4G LTE Telemetry with Two-Layer FSM (`src/sim/`, `src/fsm/`, `src/transport/`):**
  - Drives the **A7680C** 4G LTE module using AT commands under a two-layer Finite State Machine (`FSM_LAYER_SIM` → `FSM_LAYER_TRANSPORT`) with automatic reset and recovery.
  - Supports **MQTT** (default, QoS 1) and **HTTP** (`application/json`).
- **Multithreaded POSIX Architecture (`src/device_setup.c`, `sys/`):**
  - Concurrent worker threads (`updateDustDataTask`, `updateGPSTask`, `dataHandlerTask`, `send2WebTask`) synchronized with POSIX semaphores, mutexes, and condition variables.
  - Uses an 8 KB ring buffer (`RING_BUFFER_SIZE = 8192`) to decouple sensor aggregation from cellular transmission.
- **Dual-Board Support & Auto-Start Service (`scripts/`):**
  - Supports both **Raspberry Pi** (`RPI`) and **BeagleBone Black** (`BBB`).
  - Includes a `systemd` unit (`scripts/drone.service`) and installer (`scripts/setup_service.sh`) for automatic boot startup.

---

## Hardware Requirements & Wiring

### Required Hardware
- **Companion Computer:** Raspberry Pi (default) or BeagleBone Black running Linux
- **Dust Sensor:** Plantower PMS7003
- **Flight Controller:** Pixhawk (streaming MAVLink telemetry on `TELEM` port)
- **Cellular Module:** SIMCom A7680C 4G LTE module
- **Power & Interfaces:** LM2596 5V step-down regulator (for SIM module), USB-to-UART adapters (for Raspberry Pi USB serial connections)

### Hardware Setup Guides & Pinouts
- Raspberry Pi UART & wiring guide: [`doc/RPi_UART_Guide.md`](doc/RPi_UART_Guide.md)
- Raspberry Pi pinout diagram: [`doc/Raspberry-Pi-Pinout.jpg`](doc/Raspberry-Pi-Pinout.jpg)
- BeagleBone Black UART guide: [`doc/BBB_UART_Guide.md`](doc/BBB_UART_Guide.md)
- BeagleBone Black pinout diagram: [`doc/Beaglebone-Black-Pinout.jpg`](doc/Beaglebone-Black-Pinout.jpg)

---

## Project Structure

```text
DMD_DustMappingDrone/
├── doc/                        # UART guides, pinout diagrams, runtime logs
├── ext/mavlink/c_library_v2/   # Bundled MAVLink v2 C headers
├── scripts/
│   ├── drone.service           # systemd service template
│   └── setup_service.sh        # Automated systemd service installer
├── src/
│   ├── main.c                  # Entry point & thread lifecycle management
│   ├── device_setup.c/.h       # Board macros, module toggles, thread & task setup
│   ├── drivers/uart.c/.h       # Linux termios UART driver & device path mappings
│   ├── dust_sensor/            # PMS7003 parser & AQI calculation
│   ├── fsm/                    # Two-layer FSM (SIM layer + MQTT/HTTP transport)
│   ├── gps/                    # MAVLink v2 GPS parser & hover detection
│   ├── sim/                    # A7680C AT command engine & SIM FSM
│   └── transport/              # MQTT/HTTP handlers & transport_config_template.h
├── sys/                        # JSON formatter, ring buffer, logging macros
├── Makefile                    # Build, run, clean, and systemd install targets
└── LICENSE                     # MIT License
```

---

## Getting Started

### Prerequisites
- Linux environment (Raspberry Pi OS / Ubuntu / Debian on BeagleBone Black)
- `gcc`, `make`, and POSIX threads (`pthread`)

### 1. Clone the Repository
```bash
git clone https://github.com/Ben-RobAIoT/DMD_DustMappingDrone.git
cd DMD_DustMappingDrone
```

### 2. Configure Transport Credentials (Required Before Building)
`src/transport/transport_config.h` is excluded via `.gitignore` so sensitive broker/server credentials are never committed. Create it from the provided template before compiling:

```bash
cp src/transport/transport_config_template.h src/transport/transport_config.h
```

Edit `src/transport/transport_config.h` with your MQTT broker or HTTP endpoint details:
```c
/* =====    MQTT    ===== */
#define     MQTT_CLIENT_ID      "ENTER_CLIENT_ID"
#define     MQTT_USERNAME       "ENTER_USERNAME"
#define     MQTT_PASSWORD       "ENTER_PASSWORD"
#define     MQTT_SERVER_ADDR    "tcp://your_server:1883"
#define     MQTT_PUB_TOPIC      "your/pub/topic"
#define     MQTT_SUB_TOPIC      "your/sub/topic"

/* ===== HTTP ===== */
#define     HTTP_SERVER_URL     "http://your_server.com/api"
#define     HTTP_ACCEPT_TYPE    "application/json"
#define     HTTP_CONTENT_TYPE   "application/json"
```

### 3. Configure Target Board, Modules & UART Paths
- **Board & Module Toggles (`src/device_setup.h`):**
  ```c
  /* modules ON/OFF for testing */
  #define DUST_SENSOR_ENABLE  1
  #define GPS_ENABLE          1
  #define SIM_ENALBE          1

  /* select board */
  #define BBB                 0
  #define RPI                 1
  ```
- **UART Device Paths (`src/drivers/uart.h`):**
  - **Raspberry Pi (`RPI == 1`):** `UART0_FILE_PATH` (`/dev/ttyAMA0` for SIM), `USB0_FILE_PATH` (`/dev/ttyUSB0` for PMS7003), `USB1_FILE_PATH` (`/dev/ttyUSB1` for Pixhawk). Update `/dev/ttyAMA0` to `/dev/serial0` if required by your OS.
  - **BeagleBone Black (`BBB == 1`):** `UART1_FILE_PATH` (`/dev/ttyS1` for PMS7003), `UART2_FILE_PATH` (`/dev/ttyS2` for Pixhawk), `UART5_FILE_PATH` (`/dev/ttyS5` for SIM).
- **Transport Protocol (`src/fsm/fsm.c`):**
  - Set `ctx.transType` in `fsm_context_init()` to `TRANSPORT_MQTT` (default) or `TRANSPORT_HTTP`.

### 4. Build and Run
Compile the application (`build/bin/app`):
```bash
make
```

Run the application:
```bash
make run
```

Clean build artifacts:
```bash
make clean
```

### 5. Install as a Background Systemd Service
Build and register `drone.service` to run automatically at boot:
```bash
make install-service
```

Manage the service with `systemctl` / `journalctl`:
```bash
systemctl status drone.service
journalctl -u drone.service -f
sudo systemctl stop drone.service
```

---

## JSON Telemetry Payload

Each measurement queued into the ring buffer (`sys/json.c`) is formatted as:

```json
{
  "lat": 10.731800,
  "lng": 106.698100,
  "alt": 10.000000,
  "pm2_5": 18,
  "aqi": 63.457081
}
```

---

## License

This project is licensed under the MIT License — see the [`LICENSE`](LICENSE) file for details.

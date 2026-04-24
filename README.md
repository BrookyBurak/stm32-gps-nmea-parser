# STM32 GPS NMEA Parser (LwGPS)

Interrupt-driven GPS NMEA sentence parser on STM32F411RE (Nucleo-64) using the [LwGPS](https://github.com/MaJerle/lwgps) library. Receives serial data from a GPS module, parses standard NMEA sentences, and exposes position, speed, altitude, and bearing data through a clean struct-based API.

---

## Hardware

| Component | Details |
|-----------|---------|
| MCU | STM32F411RE (Nucleo-64) |
| GPS Module | NEO-6M (or any NMEA-compatible module) |
| Interface | USART2 @ 9600 baud |

---

## Wiring

![Wiring Diagram](docs/wiring.svg)

| GPS Module Pin | STM32F411RE Pin | Function |
|---------------|-----------------|----------|
| VCC | 3.3V or 5V | Power (check module spec) |
| GND | GND | Ground |
| TX | PA3 (USART2_RX) | GPS → MCU data |
| RX | PA2 (USART2_TX) | MCU → GPS (optional) |

> The GPS module continuously transmits NMEA sentences at 9600 baud without any configuration. The RX line is only needed if you want to send NMEA commands (e.g. change the update rate via `$PUBX`).

---

## How It Works

```
GPS Module TX  ──UART interrupt──►  rx_buffer[]  ──lwgps_process()──►  gps struct
```

1. `HAL_UART_Receive_IT()` receives one byte at a time into `rx_data`
2. `HAL_UART_RxCpltCallback()` buffers bytes until a newline (`\n`) signals end of sentence
3. `lwgps_process()` parses the complete NMEA sentence
4. Parsed data is available in the `gps` struct

---

## Reading GPS Data

After `lwgps_init(&gps)` and receiving a valid fix:

```c
gps.latitude          // decimal degrees (e.g. 41.015137)
gps.longitude         // decimal degrees (e.g. 28.979530)
gps.altitude          // meters above sea level
gps.speed             // speed over ground, knots
gps.course            // course over ground, degrees
gps.satellites_in_use // number of satellites used for fix
gps.fix               // 0 = no fix, 1 = GPS fix, 2 = DGPS fix
```

### Distance and Bearing Between Two Points

```c
lwgps_float_t distance, bearing;

lwgps_distance_bearing(
    lat_start, lon_start,   // origin coordinates
    lat_end,   lon_end,     // destination coordinates
    &distance,              // result: metres
    &bearing                // result: degrees (0–360, clockwise from north)
);
```

---

## Project Structure

```
memo_gps_test/
├── Core/
│   ├── Inc/
│   └── Src/
│       ├── main.c          ← UART callback + parser integration
│       └── lwgps/
│           ├── lwgps.c     ← LwGPS parser implementation
│           ├── lwgps.h     ← Public API
│           └── lwgps_opt.h ← Configuration options
├── Drivers/                ← STM32 HAL
├── memo_gps_test.ioc       ← STM32CubeMX config
└── docs/
    └── wiring.svg
```

---

## Getting Started

1. Connect the GPS module as shown in the wiring table
2. Open the project in **STM32CubeIDE**
3. Build and flash to the Nucleo-64
4. Run in debug mode and inspect the `gps` struct in the watch window
5. Wait **30–60 seconds** for the GPS to acquire a fix (the blue LED on a NEO-6M blinks at 1 Hz when locked)

---

## Software Requirements

- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
- [LwGPS v2.x](https://github.com/MaJerle/lwgps) (source included under `Core/Src/lwgps/`)
- STM32 HAL (included in `Drivers/`)

---

## References

- [LwGPS Documentation](https://docs.majerle.eu/projects/lwgps/)
- [u-blox NEO-6M Datasheet](https://content.u-blox.com/sites/default/files/products/documents/NEO-6_DataSheet_(GPS.G6-HW-09005).pdf)
- [STM32F411 Nucleo-64 User Manual (UM1724)](https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf)

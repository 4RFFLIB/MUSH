<div align="center">
    <img src="./docs/img/MUSH_Logo.png" width="50%" />
</div>

----

<div align="center">
    <h3>Support My Work on Ko-fi</h3>
    <p>If you find my projects helpful, consider leaving a tip to help keep them alive and growing!</p>
    <a href="https://ko-fi.com/mushfw/goal?g=0">
        <img src="./docs/img/support_me_on_kofi.png" alt="Ko-fi Banner" height="40" />
    </a>
</div>

----

# MUSH

> **One firmware. Every stage of embedded development.**

MUSH is an open-source embedded software architecture that enables the
same firmware project to run across multiple execution environments:

-   **MCU** --- Production deployment
-   **Ubuntu** --- Native development and debugging
-   **SITL** (Software-in-the-Loop) --- Virtual hardware validation
-   **HIL** (Hardware-in-the-Loop) --- Integration with real hardware

Instead of writing firmware specifically for a microcontroller, MUSH
encourages developers to build portable embedded applications that can
be developed, tested, and validated long before the target hardware is
ready.

------------------------------------------------------------------------

## Vision

Embedded development should not depend on hardware availability.

MUSH provides a common project structure and platform abstraction that
allows firmware to move seamlessly through the entire development
lifecycle:

``` text
Develop
    │
    ▼
Ubuntu
    │
    ▼
SITL
    │
    ▼
HIL
    │
    ▼
MCU
```

**Write once. Validate everywhere.**

------------------------------------------------------------------------

## Goals

-   Portable embedded application architecture
-   Cross-platform builds using CMake
-   Clear separation between application and hardware
-   Platform abstraction for MCU and Ubuntu
-   Support native execution, SITL, HIL, and production firmware
-   Modular and testable codebase

------------------------------------------------------------------------

## Architecture

``` text
Application
│
├── Business Logic
├── Algorithms
├── State Machines
└── Services
        │
        ▼
MUSH API
│
├── Timer
├── Logger
├── GPIO
├── UART
├── SPI
├── I²C
├── CAN
├── Schedular (optional)
├── Thread (optional)
└── Queue (optional)
        │
        ▼
Execution Layer
│
├── Bare Metal
└── FreeRTOS

Hardware Layer

        │
        ├──────────────┐
        ▼              ▼
    Ubuntu          STM32
```

The application layer contains no platform-specific code and can be
compiled for both Ubuntu and the target MCU.

------------------------------------------------------------------------

## Project Structure

``` text
mush/
├── app/            # Application layer
├── platform/       # Platform implementations
│   ├── linux/
│   └── stm32/
├── mcal/           # Hardware drivers
├── sensors/        # Sensors
├── services/       # Logger, Event Bus, Configuration
├── os/             # Thread, Queue, Mutex abstractions
├── tests/          # Unit tests
├── examples/       # Example projects
├── docs/           # Documentation
└── CMakeLists.txt
```

------------------------------------------------------------------------

## Design Principles

-   Platform-independent application code
-   Composition over tight coupling
-   Small and reusable modules
-   Hardware abstraction without sacrificing performance
-   Test-first development where practical
-   Simulation and real hardware should share the same application code

------------------------------------------------------------------------

## Relationship with Virtual Embedded Lab

MUSH is the portable firmware architecture.

The **Virtual Embedded Lab (VELab)** is the environment that runs and
validates MUSH projects.

``` text
                  Virtual Embedded Lab
                     │              │
   Ubuntu            │              │
      │              │              │
      │             SITL           HIL
      │              │              │
      └──────────────┼──────────────┘
                     ▼
                 MUSH Firmware
                     │
                     ▼
                    MCU
```
| Mode       | Execution                              |
| ---------- | -------------------------------------- |
| **MCU**    | MUSH + MCU                             |
| **Ubuntu** | Ubuntu + MUSH                          |
| **SITL**   | VELab / Simulator + MUSH               |
| **HIL**    | VELab / Simulator + MUSH + MCU         |


------------------------------------------------------------------------

## Roadmap


------------------------------------------------------------------------

## Contributing

MUSH is an open-source project focused on building a modern, portable
embedded software architecture.

Contributions are welcome through discussions, issues, documentation
improvements, examples, bug fixes, and pull requests.

------------------------------------------------------------------------

## License

This project is released under the MIT License.
# Hi, I'm Varsha

Embedded and IoT software engineer with 8 years of experience building C/C++ connectivity middleware, RTOS-based platform libraries, wireless developer tools, and smart-home integrations for Cypress / Infineon products.

I have worked across Wi-Fi and BLE connectivity, FreeRTOS-based platforms, PSoC 6, WICED, AnyCloud, Mbed OS, ModusToolbox, Secure Sockets over LwIP, mDNS, HTTP client/server flows, MQTT, SoftAP onboarding, mbedTLS upgrades, HomeKit IP/PAL integration, and multi-core connectivity middleware.

## What I build

- Connectivity middleware and reusable platform APIs for constrained embedded systems
- Wi-Fi and BLE integration layers across Cypress / Infineon device platforms
- RTOS-based networking libraries using FreeRTOS, LwIP, mbedTLS, WHD, and ModusToolbox components
- Multi-core IPC request/response abstractions for virtualized connectivity APIs
- Developer-facing tools, test automation, validation support, and release-quality documentation

## Highlighted work

### Virtual Connectivity Manager

[`virtual-connectivity-manager`](https://github.com/varshabg/virtual-connectivity-manager) is a C library for virtualizing connectivity middleware across multiple cores. It uses IPC so APIs running on a primary connectivity core can be accessed from a secondary core while hiding IPC details from application code and middleware libraries.

The public implementation includes virtual API support for Wi-Fi Connection Manager and MQTT flows, with queue-based request/response handling, asynchronous event callback routing, PSoC 62S2 / PSoC Edge support notes, release documentation, and generated API documentation.

## Public Infineon codebases aligned with my experience

These repositories map closely to the product areas I worked in at Cypress / Infineon:

- [`Infineon/wifi-connection-manager`](https://github.com/Infineon/wifi-connection-manager) - Wi-Fi connection lifecycle APIs for Cypress platforms with Wi-Fi connectivity.
- [`Infineon/wifi-core-freertos-lwip-mbedtls`](https://github.com/Infineon/wifi-core-freertos-lwip-mbedtls) - FreeRTOS, LwIP, mbedTLS, WHD, WCM, secure sockets, and connectivity utilities bundled for Wi-Fi support.
- [`Infineon/wifi-host-driver`](https://github.com/Infineon/wifi-host-driver) - Embedded Wi-Fi Host Driver APIs for Cypress WLAN chips.
- [`Infineon/wifi-mw-core`](https://github.com/Infineon/wifi-mw-core) - Core Wi-Fi middleware components used by ModusToolbox Wi-Fi examples.
- [`Infineon/bless`](https://github.com/Infineon/bless) - PSoC 6 BLE middleware and Bluetooth LE protocol stack APIs.
- [`Infineon/mtb-example-btstack-freertos-wifi-onboarding`](https://github.com/Infineon/mtb-example-btstack-freertos-wifi-onboarding) - Wi-Fi onboarding with BLE on FreeRTOS.

## Technical focus

`C` `C++` `FreeRTOS` `LwIP` `mbedTLS` `WHD` `Wi-Fi` `BLE` `MQTT` `HTTP` `mDNS` `SoftAP` `HomeKit` `PSoC 6` `ModusToolbox` `AnyCloud` `WICED` `Mbed OS` `IPC` `embedded networking` `test automation`

## Engineering strengths

- API and library design for maintainable embedded middleware
- Cross-functional design reviews, code reviews, validation strategy, and release support
- Debugging across RTOS, network, TLS/crypto, flash, file-system, and platform-integration layers
- Mentoring, onboarding documentation, stakeholder demos, and internal technical training

Currently based in Toronto and returning to embedded software roles after a planned family-health and relocation career pause.

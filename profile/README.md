# NaBrIks

> **Language:** English | [Русский](README.ru.md)

Bluetooth, Wi-Fi, embedded web server, LVGL UI runtime, and desktop/device applications for ESP32, RP2350, and .NET.

## Embedded & Hybrid Libraries

| Preview | Project | Description |
| --- | --- | --- |
| <a href="https://github.com/NaBrIks/NaWServer/blob/main/docs/images/nawserver-capabilities.png"><img src="https://raw.githubusercontent.com/NaBrIks/NaWServer/main/docs/images/nawserver-capabilities.png" width="112" alt="NaWServer capabilities diagram"></a> | [**NaWServer**](https://github.com/NaBrIks/NaWServer) | Portable embedded web server supporting HTTP, WebSocket, SSE, and MCP transport for ESP32, Pico 2 W, Windows, and Linux. |
| <a href="https://github.com/NaBrIks/NaCBORUIforLVGL/blob/main/docs/images/readme-s3-cockpit.png"><img src="https://raw.githubusercontent.com/NaBrIks/NaCBORUIforLVGL/main/docs/images/readme-s3-cockpit.png" width="112" alt="NaCBORUIforLVGL demo screen"></a> | [**NaCBORUIforLVGL**](https://github.com/NaBrIks/NaCBORUIforLVGL) | UI contracts, codecs, and LVGL runtime where screens, styles, and data bindings are encoded in CBOR. |
| <a href="https://github.com/NaBrIks/NaBTools/blob/main/docs/images/semaps-architecture.png"><img src="https://raw.githubusercontent.com/NaBrIks/NaBTools/main/docs/images/semaps-architecture.png" width="112" alt="NaBTools Bluetooth architecture"></a> | [**NaBTools**](https://github.com/NaBrIks/NaBTools) | Bluetooth/BLE library for ESP32 with scanning, packet decoding, device modules, and diagnostic tools. |
| | [**NaWFstore**](https://github.com/NaBrIks/NaWFstore) | Wi-Fi profile manager for ESP-IDF storing prioritized network profiles in NVS with automatic fallback and recovery. |
| | [**NaTagBus**](https://github.com/NaBrIks/NaTagBus) | Hybrid tag bus protocol (`.NET 11` NuGet + zero-allocation `C++17` for ESP-IDF, CMake, and RP2350 Pico 2 W). |

## Web & .NET Libraries

| Preview | Project | Description |
| --- | --- | --- |
| <a href="https://github.com/NaBrIks/NaWebUI/blob/main/docs/images/overview.png"><img src="https://raw.githubusercontent.com/NaBrIks/NaWebUI/main/docs/images/overview.png" width="112" alt="NaWebUI gallery overview"></a> | [**NaWebUI**](https://github.com/NaBrIks/NaWebUI) | Compact high-density industrial UI component library for .NET 11 Blazor Interactive Server and standalone zero-dependency HTML/CSS/ESM. |

## Applications & Tooling

| Preview | Project | Description |
| --- | --- | --- |
| | [**NaFlexDeck**](https://github.com/NaBrIks/NaFlexDeck) | Universal ESP32-S3 touch control deck with a `.NET` host agent and plugins for `NaCBORUIDesigner` and `NaSeqMen`. |
| <a href="https://github.com/NaBrIks/NaSeqMen/blob/main/docs/images/preview.jpg"><img src="https://raw.githubusercontent.com/NaBrIks/NaSeqMen/main/docs/images/preview.jpg" width="112" alt="NaSeqMen visual graph router"></a> | [**NaSeqMen**](https://github.com/NaBrIks/NaSeqMen) | Universal `.NET 11` visual graph router connecting input events, values, actions, plugins, and the `NaTagBus` bus. |
| | [**NaDash**](https://github.com/NaBrIks/NaDash) | Automotive and motorcycle ESP32 telemetry dashboard displaying BLE TPMS tire pressure and temperature on LVGL and web UI. |
| | [**NaCBORUIDesigner**](https://github.com/NaBrIks/NaCBORUIDesigner) | Visual and AI-assisted UI studio for `NaCBORUIforLVGL` built with .NET 11 MAUI (Windows / Android) and a plugin SDK. |
| <a href="https://github.com/NaBrIks/NaBootloader/blob/main/docs/images/nabootloader-cover.webp"><img src="https://raw.githubusercontent.com/NaBrIks/NaBootloader/main/docs/images/nabootloader-cover.webp" width="112" alt="NaBootloader service firmware"></a> | [**NaBootloader**](https://github.com/NaBrIks/NaBootloader) | Standalone service firmware for application recovery, network OTA updates, flash partitioning, and LittleFS file management on ESP32-S3 and RP2350 Pico 2 W. |

## Engineering Standards

| Preview | Project | Description |
| --- | --- | --- |
| <a href="https://github.com/NaBrIks/NaDevLaw/blob/main/docs/images/nadevlaw-cover.jpg"><img src="https://raw.githubusercontent.com/NaBrIks/NaDevLaw/main/docs/images/nadevlaw-cover.jpg" width="112" alt="NaDevLaw engineering constitution vs Quick & Dirty"></a> | [**NaDevLaw**](https://github.com/NaBrIks/NaDevLaw) | Universal engineering constitution, invariants, and mechanical guards for developers and AI agents (primary text maintained in Russian). |
| <a href="https://github.com/NaBrIks/NaDevLaw.Editor/blob/main/docs/images/nadevlaw-editor-cover.jpg"><img src="https://raw.githubusercontent.com/NaBrIks/NaDevLaw.Editor/main/docs/images/nadevlaw-editor-cover.jpg" width="112" alt="NaDevLaw.Editor scholar robot"></a> | [**NaDevLaw.Editor**](https://github.com/NaBrIks/NaDevLaw.Editor) | Flat-file `.NET 11` Blazor Server editor for `NaDevLaw` constitution rules and mechanical guards (built on `NaWebUI`). |

## Architecture & Dependencies

![NaBrIks Ecosystem Dependencies](./images/ecosystem-dependencies.svg)

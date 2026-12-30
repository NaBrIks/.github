# NaBrIks

> **Язык:** [English](README.md) | Русский

Bluetooth, Wi-Fi, веб-сервер, интерфейсы для встраиваемых устройств и прикладные проекты для ESP32, RP2350 и .NET.

## Встраиваемые и гибридные библиотеки

| Иллюстрация | Проект | Назначение |
| --- | --- | --- |
| <a href="https://github.com/NaBrIks/NaWServer/blob/main/docs/images/nawserver-capabilities.png"><img src="https://raw.githubusercontent.com/NaBrIks/NaWServer/main/docs/images/nawserver-capabilities.png" width="112" alt="Схема возможностей NaWServer"></a> | [**NaWServer**](https://github.com/NaBrIks/NaWServer) | Переносимый веб-сервер с HTTP, WebSocket и SSE для ESP32, Pico 2 W, Windows и Linux. |
| <a href="https://github.com/NaBrIks/NaCBORUIforLVGL/blob/main/docs/images/readme-s3-cockpit.png"><img src="https://raw.githubusercontent.com/NaBrIks/NaCBORUIforLVGL/main/docs/images/readme-s3-cockpit.png" width="112" alt="Демонстрационный экран NaCBORUIforLVGL"></a> | [**NaCBORUIforLVGL**](https://github.com/NaBrIks/NaCBORUIforLVGL) | Контракты, редактор и среда выполнения интерфейсов LVGL. Экраны, стили и привязки к данным описываются в CBOR. |
| <a href="https://github.com/NaBrIks/NaBTools/blob/main/docs/images/semaps-architecture.png"><img src="https://raw.githubusercontent.com/NaBrIks/NaBTools/main/docs/images/semaps-architecture.png" width="112" alt="Архитектура Bluetooth-библиотеки NaBTools"></a> | [**NaBTools**](https://github.com/NaBrIks/NaBTools) | Библиотека для Bluetooth на ESP32. Сканирование BLE, разбор пакетов, модули устройств и инструменты исследования. |
| | [**NaWFstore**](https://github.com/NaBrIks/NaWFstore) | Библиотека управления Wi-Fi для ESP-IDF. Хранит профили сетей в NVS, выбирает сеть по приоритету и восстанавливает соединение. |
| | [**NaTagBus**](https://github.com/NaBrIks/NaTagBus) | Гибридный протокол шины тэгов (`.NET 11` NuGet + безаллокационный `C++17` для ESP-IDF, CMake и RP2350 Pico 2 W). |

## Веб- и .NET-библиотеки

| Иллюстрация | Проект | Назначение |
| --- | --- | --- |
| <a href="https://github.com/NaBrIks/NaWebUI/blob/main/docs/images/overview.png"><img src="https://raw.githubusercontent.com/NaBrIks/NaWebUI/main/docs/images/overview.png" width="112" alt="Обзор галереи NaWebUI"></a> | [**NaWebUI**](https://github.com/NaBrIks/NaWebUI) | Компактная библиотека индустриальных UI-компонентов для `.NET 11` Blazor Interactive Server и автономного HTML/CSS/ESM без внешних зависимостей. |

## Прикладные программы и сервисы

| Иллюстрация | Проект | Назначение |
| --- | --- | --- |
| | [**NaFlexDeck**](https://github.com/NaBrIks/NaFlexDeck) | Универсальный сенсорный пульт на ESP32-S3 с `.NET`-агентом и плагинами для `NaCBORUIDesigner` и `NaSeqMen`. |
| <a href="https://github.com/NaBrIks/NaSeqMen/blob/main/docs/images/preview.jpg"><img src="https://raw.githubusercontent.com/NaBrIks/NaSeqMen/main/docs/images/preview.jpg" width="112" alt="Визуальный редактор связей NaSeqMen"></a> | [**NaSeqMen**](https://github.com/NaBrIks/NaSeqMen) | Универсальный графовый коммутатор событий, значений и действий на `.NET 11` с плагинами и шиной `NaTagBus`. |
| | [**NaDash**](https://github.com/NaBrIks/NaDash) | Бортовая панель на ESP32 для авто и мото. Показывает давление и температуру шин с BLE-датчиков на дисплее и в браузере. |
| | [**NaCBORUIDesigner**](https://github.com/NaBrIks/NaCBORUIDesigner) | Визуальный и ИИ-редактор интерфейсов `NaCBORUIforLVGL` на .NET 11 MAUI (Windows / Android) с плагинной архитектурой. |
| <a href="https://github.com/NaBrIks/NaBootloader/blob/main/docs/images/nabootloader-cover.webp"><img src="https://raw.githubusercontent.com/NaBrIks/NaBootloader/main/docs/images/nabootloader-cover.webp" width="112" alt="Сервисный загрузчик NaBootloader"></a> | [**NaBootloader**](https://github.com/NaBrIks/NaBootloader) | Сервисный загрузчик и контур восстановления прошивки, разделов Flash и файлов для ESP32-S3 и RP2350 Pico 2 W. |

## Инженерные стандарты

| Иллюстрация | Проект | Назначение |
| --- | --- | --- |
| <a href="https://github.com/NaBrIks/NaDevLaw/blob/main/docs/images/nadevlaw-cover.jpg"><img src="https://raw.githubusercontent.com/NaBrIks/NaDevLaw/main/docs/images/nadevlaw-cover.jpg" width="112" alt="NaDevLaw: инженерная конституция против Quick & Dirty"></a> | [**NaDevLaw**](https://github.com/NaBrIks/NaDevLaw) | Универсальная инженерная конституция, инварианты и механические проверки для разработчиков и ИИ-агентов (основной текст ведётся на русском). |
| <a href="https://github.com/NaBrIks/NaDevLaw.Editor/blob/main/docs/images/nadevlaw-editor-cover.jpg"><img src="https://raw.githubusercontent.com/NaBrIks/NaDevLaw.Editor/main/docs/images/nadevlaw-editor-cover.jpg" width="112" alt="NaDevLaw.Editor: робот-законодатель"></a> | [**NaDevLaw.Editor**](https://github.com/NaBrIks/NaDevLaw.Editor) | Лёгкий локальный редактор правил и механических проверок `NaDevLaw` поверх исходных Markdown-файлов на `.NET 11` Blazor Server и `NaWebUI`. |

## Архитектура и зависимости

![Карта зависимостей экосистемы NaBrIks](./images/ecosystem-dependencies.ru.svg)

# NaBrIks

Bluetooth, Wi-Fi, веб-сервер, интерфейсы для встраиваемых устройств и прикладные проекты для ESP32 и Windows.

## Библиотеки

| Иллюстрация | Проект | Назначение |
| --- | --- | --- |
| <a href="https://github.com/NaBrIks/NaWServer/blob/main/docs/images/nawserver-capabilities.png"><img src="https://raw.githubusercontent.com/NaBrIks/NaWServer/main/docs/images/nawserver-capabilities.png" width="112" alt="Схема возможностей NaWServer"></a> | [**NaWServer**](https://github.com/NaBrIks/NaWServer) | Переносимый веб-сервер с HTTP, WebSocket и SSE для ESP32, Pico 2 W, Windows и Linux. |
| <a href="https://github.com/NaBrIks/NaCBORUIforLVGL/blob/master/docs/images/readme-s3-cockpit.png"><img src="https://raw.githubusercontent.com/NaBrIks/NaCBORUIforLVGL/master/docs/images/readme-s3-cockpit.png" width="112" alt="Демонстрационный экран NaCBORUIforLVGL"></a> | [**NaCBORUIforLVGL**](https://github.com/NaBrIks/NaCBORUIforLVGL) | Редактор и среда выполнения интерфейсов LVGL. Экраны, стили и привязки к данным описываются в CBOR. |
| <a href="https://github.com/NaBrIks/NaBTools/blob/main/docs/images/semaps-architecture.png"><img src="https://raw.githubusercontent.com/NaBrIks/NaBTools/main/docs/images/semaps-architecture.png" width="112" alt="Архитектура Bluetooth-библиотеки NaBTools"></a> | [**NaBTools**](https://github.com/NaBrIks/NaBTools) | Библиотека для Bluetooth на ESP32. Сканирование BLE, разбор пакетов, модули устройств и инструменты исследования. |
| | [**NaWFstore**](https://github.com/NaBrIks/NaWFstore) | Библиотека управления Wi-Fi для ESP-IDF. Хранит профили сетей в NVS, выбирает сеть по приоритету и восстанавливает соединение. |
| | [**NaTagBus**](https://github.com/NaBrIks/NaTagBus) | Гибридный протокол шины тэгов (`.NET 11` NuGet + безаллокационный `C++17` для ESP-IDF, CMake и RP2350 Pico 2 W). |

## Прикладные программы

| Иллюстрация | Проект | Назначение |
| --- | --- | --- |
| | [**NaFlexDeck**](https://github.com/NaBrIks/NaFlexDeck) | Сенсорный пульт на ESP32-S3 для управления OBS Studio и запуска команд через .NET-агент. |
| <a href="https://github.com/NaBrIks/NaSeqMen/blob/main/docs/images/preview.jpg"><img src="https://raw.githubusercontent.com/NaBrIks/NaSeqMen/main/docs/images/preview.jpg" width="112" alt="Визуальный редактор связей NaSeqMen"></a> | [**NaSeqMen**](https://github.com/NaBrIks/NaSeqMen) | Визуальный редактор связей между устройствами ввода, горячими клавишами, OBS Studio и скриптами C#. |
| | [**NaDash**](https://github.com/NaBrIks/NaDash) | Бортовая панель на ESP32 для авто и мото. Показывает давление и температуру шин с BLE-датчиков на дисплее и в браузере. |
| | [**NaCBORUIDesigner**](https://github.com/NaBrIks/NaCBORUIDesigner) | Визуальный и ИИ-редактор интерфейсов `NaCBORUIforLVGL` на .NET 11 MAUI (Windows / Android) с плагинной архитектурой. |

## Архитектура и зависимости

![Карта зависимостей экосистемы NaBrIks](./images/ecosystem-dependencies.ru.svg)

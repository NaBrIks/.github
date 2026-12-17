# Пакеты, зависимости и сборка экосистемы NaBrIks

## 1. Изоляция публичных репозиториев

Любой публичный репозиторий `NaBrIks` обязан собираться при чистом изолированном `git clone` без знания расположения соседних папок на диске автора:
- **Запрещены в Git:** межрепозиторные `<ProjectReference>` (`..\..\..\..\..\SPLA`), выходы за корень репозитория (`../NaWServer`, внешние `EXTRA_COMPONENT_DIRS`), перекрёстные `<Compile Include>` между проектами и вложенные `.gitmodules` на общие библиотеки.
- **.NET:** только `<PackageReference>` с централизованным управлением версиями в `Directory.Packages.props`.
- **ESP-IDF:** только `idf_component.yml` с закреплённым Git URL и ревизией (`version:`).
- **Нативный C/C++ (CMake):** только `FetchContent` с закреплённым репозиторием и тегом/коммитом.

## 2. Локальный NuGet-фид и публикация (`NuGet.org`)

- **GitHub Packages не используется**, так как требует токен с правом `read:packages` даже для публичных пакетов.
- На этапе активной разработки и локальной проверки все NuGet-пакеты собираются в общий локальный каталог **`C:\GitKOE\local\nuget`**.
- Каталог регистрируется один раз в пользовательском `%AppData%\NuGet\NuGet.Config` (строго вне Git-репозиториев):
  ```powershell
  dotnet nuget add source C:\GitKOE\local\nuget --name GitKOE.Local
  ```
  Если в `%AppData%\NuGet\NuGet.Config` включена секция `<packageSourceMapping>`, добавьте туда маппинг для `GitKOE.Local` (`SPLA.*`, `NaCBORUI.*`, `NaSeqMen.*`, `NaTagBus.*`, `NaFlexDeck.*`), иначе NuGet пропустит локальный фид при восстановлении.
- После стабилизации и проверки пакеты публикуются на **`NuGet.org`** — в `.csproj` и `Directory.Packages.props` ничего менять не требуется.

## 3. Скрипт `PackNuGet.ps1` для агентов

Каждый репозиторий, выпускающий NuGet-пакеты (`SPLA`, `NaCBORUIforLVGL`, `NaCBORUIDesigner`, `NaSeqMen`, `NaTagBus`), предоставляет в корне скрипт `PackNuGet.ps1` со стандартным параметром:
```powershell
.\PackNuGet.ps1 [-OutputDir C:\GitKOE\local\nuget] [-Configuration Release]
```
Агент при изменении библиотечного пакета:
1. Повышает версию в `Directory.Build.props` (или `.csproj`).
2. Запускает `.\PackNuGet.ps1` для публикации новой версии в `C:\GitKOE\local\nuget`.
3. Обновляет версию в `Directory.Packages.props` потребляющего репозитория и проверяет его сборку и тесты.

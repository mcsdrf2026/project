# CHANGELOG

Все заметные изменения проекта **Horror Key Game**.
Формат основан на [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/),
версии — [SemVer](https://semver.org/lang/ru/).
Главный артефакт — `HorrorKeyGame.rbxlx` (все скрипты лежат внутри него).

## Как ведётся журнал

- Одна версия = один коммит и пуш в этот репозиторий.
- Разделы внутри версии: `Added` / `Changed` / `Fixed` / `Removed` / **`Откаты`**.
- `Откаты` — обязательный раздел, если что-то отменяли: что именно, почему и в каком скрипте.
- Даты в формате `ГГГГ-ММ-ДД`.
- Незакоммиченные правки копятся в `[Unreleased]`.

---

## [Unreleased]

_(следующие правки пишем сюда, перед релизом переносим в новую версию)_

---

## [0.5.0] — 2026-12-07

Тема: **атмосферный хоррор-дом (мягкий апгрейд текущего места, игровая логика сохранена)**.

### Added — планировка, ловушка
- `Wall_Trap_A` (1×12×12, X = −14, Z −25…−13) — узкий проход **4 studs** из прихожей в тупик.
- `Prop_FakeDoor` (6×10×0.6, WoodPlanks) — фальшивая «выходная» дверь в тупике.
- 3 надписи на стенах (`SurfaceGui` + `TextLabel`): «ОН ЗДЕСЬ», «ВЫХОД ЕСТЬ», «НЕ ОТКРЫВАЙ».

### Added — детали (24 объекта)
Коробки ×3, настенные часы, треснувшее зеркало, упавший стул (2 части), книги ×3,
матрас, разбитая посуда ×4, трубы ×2, лужи ×2 (Glass, `Transparency = 0.35`),
плюшевый мишка (2 части), шкаф с отъезжающей дверцей.

### Added — звук (7 объектов)
- `SoundService.Ambient_Wind` — фон, `Looped`, `Volume 0.25`.
- `House.Floor → FloorCreak` (+ скрипт: случайный скрип каждые 8–25 с, `RollOff 4/40`).
- `Prop_Puddle_1 → Water_Drip` (`rbxasset://sounds/impact_water.mp3`) + скрипт капель.
- `Prop_FakeDoor → Whisper` (`Looped`, `Volume 0.35`, `RollOffMaxDistance 12`).
- `Prop_Closet → ScareSound`, `Scare_Mirror → ScareSound` (`uuhhh.mp3`, speed 0.7 / 1.3).
- `ServerScriptService → Ambient`: включает все зацикленные звуки + `AmbientReverb = Cave`.

### Added — скримеры
- `Scare_Mirror` — невидимый Part перед зеркалом в прихожей (`Touched`, один раз).
- `Prop_ClosetDoor` — `ProximityPrompt` «Открыть»: дверца отъезжает, через 0.3 с — звук.
- Старый `ScreamTrigger` в коридоре (телепорт в начало) сохранён.

### Changed
- `Lighting` → ночь: `TimeOfDay 22:30:00`, `Brightness 0.4`, `Ambient 25,25,30`,
  `OutdoorAmbient 15,15,20`, `FogEnd 70`, `FogStart 10`, `FogColor 12,14,18`,
  `ExposureCompensation −0.2`, `EnvironmentDiffuse/SpecularScale 0.2`.
- Материалы: стены прихожей (`Wall_West*`, `Wall_Hall*`) → `WoodPlanks` (105,90,75),
  остальные стены → `Concrete` (95,92,88), пол → `WoodPlanks` (85,70,55),
  потолок → `Concrete` (70,68,65); земля затемнена (55,65,50), деревья тоже.
- Лампы: `Material = Neon`, цвет 255,190,130; `PointLight` 0.8 / Range 14 / 255,196,140.
- Добавлен красный акцент: `Lamp_Red_Kitchen` (Neon + `PointLight` 0.6/10/255,40,40).
- Скрипт `Flicker` в `Lamp_Corridor` — мерцание с паузами.

### Fixed
- Формат звука: Studio хранит трек как `Content name="AudioContent"><uri>…</uri>`,
  а не `SoundId/url`. Новые `Sound` переведены в правильный формат, иначе
  остались бы пустыми (6 объектов сконвертировано).

### Откаты
- **Откачен «дневной свет» 0.4.0** (14:00 / Brightness 2 / Ambient 100 / FogEnd 1000) →
  ночной хоррор. Причина: цель — психологический хоррор, а не «заброшенный день».
- Точка возврата до 0.5.0: `%TEMP%\HorrorKeyGame_pre_horror_050.rbxlx`, коммит `25c7cdf`.
- **Логика игры не менялась**: ключ, дверь, батарейки, фонарик, скример в коридоре,
  HUD, `GameEvents` — как в 0.4.0.

### Notes
- `Ambient_Wind`, `FloorCreak`, `Whisper` созданы с **пустым** SoundId: вставь трек
  из Toolbox (Audio → `wind ambience` / `floor creak` / `whisper`), объекты уже
  настроены (Volume, RollOff, Looped) — менять ничего не нужно.

---

## [0.4.0] — 2026-12-07

Тема: **дневное освещение + материалы + фон (убираем «чёрные» объекты)**.

### Added

- `Workspace.Trees` — 6 простых деревьев (12 `Part`: ствол `Wood` + крона `Grass`, шар 10×10×10)
  вокруг дома: (45,35), (−45,35), (45,−35), (−45,−35), (0,50), (0,−50).
  Нужны, чтобы при повороте камеры не было резкого перехода в пустоту.
- Земля `House.Ground` увеличена: **200×2×200 → 500×2×500** (край земли не виден).

### Changed

- `Lighting`: `TimeOfDay = 14:00:00`, `Brightness = 2` (было 0.5),
  `Ambient = 100,100,100` (**было 0,0,0 — главная причина черноты**),
  `OutdoorAmbient = 130,130,130`, `FogEnd = 1000` (было 120), `FogStart = 100`,
  `FogColor = 200,200,200` (было 0,0,0), `EnvironmentDiffuseScale = 1`,
  `EnvironmentSpecularScale = 1`.
- Цвета деталей (были почти чёрные): пол `100,95,90`, потолок `80,78,75`,
  15 стен `100,80,70`, земля `90,110,80`, батарейки `70,70,70`,
  дверь/ящик/тумбочки `130,95,65`, диван `110,60,60`, кухонная тумба `130,100,70`.
- Материалы: стены/пол/потолок — `Concrete`; дверь, ящик, тумбочки, кухонная тумба —
  `Wood`; земля — `Grass`; батарейки — `Metal`; диван — `Plastic`. `Reflectance = 0` у всех.

### Fixed

- Кириллица больше не ломается при XML-правках файла. Studio хранит русский текст
  как числовые ссылки на UTF-8-байты (`&#208;&#158;` = «О»), а `XmlDocument`
  превращает их в символы U+0080–U+00FF. Добавлен шаг **repair**: такие строки
  собираются обратно в байты (Latin-1) и декодируются как UTF-8.
  Проверка: `C1 = 0`, `ActionText` = «Открыть», «Взять ключ», «Взять батарейку».

### Откаты

- **Откачен ночной свет 0.3.2** (`TimeOfDay 00:00:00`, `Brightness 0.5`,
  `Ambient 0,0,0`, чёрный туман `FogEnd 120`) → дневной. Причина: объекты
  выглядели полностью чёрными.
- Точка возврата «как было до правок»: `%TEMP%\HorrorKeyGame_pre_daylight.rbxlx`
  и коммит `3693392`.
- Вернуть ночь одним движением: `TimeOfDay = 00:00:00`, `Brightness = 0.5`,
  `Ambient = 0,0,0`, `FogEnd = 120`, `FogColor = 0,0,0`.

---

## [0.3.2] — 2026-12-07

Тема: **исправлена ошибка открытия «Missing NetAsset Data»**.

### Fixed

- Studio не открывал место: `We could not open the place ... Missing NetAsset Data`.
  Причина: файл 0.3.1 собирался из базы 0.2.0, в которой нет служебного блока
  `<SharedStrings>`, а юнион `Battery` ссылается на него через
  `NetAssetRef [SolidMeshHolder] = yuZpQdnvvUBOTYh1jqZ2cA==`
  (и через `SharedString`: `MeshData2`, `ChildData2`, `AeroMeshData`,
  `Tags`, `PhysicalConfigData`). Ссылка «в пустоту» = отсутствующие данные меша.
- Исправлено: блок `<SharedStrings>` (3 записи, 9 216 символов, **чистый ASCII** —
  кодировку не задевает) скопирован из бэкапа Studio последним элементом `<roblox>`.
- Проверка после сборки: **18 ссылок `SharedString`/`NetAssetRef` → 0 отсутствующих
  ключей**; `SharedStrings` — последний элемент; 0 символов C1; 63 678 байт;
  UTF-8 без BOM; кириллица корректна (185 «о», `ActionText` = «Открыть»).

### Откаты

- **Откачен файл 0.3.1** (коммит `d6aa098`): он не открывался в Studio из-за
  отсутствующей таблицы NetAsset. Пересобран из `b2ce1ff` (0.2.0) + модель
  `Battery` из бэкапа + блок `<SharedStrings>`.
- Правило: при переносе `UnionOperation`/`MeshPart` копировать не только узел
  `Item`, но и служебные блоки `<SharedStrings>` из исходного файла.

---

## [0.3.1] — 2026-12-07

Тема: **исправление кодировки (кириллица) + уменьшение батареек**.

### Fixed

- **Кириллица в `.rbxlx` была испорчена в 0.3.0.** Причина: файл читался
  `Get-Content` **без `-Encoding`** (PowerShell 5.1 → системная ANSI-кодировка),
  из-за чего UTF-8-текст превращался в «ÐžÐ±Ñ‚ÐºÑ€…» и записывался обратно уже
  дважды закодированным. В Studio все подписи («Открыть», «Взять ключ»,
  «Взять батарейку») и комментарии в скриптах показывались «кракозябрами».
- Исправлено так: файл восстановлен из 0.2.0 (`git show b2ce1ff`), модель
  `Battery` заново перенесена из бэкапа Studio, запись — только через
  `[System.IO.File]::ReadAllText($p, UTF8)` и `XmlWriter` с `UTF8Encoding($false)`.
- Проверка после фикса: `CYR_o = 185`, битых `Р` = 1, C1-контролов = 0,
  `ActionText` двери = коды `1054,1090,1082,1088,1099,1090,1100` = «Открыть»,
  в скриптах 211 кириллических символов.

### Changed

- Батарейки уменьшены: **1.925 × 0.7 × 0.7 → 1.1 × 0.4 × 0.4**
  (масштаб модели 0.35 → **0.2**). Низ по-прежнему на крышке тумбочки,
  центр `Y = 3.2` (было 3.35).

### Откаты

- **Откачен файл версии 0.3.0** (коммит `d96dbb1`): он содержал испорченную
  кодировку. Новый файл собран из `b2ce1ff` (0.2.0) + модель `Battery`
  из бэкапа Studio (`%TEMP%\HorrorKeyGame_pre_battery_swap.rbxlx`).
- **Правило на будущее:** `.rbxlx` читать и писать **только** как UTF-8
  (`[System.IO.File]::ReadAllText` / `WriteAllText` / `XmlWriter` с
  `UTF8Encoding($false)`). Никакого `Get-Content` без `-Encoding` — Roblox
  трактует текст файла как UTF-8-байты, и любая ANSI-перекодировка ломает кириллицу.

---

## [0.3.0] — 2026-12-07

Тема: **тестовые батарейки заменены на бесплатную модель `Battery`**.

### Added

- `Battery` — бесплатная модель из Toolbox (вставлена пользователем как
  `UnionOperation`: Metal, 5.5 × 2 × 2, почти чёрная) поставлена копиями на все
  три тумбочки: уменьшена до **1.925 × 0.7 × 0.7** (коэффициент 0.35),
  низ ровно на крышке тумбочки (`Y = 3.0`, центр `Y = 3.35`),
  `CanCollide = false`, `Transparency = 0`, `Anchored = true`.
- `.gitattributes` — `*.rbxlx -text`: git не нормализует переводы строк в файле места.

### Changed

- `Nightstand_Hall` / `Nightstand_Living` / `Nightstand_Kitchen`: дочерняя
  `Part`-батарейка (Neon, 0.8 × 1.2 × 0.8, зелёная) заменена на `UnionOperation`
  `Battery` (клон модели), порядок детей сохранён: `Battery → ProximityPrompt → Script`.
- Позиция батарейки по высоте: было `Y = 3.6` (деталь высотой 1.2), стало `Y = 3.35`
  (модель высотой 0.7) — низ в обоих случаях на крышке `Y = 3.0`.
- Исходная модель из `Workspace` (висела в воздухе на `(0, 14, 11.25)`) удалена:
  её геометрия сохранена в трёх копиях на тумбочках.

### Откаты

- **Отменено использование тестового примитива** в роли батарейки
  (`Part` + `Material = Neon` + зелёный цвет) из 0.2.0 — вместо него модель.
  Затронуто: `HorrorKeyGame.rbxlx`, объекты `Nightstand_*/Battery`.
- **Правок скриптов не потребовалось** (откат логики не выполнялся):
  `UnionOperation` — наследник `BasePart`, поэтому `battery.Transparency = 1`
  и `battery.CanCollide = false` в скрипте тумбочки работают как раньше.
  ⚠️ Если модель когда-нибудь заменят на `Model`, скрипт придётся дополнить
  перебором `BasePart` внутри (`GetDescendants()`), иначе будет ошибка.

### Notes

- Три клона получили уникальные `UniqueId`, чтобы Studio не путала объекты.
- Проверка после замены: XML парсится, 150 объектов, 3 `UnionOperation`
  с корректными CFrame/`size`, 0 старых `Part`-батареек, union'ов в корне
  `Workspace` нет, 8 скриптов на месте, CDATA 10/10, UTF-8 без BOM.

---

## [0.2.1] — 2026-12-07

Точка отката: файл места сохранён из Roblox Studio после вставки модели `Battery`.

### Changed

- Studio перезаписал `HorrorKeyGame.rbxlx` в собственном формате:
  **288 КБ / 154 объекта** вместо 43 КБ / 61 объекта. Содержимое 0.2.0 сохранено
  (8 скриптов, 3 тумбочки, `DRAIN_PER_TICK = 2`).
- В `Workspace` появилась модель `Battery` (`UnionOperation`, 5.5 × 2 × 2,
  Material = Metal, Color = RGB(17,17,17), позиция `(0, 14, 11.25)`, без детей).

---

## [0.2.0] — 2026-12-07

Тема: **батарейки + медленный разряд фонарика**.

### Added

- Три тумбочки (`Part` 3×3×3, Wood, `Anchored`):
  - `Nightstand_Hall` — прихожая, позиция (−27, 1.5, 14);
  - `Nightstand_Living` — гостиная, (26, 1.5, 3);
  - `Nightstand_Kitchen` — кухня, (26, 1.5, −21).
- Дочерняя деталь `Battery` в каждой тумбочке: `Part` 0.8×1.2×0.8, `Material = Neon`,
  зелёная (0xFF3CFF78) — светится в темноте, служит маркером.
- `ProximityPrompt` «Взять батарейку» (`ObjectText = Тумбочка`, `HoldDuration = 0.2`,
  `MaxActivationDistance = 8`, `RequiresLineOfSight = false`).
- Серверный `Script` в каждой тумбочке: константа `BATTERY_CHARGE = 40`, при активации
  гасит батарейку (`Transparency = 1`, `CanCollide = false`), отключает prompt и шлёт
  `events:FireClient(player, "Battery", BATTERY_CHARGE)`.
- `FlashlightClient`: подписка на `GameEvents` — ветка `"Battery"` добавляет заряд
  (`math.min(CHARGE_MAX, charge + value)`) и включает фонарик.
- `HudClient`: ветка `"Battery"` → сообщение «Батарейка! Фонарик подзаряжен.».
- Репозиторий: `README.md`, `CHANGELOG.md`, `.gitignore`.

### Changed

- `FlashlightClient`: `DRAIN_PER_TICK` **5 → 2** (заряд −2 % каждые 2 с вместо −5 %).
  Полного заряда хватает **~100 с** вместо ~40 с; с тремя батарейками по +40 % — до ~220 с.
- `FlashlightClient`: цикл разряда `while charge > 0 do` → `while true do` с условием
  `if isOn and charge > 0` — теперь батарейка может «оживить» уже севший фонарик.
- `FlashlightClient.updateLight()` сам формирует текст индикатора: при нуле
  «Фонарик сел (ищи батарейку)».
- `README.md` / `README.txt`: описаны батарейки, новые тайминги, обновлён чек-лист.

### Откаты

- **Отменено проектное решение 0.1.0 «перезарядки нет».** Причина: игрок мог остаться
  в полной темноте и не пройти уровень. Затронуто: `StarterPlayerScripts.FlashlightClient`.
- **Отменено «жёсткое» выключение света по окончании заряда** (`spot.Enabled = false`
  в хвосте цикла + завершение цикла). Причина: после нуля свет не возвращался никогда.
  Заменено на вычисление состояния света внутри `updateLight()`.

### Fixed

- Служебный файл блокировки Roblox Studio (`*.lock`) больше не попадает в git (`.gitignore`).

---

## [0.1.0] — 2026-12-07

Тема: **базовая играбельная версия**.

### Added

- Место `HorrorKeyGame.rbxlx`, собранное с нуля в XML-формате Roblox (без Baseplate-шаблона).
- `Lighting`: `ClockTime = 0`, `TimeOfDay = 00:00:00`, `Brightness = 0.5`,
  `Ambient = (0,0,0)`, `OutdoorAmbient = (0,0,0)`, `FogEnd = 120`, `FogStart = 0`,
  `GlobalShadows = true`.
- Геометрия дома из `Part`: `Ground`, `Floor` (60×50), `Ceiling` (y = 12.5),
  15 стен с проёмами (прихожая | коридор | гостиная + кухня), высота стен 12.
- `ExitDoor` + `ProximityPrompt` «Открыть» + `Script` (проверка `HasKey`).
- `KeyCrate` + `ProximityPrompt` «Взять ключ» + `Script` (`BoolValue HasKey` на `Player`).
- `ScreamTrigger` (`Transparency = 1`, `CanCollide = false`) + `Sound «ScreamSound»`
  (`rbxasset://sounds/uuhhh.mp3`, `PlaybackSpeed = 0.6`) + `Script`
  (звук, красная вспышка, телепорт в `StartPoint`).
- `StartSpawn` (`SpawnLocation`, прихожая) и `StartPoint` (точка телепорта).
- 4 лампы (`Part` + `PointLight`: Brightness 0.7, Range 22, тёплый цвет).
- `HudClient` (`LocalScript`, UI из кода, сообщения, красная вспышка).
- `FlashlightClient` (`LocalScript`, `SpotLight` на камере, заряд, индикатор `%`).
- `ReplicatedStorage.GameEvents` (`RemoteEvent`) — канал сообщений сервер → клиент.
- Декор: `Sofa`, `KitchenCounter`.
- `README.txt` — краткая памятка.

### Notes

- Проверки при сборке: XML парсится, 49 объектов, все `referent` уникальны, CDATA 5/5,
  UTF-8 без BOM.
- Скример сделан одноразовым осознанно: иначе коридор непроходим и кухня недостижима.

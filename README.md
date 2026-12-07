# 🔑 Horror Key Game

Мини-хоррор для **Roblox Studio** на **Luau**: ты заходишь в тёмный дом, находишь ключ,
открываешь выходную дверь и выбираешься. В коридоре стоит скример, который пугает и
телепортирует в начало, а фонарик постепенно садится — заряд восполняется батарейками,
разбросанными по тумбочкам.

**Главный файл проекта — [`HorrorKeyGame.rbxlx`](HorrorKeyGame.rbxlx).**
Это готовое место (place) Roblox: геометрия дома, все скрипты, освещение, звук и UI
лежат внутри одного файла. Отдельных `.lua`-файлов нет.

| Параметр | Значение |
|---|---|
| Платформа | Roblox Studio (Luau) |
| Версия | **0.5.0** (см. [CHANGELOG.md](CHANGELOG.md)) |
| Файл места | `HorrorKeyGame.rbxlx` — XML-формат Roblox |
| Доп. файлы | `README.txt` (краткая памятка рядом с файлом места), `.gitignore` |

---

## Как открыть

1. Запустить Roblox Studio → **File → Open from File…**
2. Выбрать `HorrorKeyGame.rbxlx`
3. Нажать **Play (F5)**

Ничего достраивать не нужно.

> ⚠️ Если кажется, что света нет: `File → Studio Settings → Rendering → **Quality Level = 10**`.
> На низком качестве Studio не отрисовывает PointLight / SpotLight.

## Управление

| Клавиша | Действие |
|---|---|
| `WASD` / `Space` / `Shift` | стандартное движение |
| **`E`** (удерживать) | взять ключ, взять батарейку, открыть дверь |
| **`F`** | включить / выключить фонарик |

Заряд фонарика показан в левом нижнем углу: `Фонарик: 100%`.

## Игровой цикл

```
Прихожая (спавн)  →  Коридор (скример: звук + вспышка + телепорт назад)
                  →  Кухня (ящик с ключом)
                  →  Батарейки на тумбочках (по пути)
                  →  Прихожая: выходная дверь с ключом → «ТЫ ВЫБРАЛСЯ!»
```

| Комната | Что там |
|---|---|
| Прихожая | спавн, выходная дверь, тумбочка с батарейкой |
| Коридор | скример (одноразовый), единственный путь на кухню |
| Кухня | ящик с ключом, тумбочка с батарейкой |
| Гостиная | декор, тумбочка с батарейкой |

## Структура проекта

### Файлы репозитория

```
HorrorKeyGame.rbxlx   — место Roblox (главный артефакт: все скрипты внутри)
README.md             — этот файл
README.txt            — краткая памятка plain-text для папки с игрой
CHANGELOG.md          — все изменения по версиям, включая откаты
.gitignore            — исключает служебные *.lock от Roblox Studio
```
### Дерево инстансов

```
Lighting                 TimeOfDay=22:30:00, Brightness=0.4,
                         Ambient=(25,25,30), OutdoorAmbient=(15,15,20),
                         FogEnd=70, FogStart=10, FogColor=(12,14,18)

Workspace.House (Folder)
├── Ground, Floor, Ceiling, 15 × Wall_*      геометрия дома (Part, Concrete)
├── ExitDoor        → ProximityPrompt «Открыть»        + Script
├── KeyCrate        → ProximityPrompt «Взять ключ»     + Script
├── ScreamTrigger   → Sound «ScreamSound»              + Script
├── Nightstand_Hall / Nightstand_Living / Nightstand_Kitchen
│   ├── Battery (UnionOperation — бесплатная модель, Metal, 1.1×0.4×0.4)
│   ├── ProximityPrompt «Взять батарейку»
│   └── Script
├── StartSpawn (SpawnLocation), StartPoint (точка телепорта)
├── Lamp_Hall / Lamp_Corridor / Lamp_Living / Lamp_Kitchen → PointLight
└── Sofa, KitchenCounter, 24 × Prop_*         декор: мебель, посуда, лужи, шкаф, мишка
    + Wall_Trap_A (тупик) + Prop_FakeDoor + 3 × Sign_* (SurfaceGui)

Workspace.Trees                           6 деревьев (ствол Wood + крона Grass) — фон
ReplicatedStorage.GameEvents                     RemoteEvent (канал сообщений)
StarterPlayer.StarterPlayerScripts
├── HudClient                                    LocalScript — сообщения, красная вспышка
└── FlashlightClient                             LocalScript — SpotLight на камере, заряд
ServerScriptService                              пустой: вся серверная логика в объектах
```

## Скрипты

| Где лежит | Тип | Что делает |
|---|---|---|
| `Workspace.House.KeyCrate` | `Script` | По `ProximityPrompt.Triggered` создаёт `Player.HasKey = true`, ящик становится прозрачным |
| `Workspace.House.ExitDoor` | `Script` | Проверяет `HasKey`; без ключа — `FireClient("NeedKey")`, с ключом — дверь исчезает + `"Escaped"` |
| `Workspace.House.ScreamTrigger` | `Script` | `Touched` → `Sound:Play()` + `FireClient("Scream")` + телепорт в `StartPoint` (срабатывает один раз) |
| `Workspace.House.Nightstand_*` | `Script` | `Triggered` → батарейка исчезает, `FireClient("Battery", 40)` |
| `StarterPlayerScripts.HudClient` | `LocalScript` | Ловит `GameEvents` → текстовые сообщения и красная вспышка скримера |
| `StarterPlayerScripts.FlashlightClient` | `LocalScript` | `SpotLight` на камере, заряд −2 каждые 2 с, приём `"Battery"` (+40 %) |
## Настройки (что крутить)

| Параметр | Где | Сейчас |
|---|---|---|
| Время работы фонарика | `FlashlightClient` → `CHARGE_MAX` / `DRAIN_PER_TICK` / `TICK_TIME` | 100 / **2** / 2 с → ~100 с |
| Сила и угол света | `FlashlightClient` → `spot.Brightness` / `Range` / `Angle` | 3 / 45 / 60° |
| Заряд от батарейки | `Nightstand_*` → `BATTERY_CHARGE` | **40 %** |
| Атмосфера | `Lighting` | TimeOfDay 22:30, Brightness 0.4, Ambient (25,25,30), FogEnd 70 |
| Дистанция подсказок | все `ProximityPrompt.MaxActivationDistance` | 8 studs |

## Чек-лист теста

- [ ] Игра запускается без красных ошибок в Output
- [ ] Спавн в прихожей, вокруг темно, 4 лампы горят
- [ ] Фонарик светит вперёд и поворачивается с камерой
- [ ] Индикатор падает на 2 % каждые 2 с (~100 с на полный заряд); `F` выключает фонарик и расход
- [ ] Батарейка на тумбочке: подсказка «Взять батарейку» → +40 % и сообщение; батарейка исчезает
- [ ] Севший фонарик снова зажигается батарейкой
- [ ] Без ключа дверь: «Заперто. Нужен ключ.», дверь на месте
- [ ] С ключом дверь исчезает, «ТЫ ВЫБРАЛСЯ!», можно выйти на улицу
- [ ] Коридор: звук + красная вспышка + телепорт в прихожую
- [ ] После скримера коридор проходится спокойно (триггер одноразовый)

## Известные ограничения

- **Звук скримера** — встроенный `rbxasset://sounds/uuhhh.mp3` (speed 0.6). Замена на Toolbox-звук: 4 шага в `README.txt`.
- **3 звука пока пустые** (`Ambient_Wind` в SoundService, `FloorCreak` в `House.Floor`, `Whisper` в `Prop_FakeDoor`): вставь трек из Toolbox — Volume / RollOff / Looped уже настроены.
- **Батарейка тратится и при полном заряде** (кап считается на клиенте) — так проще для базовой версии.
- **Батарейка — тёмная металлическая модель** (в отличие от прежней Neon-детали не светится): в темноте её выдаёт подсказка «Взять батарейку».
- **Фонарик локальный**: другие игроки его свет не видят.
- **Скример одноразовый** — иначе коридор непроходим; как сделать кулдаун — комментарий в скрипте.
- `Player.HasKey` живёт на игроке, поэтому сохраняется после респавна.

## Журнал изменений

Все изменения по версиям, **включая откаты** — в [CHANGELOG.md](CHANGELOG.md).

## Лицензия / авторство

Учебный проект. Ассеты — стандартные материалы Roblox (`rbxasset://`), сторонних файлов нет.
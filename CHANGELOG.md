# Changelog

## 0.4.8

- **Сброс ошибки виден сразу.** После нажатия «Сбросить ошибку» ошибка мгновенно
  исчезает из баннера и колокольчика, не дожидаясь обновления данных от
  интеграции. Если робот не принял сброс, ошибка вернётся в течение минуты.
- **Кнопка сброса у всех ошибок.** Ошибки, которые приходят атрибутом `error`
  (а не списком `faults`), тоже получают кнопку «Сбросить ошибку» — раньше
  их было нечем сбросить из карточки.

## 0.4.7

- **«Тряпки» вместо «салфеток».** Все русские надписи о моющих салфетках
  переименованы в «тряпки»: «Тряпки», «Сушить тряпки», «Стирка тряпок»,
  «Идёт стирка тряпок», «Идёт сушка тряпок», «Влажность тряпок»,
  «Фильтр роликовой тряпки», «Тряпки, подъём и где мыть». «Промыть тряпки»
  уже звучал так с 0.4.1.

## 0.4.6

- **Плотный фон поповера.** Меню ⋮ (и поповер «Док и уход») больше не просвечивает:
  под полупрозрачный цвет темы подложена непрозрачная основа — в светлых темах
  белая, в тёмных почти чёрная, карта не видна сквозь панель.
- **Закрытие тапом вне карточки.** Открытый поповер теперь закрывается тапом
  по пустому месту за пределами карточки, а не только по затемнению внутри неё.
- **Детекция тёмной темы на старых версиях HA.** Когда Home Assistant не присылает
  `themes.darkMode`, карточка определяла тёмный режим по яркости цвета текста —
  и делала это наоборот: светлый текст считала светлой темой. Фолбэк исправлен,
  тёмные темы распознаются и без `darkMode`.

## 0.4.5

- **Чёрный фон под картой в тёмных темах.** Область под/вокруг картинки карты теперь
  чистый чёрный (совпадает с инвертированной картой). Убран баг, когда светлый фон
  карты, записанный в светлом режиме, оставался после переключения в тёмный.

## 0.4.4

- **Надёжная инверсия карты.** Если замер яркости картинки недоступен (cross-origin),
  в тёмной теме карта теперь инвертируется по умолчанию (карты Dreame почти всегда
  светлые). Новая опция `invert_map` (`auto` / `on` / `off`, по умолчанию `auto`)
  в редакторе карточки и в YAML.

## 0.4.3

- **Тёмная карта в тёмных темах.** Картинка карты (у Dreame белый фон) автоматически
  инвертируется в тёмных темах — фон карты становится чёрным, цвета комнат и
  маршрута сохраняются. Миниатюры карт в истории тоже. В светлых темах и тёмные
  карты не затрагиваются.

## 0.4.2

- **Фикс серого фона в стеклянных темах.** Вторичные поверхности в тёмном режиме
  больше не серели от микса с цветом текста (белым) — теперь это почти чёрное
  стекло с лёгким подъёмом для контраста. Карта больше не заливает весь фон
  светлым средним цветом картинки карты в тёмных темах.

## 0.4.1

- **Больше «воздуха».** Убраны все разделители «·» из интерфейса карты —
  статус и комната, заряд и площадь, режимы уборки, чипы комнат, зоны,
  сушка салфеток, таб док-станции. Вместо точки теперь типографский
  пробел или отступ. Попутно «Стирать салфетки» → «Промыть тряпки»,
  «Опустошить» → «Очистить бак».
- **Совместимость со стеклянными темами** (например, Liquid Glass). Фон карточки
  теперь наследует `--ha-card-background` темы (полупрозрачное «стекло» вместо
  непрозрачной заливки), подтягиваются `--ha-card-backdrop-filter` (блюр) и
  `--ha-card-box-shadow` (блики по углам). Вторичные поверхности больше не берут
  `secondary-background-color` темы (в Liquid Glass это фиолетовый), а выводятся
  из фона карточки нейтральным миксом. В стандартных темах вид не меняется.
- **Названия комнат.** Интеграция присылает названия с заглавной буквой в каждом
  слове («Ванная Комната»); для русского языка карта теперь оставляет заглавную
  только первому слову («Ванная комната»). Аббревиатуры вроде «ТВ» не трогаются.
  В английском интерфейсе названия показываются как есть.

## 0.4.0

- **Русский язык.** The card now follows Home Assistant's language: with a Russian
  locale every built-in string is in Russian — navigation, cleaning controls, dock,
  care alerts, settings menu, history, remote, the card editor, plus Russian
  plural forms ("1 комната / 2 комнаты / 5 комнат"), localized numbers and dates.
  Entity states keep using HA's own translations, with a built-in Russian fallback
  for options the integration doesn't translate. English everywhere else.
- **Theme adaptation.** The card detects dark mode (`hass.themes.darkMode`, falling
  back to the theme's text colour) and no longer darkens the accent for primary
  buttons in dark themes; warning/error tints are tuned per mode. The card corner
  radius now follows `--ha-card-border-radius`, and the "no map" placeholder colour
  follows the theme instead of a fixed grey.

## 0.3.1

- **New screenshots** of the 0.3.0 layout, with more in a "More screenshots" section. Images
  use full URLs so they show up inside HACS.
- **Troubleshooting** notes for settings under System › More and for parts that are hidden.
- No changes to the card itself.

## 0.3.0

- **Settings menu.** Settings are now a menu like Home Assistant's own: Cleaning, Mopping,
  Carpet, Dock, Obstacle avoidance, Rooms, Maps, Schedule, Voice & sound, System and
  Maintenance, each split into short titled sections. Desktop and tablet show the menu and
  the open category side by side; on a phone each category opens as its own screen with a
  back arrow. Categories your robot has nothing for are hidden.
- **Rooms settings** pick the room with chips, and list each room's settings in a fixed order
  (mode, suction, wetness, route, passes, order, floor).
- Toggling a setting no longer scrolls the settings pane back to the top.
- **Dock & care on one page.** The Dock and Care pages are merged. Dock status, actions,
  settings and tools sit next to parts and lifetime totals, without the repeated status line
  and the separate drying panel.
- **Status bar.** The state is larger, the suction and wetness summary is gone (it is already
  in the Cleaning panel), and the "1 care alert" chip is now the same bell with a badge that
  the phone layout uses.
- **Dock levels** are an even grid (2 × 2 for four) with an icon for each level.
- **Wetness** labels no longer have bars over them; the current band is highlighted.
- **Parts your robot doesn't have are hidden.** Some models report parts they lack (an
  L20 Ultra lists a silver-ion module). The card now lists only parts that have a sensor.

## 0.2.3

- **Corners stay rounded under any theme.** 0.2.2 read Home Assistant's radius variables, and a
  theme that sets them to 0 made the whole card square. The card now uses its own 12 px radius
  (including the outer card) and ignores the theme's value.
- New `border_radius` option (px) to change it; panels, tiles, inputs and the phone sheet scale
  from that value.

## 0.2.2

- **Native rounded corners.** Radii now come from Home Assistant's own tokens
  (`--ha-card-border-radius`, `--ha-border-radius-*`), so panels, tiles, popovers, the phone
  sheet and zone boxes match the default look and follow your theme. Buttons, chips and
  pills are fully round like HA's own buttons.
- **Full-screen mode floats like a card.** It now sits inside a small gutter with rounded
  corners and a border instead of a square slab pinned to the screen edges.
- **Scrolling columns** are clipped at the card edge, so panels no longer end in a flat cut
  mid-gutter.

## 0.2.1

- **Edit mode.** Full-screen mode now steps aside while the dashboard is in edit mode, so
  the page scrolls and the card's Edit button is reachable again.

## 0.2.0

- **Phone layout fixes.** The bottom controls no longer run off screen, the banner no longer
  hides behind the top bar, and the toolbar no longer overlaps Home Assistant's header.
- **Full-screen mode** (`fullscreen`). In panel views the card pins itself to the visible
  screen, locks page scrolling and keeps its size steady while it redraws.
- **Kiosk mode buttons** (`show_back`, `show_menu`) in the phone, tablet and desktop layouts.
- **Suction** shown as Quiet, Standard, Turbo, Max. **Wetness** is a 1–32 slider that uses the
  robot's own bands.
- **Units.** Areas and zone sizes follow Home Assistant's unit system.
- **Care alerts.** Maintenance reminders live in the bell badge only; the banner is for faults
  and problems.
- **Mop washing** is detected from `vacuum_state`, with Pause, Resume and a clear Stop wash
  button.
- **Remote control** waits for each move step, sends an explicit stop, stops when the page is
  hidden, turns more gently and has a centered direction pad.
- **Spot cleaning** is sent as a small zone clean, because the robot aborts native spot cleans.
- **Optional dock toggles** `show_water_tank_draining` and `show_auto_water_refilling` for docks
  with the drain-and-refill kit.

## 0.1.0

- First release.

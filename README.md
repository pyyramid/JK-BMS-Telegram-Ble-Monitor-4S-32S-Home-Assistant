# Універсальний монітор батареї 4S–32S (ESP32-S3 + JK BMS + Telegram)

[Українська](#українська) · [English](#english)

---

## Українська
<img width="422" height="521" alt="{25435AE6-8F2D-4E99-B535-E4CDCD09B5AE}" src="https://github.com/user-attachments/assets/3982c1e3-a993-4c6f-9b4a-d673abb402d5" />

Проєкт на базі **ESPHome (ESP-IDF)** для моніторингу **однієї** акумуляторної батареї (**від 4S/12V до 32S**: 12V/4S, 24V/8S, 36V/12S, 48V/16S, 24S, 32S) із платою **JK BMS** через Bluetooth Low Energy (BLE). Підтримує сповіщення та звіти в **Telegram**, інтеграцію з **Home Assistant** та локальний веб-інтерфейс.

> Проєкт працює в режимі **лише читання** (без керування MOSFET-ключами заряду/розряду BMS).

### Можливості

- Вибір конфігурації батареї **від 4S до 32S** двома способами:
  - у файлі `bms-devices.yaml` (`bms_cells`: будь-яке ціле число від `'4'` до `'32'`);
  - прямо у **Home Assistant** або **Web UI** без перепрошивки (поле **«Кількість комірок (S)»**, значення зберігається у флеші).
- Робота з **1 JK BMS** (`esp32_ble: max_connections: 1`, компонент `syssi/esphome-jk-bms`).
- Окремий файл `bms-devices.yaml` для MAC-адреси, назви, підпису хімії АКБ (`bms_type`), кількості комірок (`bms_cells`) та протоколу (`bms_protocol`).
- Повний набір сенсорів: напруга, струм, SOC (%), 2 температури АКБ, температура плати BMS (MOSFET), min/max/delta комірок, статус ключів заряду та розряду. Окремі сенсори комірок 1–32 приховані (`internal: true`), а у Web UI, Home Assistant та Telegram показуються лише вибрані `4..S` комірки (у Web UI / HA — двома компактними рядками `Комірки 1–16` та `Комірки 17–32`, безпечними для ліміту HA у 255 символів).
- Підтримка різних хімій АКБ (**LiFePO4**, **Li-ion/NMC**, **LTO**) — достатньо змінити пороги комірок і температур у `alerts.yaml`.
- **Telegram-алерти** з префіксом `[АКБ]`:
  - гістерезис (одне сповіщення на подію + повідомлення про повернення в норму);
  - debounce проти коротких пускових просадок;
  - відсіювання обривів термодатчиків NTC (поза діапазоном `-35…100 °C`);
  - backoff (`120 с`) після помилки HTTPS, щоб уникнути шторму запитів.
- Команди в Telegram (авторизація лише для дозволеного `tg_chat`, боти відсіюються):
  - `/status` або кнопка **📊 Поточні показники** — статус батареї, активні попередження, час роботи ESP32 та сигнал Wi-Fi.
  - `/cells` або кнопка **🔋 Комірки** — напруга вибраних комірок `1..S` (по 4 в рядок), min/max/Δ і статус MOSFET-ключів.
- Інтеграція з **Home Assistant** (шифрований ESPHome API, `reboot_timeout: 0s`).
- Локальний веб-інтерфейс (`web_server` v3) із Digest-автентифікацією.
- OTA-оновлення прошивки через мережу.

### Структура файлів

| Файл | Призначення |
| --- | --- |
| `solar-monitor.yaml` | Головна конфігурація ESP32-S3: Wi-Fi, API, OTA, веб-сервер, BLE, сенсори комірок 1–32, вибір `4S–32S`, алерти та Telegram. |
| `bms-devices.yaml` | MAC-адреса JK BMS, назва, підпис `bms_type`, початкова кількість комірок `bms_cells` (`4..32`) та протокол. |
| `alerts.yaml` | Пороги спрацювання/скидання алертів і попереджень (за замовчуванням для LiFePO4, із прикладами для NMC та LTO). |
| `secrets.yaml` | Секретні дані (Wi-Fi, паролі, API-ключ, токен і ID чату Telegram). **Не додавайте реальний файл у публічний репозиторій!** |
| `create_telegram_bot.txt` | Покрокова інструкція зі створення Telegram-бота через `@BotFather` (UA + EN). |

### Апаратні вимоги

- Плата **ESP32-S3-N16R8** (16 MB Flash, 8 MB Octal PSRAM) — якщо використовується інший модуль без Octal PSRAM, скоригуйте або видаліть секцію `psram:` у `solar-monitor.yaml`.
- 1 акумуляторна батарея (4S–32S) із платою **JK BMS** (BLE).

### Швидкий старт

1. Покладіть усі 4 YAML-файли (`solar-monitor.yaml`, `bms-devices.yaml`, `alerts.yaml`, `secrets.yaml`) в одну директорію ESPHome.
2. Створіть Telegram-бота (див. `create_telegram_bot.txt`) і заповніть `secrets.yaml`:
   - `wifi_ssid`, `wifi_password` — дані Wi-Fi (2.4 ГГц);
   - `ap_password` — пароль резервної точки доступу;
   - `api_key` — ключ шифрування ESPHome API (32 байти у base64);
   - `web_password` — пароль для входу у `web_server` (логін `admin`);
   - `tg_token` — токен бота від `@BotFather`;
   - `tg_chat` — числовий ID вашого чату Telegram.
3. У `bms-devices.yaml` вкажіть реальну MAC-адресу, `bms_type` (наприклад, `"LiFePO4"`), `bms_cells` (`'4'`–`'32'`) та перевірте `bms_protocol`:
   - `JK02_32S` — нові плати JK (`v11+` / `v14+` / `PB`, до 32S);
   - `JK02_24S` — старіші плати JK (`< v11`, до 24S);
   - `JK04` — старі плати (`<= v3.0`).
4. За потреби скоригуйте пороги в `alerts.yaml` (для Li-ion/NMC або LTO змініть лише пороги напруги комірок і температур — вони не залежать від кількості `S`).
5. Зберіть та прошийте пристрій:
   ```bash
   esphome run solar-monitor.yaml
   ```
6. Після запуску можна змінювати кількість комірок (`4`–`32`) прямо у Web UI або Home Assistant (**«Кількість комірок (S)»**) без повторної прошивки.

> Перевірте знак струму в `АКБ Струм`: очікується `+` для заряду і `-` для розряду (від цього залежать алерти струму, холодного заряду та перегріву при заряді/розряді).

### Алерти за замовчуванням для LiFePO4 (`alerts.yaml`)

| Подія | Спрацювання | Скидання |
| --- | --- | --- |
| Розбаланс комірок (Δ) | `> 0.10 В` (debounce 3×) | `< 0.06 В` |
| Низька напруга комірки | `< 2.88 В` (debounce 3×) | `> 3.00 В` |
| Критично низька комірка | `< 2.85 В` (debounce 2×) | `> 2.95 В` |
| Висока напруга комірки | `> 3.60 В` | `< 3.55 В` |
| Температура АКБ | `> 40 °C` | `< 37 °C` |
| Температура плати BMS | `> 70 °C` | `< 60 °C` |
| Холодний заряд | заряд і `< 0 °C` | `> 3 °C` або стоп |
| Втрата зв'язку JK BMS | `> 60 с` (`> 120 с` зі старту) | відновлення (`< 20 с`) |
| Великий струм заряду / розряду | `>= 120 А` / `>= 80 А` | `-10%` від порогу |
| Заряд при перегріві АКБ | заряд і `>= 45 °C` | `< 42 °C` або стоп |
| Розряд при перегріві АКБ | розряд і `>= 55 °C` | `< 52 °C` або стоп |
| Розряд на морозі | розряд і `<= -15 °C` | `> -12 °C` або стоп |

### Безпека

- Додайте `secrets.yaml` до `.gitignore`, щоб не опублікувати паролі та токен Telegram-бота.
- `web_server` використовує Digest-автентифікацію без TLS — відкривайте його лише в довіреній локальній мережі (LAN).

---

## English
<img width="422" height="521" alt="{25435AE6-8F2D-4E99-B535-E4CDCD09B5AE}" src="https://github.com/user-attachments/assets/d0e18307-6ccb-4928-a967-6896447678e1" />

An **ESPHome (ESP-IDF)** project for monitoring a **single** battery pack (**4S/12V up to 32S**: 12V/4S, 24V/8S, 36V/12S, 48V/16S, 24S, 32S) equipped with a **JK BMS** board over Bluetooth Low Energy (BLE). Supports **Telegram** alerts and reports, **Home Assistant** integration, and a local web interface.

> This configuration operates in **read-only** mode (it does not toggle BMS charging/discharging MOSFET switches).

### Features

- Selectable pack size from **4S to 32S** in two ways:
  - in `bms-devices.yaml` (`bms_cells`: any integer from `'4'` to `'32'`);
  - directly in **Home Assistant** or the **Web UI** without reflashing (**"Кількість комірок (S)"**, persisted to flash).
- Dedicated to **1 JK BMS** unit (`esp32_ble: max_connections: 1`, `syssi/esphome-jk-bms` pinned commit).
- Separate `bms-devices.yaml` file for the MAC address, name, chemistry label (`bms_type`), initial cell count (`bms_cells`), and protocol (`bms_protocol`).
- Full sensor set: pack voltage, current, SOC (%), 2 battery temperatures, BMS MOSFET board temperature, min/max/delta cell voltage, and charging/discharging MOSFET status. Individual cell sensors 1–32 are hidden (`internal: true`), while Web UI, Home Assistant, and Telegram dynamically show only the selected `4..S` cells (in Web UI / HA via two compact rows, `Комірки 1–16` and `Комірки 17–32`, safely under HA's 255-character limit).
- Supports different cell chemistries (**LiFePO4**, **Li-ion/NMC**, **LTO**) — simply adjust the per-cell voltage and temperature thresholds in `alerts.yaml`.
- **Telegram alerts** prefixed with `[АКБ]`:
  - hysteresis (one alert per event + recovery notification);
  - debounce against short inrush voltage sags;
  - NTC open-circuit/fault filtering (outside `-35…100 °C`);
  - retry backoff (`120 s`) after HTTPS errors to prevent request storms.
- Telegram commands (restricted to the authorized `tg_chat`, bots ignored):
  - `/status` or **📊 Поточні показники** button — battery status, active warnings, ESP32 uptime, and Wi-Fi RSSI.
  - `/cells` or **🔋 Комірки** button — selected cell voltages `1..S` (4 per row), min/max/Δ, and MOSFET switch states.
- **Home Assistant** integration (encrypted ESPHome API, `reboot_timeout: 0s`).
- Local web interface (`web_server` v3) protected with Digest auth.
- Over-the-Air (OTA) firmware updates.

### File Structure

| File | Purpose |
| --- | --- |
| `solar-monitor.yaml` | Main ESP32-S3 configuration: Wi-Fi, API, OTA, web server, BLE, cell sensors 1–32, `4S–32S` selector, alerts, and Telegram. |
| `bms-devices.yaml` | JK BMS MAC address, name, `bms_type` label, initial `bms_cells` count (`4..32`), and protocol version. |
| `alerts.yaml` | Alert and warning trigger/clear thresholds (LiFePO4 defaults with NMC & LTO reference values). |
| `secrets.yaml` | Credentials (Wi-Fi, passwords, API key, Telegram bot token & chat ID). **Never commit real secrets to Git!** |
| `create_telegram_bot.txt` | Step-by-step guide to creating a Telegram bot via `@BotFather` (UA + EN). |

### Hardware Requirements

- **ESP32-S3-N16R8** board (16 MB Flash, 8 MB Octal PSRAM) — if using a different variant without Octal PSRAM, adjust or remove the `psram:` block in `solar-monitor.yaml`.
- 1 battery pack (4S–32S) with a **JK BMS** (BLE).

### Quick Start

1. Place all 4 YAML files (`solar-monitor.yaml`, `bms-devices.yaml`, `alerts.yaml`, `secrets.yaml`) in the same ESPHome folder.
2. Create a Telegram bot (see `create_telegram_bot.txt`) and fill in `secrets.yaml`:
   - `wifi_ssid`, `wifi_password` — 2.4 GHz Wi-Fi credentials;
   - `ap_password` — fallback hotspot password;
   - `api_key` — 32-byte base64 ESPHome API encryption key;
   - `web_password` — `web_server` password (username: `admin`);
   - `tg_token` — Telegram bot token from `@BotFather`;
   - `tg_chat` — numeric Telegram chat ID.
3. In `bms-devices.yaml`, set the real MAC address, `bms_type` (e.g., `"LiFePO4"`), `bms_cells` (`'4'`–`'32'`), and verify `bms_protocol`:
   - `JK02_32S` — newer JK boards (`v11+` / `v14+` / `PB`, up to 32S);
   - `JK02_24S` — older JK boards (`< v11`, up to 24S);
   - `JK04` — very old boards (`<= v3.0`).
4. Optionally tune thresholds in `alerts.yaml` (for Li-ion/NMC or LTO, only cell voltage and temperature thresholds need changing — they do not depend on `S` count).
5. Compile and flash:
   ```bash
   esphome run solar-monitor.yaml
   ```
6. After boot, you can change the cell count (`4`–`32`) directly in the Web UI or Home Assistant (**"Кількість комірок (S)"**) without reflashing.

> Verify the sign of the current sensor (`АКБ Струм`): `+` must mean charging and `-` discharging (current, cold-charging, and over-temperature alerts depend on it).

### Default Alert Thresholds for LiFePO4 (`alerts.yaml`)

| Event | Trigger | Clear |
| --- | --- | --- |
| Cell imbalance (Δ) | `> 0.10 V` (3× debounce) | `< 0.06 V` |
| Low cell voltage | `< 2.88 V` (3× debounce) | `> 3.00 V` |
| Critically low cell | `< 2.85 V` (2× debounce) | `> 2.95 V` |
| High cell voltage | `> 3.60 V` | `< 3.55 V` |
| Battery temperature | `> 40 °C` | `< 37 °C` |
| BMS board temperature | `> 70 °C` | `< 60 °C` |
| Cold charging | charging & `< 0 °C` | `> 3 °C` or stopped |
| JK BMS connection lost | `> 60 s` (`> 120 s` after boot) | restored (`< 20 s`) |
| High charge / discharge current | `>= 120 A` / `>= 80 A` | `-10%` below threshold |
| Charging while overheated | charging & `>= 45 °C` | `< 42 °C` or stopped |
| Discharging while overheated | discharging & `>= 55 °C` | `< 52 °C` or stopped |
| Discharging in freezing cold | discharging & `<= -15 °C` | `> -12 °C` or stopped |

### Security Notes

- Add `secrets.yaml` to `.gitignore` to avoid committing passwords or your Telegram bot token.
- `web_server` uses Digest auth over plain HTTP (no TLS) — expose it only on a trusted local network (LAN).

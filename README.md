# Faital Bluetooth Speaker — ESP-IDF

Прошивка портативної Bluetooth-колонки для бездротового відтворення стереозвуку з телефона або ПК та фізичного керування відтворенням.

## Про проєкт

Основна прошивка для **ESP32 DevKit V1 на ESP-IDF**: звук через PCM5102A, енкодер і кнопки, автоматичне перепідключення, заряд акумулятора на OLED та статус на WS2812.
Роботу перевірено на бредборді; власну двошарову PCB спроєктовано в KiCad, але ще не виготовлено.

## Швидкий старт

Потрібні Git і PlatformIO Core або VS Code з PlatformIO; команди виконуйте в терміналі PlatformIO.

```sh
git clone https://github.com/dnepliuk/bluetooth-speaker_esp-idf.git
cd bluetooth-speaker_esp-idf
```

При вимкненому живленні підключіть PCM5102A: **BCK → GPIO26, WS/LCK → GPIO25, DATA/DIN → GPIO19, GND → GND ESP32**.
ESP32 живиться через USB. Для PCM5102A подайте 3,3 В на вхід `3V3` або 5 В на `VIN/5V` лише якщо цей вхід вашого модуля розрахований на 5 В; земля спільна.
Модуль має бути налаштований на I²S без зовнішнього MCLK. Аналогові L/R підключіть до входів TPA3116D2, а динаміки — до виходів підсилювача з окремим відповідним живленням.
Повний пін-аут — у [довідці підключення](docs/testing.md#hardware-reference).

```sh
pio run -e esp32doit-devkit-v1
pio run -e esp32doit-devkit-v1 -t upload --upload-port COMx
pio device monitor -e esp32doit-devkit-v1 --port COMx --baud 115200
```

Замініть `COMx` портом плати. Увімкніть Bluetooth телефона, виберіть **Faital Bluetooth Speaker** та запустіть музику з невеликою гучністю.
Для ручного парування коротко натисніть кнопку GPIO23; після наступного запуску колонка спробує підключитися до останнього джерела.

## Архітектура

```text
Телефон / ПК → A2DP / SBC → ESP32: декодування → PCM + гучність → I²S
            → PCM5102A: аналоговий звук → TPA3116D2 → динаміки
```

**A2DP** передає звук, **AVRCP** — команди Play/Pause, Next/Previous, стан відтворення та гучність.
Готова **ESP32-A2DP** забезпечує інтеграцію A2DP/AVRCP, базові механізми reconnect і збереження останнього пристрою; SBC декодує стек ESP-IDF.
Логіка проєкту адаптує I²S, керування, парування й reconnect та реалізує ADC/OLED і WS2812 на готових драйверах.

## Документація

- [Тести й результати](docs/testing.md) — історія, умови прогонів, повний пін-аут і перевірка калібрування ADC.
- [Аудіо та керування](components/speaker_audio/README.md), [батарея й OLED](components/speaker_battery/README.md), [інтеграція ESP32-A2DP](components/esp32_a2dp/README.md) — деталі компонентів, таймінги та reconnect.
- [WS2812](docs/ws2812.md) — стани, анімації та реалізація індикації.
- [KiCad: схема та PCB](https://github.com/dnepliuk/bluetooth-speaker-esp32).
- [Попередня Arduino-версія](https://github.com/dnepliuk/esp32-a2dp-i2s-lab).

## Технологічний стек

- C++, ESP-IDF 6.1.0 / FreeRTOS, PlatformIO (`espressif32@7.1.3`).
- ESP32-A2DP 1.8.11; драйвери I²S, PCNT, ADC, I²C, RMT та NVS.
- Espressif Button 4.2.3, LED Strip 3.1.1, chill-sam/ssd1306 1.1.2.

Налаштування: [platformio.ini](platformio.ini), [src/app_config.h](src/app_config.h); версії залежностей — [dependencies.lock](dependencies.lock).

## Результати

Перевірки **05.12.2026**, прошивка **0.6.1-stage6**, бредборд.

| Перевірка | Результат |
| --- | --- |
| Автопідключення | 4/4 завершених запусків із першої спроби за 2,97–6,81 с; перерваний Reset запис не оцінено |
| Стерео й керування | L/R правильні на слух; енкодер працює в обидва боки; 17/17 AVRCP-команд прийнято |
| Недоступне джерело | Ліміт 5 спроб на 8,55 с; ще 6 хв 19 с без шостої; ручне парування і звук відновлено в окремому прогоні |
| Індикація | OLED і WS2812 працюють; попередження GPIO27 відсутнє; точність батареї цього разу не вимірювали |
| Аудіо | 19 хв 29,73 с без чутного тріску чи провалів; 117 записів I²S із `dropped=0`, `write_errors=0` |

[Умови, межі перевірок та ідентифікатори прошивки](docs/testing.md#validation-2026-12-05).

## Автор

**Дмитро Неплюхин** — GitHub: [dnepliuk](https://github.com/dnepliuk).

Сторонні компоненти: ESP32-A2DP — Phil Schatzmann ([Apache-2.0](components/esp32_a2dp/upstream/LICENSE)); ESP-IDF, Button і LED Strip — Espressif ([ESP-IDF](https://github.com/espressif/esp-idf/blob/v6.1/LICENSE), [Button](https://github.com/espressif/esp-iot-solution/blob/be7379fd47a5c787ae50b3a0d6ce6d585ef65045/components/button/license.txt), [LED Strip](https://github.com/espressif/idf-extra-components/blob/65ccbe1918e094bf21e87d6cef08aba000f40432/led_strip/LICENSE), Apache-2.0); SSD1306 — Jonathan Wåhrenberg / Chill-Sam ([MIT](https://github.com/Chill-Sam/esp-ssd1306/blob/d95eaac62a8fc697b0a63cc001ae3dfca48aee66/LICENSE)); шрифт — Adafruit Industries ([BSD](components/speaker_battery/fonts/adafruit/license.txt)).

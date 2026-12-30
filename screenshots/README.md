# Скриншоты

Реальные фото экрана Redmi 7 (`onclite`) с этапов установки LineageOS 24.0 (сборка 20261226). Это не рендеры и не скриншоты других устройств: на кадрах с меню или шапкой Lineage Recovery видно `Product name - onclite`.

Все изображения — JPEG, обрезаны по границам экрана без перспективного искажения, без EXIF/XMP. Оригиналы в репозиторий не входят.

| Файл | Что показывает | Где используется |
|---|---|---|
| `lineage-recovery-menu.jpg` | Главное меню Lineage Recovery 24.0 (20261226), `Product name - onclite` | [README, раздел 5](../README.md#5-lineage-recovery) |
| `adb-sideload.jpg` | Экран `ADB Sideload` с сообщениями `/cache: File exists` | [troubleshooting](../docs/troubleshooting.md#сообщения-failed-to-mount-cache-file-exists) |
| `format-data-cache.jpg` | `Formatting /data`, `Formatting /cache`, `Data wipe complete` | [README, раздел 6.3](../README.md#63-форматирование) |
| `firmware-install-complete.jpg` | Завершение установки firmware 12.5.3.0: `Installation completed`, `Install completed with status 0` | [README, раздел 6.1](../README.md#61-установка-firmware) |
| `rom-install-start.jpg` | Начало установки ROM: `Target: xiaomi/onc/onc:9/...`, `Patching system image unconditionally...` | [README, раздел 6.4](../README.md#64-установка-rom) |
| `rom-install-complete.jpg` | Завершение установки ROM: `Patching system/vendor/dtbo/vbmeta`, `script succeeded: result was [1.000000]`, `Install completed with status 0` | [README, раздел 6.4](../README.md#64-установка-rom) |
| `recovery-cache-errors.jpg` | Меню recovery с логами `Failed to mount /cache: File exists` | [troubleshooting](../docs/troubleshooting.md#сообщения-failed-to-mount-cache-file-exists) |

Пока нет реальных кадров для этапов «проверка модели», «Mi Unlock», fastboot и первого запуска LineageOS. Если они появятся — добавим по тем же правилам.

## Правила

Подходят только изображения, снятые на Redmi 7 (`onclite`), или фотографии его экрана, где однозначно видно `Product name - onclite` / `Version 24.0 (20261226)`.

Не подходят:

- скриншоты и фото других устройств;
- материалы после первого запуска: Gboard, scrcpy, батарея, установленные приложения;
- изображения с серийниками, IMEI, PIN, IP/SSID, аккаунтами, уведомлениями, путями, подписками и т.п.

Полный список требований — в [docs/sources-and-exclusions.md](../docs/sources-and-exclusions.md#правила-для-скриншотов).

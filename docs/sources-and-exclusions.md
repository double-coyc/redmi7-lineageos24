# Источники, проверка и что намеренно исключено

## Первоисточники

Проверено 30.12.2026.

| Что | Ссылка |
|---|---|
| Релиз LineageOS 24.0 (2026-12-26), инструкция по установке | <https://gitlab.com/LineageOS-onc/android/-/releases/2026-12-26> |
| Все релизы LineageOS-onc (GitLab) | <https://gitlab.com/LineageOS-onc/android/-/releases> |
| Firmware 12.5.3.0 (GitHub) | <https://github.com/LineageOS-onc/firmware/releases/tag/12.5.3.0> |
| Тема автора на XDA | <https://xdaforums.com/t/development-rom-onc-17-lineageos-24-0-for-redmi-7-and-y3-signature-spoofing-ota-updates-4-9-kernel.4794009/> |
| LineageOS Wiki: устройство onclite | <https://wiki.lineageos.org/devices/onclite/variant1/> |
| LineageOS Wiki: установка на onclite | <https://wiki.lineageos.org/devices/onclite/install/variant1/> |
| LineageOS Wiki: adb и fastboot | <https://wiki.lineageos.org/adb_fastboot_guide.html> |
| LineageOS FAQ: блокировка загрузчика | <https://wiki.lineageos.org/faq#canshould-i-relock-my-bootloader> |
| Android Platform-Tools | <https://developer.android.com/tools/releases/platform-tools> |
| Mi Unlock (Xiaomi) | <https://en.miui.com/unlock/download_en.html> |

### Что важно знать об источниках

- **Официальная поддержка `onclite` в LineageOS остановлена.** Wiki прямо пишет: устройство больше не поддерживается, инструкция установки относится к LineageOS 21 (Android 14). Мы используем wiki только для официального порядка разблокировки, fastboot и sideload.
- **Наша сборка — неофициальная LineageOS 24.0 (Android 17) от Hadad** (`LineageOS-onc`). Её release notes — главный источник порядка установки для версии от 26.12.2026.
- **Релизы переехали с GitHub на GitLab.** В GitHub-репозитории `LineageOS-onc/android` остались сборки по 18.11.2026. Релизы начиная с 08.12.2026 публикуются в GitLab. Firmware остаётся в GitHub-репозитории `LineageOS-onc/firmware`.
- **Порядок установки в сборке 2026-12-26:** firmware → `Reboot to recovery` → format data → format cache → format system → ROM. В более старых релизах (например, 2026-11-18) порядок был другим: сначала форматирование, потом firmware. Не смешивайте инструкции разных версий.
- **LineageOS Wiki** распространяется по лицензии CC BY-SA 3.0; в README использованы только ссылки и краткий пересказ шагов, без копирования текста wiki.

## Проверенные артефакты

Сборка: `lineage-24.0-20261226-HADADRELEASE-onclite.zip`.

| Файл | Размер, байт | SHA-256 |
|---|---:|---|
| `lineage-24.0-20261226-HADADRELEASE-onclite.zip` | 1 394 897 293 | `2bf0ff24cfb703fc71fe1d8589c642c3068dafe612b63e9b8b0f3d0ea5bf6914` |
| `firmware-12.5.3.0-onclite-signed.zip` | 53 110 359 | `e93ca0dbfe4d3e5fa42cd9ed2df6749ceeeaedef89e36f175bb84a29a70cfb3e` |
| `recovery.img` (из ROM-архива) | 67 108 864 | `243b1ac99213d18de673bb5650dfe1aa4e0acb3786a01a04620e483228bf119b` |

- SHA-256 ROM-архива совпадает с хешем в ссылке на GitLab-пакет релиза 2026-12-26.
- SHA-256 firmware совпадает с digest, указанным GitHub API для ассета релиза `12.5.3.0`.
- `recovery.img`, извлечённый из ROM-архива, побайтово совпадает с `recovery.img` внутри архива.
- Метаданные ROM-архива: `pre-device=onclite,onc`, `post-sdk-level=37`, `post-security-patch-level=2026-12-01`, `ota-type=BLOCK`.
- В release notes 2026-12-26 указано: `LineageOS 24.0 (20261226) | STABLE 1`, Android 17.

## Что намеренно не публикуется

### Опасные и обходные методы

- EDL / Sahara / Firehose, скрипты для загрузчика Qualcomm и работа с разделами через низкоуровневый режим.
- `devinfo`, `frp`, `config` и любые манипуляции с ними; обходы Factory Reset Protection.
- Неофициальная разблокировка загрузчика, «анлокеры», смена региона/аккаунта, обходы проверок Xiaomi.
- MiAssistant/MiFlashPro для перепрошивки стока, fastboot-образы MIUI и полные стоковые архивы.
- Root (Magisk, KernelSU, `addonsu`), модифицированные APK, GApps, патчи Play Integrity/SafetyNet, signature spoofing и прочие модификации.

### Персональные данные и артефакты

- Серийные номера, IMEI/MEID, CPU ID, токены, PIN/пароли/графические ключи.
- IP-адреса, MAC-адреса, SSID, имена хостов, локальные пути и имена пользователей.
- Mi-аккаунт, почта, номера телефонов, контакты, SMS, уведомления, подписки, cookies, логи, UI-дампы.
- Резервные копии данных и разделов, списки приложений, дампы памяти.
- APK-архивы и ROM/firmware-бинарники: в репозитории только ссылки на первоисточники и контрольные суммы.
- Логи и скриншоты с личными данными.

### Другие устройства

Гайд и все материалы — **только про Xiaomi Redmi 7 (`onclite` / `onc`)**.

Не используются и не публикуются материалы других устройств, включая универсальные скриншоты чужого интерфейса MIUI, даже если экран выглядит похоже.

## Скриншоты в репозитории

В `screenshots/` загружены 7 фотографий экрана Redmi 7 (`onclite`) со сборки `24.0 (20261226)`:

- `lineage-recovery-menu.jpg` — главное меню Lineage Recovery;
- `adb-sideload.jpg` — экран `ADB Sideload`;
- `format-data-cache.jpg` — форматирование `data`/`cache`;
- `firmware-install-complete.jpg` — завершение установки firmware 12.5.3.0;
- `rom-install-start.jpg` — начало установки ROM;
- `rom-install-complete.jpg` — завершение установки ROM (`Install completed with status 0`);
- `recovery-cache-errors.jpg` — сообщения `/cache: File exists` в логе recovery.

Все файлы — JPEG-фото Redmi 7, обрезанные по границам экрана без перспективного искажения; EXIF/XMP отсутствуют, персональных данных на кадрах нет. На кадрах с меню или шапкой recovery видно `Product name - onclite`, на кропе лога установки — `xiaomi/onc/onc`. Оригиналы в репозиторий не входят. Назначение файлов и ссылки на разделы — в [screenshots/README.md](../screenshots/README.md).

## Правила для скриншотов

Скриншоты Redmi 7 добавляются в `screenshots/` только если соблюдены все условия:

1. Снято на Redmi 7 (`onclite`) или это фотография его экрана, где видно `Product name - onclite` / `Version 24.0 (20261226)`; текст читается, пропорции не искажены.
2. Сюжет не выходит за рамки гайда: подготовка, разблокировка, fastboot, Lineage Recovery, sideload firmware/ROM, первый запуск. Никаких установленных приложений, Gboard, scrcpy и настроек батареи.
3. Нет персональных данных:
   - серийников, IMEI, PIN, паролей, QR-кодов;
   - IP/MAC/SSID, названий сетей, имени устройства;
   - аккаунтов, почты, номеров, уведомлений, сообщений;
   - путей с именем пользователя, логинов, токенов, подписок.
4. Обрезаны или замазаны статус-бар и уведомления, если там есть лишнее (VPN, аккаунты, время/дата не критичны).
5. Файл переименован по смыслу, без даты/времени/имени пользователя в имени.
6. Перед коммитом проверены метаданные изображения (EXIF/XMP) и отсутствие скрытых слоёв.

Если скриншот не проходит хотя бы один пункт — он не публикуется.

# Источники и проверка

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
| Xiaomi FAQ: Boot Loader Lock Use Introduction FAQ | <https://www.mi.com/global/support/faq/details/KA-07238/> |
| Xiaomi Community: Complete Guide to Unlocking the Bootloader | <https://new.c.mi.com/global/post/101245> |
| MiForge/MiUnlockTool — open-source CLI с выбором SMS/email | <https://github.com/MiForge/MiUnlockTool> |

### Что важно знать об источниках

- **Официальная поддержка `onclite` в LineageOS остановлена.** Wiki прямо пишет: устройство больше не поддерживается, инструкция установки относится к LineageOS 21 (Android 14). Мы используем wiki только для официального порядка разблокировки, fastboot и sideload.
- **Наша сборка — неофициальная LineageOS 24.0 (Android 17) от Hadad** (`LineageOS-onc`). Её release notes — главный источник порядка установки для версии от 26.12.2026.
- **Релизы переехали с GitHub на GitLab.** В GitHub-репозитории `LineageOS-onc/android` остались сборки по 18.11.2026. Релизы начиная с 08.12.2026 публикуются в GitLab. Firmware остаётся в GitHub-репозитории `LineageOS-onc/firmware`.
- **Порядок установки в сборке 2026-12-26:** firmware → `Reboot to recovery` → format data → format cache → format system → ROM. В более старых релизах (например, 2026-11-18) порядок был другим: сначала форматирование, потом firmware. Не смешивайте инструкции разных версий.
- **LineageOS Wiki** распространяется по лицензии CC BY-SA 3.0; в README использованы только ссылки и краткий пересказ шагов, без копирования текста wiki.
- **Условия разблокировки загрузчика.** По Xiaomi FAQ и LineageOS Wiki нужны один и тот же Mi-аккаунт на телефоне и ПК, привязанный номер телефона, рабочая SIM и интернет; один аккаунт может разблокировать 4 устройства за год (1 HyperOS + 3 MIUI) и не чаще одного устройства в 30 дней. Ожидание обычно составляет 168 часов (7 суток); точный срок показывает телефон/Mi Unlock. Redmi 7 работает на MIUI, поэтому ограничения HyperOS (заявка в Xiaomi Community, 30-дневный возраст аккаунта и т.п.) к нему не применяются.
- **CLI `miunlock`.** Open-source клиент MiForge/MiUnlockTool с выбором SMS или email при входе. Не является официальным приложением Xiaomi, но проходит ту же серверную проверку (`/api/v3/ahaUnlock`) и не обходит ожидание и лимиты аккаунта; в гайде описан как альтернатива, если официальное приложение не даёт выбрать email или не приходит SMS.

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

## Что не входит в гайд

- EDL / Sahara / Firehose, `devinfo`, манипуляции с FRP-разделами и прочие обходные восстановления.
- Неофициальная разблокировка загрузчика, «анлокеры», смена региона/аккаунта, обходы проверок Xiaomi.
- MiAssistant/MiFlashPro для перепрошивки стока, fastboot-образы MIUI и полные стоковые архивы.
- Root (Magisk, KernelSU, `addonsu`), модифицированные APK, GApps, патчи Play Integrity/SafetyNet, signature spoofing и прочие модификации.
- Материалы других устройств и перезаливка ROM/firmware/APK: в репозитории только ссылки на первоисточники и контрольные суммы.

# Redmi 7 (onclite) → LineageOS 24.0 (Android 17), без GApps

Пошаговый путь от стоковой MIUI до **первой загрузки LineageOS 24.0** на Xiaomi Redmi 7.

> [!WARNING]
> **Только Xiaomi Redmi 7** — кодовое имя `onclite`, платформа `onc`.
> Не Redmi 7A, не Redmi Note 7 и не любая другая модель. Прошивка не для того устройства может превратить его в кирпич.
>
> **Разблокировка загрузчика стирает все данные.** Сделайте резервную копию заранее.
>
> **Сборка LineageOS 24.0 — неофициальная** (Hadad, проект `LineageOS-onc`). Официальная поддержка `onclite` в LineageOS остановилась на версии 21. Все действия — на ваш риск.
>
> **Гайд заканчивается на первом запуске.** Установка приложений, GApps, root, Gboard, scrcpy, настройка батареи и прочее сюда не входят.

## Содержание

1. [Коротко](#1-коротко)
2. [Что понадобится](#2-что-понадобится)
3. [Подготовка](#3-подготовка)
4. [Официальная разблокировка загрузчика](#4-официальная-разблокировка-загрузчика)
5. [Lineage Recovery](#5-lineage-recovery)
6. [Firmware, форматирование и ROM](#6-firmware-форматирование-и-rom)
7. [Первый запуск — и стоп](#7-первый-запуск--и-стоп)
8. [Если что-то пошло не так](#8-если-что-то-пошло-не-так)
9. [Проверено на сборке](#9-проверено-на-сборке)
10. [Источники](#10-источники)
11. [Что не входит в гайд](#11-что-не-входит-в-гайд)

---

## 1. Коротко

| | |
|---|---|
| Устройство | Xiaomi Redmi 7 (`onclite` / `onc`) |
| Система | LineageOS 24.0, Android 17 (SDK 37), сборка Hadad от 26.12.2026 |
| Файл сборки | `lineage-24.0-20261226-HADADRELEASE-onclite.zip` |
| GApps | нет; гайд для варианта без Google-сервисов |
| Начало | стоковая MIUI с заблокированным загрузчиком |
| Конец | первый запуск LineageOS, экран первичной настройки |

Маршрут:

1. Резервная копия и подготовка ПК.
2. Официальная разблокировка через Mi Unlock (со своим Mi-аккаунтом и ожиданием).
3. Прошивка `recovery.img` из комплекта сборки.
4. Загрузка в Lineage Recovery.
5. Sideload firmware `12.5.3.0`.
6. Перезагрузка в recovery.
7. Форматирование `data`, `cache`, `system`.
8. Sideload ROM.
9. Перезагрузка в систему и первый запуск.

Порядок шагов 5–8 — из официальных release notes сборки от 26.12.2026. В более старых версиях порядок отличался: не переносите старые инструкции на эту сборку.

---

## 2. Что понадобится

### Железо и аккаунты

- Xiaomi Redmi 7 (`onclite`), заряженный минимум наполовину.
- Исправный кабель с передачей данных и USB-порт ПК (лучше USB 2.0 на задней панели, без хабов).
- ПК на Windows 10/11 (в гайде команды для PowerShell; на Linux/macOS команды `adb`/`fastboot` те же).
- Mi-аккаунт с привязанным номером телефона и SIM-карта в телефоне — для официальной разблокировки.
- Стабильный интернет на ПК и телефоне.

### Программы

- [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) — `adb` и `fastboot`.
- [Mi Unlock](https://en.miui.com/unlock/download_en.html) — официальная утилита Xiaomi. LineageOS Wiki также ссылается на [официальный архив версии 7.6.727.43](https://miuirom.xiaomi.com/rom/u1106245679/7.6.727.43/miflash_unlock_en_7.6.727.43.zip).
- Драйверы Xiaomi из комплекта Mi Unlock (`driver_install_64.exe` для 64-битной Windows).
- 7-Zip или другой архиватор.

### Файлы

| Файл | Размер | Откуда |
|---|---:|---|
| `lineage-24.0-20261226-HADADRELEASE-onclite.zip` | 1 394 897 293 Б | [GitLab: релиз 2026-12-26](https://gitlab.com/LineageOS-onc/android/-/releases/2026-12-26) |
| `firmware-12.5.3.0-onclite-signed.zip` | 53 110 359 Б | [GitHub: LineageOS-onc/firmware, релиз 12.5.3.0](https://github.com/LineageOS-onc/firmware/releases/tag/12.5.3.0) |
| `recovery.img` | 67 108 864 Б | **Не скачивается отдельно** — извлекается из корня ROM-архива |

Контрольные суммы — в разделе [«Проверено на сборке»](#9-проверено-на-сборке). Бинарники в этот репозиторий не перезаливаются: только ссылки на первоисточники и хеши.

> [!NOTE]
> В декабре 2026 автор перенёс релизы LineageOS из GitHub в GitLab. На GitHub `LineageOS-onc/android` остались только старые сборки по 18.11.2026. Firmware по-прежнему лежит в GitHub-репозитории `LineageOS-onc/firmware`.

---

## 3. Подготовка

### 3.1. Резервная копия и аккаунты

1. Скопируйте фото, видео, документы, загрузки и прочие файлы внутренней памяти на ПК или в облако.
2. Сохраните контакты, SMS, историю звонков, списки приложений и пароли вручную или штатными средствами MIUI.
3. **Удалите все Google-аккаунты** из настроек телефона до сброса/разблокировки — это снижает риск Factory Reset Protection (FRP).
4. Mi-аккаунт пока нужен для Mi Unlock. Не удаляйте его до завершения разблокировки.
5. Проверьте на стоковой MIUI связь и базовые функции: звонки, SMS, Wi-Fi, камеру, датчики. Если что-то не работает в стоке, в LineageOS это обычно тоже не заработает.

### 3.2. ПК

1. Распакуйте Platform-Tools, например в `C:\platform-tools`.
2. Откройте PowerShell в этой папке и проверьте инструменты:

   ```powershell
   .\adb version
   .\fastboot --version
   ```

   Если папка добавлена в `PATH`, можно писать просто `adb` и `fastboot`.

3. Установите драйверы Xiaomi из комплекта Mi Unlock (`driver_install_64.exe`). При необходимости проверьте в Диспетчере устройств, что телефон определяется без жёлтого треугольника.

### 3.3. Телефон

1. Включите режим разработчика: `Настройки → О телефоне` → нажмите на версию MIUI 7 раз.
2. В `Настройки → Расширенные настройки → Для разработчиков` включите:
   - отладку по USB (`USB debugging`);
   - разблокировку OEM (`OEM unlocking`), если пункт доступен.
3. Подключите телефон к ПК, разрешите отладку с этого компьютера (RSA-ключ).
4. Проверьте, что ПК видит телефон:

   ```powershell
   adb devices
   ```

   В списке должно быть устройство в состоянии `device`.

5. Убедитесь, что это именно Redmi 7:

   ```powershell
   adb shell getprop ro.product.device
   ```

   Ожидаемый ответ — `onclite` или `onc`. Если другое значение — **остановитесь**, это не тот гайд и не та прошивка.

---

## 4. Официальная разблокировка загрузчика

Используется только официальный путь Xiaomi: привязка устройства в MIUI → ожидание → Mi Unlock. Никаких обходов, платных «разблокировок» и сторонних утилит.

1. Войдите в Mi-аккаунт на телефоне. Убедитесь, что к аккаунту привязан номер телефона.
2. Вставьте SIM-карту и включите интернет на телефоне.
3. Откройте `Настройки → Расширенные настройки → Для разработчиков → Статус Mi Unlock` (`Mi Unlock status`).
4. Нажмите «Добавить аккаунт и устройство» (`Add account and device`; в другой локализации MIUI кнопка может называться «Связать аккаунт с устройством») и дождитесь успешной привязки.
5. Если система сообщает, что нужно ждать — ждите. Обычно это **168 часов (7 суток)**, но Xiaomi может назначить срок до 30 дней. Не выходите из аккаунта, не меняйте аккаунт и не делайте сброс в этот период.
6. Скачайте и установите Mi Unlock на ПК. Запустите `driver_install_64.exe` из комплекта, если драйверы ещё не установлены.
7. Перезагрузите телефон в fastboot: выключите его и зажмите **Volume Down + Power** до появления надписи `FASTBOOT` (или выполните `adb reboot bootloader`).
8. Подключите телефон к ПК, запустите Mi Unlock от имени администратора и войдите в **тот же самый** Mi-аккаунт.
9. Следуйте подсказкам программы. Если она пишет «подождите N часов» — ждите и повторите позже. Если разблокировка разрешена, телефон подтвердит её и выполнит сброс данных.
10. После сброса телефон загрузится в MIUI как после покупки. При первичной настройке **не входите в Google-аккаунт** и не настраивайте MIUI глубоко: дальше всё равно будем всё форматировать.
11. Снова включите режим разработчика и отладку по USB: они сбрасываются вместе с данными.

> [!CAUTION]
> После установки Lineage Recovery и LineageOS **не блокируйте загрузчик обратно**. Возврат блокировки возможен только на полностью стоковой прошивке; с кастомным recovery/ROM это приведёт к нерабочему устройству.

Проверка, что загрузчик открыт: при включении появляется предупреждение об открытом загрузчике, а в fastboot устройство видно в `fastboot devices`.

---

## 5. Lineage Recovery

1. Скачайте ROM-архив и firmware-архив по ссылкам из раздела 2. Сверьте SHA-256 (раздел 9).
2. Извлеките `recovery.img` из **корня** ROM-архива. Не берите recovery от других сборок и других устройств.
3. Подключите телефон к ПК и перейдите в fastboot:

   ```powershell
   adb devices
   adb reboot bootloader
   fastboot devices
   ```

   `fastboot devices` должен показать устройство. Если пусто — смотрите [troubleshooting](docs/troubleshooting.md).

4. Прошейте recovery:

   ```powershell
   fastboot flash recovery recovery.img
   ```

   Дождитесь `OKAY` / `Finished`. Если появилась ошибка `Flashing is not allowed in Lock State` — загрузчик всё ещё заблокирован, вернитесь к разделу 4.

5. **Не перезагружайтесь в MIUI.** Если загрузиться в стоковую систему, она может восстановить стоковый recovery.
6. Выключите телефон (долгое удержание кнопки питания) и загрузитесь в recovery: зажмите **Volume Up + Power** и держите до появления логотипа `Redmi`, затем отпустите.
7. Убедитесь, что открылся именно **Lineage Recovery** (логотип LineageOS), а не стоковое меню MIUI. Если открылось стоковое recovery — начните раздел 5 заново.

   <img src="screenshots/lineage-recovery-menu.jpg" alt="Главное меню Lineage Recovery 24.0 (20261226) на Redmi 7, Product name - onclite" width="300">

   *Главное меню Lineage Recovery 24.0 (20261226) на Redmi 7: `Product name - onclite`.*

---

## 6. Firmware, форматирование и ROM

Порядок соответствует release notes сборки `20261226`:

> firmware → перезагрузка в recovery → format data/cache/system → ROM.

### 6.1. Установка firmware

1. В Lineage Recovery выберите `Apply update` → `Apply from ADB`.
2. На ПК проверьте, что телефон в режиме sideload:

   ```powershell
   adb devices
   ```

3. Отправьте firmware:

   ```powershell
   adb sideload firmware-12.5.3.0-onclite-signed.zip
   ```

4. Дождитесь завершения на экране телефона. Это отдельный пакет firmware от автора сборки, а не полный образ MIUI.

   <img src="screenshots/firmware-install-complete.jpg" alt="Завершение установки firmware 12.5.3.0 на Redmi 7: Installation completed, Install completed with status 0" width="300">

   *Завершение установки firmware: пункты 9–12 (`ADSP`, `TrustZone`, `Boot Splash Logo`), `Installation completed`, `Install completed with status 0`.*

### 6.2. Перезагрузка в recovery

1. Вернитесь в главное меню recovery.
2. Выберите `Reboot to recovery` (в зависимости от версии recovery пункт может находиться в `Advanced`).
3. Если пункта нет или recovery не перезагружается — выключите телефон и снова загрузитесь комбинацией **Volume Up + Power**.

### 6.3. Форматирование

В recovery отформатируйте по очереди:

1. `data` — `Factory reset` → `Format data / factory reset` (подтвердите; это удалит шифрование и всю внутреннюю память);
2. `cache` — `Format cache`;
3. `system` — `Format system`.

Названия пунктов могут немного отличаться в зависимости от версии Lineage Recovery. Форматируйте **только** `data`, `cache` и `system`. Не трогайте `boot`, `vendor`, `modem`, `recovery` и другие разделы.

<img src="screenshots/format-data-cache.jpg" alt="Форматирование data и cache в Lineage Recovery: Formatting /data, Formatting /cache, Data wipe complete" width="300">

*Форматирование `data` и `cache`: `Data wipe complete`. Сообщения `Failed to mount /cache: File exists` в логе — штатный шум этой сборки, они не помешали установке; подробнее в [troubleshooting](docs/troubleshooting.md#сообщения-failed-to-mount-cache-file-exists).*

### 6.4. Установка ROM

1. Вернитесь в главное меню: `Apply update` → `Apply from ADB`.
2. Отправьте ROM:

   ```powershell
   adb sideload lineage-24.0-20261226-HADADRELEASE-onclite.zip
   ```

3. Дождитесь завершения установки **на экране телефона**. Не отключайте кабель и не перезагружайте телефон раньше времени.

> [!NOTE]
> `adb` может показывать прогресс до ~45–47 %, а затем вывести `Total xfer: 0.98x` или `adb: failed to read command: No error` / `Success`. Это нормально, если на экране recovery установка завершилась успешно. Ориентируйтесь на экран телефона.

   | Начало установки | Завершение установки |
   |---|---|
   | <img src="screenshots/rom-install-start.jpg" alt="Начало установки LineageOS 24.0: Target xiaomi/onc/onc:9/PKQ1.181021.001/V11.0.3.0.PFLMIXM, Patching system image unconditionally" width="360"> | <img src="screenshots/rom-install-complete.jpg" alt="Завершение установки LineageOS 24.0 на Redmi 7: Patching system/vendor/dtbo/vbmeta, script succeeded: result was [1.000000], Install completed with status 0" width="200"> |

   *Установка ROM: начало (`Patching system image unconditionally...`) и завершение (`Install completed with status 0`). Строка `Target` — fingerprint базы, на которой собрана ROM; это не ошибка.*

4. Дополнения (GApps, root и т.п.) в этом гайде не устанавливаются. Если они вам нужны, ставьте их **до первого запуска** по инструкции автора сборки; после первого запуска уже поздно.
5. Вернитесь в главное меню и выберите `Reboot system now`.

---

## 7. Первый запуск — и стоп

1. После `Reboot system now` начнётся первая загрузка. Она может занимать до 15 минут и дольше на старом телефоне. Не нажимайте кнопки, не перезагружайте и не выдёргивайте батарею/кабель.
2. Дождитесь экрана первичной настройки LineageOS: выбор языка, Wi-Fi, время, PIN/отпечаток.
3. Google-аккаунт система не предложит — GApps в сборке нет. Настройте минимум, чтобы попасть на рабочий стол.
4. Проверьте базовые вещи: Wi-Fi, SIM/звонки/SMS, камеру. Если что-то не работает — не спешите перепрошивать, сначала посмотрите [troubleshooting](docs/troubleshooting.md).

**На этом гайд закончен.** Дальше — установка приложений, клавиатур, scrcpy и прочая эксплуатация; это уже за рамками «до первого запуска».

---

## 8. Если что-то пошло не так

Кратко:

- `adb devices` пусто или `unauthorized` — драйверы, кабель, режим USB, подтверждение RSA на телефоне.
- `fastboot devices` пусто — драйверы Xiaomi, другой USB-порт/кабель, попробуйте USB 2.0.
- `Flashing is not allowed in Lock State` — загрузчик не разблокирован.
- Вместо Lineage Recovery открылось стоковое — вы загрузились в MIUI после прошивки recovery; прошейте recovery снова и сразу загружайтесь в recovery.
- `adb sideload` оборвался на 45–47 % или написал `Total xfer: 0.98x` / `failed to read command: No error` — проверьте экран телефона; часто это нормальное завершение.
- В логах recovery мелькают `ERROR: recovery: ... /cache: File exists` — на этой сборке это не помешало форматированию и установке (примеры на фото в troubleshooting).
- `E3004` — не тот архив или не то устройство.
- Долгий bootloop — проверьте, что порядок был именно такой: firmware → reboot recovery → format data/cache/system → ROM; повторите с чистого листа.

Подробнее — в [docs/troubleshooting.md](docs/troubleshooting.md). Чек-лист — в [docs/checklist.md](docs/checklist.md).

---

## 9. Проверено на сборке

Сборка: `lineage-24.0-20261226-HADADRELEASE-onclite.zip` (LineageOS 24.0, Android 17 / SDK 37, security patch 2026-12-01, `pre-device=onclite,onc`).

| Файл | Размер, байт | SHA-256 |
|---|---:|---|
| `lineage-24.0-20261226-HADADRELEASE-onclite.zip` | 1 394 897 293 | `2bf0ff24cfb703fc71fe1d8589c642c3068dafe612b63e9b8b0f3d0ea5bf6914` |
| `firmware-12.5.3.0-onclite-signed.zip` | 53 110 359 | `e93ca0dbfe4d3e5fa42cd9ed2df6749ceeeaedef89e36f175bb84a29a70cfb3e` |
| `recovery.img` (из ROM-архива) | 67 108 864 | `243b1ac99213d18de673bb5650dfe1aa4e0acb3786a01a04620e483228bf119b` |

`recovery.img`, извлечённый из ROM-архива, побайтово совпадает с `recovery.img` внутри архива.

Проверка на Windows PowerShell:

```powershell
Get-FileHash .\lineage-24.0-20261226-HADADRELEASE-onclite.zip -Algorithm SHA256
Get-FileHash .\firmware-12.5.3.0-onclite-signed.zip -Algorithm SHA256
Get-FileHash .\recovery.img -Algorithm SHA256
```

На Linux/macOS:

```bash
sha256sum lineage-24.0-20261226-HADADRELEASE-onclite.zip firmware-12.5.3.0-onclite-signed.zip recovery.img
```

Хеши относятся только к этой сборке. Если автор выпустил новую версию — скачайте её, сверьте hash со страницей релиза и следуйте инструкции из его release notes.

---

## 10. Источники

- Релиз LineageOS 24.0 (2026-12-26), инструкция по установке: <https://gitlab.com/LineageOS-onc/android/-/releases/2026-12-26>
- Все релизы LineageOS-onc: <https://gitlab.com/LineageOS-onc/android/-/releases>
- Firmware 12.5.3.0: <https://github.com/LineageOS-onc/firmware/releases/tag/12.5.3.0>
- Тема автора на XDA: <https://xdaforums.com/t/development-rom-onc-17-lineageos-24-0-for-redmi-7-and-y3-signature-spoofing-ota-updates-4-9-kernel.4794009/>
- LineageOS Wiki — информация об устройстве: <https://wiki.lineageos.org/devices/onclite/variant1/>
- LineageOS Wiki — установка (официально для LineageOS 21, полезна для раздела про разблокировку, fastboot и sideload): <https://wiki.lineageos.org/devices/onclite/install/variant1/>
- LineageOS Wiki — настройка adb и fastboot: <https://wiki.lineageos.org/adb_fastboot_guide.html>
- Android Platform-Tools: <https://developer.android.com/tools/releases/platform-tools>
- Официальная страница Mi Unlock: <https://en.miui.com/unlock/download_en.html>
- LineageOS FAQ — можно ли снова заблокировать загрузчик: <https://wiki.lineageos.org/faq#canshould-i-relock-my-bootloader>

---

## 11. Что не входит в гайд

Гайд намеренно ограничен официальным маршрутом разблокировки и штатной установкой через Lineage Recovery.

Не рассматриваются и не публикуются:

- EDL / Firehose / Sahara, `devinfo`, манипуляции с FRP-разделами и прочие обходные восстановления;
- неофициальная разблокировка загрузчика, смена региона/аккаунта, обходы проверок;
- root, Magisk, KernelSU, модифицированные APK, GApps и Windows-утилиты для прошивки;
- персональные данные: серийники, IMEI, PIN/пароли, IP/MAC/SSID, почта, подписки, резервные копии, логи и скриншоты с личной информацией;
- скриншоты и материалы других устройств.

Подробности и правила для скриншотов — в [docs/sources-and-exclusions.md](docs/sources-and-exclusions.md) и [screenshots/README.md](screenshots/README.md).

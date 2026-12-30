# Troubleshooting: Redmi 7 (`onclite`) → LineageOS 24.0

Только безопасные действия в рамках официального маршрута: Mi Unlock → fastboot → Lineage Recovery → sideload. Никаких EDL/Firehose, `devinfo`, сброса FRP-раздела и прочих обходов.

## Диагностика

```powershell
adb devices
adb shell getprop ro.product.device
adb reboot bootloader
fastboot devices
```

Ожидаемо:

- `adb devices` — устройство в состоянии `device` (или `sideload` в режиме sideload);
- `getprop ro.product.device` — `onclite` или `onc`;
- `fastboot devices` — устройство в fastboot.

Если `adb`/`fastboot` не находятся, запускайте их из папки Platform-Tools как `.\adb.exe` и `.\fastboot.exe` или добавьте папку в `PATH`.

## ПК не видит телефон в ADB

- Проверьте кабель: нужен кабель с передачей данных, не только зарядный.
- Попробуйте другой USB-порт, желательно USB 2.0 на задней панели ПК, без хабов.
- На телефоне выберите режим USB «Передача файлов» и подтвердите запрос отладки по USB (RSA-ключ).
- Установите драйверы Xiaomi из Mi Unlock (`driver_install_64.exe`).
- Проверьте Диспетчер устройств: не должно быть неизвестных устройств с жёлтым треугольником.
- Перезапустите ADB:

  ```powershell
  adb kill-server
  adb start-server
  adb devices
  ```

## ПК не видит телефон в fastboot

- Убедитесь, что телефон действительно в fastboot: на экране надпись `FASTBOOT`.
- Установите драйверы Xiaomi; в Диспетчере устройств устройство может называться `Android Bootloader Interface` или `Kedacom USB Device`.
- Попробуйте другой кабель/порт, USB 2.0 или хаб.
- На Windows 10/11 может помочь отключение быстрой загрузки и перезагрузка ПК.
- Проверьте: `fastboot devices`. Если снова пусто — другой USB-порт/кабель/драйвер.

## Mi Unlock не видит телефон или не разблокирует

- Запустите Mi Unlock от имени администратора.
- Установите драйверы Xiaomi из комплекта Mi Unlock.
- Телефон должен быть в fastboot (`fastboot devices`), SIM вставлена, интернет на телефоне работает.
- На телефоне и на ПК должен быть **один и тот же** Mi-аккаунт; к аккаунту привязан номер телефона.
- Проверьте лимиты аккаунта: не чаще одного устройства раз в 30 дней; до 4 устройств в год (1 HyperOS + 3 MIUI). Ограничения HyperOS (заявка в Xiaomi Community, 30-дневный возраст аккаунта, уровень Community) для Redmi 7 на MIUI не нужны.
- Если приложение пишет «подождите N часов» (`Please unlock after ... hours`) — это официальный срок. Ждите, не выходите из аккаунта, не меняйте его и не делайте сброс: таймер сбросится. Телефон должен выходить в сеть.
- Если при входе на ПК официальное приложение не даёт выбрать способ подтверждения или не приходит SMS — используйте CLI `miunlock`: при входе доступен выбор SMS или email (см. [раздел 4.4 README](../README.md#44-подтверждение-аккаунта-на-пк-sms-или-email-через-cli)). Тот же Mi-аккаунт, те же проверки и сроки Xiaomi.
- `The current unlocked account does not correspond...` / «аккаунт и устройство не совпадают»: проверьте один и тот же аккаунт на телефоне и ПК, привязку в `Статус Mi Unlock` и срок ожидания. Не меняйте аккаунт и не сбрасывайте телефон.
- `Insufficient account privileges or limited account`: аккаунт ограничен Xiaomi; обходов нет — обратитесь в официальную поддержку или используйте другой аккаунт.
- `Account and device inconsistent` / «Account query abnormal»: проверьте тот же аккаунт, привязку и ожидание; в официальном FAQ Xiaomi для части версий MIUI рекомендуется отключить защиту аккаунта (`Аккаунт → Безопасность и вход → Защита аккаунта`, если пункт есть).
- Ошибки аккаунта/региона/лимита устройств решаются только через официальную поддержку Xiaomi. Обходные пути в этом гайде не рассматриваются.

## `FAILED (remote: 'Flashing is not allowed in Lock State')`

Загрузчик всё ещё заблокирован. Завершите официальную разблокировку через Mi Unlock (раздел 4 README) и повторите `fastboot flash recovery recovery.img`.

## После прошивки recovery открывается стоковое recovery или MIUI

Причина: телефон успел загрузиться в MIUI, и она восстановила стоковый recovery.

Что делать:

1. Снова переведите телефон в fastboot (Volume Down + Power или `adb reboot bootloader`).
2. Повторите `fastboot flash recovery recovery.img`.
3. **Не перезагружайте телефон в систему.** Выключите его и загрузитесь в recovery: **Volume Up + Power** до логотипа `Redmi`.
4. Убедитесь, что виден логотип LineageOS / Lineage Recovery.

## Ошибки `adb sideload`

### `E3004` или «This package is for device...»

Архив не для Redmi 7 (`onclite`/`onc`) либо повреждён. Проверьте имя файла, SHA-256 и устройство:

```powershell
adb shell getprop ro.product.device
```

Не продолжайте прошивку чужого архива.

### `Signature verification failed`

Архив повреждён или это не та сборка. Скачайте файл заново, сверьте SHA-256. Для firmware/ROM от Hadad из этого гайда проверка подписи должна проходить; не отключайте проверку «наугад».

### Прогресс остановился на 45–47 %, `Total xfer: 0.98x`, `failed to read command: No error/Success`

Часто это штатное завершение sideload: `adb` показывает передачу файла, а не установку. Смотрите на **экран телефона**:

- если recovery сообщает об успешной установке — всё в порядке, возвращайтесь в меню;
- если на телефоне ошибка — зафиксируйте её текст и проверьте, какой файл и на каком шаге вы устанавливали.

Не отключайте кабель, пока на экране не появится результат.

### `adb devices` пусто в режиме sideload

- На телефоне должно быть выбрано `Apply update` → `Apply from ADB`.
- Проверьте кабель/порт.
- Выполните `adb devices` ещё раз; устройство должно быть в состоянии `sideload`.

### Сообщения `Failed to mount /cache: File exists`

В Lineage Recovery 24.0 на Redmi 7 перед установкой и во время форматирования в логе могут появляться строки вида:

```text
ERROR: recovery: [libfs_mgr] Failed to mount /cache: File exists
ERROR: recovery: Can't mount /cache/recovery/last_install
ERROR: recovery: [libfs_mgr] Failed to mount for path [/cache/recovery/command]
```

На реальном устройстве эти сообщения не помешали завершить форматирование (`Data wipe complete`) и установку firmware/ROM (`Install completed with status 0`). Ориентируйтесь на итоговые строки операций; если установка прервалась с другой ошибкой — смотрите её текст.

| Меню recovery с логами `/cache` | Экран `ADB Sideload` |
|---|---|
| <img src="../screenshots/recovery-cache-errors.jpg" alt="Lineage Recovery на Redmi 7 с сообщениями Failed to mount /cache: File exists" width="280"> | <img src="../screenshots/adb-sideload.jpg" alt="Экран ADB Sideload в Lineage Recovery на Redmi 7" width="280"> |

## Bootloop после установки ROM

Если телефон висит на заставке дольше 20–25 минут:

1. Убедитесь, что порядок был именно такой (для сборки 2026-12-26):
   - firmware `12.5.3.0`;
   - `Reboot to recovery`;
   - форматирование `data`, `cache`, `system`;
   - ROM `24.0`;
   - никаких дополнений после ROM.
2. Проверьте, что форматировался именно `data` (Format data / factory reset), а не просто «wipe».
3. Перезагрузитесь в Lineage Recovery (Volume Up + Power) и повторите шаги 6.1–6.4 с чистого листа.
4. Убедитесь, что скачаны файлы именно для `onclite`/`onc` и их SHA-256 совпадают.
5. Если ничего не помогает — проверьте раздел Issues/обсуждений автора сборки. **Не используйте EDL/FRP-обходы** как «быстрое решение».

## FRP / запрос старого Google-аккаунта после первого запуска

Профилактика: удалить все Google-аккаунты из настроек стоковой MIUI **до** разблокировки/сброса и не входить в Google при первичной настройке MIUI после разблокировки.

Если FRP всё же сработал: в FAQ автора сборки описан способ через fastboot, но в этот гайд он намеренно не включён. Обратитесь к первоисточникам (release notes / XDA) или в официальную поддержку. Не вводите случайные команды из форумов.

## Телефон не входит в fastboot после ошибки

- Долгое удержание Power (10–15 секунд) — принудительное выключение.
- Затем Volume Down + Power — fastboot.
- Если телефон не реагирует на кнопки, поставьте на зарядку на 15–20 минут и повторите.

## Что не делать

- Не прошивать `boot`, `vendor`, `modem`, `devinfo`, `frp`, `config` и прочие разделы «наугад».
- Не использовать MiAssistant, EDL/Firehose, `devinfo`-модификации, FRP-обходы и сторонние «анлокеры».
- Не блокировать загрузчик обратно, пока установлены Lineage Recovery/LineageOS.
- Не публиковать логи и скриншоты без очистки персональных данных.

# Dashbord 1.1 — задачи отдела

Онлайн-версия: https://luxtendebant-ux.github.io/Dashbord_1.1/

| Файл | Назначение |
|---|---|
| `index.html` | Дашборд (одним файлом) |
| `manifest.webmanifest`, `sw.js`, `icons/` | Установка как приложение (PWA) и работа без сети |
| `app/Dashbord_1.1.apk` | Приложение для Android |
| `android/` | Исходный проект Android (Trusted Web Activity) |

## Данные
Данные хранятся в браузере каждого сотрудника (localStorage) и на GitHub не передаются. Обмен между сотрудниками и устройствами — через основную книгу Excel (раздел «Excel и обмен»).

## Приложение для Android
Открывает онлайн-версию в движке Chrome: данные общие с Chrome на этом телефоне, обновления дашборда приходят автоматически, переустанавливать APK не нужно.

Установка: скачать APK → разрешить установку из этого источника → установить.

Адресная строка вверху исчезнет после размещения `android/assetlinks.json` по адресу `https://luxtendebant-ux.github.io/.well-known/assetlinks.json` (репозиторий `luxtendebant-ux.github.io`).

Сборка: `cd android && gradle assembleRelease` (JDK 17+, Android SDK 34). Ключ подписи и `signing.properties` в репозиторий не входят — хранить отдельно; без них обновление с той же подписью невозможно.

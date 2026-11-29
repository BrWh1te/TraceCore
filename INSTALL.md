# Installation / Установка

## Current release / Актуальная версия

**TraceCore v0.19 Alpha**

[Download TraceCore](https://github.com/BrWh1te/TraceCore/releases/tag/v0.19.0-alpha)

## System requirements

- Windows 10/11 x64.
- Self-contained application.
- No separate .NET SDK or runtime installation required.
- Internet connection is required only for downloading and checking updates.

## Installation

1. Download the installer from the official GitHub release page.
2. Verify the published SHA-256 checksum.
3. Run the installer.
4. Launch TraceCore using the desktop shortcut.

The installer is not digitally signed. Windows may display a security warning. Verify the file's origin and checksum. Do not disable Windows security features.

## SHA-256 verification

Open PowerShell in the download directory and run:

`Get-FileHash .\TraceCore_v0.19_Alpha_Setup.exe -Algorithm SHA256`

Compare the result with the published SHA-256 checksum.

## Updates

Open Settings → About and click Check for updates.

If a newer version is available, open its release page and download the installer.

Installation is currently manual. In-place updates are not yet supported.

## Local data

Application files:

`%LOCALAPPDATA%\Programs\TraceCore`

Local application data:

`%LOCALAPPDATA%\TraceCore`

Back up local application data before updating or uninstalling.

---

# Инструкция на русском языке

## Системные требования

- Windows 10/11 x64.
- Автономная сборка приложения.
- Установка .NET SDK и среды выполнения не требуется.
- Интернет необходим только для скачивания и проверки обновлений.

## Установка

1. Скачайте установщик с официальной страницы релиза.
2. Проверьте контрольную сумму SHA-256.
3. Запустите установщик.
4. Откройте TraceCore через ярлык на рабочем столе.

Установщик не имеет цифровой подписи. Windows может отображать предупреждение безопасности. Проверяйте источник файла и контрольную сумму. Не отключайте средства защиты Windows.

## Обновление программы

1. Откройте настройки TraceCore.
2. Нажмите «Проверить обновления».
3. При наличии новой версии откройте страницу релиза.
4. Скачайте новый установщик.
5. Закройте TraceCore.
6. Создайте резервную копию локальных данных.
7. Переименуйте папку `%LOCALAPPDATA%\Programs\TraceCore` в `TraceCore_old`.
8. Запустите новый установщик.
9. Убедитесь в корректной работе новой версии.

После успешной проверки резервную папку предыдущей установки можно удалить.

## Удаление программы

1. Полностью закройте TraceCore.
2. Удалите папку `%LOCALAPPDATA%\Programs\TraceCore`.
3. Удалите ярлыки приложения.

Для сохранения истории, настроек и базы знаний не удаляйте папку `%LOCALAPPDATA%\TraceCore`.

Стандартный деинсталлятор и установка поверх предыдущей версии пока не реализованы.

## Статус разработки

TraceCore находится на стадии Alpha. Возможны ошибки и ограничения функциональности. Совместимость со всеми конфигурациями Windows не гарантируется.

## Licensing / Лицензирование

Free for personal, non-commercial use.

Organizational, professional and commercial installation or evaluation requires prior written approval.

Бесплатно для личного некоммерческого использования.

Установка, тестирование и использование в организациях, а также профессионческое и коммерческое использование требуют предварительного письменного разрешения правообладателя.

See / Подробнее: [LICENSING.md](LICENSING.md).

---

Copyright © 2026 brwh1te.
All rights reserved. Все права защищены.

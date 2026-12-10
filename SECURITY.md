# TraceCore — Incident Intelligence

## Политика безопасности / Security Policy

**Русский** | [English](#english)

**Автор:** brwh1te  
**Редакция для версии 0.21.10 Alpha**

### 1. Принципы безопасности

TraceCore разработан с учётом следующих принципов:

- Локальная обработка пользовательских данных.
- Отсутствие обязательного подключения к облачным сервисам.
- Отсутствие встроенной телеметрии разработчика.
- Контролируемая пользователем загрузка обновлений.
- Проверка целостности загружаемых компонентов.
- Сохранение пользовательских данных при штатном обновлении.

### 2. Безопасность локального ИИ

Локальный сервер искусственного интеллекта использует интерфейс обратной связи `127.0.0.1`.

Взаимодействие приложения с сервером модели предусматривает использование случайно генерируемого ключа доступа.

Для обработки запросов не требуется подключение к внешним сервисам искусственного интеллекта.

Ответы модели необходимо проверять перед практическим применением. Рекомендации ИИ не являются основанием для автоматического выполнения команд в информационных системах.

### 3. Обновления и установка компонентов

Официальным источником распространения TraceCore является:

https://github.com/BrWh1te/TraceCore

Механизм обновления и установщик дополнительного AI-пакета предусматривают проверку контрольных сумм SHA-256 и проверку путей при распаковке архивов.

При штатном обновлении приложения предусматривается сохранение предыдущей версии в резервной копии.

Проверка контрольной суммы позволяет обнаружить повреждение файлов, но не заменяет независимую цифровую подпись.

### 4. Известные ограничения

TraceCore находится на стадии Alpha.

- Независимый аудит безопасности не проводился.
- Независимая цифровая подпись релизных пакетов пока не реализована.
- Пользовательские данные не защищены отдельным механизмом шифрования TraceCore.
- Искусственный интеллект может формировать ошибочные или потенциально небезопасные рекомендации.
- Наличие механизмов проверки целостности не гарантирует абсолютную безопасность.

### 5. Сообщение об уязвимостях

Не публикуйте в открытых GitHub Issues:

- Пароли, токены и ключи доступа.
- Конфиденциальные журналы.
- Персональные данные.
- Подробности эксплуатации уязвимостей.
- Внутреннюю информацию организаций.

При обнаружении предполагаемой уязвимости используйте функцию GitHub Private Vulnerability Reporting, если она доступна.

В противном случае запросите конфиденциальный канал связи с разработчиком, не раскрывая чувствительную информацию публично.

### 6. Содержание сообщения

При обращении рекомендуется указать:

- Версию TraceCore.
- Версию операционной системы Windows.
- Описание обнаруженной проблемы.
- Последовательность действий для воспроизведения.
- Ожидаемый и фактический результат.
- Обезличенный пример, если это возможно.

Для Alpha-версий не гарантируются сроки ответа, исправления ошибок или предоставления технической поддержки.

### 7. Рекомендации пользователям

- Загружайте приложение из официального репозитория.
- Проверяйте происхождение установочных файлов и контрольные суммы.
- Не отключайте антивирусную защиту и другие средства защиты конечных устройств.
- Создавайте резервные копии важных данных.
- Проверяйте рекомендации ИИ перед выполнением.
- Не передавайте конфиденциальные данные третьим лицам без предварительной проверки.

Дополнительная информация:

- [Политика конфиденциальности](PRIVACY.md)
- [Отказ от ответственности](DISCLAIMER.md)
- [Сторонние компоненты](THIRD-PARTY-NOTICES.md)
- [Лицензия TraceCore](LICENSE.ru.txt)

---

## English

[Русская версия](#политика-безопасности--security-policy)

**Author:** brwh1te  
**Revision for version 0.21.10 Alpha**

### 1. Security principles

TraceCore is designed around the following principles:

- Local processing of user data.
- No mandatory connection to cloud services.
- No built-in developer telemetry.
- User-controlled update downloads.
- Integrity verification of downloaded components.
- Preservation of user data during normal updates.

### 2. Local AI security

The local artificial intelligence server uses the `127.0.0.1` loopback interface.

Communication between the application and the model server is designed to use a randomly generated access key.

Request processing does not require external artificial intelligence services.

Model responses must be verified before practical use. AI recommendations do not constitute authorization for automatic command execution in information systems.

### 3. Updates and component installation

The official TraceCore distribution source is:

https://github.com/BrWh1te/TraceCore

The update mechanism and optional AI package installer are designed to verify SHA-256 checksums and validate archive extraction paths.

During normal application updates, the previous version is intended to be preserved as a backup.

Checksum verification helps detect file corruption but does not replace an independent digital signature.

### 4. Known limitations

TraceCore is currently in Alpha.

- No independent security audit has been conducted.
- Independent digital signing of release packages has not yet been implemented.
- User data is not protected by a dedicated TraceCore encryption mechanism.
- Artificial intelligence may generate incorrect or potentially unsafe recommendations.
- Integrity verification mechanisms do not guarantee absolute security.

### 5. Vulnerability reporting

Do not publish the following information in public GitHub Issues:

- Passwords, tokens or access keys.
- Confidential logs.
- Personal data.
- Vulnerability exploitation details.
- Internal organizational information.

For suspected vulnerabilities, use GitHub Private Vulnerability Reporting if available.

Otherwise, request a confidential communication channel with the developer without publicly disclosing sensitive information.

### 6. Report contents

A vulnerability report should include:

- TraceCore version.
- Windows version.
- Description of the issue.
- Steps to reproduce.
- Expected and actual behavior.
- A sanitized example, where possible.

Alpha releases have no guaranteed response time, remediation deadline or technical support commitment.

### 7. User recommendations

- Download the application from the official repository.
- Verify installer origin and checksums.
- Do not disable antivirus software or endpoint protection.
- Back up important data.
- Verify AI recommendations before execution.
- Review confidential information before sharing it with third parties.

Additional information:

- [Privacy Policy](PRIVACY.md)
- [Disclaimer](DISCLAIMER.md)
- [Third-Party Notices](THIRD-PARTY-NOTICES.md)
- [TraceCore License](LICENSE.txt)

---

**TraceCore — Incident Intelligence**  
Analyze. Diagnose. Resolve.

Copyright © 2026 brwh1te. All rights reserved.

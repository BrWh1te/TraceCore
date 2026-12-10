# TraceCore — Incident Intelligence

## Политика конфиденциальности / Privacy Policy

**Русский** | [English](#english)

**Автор:** brwh1te  
**Редакция для версии 0.21.10 Alpha**

### 1. Общие положения

TraceCore разработан для локального анализа журналов, расследования инцидентов, диагностики и мониторинга информационных систем.

Основные функции приложения работают без подключения к интернету.

### 2. Локальная обработка данных

TraceCore обрабатывает данные непосредственно на компьютере пользователя.

В зависимости от используемых функций приложение может хранить:

- Историю анализа журналов.
- Результаты диагностики.
- Пользовательские настройки.
- Записи локальной базы знаний.
- Историю диалогов с искусственным интеллектом.
- Служебные журналы приложения.

В версии 0.21.10 Alpha основные пользовательские данные хранятся в каталоге:

`%LOCALAPPDATA%\TraceCore-Preview020`

Пользователь самостоятельно управляет резервным копированием и удалением локальных данных.

Локальные данные не защищены отдельным механизмом шифрования TraceCore.

### 3. Искусственный интеллект

TraceCore предусматривает использование локальной языковой модели.

Обработка запросов осуществляется непосредственно на компьютере пользователя. Взаимодействие приложения с локальным сервером модели выполняется через интерфейс обратной связи (loopback).

Для работы локального ИИ не требуется использование облачных сервисов искусственного интеллекта, внешних API или регистрация учётной записи.

История диалогов сохраняется локально.

### 4. Сетевые подключения

Подключение к интернету может потребоваться для следующих операций:

- Ручная проверка наличия обновлений.
- Загрузка обновлений приложения.
- Загрузка дополнительного пакета искусственного интеллекта.
- Открытие внешних страниц в браузере.
- Получение зависимостей при самостоятельной сборке приложения.

При проверке обновлений и загрузке компонентов используются ресурсы GitHub.

Внешние сервисы могут получать стандартные технические сведения о сетевом подключении, включая IP-адрес, HTTP-заголовки и информацию о запрашиваемых файлах.

Эти операции не являются частью локального анализа пользовательских журналов.

### 5. Телеметрия и передача данных

В TraceCore не предусмотрена намеренная отправка телеметрии, содержимого анализируемых журналов, истории диалогов с ИИ или записей локальной базы знаний разработчику.

Приложение не предусматривает обязательной регистрации пользователя.

### 6. Конфиденциальная информация

Анализируемые журналы могут содержать конфиденциальные сведения:

- Персональные данные.
- IP-адреса.
- Пароли и токены доступа.
- Имена пользователей.
- Внутренние адреса информационных систем.
- Сведения об инфраструктуре организаций.

Автоматическое маскирование не гарантирует полного удаления конфиденциальной информации.

Перед экспортом, публикацией или передачей журналов, отчётов и диалогов третьим лицам пользователь должен самостоятельно проверить их содержимое.

### 7. Безопасность данных

Пользователь самостоятельно отвечает за безопасность своего компьютера, права доступа к локальным файлам и резервное копирование данных.

TraceCore находится на стадии Alpha. Настоящая политика описывает предусмотренное поведение приложения и не является подтверждением прохождения независимого аудита безопасности.

Дополнительная информация:

- [Политика безопасности](SECURITY.md)
- [Отказ от ответственности](DISCLAIMER.md)
- [Сторонние компоненты](THIRD-PARTY-NOTICES.md)
- [Лицензия TraceCore](LICENSE.ru.txt)

---

## English

[Русская версия](#политика-конфиденциальности--privacy-policy)

**Author:** brwh1te  
**Revision for version 0.21.10 Alpha**

### 1. General provisions

TraceCore is designed for local log analysis, incident investigation, diagnostics and information system monitoring.

The core application features operate without an internet connection.

### 2. Local data processing

TraceCore processes data directly on the user's computer.

Depending on the features used, the application may store:

- Log analysis history.
- Diagnostic results.
- User settings.
- Local knowledge base records.
- AI conversation history.
- Application diagnostic logs.

In version 0.21.10 Alpha, the primary user data directory is:

`%LOCALAPPDATA%\TraceCore-Preview020`

Users are responsible for managing local data backups and deletion.

Local data is not protected by a dedicated TraceCore encryption mechanism.

### 3. Artificial intelligence

TraceCore supports the use of a local language model.

Requests are processed directly on the user's computer. Communication between the application and the local model server takes place through the loopback interface.

Local AI operation does not require cloud AI services, external APIs or account registration.

Conversation history is stored locally.

### 4. Network connections

An internet connection may be required for:

- Manual update checks.
- Downloading application updates.
- Downloading the optional artificial intelligence package.
- Opening external pages in a browser.
- Retrieving dependencies when building the application independently.

GitHub resources are used for update checks and component downloads.

External services may receive standard connection metadata, including IP addresses, HTTP headers and information about requested files.

These operations are separate from local user log analysis.

### 5. Telemetry and data transmission

TraceCore does not intentionally transmit telemetry, analyzed log contents, AI conversation history or local knowledge base records to the developer.

The application does not require mandatory user registration.

### 6. Confidential information

Analyzed logs may contain confidential information, including:

- Personal data.
- IP addresses.
- Passwords and access tokens.
- Usernames.
- Internal system addresses.
- Organizational infrastructure information.

Automatic masking does not guarantee complete removal of confidential information.

Users must review logs, reports and conversations before exporting, publishing or sharing them with third parties.

### 7. Data security

Users are responsible for the security of their computers, local file access permissions and data backups.

TraceCore is currently in Alpha. This policy describes the intended behavior of the application and does not constitute confirmation of an independent security audit.

Additional information:

- [Security Policy](SECURITY.md)
- [Disclaimer](DISCLAIMER.md)
- [Third-Party Notices](THIRD-PARTY-NOTICES.md)
- [TraceCore License](LICENSE.txt)

---

**TraceCore — Incident Intelligence**  
Analyze. Diagnose. Resolve.

Copyright © 2026 brwh1te. All rights reserved.

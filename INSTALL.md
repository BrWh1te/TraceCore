# Установка / Installation

## Current personal installer (v0.18 Alpha)
- Windows 10/11 x64; .NET 8 SDK required.
- Internet may be required to restore build dependencies.
- Run the installer and open the desktop shortcut after successful installation.
- The installer is unsigned; verify its origin and published SHA-256. Do not disable Windows security.
- The current installer does not provide a registered Windows uninstaller. Close TraceCore, locate the application using the shortcut properties and remove the installed application files. Keep `%LOCALAPPDATA%\TraceCore` if you want to retain local data. Back up this directory before upgrading or deleting files.

## Standalone release (planned)
A self-contained Windows x64 build should require neither SDK nor internet during installation. It must be tested on a clean Windows machine before publication. Publish its checksum and applicable .NET third-party notices alongside the installer.

## Updates
In Settings → About, enter the public GitHub repository as `owner/repository` or its HTTPS GitHub URL. Click the update check button. If a newer numeric version is found, open its release page. Installation is manual. Use tags such as `v0.18.0-alpha` and `v0.19.0-alpha`.

## License requirement / Условия использования
Organizational, professional and commercial installation or evaluation requires prior written approval: [LICENSING.md](LICENSING.md). / Установка и тестирование в организации требуют предварительного письменного разрешения.

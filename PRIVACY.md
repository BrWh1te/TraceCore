# Privacy / Конфиденциальность

TraceCore is designed to process logs and incident data locally. History, settings and local knowledge are stored under `%LOCALAPPDATA%\TraceCore`. Back up or delete these files manually as appropriate.

Manual update checks contact the public GitHub API using the configured repository name and a TraceCore user-agent. GitHub receives ordinary connection metadata such as IP address. Opening a release page uses your browser. The current personal installer may contact package sources during compilation. These network operations are distinct from local log analysis.

No intentional telemetry or upload of analyzed logs is part of the described functionality. Masking is incomplete: logs can contain credentials, IP addresses, names and tokens. Review and redact all material before sharing it. This document describes the intended behavior, not an independent security audit.

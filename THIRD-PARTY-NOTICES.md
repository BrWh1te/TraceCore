# TraceCore — Incident Intelligence

## Сторонние компоненты / Third-Party Notices

**Русский** | [English](#english)

**Автор:** brwh1te  
**Copyright © 2026 brwh1te. All rights reserved.**

### 1. Общие положения

TraceCore является программным обеспечением с закрытым исходным кодом.

Приложение использует сторонние программные компоненты, распространяемые на условиях собственных лицензий.

Авторская лицензия TraceCore не отменяет и не ограничивает права, предоставленные лицензиями сторонних компонентов.

### 2. Компоненты основного приложения

| Компонент | Версия | Лицензия |
|---|---|---|
| .NET Runtime | 8.0.34 | MIT и сторонние лицензии |
| Windows Desktop Runtime / WPF | 8.0.34 | MIT и сторонние лицензии |
| Microsoft WebView2 SDK | 1.0.2903.40 | BSD-3-Clause согласно файлу LICENSE пакета |

Официальные источники:

- [.NET Runtime](https://github.com/dotnet/runtime)
- [Windows Presentation Foundation](https://github.com/dotnet/wpf)
- [Microsoft WebView2](https://developer.microsoft.com/microsoft-edge/webview2/)

Оригинальные лицензионные документы включаются в каталог `Licenses` дистрибутива TraceCore начиная с версии 0.21.10.

### 3. Компоненты локального искусственного интеллекта

TraceCore предусматривает возможность установки дополнительного пакета локального искусственного интеллекта.

| Компонент | Лицензия |
|---|---|
| Qwen2.5-Coder-7B-Instruct | Apache License 2.0 |
| llama.cpp | MIT |
| NVIDIA CUDA Runtime и cuBLAS | NVIDIA CUDA Toolkit EULA |
| LLVM OpenMP | Apache License 2.0 с исключениями LLVM |

Официальные источники:

- [Qwen2.5-Coder-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-Coder-7B-Instruct)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [NVIDIA CUDA Toolkit EULA](https://docs.nvidia.com/cuda/eula/index.html)
- [LLVM Project](https://github.com/llvm/llvm-project)

Предусмотрена локальная модель в формате GGUF с квантизацией Q4_K_M.

Пакет искусственного интеллекта является дополнительным компонентом и не требуется для использования основных функций TraceCore.

Его публичное распространение осуществляется только после проверки применимых лицензионных и экспортных требований.

### 4. Интеллектуальная собственность

Все права на сторонние компоненты, модели, товарные знаки и технологии принадлежат соответствующим правообладателям.

TraceCore является независимым проектом и не является официальным продуктом Microsoft, NVIDIA, Qwen или LLVM.

### 5. Лицензионные условия

Оригинальные тексты сторонних лицензий имеют приоритет в отношении соответствующих компонентов.

Условия использования собственных компонентов TraceCore определяются [лицензией TraceCore](LICENSE.ru.txt).

---

## English

[Русская версия](#сторонние-компоненты--third-party-notices)

### 1. General provisions

TraceCore is closed-source software.

The application uses third-party software components distributed under their respective licenses.

The proprietary TraceCore license does not override or restrict rights granted by third-party licenses.

### 2. Core application components

| Component | Version | License |
|---|---|---|
| .NET Runtime | 8.0.34 | MIT and third-party licenses |
| Windows Desktop Runtime / WPF | 8.0.34 | MIT and third-party licenses |
| Microsoft WebView2 SDK | 1.0.2903.40 | BSD-3-Clause according to the package LICENSE file |

Official sources:

- [.NET Runtime](https://github.com/dotnet/runtime)
- [Windows Presentation Foundation](https://github.com/dotnet/wpf)
- [Microsoft WebView2](https://developer.microsoft.com/microsoft-edge/webview2/)

Original license documents are included in the `Licenses` directory of the TraceCore distribution starting with version 0.21.10.

### 3. Local artificial intelligence components

TraceCore provides support for an optional local artificial intelligence package.

| Component | License |
|---|---|
| Qwen2.5-Coder-7B-Instruct | Apache License 2.0 |
| llama.cpp | MIT |
| NVIDIA CUDA Runtime and cuBLAS | NVIDIA CUDA Toolkit EULA |
| LLVM OpenMP | Apache License 2.0 with LLVM exceptions |

Official sources:

- [Qwen2.5-Coder-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-Coder-7B-Instruct)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [NVIDIA CUDA Toolkit EULA](https://docs.nvidia.com/cuda/eula/index.html)
- [LLVM Project](https://github.com/llvm/llvm-project)

The planned local model uses the GGUF format with Q4_K_M quantization.

The artificial intelligence package is optional and is not required for the core functionality of TraceCore.

Public distribution is subject to verification of applicable licensing and export requirements.

### 4. Intellectual property

All rights to third-party components, models, trademarks and technologies belong to their respective owners.

TraceCore is an independent project and is not an official product of Microsoft, NVIDIA, Qwen or LLVM.

### 5. License terms

Original third-party license texts take precedence with respect to their corresponding components.

The use of proprietary TraceCore components is governed by the [TraceCore license](LICENSE.txt).

---

**TraceCore — Incident Intelligence**  
Analyze. Diagnose. Resolve.

Copyright © 2026 brwh1te. All rights reserved.

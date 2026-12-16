# openssl-build

为 macOS 和 Windows 应用提供 OpenSSL libcrypto SDK，包含共享库、头文件和 CMake 配置。

[Releases](https://github.com/lazyreno/openssl-build/releases) · [问题反馈](https://github.com/lazyreno/openssl-build/issues)

## 支持范围

| 项目 | 配置 |
|---|---|
| OpenSSL | 3.5.8 |
| 构建形式 | `libcrypto` 共享库 |
| CMake 目标 | `OpenSSL::Crypto` |
| macOS | arm64、x64，最低系统目标 macOS 13.0 |
| Windows | arm64、x64，最低系统目标 Windows 10 |

`x64` 表示 x86_64。SDK 仅打包 `libcrypto`，不提供 `libssl` 或 `OpenSSL::SSL`；需要完整 TLS 库的项目应另行选择包含 `libssl` 的 SDK。

## 获取 SDK

从 Releases 下载匹配平台和架构的 ZIP，同时下载同名 `.sha256` 文件。例如：

```text
openssl-sdk-macos-arm64.zip
openssl-sdk-windows-x64.zip
```

OpenSSL 库版本与 SDK 发布版本分别记录，SDK 版本以 Release 标签和随包 `manifest.json` 为准。

下载后，在 macOS 使用 `shasum -a 256 文件名.zip`，或在 Windows PowerShell 使用 `Get-FileHash 文件名.zip -Algorithm SHA256`。将输出与同名 `.sha256` 文件的第一列比较，一致后解压。

| 路径 | 内容 |
|---|---|
| `include/openssl/` | OpenSSL 头文件 |
| `lib/` | macOS 动态库或 Windows 导入库 |
| `bin/` | Windows libcrypto DLL |
| `cmake/` | OpenSSL 包配置和 `OpenSSL::Crypto` 目标 |
| `manifest.json` | SDK 版本、OpenSSL 版本和目标平台信息 |
| `licenses/` | Apache-2.0 许可文本 |

## 使用方法

将以下配置加入已有应用的 `CMakeLists.txt`，将 `my_app` 替换为实际目标名：

```cmake
find_package(OpenSSL CONFIG REQUIRED)
target_link_libraries(my_app PRIVATE OpenSSL::Crypto)
```

配置应用时，通过 `OpenSSL_DIR` 指向 SDK 的 `cmake` 目录：

```bash
cmake -S . -B build -DOpenSSL_DIR="/path/to/openssl-sdk/cmake"
cmake --build build --config Release
```

Windows 应随应用部署 `bin/` 中的 libcrypto DLL；macOS 应部署 `lib/libcrypto.3.dylib`，并按应用包结构处理动态库路径和签名。

CMake 提供 `OpenSSL_RUNTIME_DIR`、`OpenSSL_LICENSE_DIR` 和 `OpenSSL_MANIFEST_FILE`，可用于定位随包文件。

采用 [Apache License 2.0](LICENSE)，随包许可文本位于 `licenses/Apache-2.0.txt`。

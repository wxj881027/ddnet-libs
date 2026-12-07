# ddnet-libs

Libraries for Linux, Windows and macOS are updated using [ddnet-lib-update.sh](https://github.com/ddnet/ddnet-scripts/blob/master/ddnet-lib-update.sh).

Libraries for Android and Emscripten (WebAssembly) are updated using [gen_libs.sh](https://github.com/ddnet/ddnet/blob/master/scripts/compile_libs/gen_libs.sh).

## WebP（QmClient 专用）

`webp/` 存放 libwebp v1.6.0（含 sharpyuv）的预编译产物，供 QmClient 的皮肤预览 WebP 缓存使用（上游 ddnet-libs 不包含该库）：

- `windows/lib64/`：MSVC 静态库（.lib）
- `android/{lib32,lib64,libarm,libarm64}/`：NDK 交叉编译的静态库（.a）
- `include/`：公共头文件

构建方式：libwebp v1.6.0，静态链接（`BUILD_SHARED_LIBS=OFF`），关闭全部工具程序（cwebp/dwebp/extras/gif2webp/img2webp/vwebp/webpinfo/webpmux/webp_js）。产出流程参考 QmClient 仓库 CI 中「Build WebP for Windows / Android」步骤的历史记录。

## HarmonyOS（QmClient 专用）

`*/harmonyos/libarm64/` 与 `*/include/harmonyos/` 存放 OpenHarmony arm64-v8a（`aarch64-linux-ohos`）预编译依赖，供 QmClient 的 DevEco / OHOS NDK 交叉编译使用：

| 目录 | 内容 |
| --- | --- |
| `sdl/` | SDL3 3.4.20，动态库 `libSDL3.so` |
| `curl/` | libcurl 8.23.0，附带 mbedTLS 静态库 |
| `freetype/` | FreeType 2.15.0，附带 brotli / bz2 |
| `opus/` | libopus / libopusfile / libogg |
| `png/` | libpng 1.6.59 |
| `sqlite3/` | SQLite 3.54.1 |
| `wavpack/` | libwavpack |
| `webp/` | libwebp + sharpyuv |

- 目标三元组：`aarch64-linux-ohos`，使用 OpenHarmony SDK 的 clang 交叉编译。
- HarmonyOS 当前构建不启用 FFmpeg 视频录制和 libwebsockets，因此未包含这两类可选库；Vulkan、zlib、EGL/GLES 使用系统库。
- 初始切片整理自 DDNet-Mobile 的 `ddnet-libs/harmonyos/arm64-v8a` 预编译产物，版本以各 `include/harmonyos` 头文件为准。

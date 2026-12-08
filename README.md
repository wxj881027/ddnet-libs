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
| `ffmpeg/` | FFmpeg 9.0.2 + libx264，静态库 |

- 目标三元组：`aarch64-linux-ohos`，使用 OpenHarmony SDK 的 clang 交叉编译。
- `sdl/harmonyos/libarm64/libSDL3.so` 在 SDL3 3.4.20 上打了显示模式补丁（`sdl/harmonyos/patches/0001-openharmony-display-modes.patch`）：由 ArkTS 传入 `display.supportedRefreshRates`，补全 `GetDisplayModes` / `SetDisplayMode`，并在 90/270° 旋转时交换宽高。系统合成器仍可能按自身策略保持 120Hz（本机 144 模式存在但 RenderService 未切换）。
- FFmpeg 9.0.2 与 libx264 以静态库形式提供（`ffmpeg/harmonyos/libarm64`，头文件复用仓库根 `ffmpeg/include`），供 QmClient 的视频录制/导出使用；libwebsockets 仍未包含。Vulkan、zlib、EGL/GLES 使用系统库。
- FFmpeg 构建参数：`--enable-static --disable-shared --enable-pic --disable-programs --disable-doc --disable-avdevice --disable-avfilter --disable-network --disable-iconv --disable-sdl2 --disable-vulkan --enable-gpl --enable-libx264`；产物用 `llvm-strip --strip-unneeded` 压缩后再入库。
- 初始切片整理自 DDNet-Mobile 的 `ddnet-libs/harmonyos/arm64-v8a` 预编译产物，版本以各 `include/harmonyos` 头文件为准。

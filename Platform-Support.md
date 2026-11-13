# Platform Support

## 支持矩阵

| 平台 | 架构 | 网络实现 | 获得方式 |
| --- | --- | --- | --- |
| Windows | x64 | WinHTTP | 发布构建 · 已测试 |
| Windows | x86 | WinHTTP | 发布构建 |
| Windows | arm64 | WinHTTP | 发布构建 |
| Linux | x64 | libcurl | 发布构建 · 已测试 |
| Linux | x86 | libcurl | 发布构建 |
| Linux | arm64 | libcurl | 发布构建 |
| macOS | x64 | libcurl（系统） | 发布构建 |
| macOS | arm64 | libcurl（系统） | 发布构建 |
| Android Termux | arm64 | libcurl | Termux 内源码编译 |

## 依赖

| 平台 | 依赖 |
| --- | --- |
| Windows | MSVC（Visual Studio 2022）或 MinGW-w64，CMake ≥ 3.16，Ninja |
| Linux | `build-essential`、`cmake`、`ninja-build`、`libcurl4-openssl-dev`、`pkg-config` |
| macOS | Xcode Command Line Tools、`cmake`、`ninja`（系统自带 libcurl，无需额外安装） |
| Termux | `clang`、`cmake`、`ninja`、`libcurl`、`pkg-config` |

Windows 使用系统自带的 WinHTTP，无需额外安装网络库。

## 构建

### Windows（MSVC）

```powershell
cmake -S main -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
```

arm64 使用 `-A ARM64`。

### Windows（MinGW-w64，静态链接）

```bash
# x64
cmake -S main -B build-win64 -G Ninja \
  -DCMAKE_C_COMPILER=x86_64-w64-mingw32-gcc \
  -DCMAKE_CXX_COMPILER=x86_64-w64-mingw32-g++ \
  -DCMAKE_SYSTEM_NAME=Windows \
  -DCMAKE_EXE_LINKER_FLAGS=-static
cmake --build build-win64

# x86
cmake -S main -B build-win32 -G Ninja \
  -DCMAKE_C_COMPILER=i686-w64-mingw32-gcc \
  -DCMAKE_CXX_COMPILER=i686-w64-mingw32-g++ \
  -DCMAKE_SYSTEM_NAME=Windows \
  -DCMAKE_EXE_LINKER_FLAGS=-static
cmake --build build-win32
```

### Linux x64 / arm64

```bash
sudo apt-get install -y build-essential cmake ninja-build libcurl4-openssl-dev pkg-config
cmake -S main -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

### Linux 交叉编译（aarch64 / i686）

```bash
# aarch64
cmake -S main -B build-arm64 -G Ninja \
  -DCMAKE_C_COMPILER=aarch64-linux-gnu-gcc \
  -DCMAKE_CXX_COMPILER=aarch64-linux-gnu-g++ \
  -DCMAKE_SYSTEM_NAME=Linux

# i686
cmake -S main -B build-x86 -G Ninja \
  -DCMAKE_C_COMPILER=i686-linux-gnu-gcc \
  -DCMAKE_CXX_COMPILER=i686-linux-gnu-g++ \
  -DCMAKE_SYSTEM_NAME=Linux
```

> 交叉编译需要目标架构的 libcurl 开发包；发布流程中 x86 产物是在 `i386/debian` 容器里原生构建的。

### macOS x64 / arm64

```bash
xcode-select --install
cmake -S main -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build

# 指定架构
cmake -S main -B build-arm64 -G Ninja -DCMAKE_OSX_ARCHITECTURES=arm64
cmake -S main -B build-x64 -G Ninja -DCMAKE_OSX_ARCHITECTURES=x86_64

# 使用 Homebrew 的 curl（可选）
cmake -S main -B build -G Ninja -DCMAKE_PREFIX_PATH=$(brew --prefix curl)
```

### Android Termux（arm64）

```bash
pkg install clang cmake ninja libcurl pkg-config
cmake -S main -B build -G Ninja -DCMAKE_PREFIX_PATH="$PREFIX"
cmake --build build
```

> Android NDK 工具链默认不提供 libcurl，直接使用 NDK 构建需要自行编译 libcurl 并配置 `CMAKE_PREFIX_PATH`；在 Termux 中通过 `pkg install libcurl` 即可。

## 测试

端到端测试使用本地 HTTP 回声服务器，不依赖真实站点：

```bash
python tests/run_tests.py build/noldoj
```

覆盖内容：

- `--version` 与 `help api`
- `auth tokeninfo` 请求
- `api` GET 查询参数与认证头
- `api` POST 类型化 JSON 请求体
- 自定义请求头与 `--include`
- `api --input`（标准输入请求体）
- 404 错误处理
- 配置文件路径

测试只在 **Windows x64** 与 **Linux x64** 上运行，其余平台只做构建。

## 持续集成与发布

- `.github/workflows/ci.yml`：每次 push / PR 在 Windows x64 与 Linux x64 上构建并运行测试。
- `.github/workflows/release.yml`：提交信息为 `build X.Y.Z` 时自动构建全部平台并创建 GitHub Release，发布说明为自上一个 Release 以来的全部提交信息。

```bash
git commit --allow-empty -m "build 1.0.1"
git push origin main
```

发布产物：

| 产物 | 平台 | 是否测试 |
| --- | --- | --- |
| `noldoj-linux-x64` | Linux x64 | 是 |
| `noldoj-linux-arm64` | Linux arm64 | 否 |
| `noldoj-linux-x86` | Linux x86 | 否 |
| `noldoj-windows-x64.exe` | Windows x64 | 是 |
| `noldoj-windows-x86.exe` | Windows x86 | 否 |
| `noldoj-windows-arm64.exe` | Windows arm64 | 否 |
| `noldoj-macos-arm64` | macOS arm64 | 否 |
| `noldoj-macos-x64` | macOS x64 | 否 |

Android / Termux 的产物依赖 Termux 自身的 libcurl，无法在 CI 中交叉产出，请在 Termux 内按上面的命令从源码编译。

也可以手动触发 Release 工作流，并填写版本号。

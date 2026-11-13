# Platform Support

## 支持矩阵

| 平台 | 架构 | 网络实现 | 状态 |
| --- | --- | --- | --- |
| Windows | x64 | WinHTTP | 已构建并测试 |
| Windows | x86 | WinHTTP | 发布构建 |
| Windows | arm64 | WinHTTP | 源码支持 |
| Linux | x64 | libcurl | 已构建并测试（CI） |
| Linux | x86 | libcurl | 源码支持 |
| Linux | arm64 | libcurl | 源码支持 |
| Android Termux | arm64 | libcurl | 源码支持 |

## 依赖

| 平台 | 依赖 |
| --- | --- |
| Windows | MSVC（Visual Studio 2022）或 MinGW-w64，CMake ≥ 3.20，Ninja |
| Linux | `build-essential`、`cmake`、`ninja-build`、`libcurl4-openssl-dev`、`pkg-config` |
| Termux | `clang`、`cmake`、`ninja`、`libcurl`、`pkg-config` |

Windows 使用系统自带的 WinHTTP，无需额外安装网络库。

## 构建

### Windows（MSVC）

```powershell
cmake -S main -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
```

### Windows（MinGW-w64，x64 静态链接）

```bash
x86_64-w64-mingw32-g++ --version
cmake -S main -B build-win64 -G Ninja \
  -DCMAKE_C_COMPILER=x86_64-w64-mingw32-gcc \
  -DCMAKE_CXX_COMPILER=x86_64-w64-mingw32-g++ \
  -DCMAKE_SYSTEM_NAME=Windows \
  -DCMAKE_EXE_LINKER_FLAGS=-static
cmake --build build-win64
```

### Linux x64

```bash
sudo apt-get install -y build-essential cmake ninja-build libcurl4-openssl-dev pkg-config
cmake -S main -B build -G Ninja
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

## 持续集成

- `.github/workflows/ci.yml`：每次 push / PR 在 Windows x64 与 Linux x64 上构建并运行测试。
- `.github/workflows/release.yml`：提交信息为 `build X.Y.Z` 时自动构建 Linux x64、Windows x64/x86 并创建 GitHub Release，发布说明为自上一个 Release 以来的全部提交信息。

```bash
git commit -m "build 1.0.1"
git push origin main
```

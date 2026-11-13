# Getting Started

## 1. 获取可执行文件

### 方式 A：从 Releases 下载

在 <https://github.com/dxxjudges/noldoj-cli/releases> 下载对应平台的产物：

- `noldoj-linux-x64`：Linux x86_64
- `noldoj-windows-x64.exe`：Windows x86_64
- `noldoj-windows-x86.exe`：Windows 32 位

Linux 上赋予执行权限并放入 `PATH`：

```bash
chmod +x noldoj-linux-x64
mv noldoj-linux-x64 ~/.local/bin/noldoj
```

Windows 上将 exe 放到任意目录并加入 `PATH` 即可。

### 方式 B：从源码构建

```bash
git clone https://github.com/dxxjudges/noldoj-cli.git
cd noldoj-cli

cmake -S main -B build -G Ninja
cmake --build build
```

详见 [Platform-Support](Platform-Support)。

## 2. 添加站点

`noldoj` 支持同时配置多个站点。每个站点需要一个**私人令牌**（Personal Access Token）。

```bash
noldoj site add --name main --url https://oj.example.com --token "<PAT>"
noldoj site use --name main
noldoj site show
```

也可以直接使用完整地址而无需命名：

```bash
noldoj --site https://oj.example.com --access-token "<PAT>" system health
```

## 3. 验证

```bash
noldoj --version
noldoj auth status       # 查看本地保存的令牌状态（不联网）
noldoj auth tokeninfo    # 请求服务端，确认令牌类型与权限范围
noldoj system health     # 健康检查
```

## 4. 开始使用

```bash
noldoj help                # 分组总览
noldoj help problem        # 某分组的命令与选项
noldoj problem list --page 1 --limit 20
noldoj submission create --problem-id 1001 --language cpp --source-file main.cpp --watch
```

## 配置文件位置

| 平台 | 目录 |
| --- | --- |
| Windows | `%USERPROFILE%\.noldoj-cli` |
| Linux / Termux | `$HOME/.noldoj-cli` |

可以用 `noldoj config path` 查看实际路径，或在命令中通过 `--config-dir` 临时覆盖。

# NoldOJ CLI Wiki

`noldoj-cli` 是 NoldOJ 评测平台的跨平台命令行客户端。它把平台的主要功能封装成子命令，并提供类似 `gh api` 的通用请求能力。

> CLI 本身不包含题目或数据，也不内置任何服务器地址：必须先用 `noldoj site add` 配置一个可访问的 NoldOJ 站点与私人令牌，否则命令无法工作。

- 站点：<https://nojc.dxxj.de5.net>（文档站，不是 OJ 站点）
- 源码：<https://github.com/dxxjudges/noldoj-cli>
- 发布：<https://github.com/dxxjudges/noldoj-cli/releases>

## 凭据存放位置

| 文件 | 内容 |
| --- | --- |
| `config.json` | 站点地址、默认站点、默认语言 |
| `credentials.json` | 各站点的私人令牌（AES-128-CTR + HMAC-SHA256 加密信封） |
| `master.key` | 仅在系统凭据库不可用时出现，保存 128 位主密钥（0600） |

主密钥由首次启动时生成，默认存入系统凭据库（Windows 凭据管理器 / macOS 钥匙串 / Linux Secret Service）。配置目录：Linux / macOS / Termux 为 `~/.noldoj-cli/`，Windows 为 `%USERPROFILE%\.noldoj-cli\`；用 `noldoj config path` 可查看实际路径。令牌不会上传到任何地方，临时使用可用 `--access-token` 覆盖而不落盘。

## 特性

- **覆盖全站功能**：认证、题目与测试点、提交、比赛、考试、题单、讨论、私信等 28 个分组、200+ 子命令。
- **任意接口请求**：`noldoj api` 支持自定义方法、查询参数、类型化字段、请求头和原始请求体。
- **真正的跨平台**：Windows 使用系统 WinHTTP，Linux、macOS 与 Android Termux 使用 libcurl，发布时统一构建。
- **脚本友好**：默认输出结构化 JSON，支持 `--raw`、`--output` 与标准输入输出组合。
- **大文件友好**：测试数据 ZIP 采用分段流式上传，最大 200 MB 也不整包读入内存。

## 快速开始

```bash
# 添加站点（私人令牌）
noldoj site add --name main --url https://oj.example.com --token "<PAT>"
noldoj site use --name main

# 验证凭据
noldoj auth tokeninfo

# 浏览题目并提交
noldoj problem list --page 1 --limit 20
noldoj submission create --problem-id 1001 --language cpp --source-file main.cpp --watch

# 直接请求任意接口
noldoj api -X GET /problems -f page=1
```

## 文档导航

| 页面 | 内容 |
| --- | --- |
| [Getting-Started](Getting-Started) | 获取可执行文件、配置站点、第一条命令 |
| [Command-Reference](Command-Reference) | 全局选项与全部命令分组 |
| [API-Requests](API-Requests) | `noldoj api` 的方法、字段与请求体规则 |
| [Authentication](Authentication) | 私人令牌、站点切换与凭据存储 |
| [Platform-Support](Platform-Support) | 各平台构建方式与依赖 |
| [Troubleshooting](Troubleshooting) | 常见错误与排查方法 |

在线手册：<https://nojc.dxxj.de5.net/cmdline.html>

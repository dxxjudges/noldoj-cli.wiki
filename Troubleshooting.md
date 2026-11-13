# Troubleshooting

排查任何问题时，先在命令后加 `--verbose`，它会打印请求与响应摘要。

```bash
noldoj --verbose problem list --page 1
```

## 连接与网络

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 连接被拒绝 / 超时 | 地址错误、端口不通、服务未启动 | 确认 `site show` 中的 `base_url`，用 `system health` 检查连通性 |
| TLS 握手失败 | 站点证书无效或系统缺少根证书 | 更新系统证书；自签站点先用可信证书 |
| 返回 HTML 而不是 JSON | URL 指向了网页根而不是接口前缀 | 确认地址应为 `https://host/api/v1`，或让 CLI 自动补全 `/api/v1` |

站点地址规范化规则：尾部斜杠会被去掉；路径为空或仅为 `/` 时自动补 `/api/v1`。

## 认证

| 现象 | 处理 |
| --- | --- |
| `401 Unauthorized` | 令牌无效或已被撤销，重新 `noldoj auth set-token --token "<PAT>"` |
| `403 Forbidden` | 当前账号权限不足（如 admin+ / su 接口），换用有权限的令牌 |
| 明明配置了令牌仍匿名 | 检查是否指向了另一个站点：`noldoj site show`，或显式 `--site` |
| 想确认令牌权限 | `noldoj auth tokeninfo` 查看服务端返回的 `scopes` 与 `expires_at` |

`auth status` 只读取本地凭证，不联网；`auth tokeninfo` 才真正请求服务端。

## 配置

| 现象 | 处理 |
| --- | --- |
| 不知道配置文件在哪 | `noldoj config path` |
| 想看配置内容 | `noldoj config show` |
| 配置损坏导致启动失败 | 备份后删除配置目录中的 `config.json`，或用 `--config-dir` 指定新目录 |
| 多环境互相干扰 | 每个环境使用独立的 `--config-dir` |

```bash
noldoj --config-dir ./tmpcfg site add --name dev --url http://localhost:3000 --token dev-token
noldoj --config-dir ./tmpcfg site show
```

## 构建

| 现象 | 处理 |
| --- | --- |
| Linux 上的 `Could NOT find CURL` | 安装开发包：`sudo apt-get install libcurl4-openssl-dev pkg-config` |
| Termux 上的 `Could NOT find CURL` | `pkg install libcurl pkg-config`，并传 `-DCMAKE_PREFIX_PATH="$PREFIX"` |
| 使用旧缓存导致平台源码不匹配 | 重新配置：`cmake -S main -B build --fresh` |
| Windows 缺少 `winhttp` 链接 | 确认使用 MSVC 或 MinGW-w64，不要使用非 Windows 工具链 |

## 输出与脚本

| 现象 | 处理 |
| --- | --- |
| 输出带缩进，不方便管道处理 | 加 `--raw` 输出紧凑 JSON |
| 需要同时看状态码和响应头 | 加 `-i` / `--include` |
| 需要把结果写入文件 | `-o result.json`，`-o -` 表示标准输出 |
| Windows PowerShell 传入中文参数报编码错误 | 这是控制台参数编码问题，可先把内容写入文件再用 `@文件` 形式传值 |

## 提交与评测

| 现象 | 处理 |
| --- | --- |
| 提交后立刻返回但无结果 | 加 `--watch` 轮询直到判题完成 |
| 编译错误但代码在本地能通过 | 确认 `--language` 与站点支持的语言一致：`noldoj ide languages` |
| 测试数据上传失败 | 检查文件命名（`name.in` / `name.out`）与大小限制（ZIP 最大 200 MB） |

## 仍然无法解决

请附上以下信息提交 Issue：<https://github.com/dxxjudges/noldoj-cli/issues>

- 操作系统与架构
- `noldoj --version` 输出
- 复现命令（使用 `--verbose` 的输出，注意先脱敏令牌）
- 期望结果与实际结果

# Authentication

`noldoj-cli` 只使用**私人令牌**（Personal Access Token，PAT）。令牌长期有效，不需要用户名密码登录，也不需要刷新流程。

## 设置令牌

### 随站点一起添加

```bash
noldoj site add --name main --url https://oj.example.com --token "<PAT>"
```

### 为已有站点更新令牌

```bash
noldoj auth set-token --token "<PAT>"

# 或从文件读取
noldoj auth set-token --token-file ~/.pat
```

### 临时覆盖（不写入本地）

```bash
noldoj --access-token "<PAT>" auth tokeninfo
```

## 查看令牌状态

| 命令 | 是否联网 | 说明 |
| --- | --- | --- |
| `noldoj auth status` | 否 | 显示本地保存的令牌（脱敏）与站点 |
| `noldoj auth tokeninfo` | 是 | 请求服务端，返回凭据类型、权限范围与到期时间 |

`tokeninfo` 返回示例：

```json
{
  "user": { "username": "tester", "role": "user" },
  "token": { "type": "pat", "scopes": ["read", "write"], "expires_at": null }
}
```

## 多站点

```bash
noldoj site add --name main   --url https://oj.example.com      --token "<PAT-A>"
noldoj site add --name mirror --url https://mirror.example.com  --token "<PAT-B>"
noldoj site use --name mirror

noldoj site list
noldoj site show
```

- `--site <name>` 选择命名站点。
- `--site <url>` 直接使用地址，凭证按规范化后的 URL 匹配。
- 未指定 `--site` 时使用配置中的 `default_site`。

## 凭据存储

令牌不落盘明文：`credentials.json` 是加密信封，使用 AES-128-CTR + HMAC-SHA256。

| 内容 | 位置 |
| --- | --- |
| 站点地址、默认站点 | `<配置目录>/config.json` |
| 加密后的私人令牌 | `<配置目录>/credentials.json` |
| 主密钥（128 位） | 系统凭据库；不可用时回退为 `<配置目录>/master.key`（0600） |

配置目录：Windows 为 `%USERPROFILE%\.noldoj-cli\`，Linux / macOS / Termux 为 `$HOME/.noldoj-cli/`。

主密钥在首次启动时由系统密码学随机源生成（16 字节），存入：

| 平台 | 系统凭据库 |
| --- | --- |
| Windows | 凭据管理器，目标名 `noldoj-cli/master-key` |
| macOS | 钥匙串（`security` 命令，服务名 `noldoj-cli`） |
| Linux | Secret Service（`secret-tool`，需安装 libsecret 工具） |
| Termux / 无桌面环境 | 自动回退到 `master.key` 文件 |

`noldoj config path` 会显示实际使用的位置。

注意：

- 旧版本遗留的明文 `credentials.json` 会在首次读取后自动迁移为加密存储。
- 主密钥丢失（如重装系统、清空凭据库）后无法解密旧文件，需要重新执行 `site add ... --token` 写入令牌。
- 删除 `master.key` 或凭据库条目等同于销毁本地令牌副本，服务端仍有效，可用原令牌重新配置。

## 常见认证错误

| 现象 | 处理 |
| --- | --- |
| `401 Unauthorized` | 令牌无效或已撤销，重新执行 `auth set-token` |
| `403 Forbidden` | 令牌权限不足（如管理接口需要 admin+ 或 su） |
| 请求发往错误站点 | 用 `noldoj site show` 确认当前站点，或显式传 `--site` |
| 本地显示有令牌但服务端报错 | `auth status` 看本地状态，`auth tokeninfo` 验证服务端 |

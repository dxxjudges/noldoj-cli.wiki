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

凭证保存在配置目录的 `credentials.json` 中：

| 平台 | 位置 |
| --- | --- |
| Windows | `%USERPROFILE%\.noldoj-cli\credentials.json` |
| Linux / Termux | `$HOME/.noldoj-cli/credentials.json` |

使用 `noldoj config path` 查看实际路径。该文件包含明文令牌，请勿提交到版本库或分享。

## 常见认证错误

| 现象 | 处理 |
| --- | --- |
| `401 Unauthorized` | 令牌无效或已撤销，重新执行 `auth set-token` |
| `403 Forbidden` | 令牌权限不足（如管理接口需要 admin+ 或 su） |
| 请求发往错误站点 | 用 `noldoj site show` 确认当前站点，或显式传 `--site` |
| 本地显示有令牌但服务端报错 | `auth status` 看本地状态，`auth tokeninfo` 验证服务端 |

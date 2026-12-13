# API Requests（noldoj api）

`noldoj api` 允许直接向站点接口发起请求，用法与 `gh api` 类似，不必等待某个接口被封装成子命令。

```text
noldoj api <路径> [选项]
```

## 路径

路径是**相对于站点根**的：

| 写法 | 实际请求 |
| --- | --- |
| `/auth/tokeninfo` | `/api/v1/auth/tokeninfo` |
| `auth/tokeninfo` | `/api/v1/auth/tokeninfo` |
| `/api/v1/auth/tokeninfo` | `/api/v1/auth/tokeninfo`（自动去掉重复前缀） |

## 方法与选项

默认方法为 `GET`。当出现 `--field`（`-f`）、`--raw-field`（`-F`）字段或 `--input` 时默认改为 `POST`；`--paginate` 在未显式指定方法时按 `GET` 处理。显式 `-X` 仅覆盖默认方法时必要。

> **破坏性变更**：`-f` / `-F` 已与 `gh api` 对齐——`-f, --field` 类型化，`-F, --raw-field` 字符串，与旧版相反。

| 选项 | 说明 |
| --- | --- |
| `-X, --method <方法>` | GET / POST / PUT / PATCH / DELETE / HEAD / OPTIONS |
| `-f, --field k=v` | 追加类型化字段，可重复 |
| `-F, --raw-field k=v` | 追加字符串字段，可重复 |
| `-H, --header "K: V"` | 追加请求头，可重复 |
| `--input <JSON\|文件\|->` | 统一请求体入口：JSON 字符串、文件或标准输入 |
| `--paginate` | 自动翻页并输出聚合后的 JSON 数组（仅 GET） |
| `--jq <表达式>` | 内置字段过滤：`.a.b`、`[]`、`\|`、`{k, k2: 表达式}`、字面量 |
| `-i, --include` | 同全局 `-i, --include` |

### 查询参数 vs JSON 请求体

- `GET`、`HEAD`、`DELETE`、`OPTIONS`：字段作为**查询参数**。
- `POST`、`PUT`、`PATCH`：字段组成 **JSON 请求体**。

### 类型化字段（-f）

`-f` 会按 JSON 解析值：

- 数字：`-f time_limit=1000`
- 布尔：`-f is_public=true`
- 空值：`-f provider=null`
- 数组：`-f tags=a,b,c`
- JSON：`-f samples='[{"input":"1 2","output":"3"}]'`
- 文件内容：`-f description=@readme.md`

需要原样字符串时使用 `-F`。

### 原始请求体

```bash
# 从标准输入
cat body.json | noldoj api /problems --input -

# 从文件
noldoj api /problems -X POST --input body.json

# 直接内联 JSON
noldoj api /problems -X POST --input '{"title":"示例"}'
```

`--body-json '<json>'`、`--body-json-file body.json` 为等价旧写法。

### 分页与过滤

`--paginate` 从响应体的 `page` / `pageSize` / `total` 推断终止条件，输出逐页拼接的数组；响应无分页字段时只请求一次。

```bash
noldoj api /problems --paginate -F limit=100
noldoj api /auth/tokeninfo --jq '.scopes'
noldoj api /mods --jq '.data[] | {name, version, mixins: .mixinCount}'
```

## 示例

```bash
# 查询令牌信息
noldoj api /auth/tokeninfo

# GET 带查询参数
noldoj api /problems -F page=1 -F limit=20

# POST 类型化请求体（有字段即默认 POST）
noldoj api /problems \
  -f title=示例题目 \
  -f time_limit=1000 \
  -f is_public=true

# 自定义请求头并查看响应头
noldoj api /problems/1 -i -H "X-Request-Id: demo"

# 内置 jq 过滤（无需外部 jq）
noldoj api --raw /problems -F page=1 --jq '.data[].title'
```

## 认证

`api` 同样使用当前站点的私人令牌。未配置令牌时请求会以匿名身份发出；需要登录态的接口会返回 401。

```bash
noldoj --site https://oj.example.com --access-token "<PAT>" api /auth/tokeninfo
```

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

默认方法为 `GET`。当出现 `-f` / `-F` 字段或 `--input` 时默认改为 `POST`，可用 `-X` 显式指定。

| 选项 | 说明 |
| --- | --- |
| `-X, --method <方法>` | GET / POST / PUT / PATCH / DELETE / HEAD / OPTIONS |
| `-f, --raw-field k=v` | 追加字符串字段，可重复 |
| `-F, --field k=v` | 追加类型化字段，可重复 |
| `-H, --header "K: V"` | 追加请求头，可重复 |
| `--input <文件\|->` | 使用文件或标准输入作为原始请求体 |
| `-i, --include` | 输出状态行与响应头 |

### 查询参数 vs JSON 请求体

- `GET`、`HEAD`、`DELETE`、`OPTIONS`：`-f` / `-F` 作为**查询参数**。
- `POST`、`PUT`、`PATCH`：`-f` / `-F` 组成 **JSON 请求体**。

### 类型化字段（-F）

`-F` 会按 JSON 解析值：

- 数字：`-F time_limit=1000`
- 布尔：`-F is_public=true`
- 空值：`-F provider=null`
- 数组：`-F tags=a,b,c`
- JSON：`-F samples='[{"input":"1 2","output":"3"}]'`
- 文件内容：`-F description=@readme.md`

需要原样字符串时使用 `-f`。

### 原始请求体

```bash
# 从标准输入
cat body.json | noldoj api /problems --input -

# 从文件
noldoj api /problems -X POST --input body.json
```

也可以使用全局选项 `--body-json '<json>'` 或 `--body-json-file body.json`。

## 示例

```bash
# 查询令牌信息
noldoj api /auth/tokeninfo

# GET 带查询参数
noldoj api -X GET /problems -f page=1 -f limit=20

# POST 类型化请求体
noldoj api /problems -X POST \
  -F title=示例题目 \
  -F time_limit=1000 \
  -F is_public=true

# 自定义请求头并查看响应头
noldoj api /problems/1 -i -H "X-Request-Id: demo"

# 与 jq 组合
noldoj api --raw /problems -f page=1 | jq '.data[].title'
```

## 认证

`api` 同样使用当前站点的私人令牌。未配置令牌时请求会以匿名身份发出；需要登录态的接口会返回 401。

```bash
noldoj --site https://oj.example.com --access-token "<PAT>" api /auth/tokeninfo
```

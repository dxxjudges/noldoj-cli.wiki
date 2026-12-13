# Command Reference

用法：

```text
noldoj [全局选项] <分组> <命令> [选项]
noldoj api <路径> [选项]
```

完整在线手册：<https://nojc.dxxj.de5.net/cmdline.html>

## 全局选项

| 选项 | 说明 |
| --- | --- |
| `--site <name\|url>` | 选择站点，缺省使用配置中的 `default_site` |
| `--access-token <token>` | 本次调用临时覆盖私人令牌，不写入本地 |
| `--config-dir <path>` | 覆盖配置目录 |
| `--input <JSON\|文件\|->` | 统一请求体入口：JSON 字符串、文件路径或标准输入 |
| `--body-json <json>` | 等价于 `--input <json>`（旧写法） |
| `--body-json-file <file>` | 等价于 `--input <file>`（旧写法） |
| `-o, --output <path>` | 输出或下载到文件，`-` 表示标准输出 |
| `--raw` | 紧凑 JSON 输出 |
| `--verbose` | 打印请求与响应摘要 |
| `-i, --include` | 输出响应状态行与响应头 |
| `-y, --yes` | 破坏性操作直接确认 |
| `-h, --help` / `-v, --version` | 帮助 / 版本 |

退出码：`0` 成功或帮助；`1` 请求失败、参数错误或认证失败。

## 命令分组

### auth

- `send-code` 发送邮箱验证码
- `verify-code` 校验邮箱验证码
- `email-enabled` 查询邮箱功能是否启用
- `change-password` 修改密码
- `forgot-password` 申请重置密码
- `reset-password` 校验验证码并重置密码
- `status` 查看当前站点令牌状态（本地）
- `tokeninfo` 检测凭据类型、权限范围与到期时间
- `set-token` 设置或更新私人令牌

### site

- `list` 列出已配置站点
- `add` 添加站点（`--name --url --token`）
- `remove` 删除站点
- `use` 设置默认站点
- `show` 显示当前生效站点

### config

- `show` 显示配置文件内容
- `path` 显示配置与凭证文件路径

### system

- `health` 健康检查
- `stats` 平台统计
- `status` 系统运行状态（admin+）
- `jobs` 任务列表
- `job` 任务详情

### problem

- `list` 题目列表
- `get` 题目详情
- `create` / `update` / `delete` 题目增改删（教师+）
- `reindex` 题目重编号（admin+）
- `export` / `import` 导入导出（json / zip）
- `visibility-get` / `visibility-set` 可见性
- `testcase-add` / `testcase-update` / `testcase-delete` / `testcase-clear` 测试点维护
- `testcase-group` 设置测试点所属分组
- `batch-testcases` 批量更新测试点
- `testdata-list` 查看测试点列表
- `testdata-upload` 上传 `name.in` / `name.out`
- `testdata-zip` 上传 ZIP 测试数据
- `ai-testdata` AI 生成测试数据（教师+）
- `groups` / `group-create` / `group-update` / `group-delete` 子任务分组
- `scoring-script` 题目级计分脚本
- `solutions` / `solution-add` / `solution-remove` 题解
- `discussions` 题目讨论
- `ac-submissions` 通过代码列表
- `hint` AI 提示
- `plagiarism-check` / `plagiarism-report` 查重

### tag

- `list` / `get` / `create` / `update` / `delete` 标签管理
- `problem-get` / `problem-set` 题目标签

### submission

- `list` 提交列表
- `get` 提交详情
- `create` 提交代码
- `delete` 删除提交（admin+）
- `detail` 提交详细信息
- `diff` 与上次提交对比
- `rejudge` 重测（教师+）
- `code` 读取通过代码
- `watch` 轮询直到判题完成

### ide

- `languages` 可用语言列表
- `review` AI 代码安全审查
- `run` 运行代码（`--wait` 自动轮询）
- `run-status` 查询运行状态

### user

- `list` / `get` 用户列表与详情（admin+）
- `create` / `delete` 创建与删除用户（su）
- `me` 当前用户信息
- `update-me` 更新个人资料
- `my-virtual-contests` 我的虚拟比赛
- `profile` 公开资料
- `rating` Rating 排行榜
- `sudo-login` 免密登录指定用户（su）
- `role` 修改角色（su）
- `ban` / `unban` 封禁与解封
- `force-logout` 强制登出
- `reset-password` 重置密码（su）
- `set-rating` 修改 Rating（su）
- `hide-rating` 切换隐藏 Rating
- `upload-limits` 上传限制（su）
- `submit-lock-exempt` 提交锁豁免（su）
- `register-enabled` / `set-register-enabled` 注册开关（su）

### group

- `list` 全部用户组（admin+）
- `mine` 我加入的组
- `create` / `update` / `delete` 用户组管理
- `members` / `member-add` / `member-remove` 成员管理
- `import` 批量导入成员（su）

### achievement

- `list` 成就列表

### statistics

- `me` 个人数据看板
- `wordcloud` 提交云图

### favorite

- `list` 收藏列表
- `status` 批量检查收藏状态
- `add` / `remove` 收藏与取消收藏

### language

- `list` 语言列表
- `create` 添加语言（su）
- `update` / `delete` 更新与删除

### contest

- `list` / `get` 比赛列表与详情
- `create` / `update` / `delete` 比赛管理
- `visibility-get` / `visibility-set` 可见性
- `problem-add` / `problem-remove` 比赛题目
- `invite` / `join` 邀请与加入
- `participants` / `participant-remove` 参赛用户
- `leaderboard` 排行榜
- `stats` 比赛统计
- `unfreeze` 解除排行榜冻结
- `announcements` 比赛内公告
- `virtual-start` 发起虚拟参赛
- `plagiarism-check` 比赛一键查重
- `discussions` 比赛讨论
- `export-csv` 导出排行榜 CSV
- `teams` / `team-create` / `team-join` / `team-mine` / `team-leave` / `team-dissolve` 队伍

### exam

- `list` / `get` 试卷列表与详情
- `create` / `update` / `delete` 试卷管理
- `visibility-get` / `visibility-set` 可见性
- `submit` 交卷
- `submission` / `submissions` 答卷
- `grade` 手动批改
- `ai-grade` AI 批改
- `leaderboard` 排行榜
- `stats` 统计
- `export-csv` 导出成绩单

### article

- `list` / `get` 文章列表与详情
- `create` / `update` / `delete` 文章管理

### upload

- `list` / `create` 文件列表与上传（教师+）
- `get` 下载或访问文件
- `delete` 删除文件（admin+）

### category

- `list` / `get` 分类列表与详情
- `create` / `update` / `delete` 分类管理
- `problem-add` / `problem-remove` 分类题目

### announcement

- `list` / `get` 公告列表与详情
- `create` / `update` / `delete` 公告管理

### problemset

- `list` / `mine` / `get` 题单列表
- `create` / `update` / `delete` 题单管理（题目列表用 `--problem-ids 1,2,3`）
- `set-problems` 覆盖式设置题目列表（`--problem-ids` 必填）
- `progress` / `mark-progress` 解题进度
- `visibility-get` / `visibility-set` 可见性

### vcontest

- `get` 虚拟比赛详情
- `ranking` 本人排名数据

### plagiarism

- `task` 查重任务进度与结果
- `pair` 查重对详情

### notification

- `list` 通知列表
- `unread-count` 未读数量
- `read-all` 全部标记已读
- `read` 标记单条已读
- `delete` 删除通知

### notebook

- `list` 错题列表
- `mark` 标记或保存笔记
- `remove` 移出错题本

### daily

- `today` 今日题目与打卡状态
- `checkin` 打卡

### discussion

- `get` / `create` / `update` / `delete` 讨论
- `reply` / `delete-reply` 回复
- `pin` 置顶
- `lock` 锁定
- `official` 标记官方题解

### message

- `list` 会话列表
- `unread-count` 未读私信总数
- `history` 与某用户的历史消息
- `send` 发送私信
- `read` 标记会话已读
- `delete` 删除单条消息

### api

见 [API-Requests](API-Requests)。

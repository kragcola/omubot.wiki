# 命令

所有命令以 `/` 开头，群聊和私聊均可使用。框架支持多级子命令（如 `/debug save` → 匹配 `debug` 命令的 `save` 子命令）。

## 内置命令

| 命令 | 别名 | 权限 | 说明 |
|------|------|------|------|
| `/debug [指令]` | — | 管理员 | 调试模式：子命令直达 / 自然语言 LLM 执行 |
| `/debug save [描述]` | 保存 / 收录 / 添加表情 | 管理员 | 保存最近图片到表情包库 |
| `/debug send [stk_id\|gif]` | 发 / 发送 | 管理员 | 发送表情包：指定 ID 或随机 |
| `/plugins` | `/p`, `/plg`, `/插件` | 管理员 | 列出所有已加载插件 |
| `/version` | — | 所有人 | 查看版本并检查 GitHub 更新 |

## /debug 详解

### 子命令直达（快速）

```
/debug 保存                    # 保存最近图片
/debug save 可爱的猫猫         # 保存并附加描述
/debug 发                      # 随机发一张表情包
/debug 发 gif                  # 随机发一张 GIF 动图
/debug send stk_cdf94f9b       # 发指定 ID
```

### 自然语言 → LLM 工具循环（灵活）

未命中任何子命令时，全量参数交给 LLM 通过工具循环执行：

```
/debug 发一张惊讶的表情        # LLM → send_sticker
/debug 发送3张开心的照片       # LLM → 3 次 send_sticker
/debug 查一下1416930401的记忆卡片  # LLM → lookup_cards
/debug 我的好感度是多少         # LLM → 查询
/debug                          # 显示系统状态摘要
```

## 注册子命令

插件通过 `Command.sub_commands` 列表注册子命令，框架自动递归匹配：

```python
Command(
    name="plugins",
    handler=self._handle_plugins,
    sub_commands=[
        Command(name="restart", handler=self._handle_restart, aliases=["重启"]),
        Command(name="list", handler=self._handle_list, aliases=["列表"]),
    ],
)
```

`/plugins restart all` → `plugins` → `restart` → handler 收到 `args="all"`。

## /version 输出示例

```
Omubot v1.1.0
GitHub: https://github.com/kragcola/omubot
最新版本: v1.1.0（发布于 2026-05-03）
已是最新版本
```

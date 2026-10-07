# 开发与检查

本页适用于新版独立源码，公开仓库当前仍为旧版。不能用旧 checkout 执行下面的新入口来认定新版门禁通过。

## 代码原则

每个可变状态有明确 owner，边界校验一次，内部不变量由 owner 建立。新增 guard、fallback、抽象、兼容分支或重试，须能指出真实合同或可触达风险。

权限、密钥、取消清理、数据一致性及外部动作门禁必须保留。不要用异常吞没、默认空结果或“成功”兜底掩盖内部违约，也不要为测试数量机械铺满分支。

新能力先找对应旧立项、修订与验收目标，再在当前三层实现。旧文档是行为参考，不能自动授予部署或外部操作权限。保留已有 WIP，不为方便测试而 reset、clean 或 stash 用户工作。

## 适用检查

```sh
uv run ruff check src tests scripts/dev/check-boundaries.py
uv run pyright
uv run pytest -q
python3 scripts/dev/check-boundaries.py
python3 scripts/dev/verify-inheritance.py
python3 scripts/dev/sync-omubot-skills.py
```

按变更先运行受影响的有意义检查，阶段交付运行适用完整门禁。没有新变更或失败，不重复全量测试。前端改动还需相应类型、状态与生产构建检查。

## 发行与验收

管理端必须先构建，Python 包携带生产静态产物；缺产物明确失败。隔离环境安装发行包并核实际运行文件，源码导出按白名单核验，不包含实例、密钥、登录态、缓存和开发历史。

配置保存、实际运行、代码候选与权限 revision 分别核对。真实测试预先固定输入范围、期限、成本和保护；程序通过之后仍阅读实际收件内容，保留失败与缺证，不重放制造成功。

## 文档维护

本地 `docs/wiki/` 是新版 Wiki 的维护源，`Home` 为首页，`_Sidebar` 为导航。正文使用同目录 `.md` 链接；发布到 GitHub Wiki 时转为页名链接。README 使用公开 Wiki 地址。

文档只陈述对应范围的事实，状态集中更新 Status。Wiki 发布使用独立文档提交，核对上传路径白名单，不携带开发 WIP。旧页通过 Git 历史保留，维护日志记录实际发布与回滚定位。

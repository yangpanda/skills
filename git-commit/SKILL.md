---
name: git-commit
description: 根据代码变更分析并生成遵循 Conventional Commits 规范的提交。当用户要提交代码时使用，例如："commit"、"提交"、"提交代码"、"生成提交信息"、任何涉及 git commit 的需求。
---

## 快速流程

1. `git status` + `git diff [--cached]` → 查看变更概览与具体内容
2. **分析分组** → 按原子性提交原则拆分/合并
3. `git add <文件>` → 暂存相关文件
4. **确定 type/scope** → 参考下方规范
5. **生成提交信息** → 用户确认
6. `git commit` → 执行提交

---

## 规范参考

### Type 选择

**决策树：**
```
变更涉及代码功能？
├─ 是 → 用户可见的新功能？
│       ├─ 是 → feat
│       └─ 否 → 修复了用户报告的 bug？
│               ├─ 是 → fix
│               └─ 否 → 性能提升？
│                       ├─ 是 → perf
│                       └─ 否 → refactor
└─ 否 → 仅格式化/分号/空格/换行？
        ├─ 是 → style
        └─ 否 → 添加或修改测试？
                ├─ 是 → test
                └─ 否 → 文档相关？
                        ├─ 是 → docs
                        └─ 否 → CI/CD 配置？
                                ├─ 是 → ci
                                └─ 否 → 构建/依赖/工具？
                                        ├─ 是 → chore/build
                                        └─ 否 → 咨询用户
```

**速查表：**
| Type | 使用场景 | 示例 |
|------|----------|------|
| `feat` | 新功能 | 新增用户登录接口 |
| `fix` | Bug 修复 | 修复空指针异常 |
| `docs` | 文档更新 | 更新 API 文档、README |
| `style` | 代码格式 | 调整缩进、去除多余空格 |
| `refactor` | 代码重构 | 重命名变量、提取函数 |
| `perf` | 性能优化 | 优化查询速度 |
| `test` | 测试相关 | 添加单元测试 |
| `chore` | 杂项 | 依赖升级、脚本修改 |
| `ci` | CI/CD | GitHub Actions 配置 |
| `build` | 构建系统 | Webpack、Maven 配置 |

### Scope 确定

1. 查看变更文件所在目录，取模块/目录名作为 scope
2. 参考历史提交：`git log --oneline --format="%s" | head -20`
3. 跨多个模块的变更可省略 scope
4. 常见 scope 示例：
   - `feat(auth):` - 认证模块
   - `fix(api):` - 接口层
   - `docs(readme):` - README 文档
   - `chore(deps):` - 依赖相关

### 提交信息格式

```
<type>(<scope>): <subject>

<body>

<footer>
```

**格式规范：**
- **Subject**：祈使语气、首字母小写、结尾无句号、控制在 50 字符以内
- **Body**：每行不超过 72 字符，解释「为什么」做此变更
- **中文项目**：使用中文描述，保持简洁清晰

---

## 详细执行步骤

### 1. 检查仓库状态

```bash
# 查看文件变更概览（修改、新增、删除）
git status

# 查看已暂存的变更内容（修改 + 新增文件 + 删除的文件）
git diff --cached

# 查看未暂存的修改内容
git diff
```

**特殊场景处理：**
- **新增文件**：`git status` 显示为 `Untracked files`，需 `git add` 后才能通过 `git diff --cached` 查看内容
- **删除文件**：`git status` 显示为 `deleted`，通过 `git diff --cached` 确认删除内容，避免误删
- **重命名文件**：`git status` 可能显示为 delete + add，确保内容连续性

确认：
- 已暂存（staged）的变更内容和文件
- 未暂存（unstaged）的变更内容
- 未跟踪（untracked）的文件及内容
- 删除的文件是否为预期操作
- 如有未暂存/未跟踪文件，询问用户是否需要暂存

### 2. 分析变更分组

**核心原则：原子性提交**

一个提交应该是一个**完整可工作的逻辑单元**。

**判断标准：**

| 情况 | 处理方式 | 示例 |
|------|----------|------|
| 变更是独立完整的工作单元 | **一起提交** | 功能代码 + 配套配置（必须一起才能工作） |
| 变更是完全不相关的多件事 | **拆分提交** | 功能A开发 + 功能B修复 + 工具配置更新 |
| 包含与项目无关的文件 | **拆分提交** | 代码变更 + 个人编辑器配置/笔记 |

**分析步骤：**
1. 查看所有变更文件
2. 识别哪些是**必须一起才能工作的**（如功能+其配置）
3. 识别哪些是**完全独立的**（如工具文档、不相关的功能）
4. 向用户说明分组建议，询问是否接受

**示例场景：**
```
变更文件：
- src/main/java/.../OrderService.java      # 新功能
- src/main/resources/application.yml        # 配套配置
- .claude/skills/commit/SKILL.md            # 工具文档

分组建议：
├─ 组1: feat(order) - OrderService + application.yml（一起提交，功能依赖配置）
└─ 组2: chore(skill) - SKILL.md（独立提交，与业务无关）
```

### 3. 拆分提交（如需要）

如果用户同意拆分，指导执行：

```bash
# 先重置暂存区
git reset HEAD

# 第一组：功能+配置（完整工作单元）
git add src/main/java/.../OrderService.java
git add src/main/resources/application.yml
git commit -m "feat(order): 添加订单折扣功能

- 实现订单金额折扣计算
- 添加折扣比例配置项"

# 第二组：工具文档
git add .claude/skills/commit/SKILL.md
git commit -m "chore(skill): 更新 commit 技能文档"
```

### 4. 用户确认

根据规范参考确定 type、scope、subject、body、footer，展示提交信息供用户确认：

```
建议的提交信息：
─────────────────────────
fix(auth): 修复 JWT 过期时间计算错误

- 修复时区问题导致的过期时间偏差
- 添加单元测试覆盖
─────────────────────────

是否确认提交？
[是] / [修改] / [取消]
```

**如用户要求修改：**
1. 询问："请问需要修改哪部分？"
   - type (当前: fix)
   - scope (当前: auth)
   - subject (当前: 修复 JWT 过期时间计算错误)
   - body (当前: ...)
2. 根据选择重新生成对应部分
3. 展示完整修改后的提交信息
4. 再次确认

### 5. 执行提交

**提交前检查清单：**
- [ ] 暂存区包含所有需要的文件
- [ ] 不包含不应提交的文件（如密钥、个人配置）

**执行方式（Windows 兼容）：**

```bash
# 方式1：使用多个 -m 参数（推荐，跨平台兼容）
git commit -m "<type>(<scope>): <subject>" -m "<body>"

# 方式2：通过标准输入传递（PowerShell）
$msg = @"
<type>(<scope>): <subject>

<body>

<footer>
"@
$msg | git commit -F -

# 方式3：使用临时文件（复杂消息）
$tmp = New-TemporaryFile
Set-Content -Path $tmp -Value @"
<type>(<scope>): <subject>

<body>

<footer>
"@
git commit -F $tmp
Remove-Item $tmp
```

---

## 参考手册

### 完整示例

**带 body 的提交：**
```
perf(db): 优化订单查询速度

- 添加订单表 created_at 索引
- 重构查询逻辑，减少 N+1 查询

优化后查询耗时从 450ms 降至 80ms
```

**破坏性变更：**
```
feat(api): 移除废弃的 v1 接口

BREAKING CHANGE: /api/v1/* 接口已移除，请迁移到 /api/v2/*
```

### 边缘场景处理

**1. 修改上次提交（amend）**
```bash
# 修改提交信息
git commit --amend -m "新的提交信息"

# 添加漏掉的文件到上次提交
git add 遗漏的文件
git commit --amend --no-edit
```

**2. 回滚提交（revert）**
```bash
# 生成一个撤销指定提交的提交
git revert <commit-hash>
```

**3. 解决冲突后的提交**
```bash
# 解决冲突后，使用默认的 merge 提交信息
git commit  # 不需要 -m，使用默认 merge 消息

# 或使用自定义消息
git commit -m "merge(branch): 合并 feature/login 分支

解决与用户服务模块的冲突"
```

**4. 空提交检查**
```bash
# 检查是否有变更
git diff --cached --quiet
if ($LASTEXITCODE -eq 0) {
    # 暂存区为空
    Write-Host "暂存区为空，无可提交内容"
}
```

**5. 暂存进度（WIP）**
```bash
# 临时保存未完成的工作
git commit -m "wip: 正在开发用户模块

TODO:
- 完成权限校验
- 添加单元测试"
```

**6. 拆分已暂存的大文件**
```bash
# 如果某个文件既有功能变更又有格式化变更，建议拆分：
git reset HEAD 大文件

# 先提交功能变更
git add -p 大文件  # 交互式选择部分变更
git commit -m "feat(xxx): 功能变更"

# 再提交格式化
git add 大文件
git commit -m "style(xxx): 代码格式化"
```

### ❌ 禁止做的事

| ❌ 错误做法 | ✅ 正确做法 |
|-------------|-------------|
| `git commit -m "fix bug"` | `git commit -m "fix(order): 修复订单金额计算精度丢失"` |
| `git commit -m "update"` | `git commit -m "docs(readme): 更新部署文档中的环境变量说明"` |
| 一行描述多件事：`feat: 添加登录并修复注册bug` | 拆分为两个提交 |
| 将不相关变更强行合并提交 | 按逻辑单元拆分提交 |
| subject 超过 72 字符 | 控制在 50 字符以内，详情放 body |
| 使用过去式：`添加了功能` | 使用祈使语气：`添加功能` |
| 提交信息以句号结尾 | 省略结尾标点 |
| 提交敏感信息（密钥、密码） | 添加到 .gitignore，使用环境变量 |

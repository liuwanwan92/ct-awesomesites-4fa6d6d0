# 计划：整理中文维护说明 + 对齐现有文档问题

## 背景

AwesomeSites 是一个前端网站备份展示仓库。README.md 包含手动维护的分类画廊索引，autoreadme CI 每日自动改写站点计数徽章和 Daily Show 区。当前痛点：
- 无维护文档，新接手者只能靠 README 猜
- CI 会改写 README 部分内容（计数 + Daily Show），手动编辑被覆盖后无人知晓
- 截图命名、目录分类对应、表格格式等缺乏统一规范
- README.md 已有约 45 处格式/链接/分类不一致

## 实施步骤

### 步骤 1：新建 `MAINTENANCE_cn.md`（中文维护指南）

包含以下章节：

1. **仓库结构与角色分工**
   - 本仓库 = 索引仓库（README + screenshot/ + autoreadme/）
   - Pack 仓库（Pack01–06 + 独立仓库）= 实际站点文件
   - 本仓库不含任何站点源文件

2. **哪些内容会被自动改写（CI）**
   - 站点数量徽章（`-NNN-` → screenshot/ 文件数）
   - `## Daily Show` 与 `## Index` 之间的所有内容（每日随机选一张截图展示）
   - 安全区：`## Index` 以下的所有分类列表完全手动维护，CI 不碰

3. **新增站点完整流程**
   - Step 1: 站点文件放入对应 Pack 仓库的分类子目录
   - Step 2: 截图放入本仓库 screenshot/ 目录
   - Step 3: 在 README.md 的 Index 区对应分类表格中追加一行
   - Step 4: 验证

4. **截图命名规则**
   - 全小写、连字符分隔
   - 优先用项目名/品牌名短名，避免完整域名
   - 域名中的点改为连字符或省略
   - 仅 Only4Mobile 分类用 .png，其余用 .jpg
   - 命名冲突时追加区分后缀

5. **分类与 Pack 目录对应关系**
   - 对照表：README 9 个分类 ↔ Pack 子目录名
   - 注意：Pack 仓库子目录名不完全统一（game vs games, other vs others, tool vs tools, minisite）
   - 判断原则：README 分类以站点主要功能为准，Pack 目录路径以实际存放为准，两者可不同

6. **README 条目格式规范**
   - 表格固定 4 列，每行以 `|` 开头和结尾
   - 图片链接格式 `[![](./screenshot/xxx.jpg)](Pack仓库URL)`
   - 分类 heading 统一用 `###`（h3）
   - 新行追加到对应分类末尾，不插中间

7. **本地预览与验证**
   - 确认截图文件存在（`ls screenshot/xxx.jpg`）
   - 确认 README 中图片路径和链接 URL 格式正确
   - 推到 GitHub 分支上预览画廊渲染效果
   - 确认站点数徽章会自动更新（不需手动改数字）

8. **常见问题处理**
   - 缺截图：必须补上，否则 Daily Show 可能选中空引用报错
   - 分类拿不准：放 Others，后续再调整
   - 条目重名：截图文件名不能重复，README 中也不能有同名文件引用
   - 想回退：git revert 或 git checkout 恢复，注意 CI 会覆盖 Daily Show 区
   - 替换已有站点：同时更新截图 + Pack 文件 + README 链接

9. **当前已知遗留问题清单**
   - 列出审计发现的所有 ~45 处 README 不一致（作为附录）

### 步骤 2：修复 README.md 中明显的格式/拼写问题

只修确定性高的格式错误，不改分类归属等需要人工判断的内容：

- heading 层级：`## Space` → `### Space`，`## Others` → `### Others`（与其他分类对齐）
- 锚点链接：`[Other](#Other)` → `[Others](#Others)`
- URL 拼写：`AwesomeSite-persepolis` → `AwesomeSites-persepolis`，`AwesomeSite-dddance` → `AwesomeSites-dddance`
- 导航行格式：`[· Car](#Car)` → `· [Car](#Car)`
- 表格格式：补齐缺失的行首 `|` 和行尾 `|`
- microwaver59.jpg 的 alt 文本修正（与其他图片一致）

### 步骤 3：在 `README_cn.md` 末尾加一行指向维护指南的链接

在 CI 改写范围之外，安全。

## 不改动

- `autoreadme/index.js`、`.github/workflows/schedule.yml`
- 不添加脚本、命令入口或测试
- 不改动 README 中站点的分类归属（需人工判断）

## 涉及文件

| 操作 | 文件 |
|------|------|
| 新建 | `MAINTENANCE_cn.md` |
| 编辑 | `README.md`（修复格式/拼写问题） |
| 编辑 | `README_cn.md`（末尾加链接） |

# AwesomeSites 维护指南

本文档面向后续接手维护的协作者，说明如何安全地新增或替换一个站点备份，并确保它在首页索引中正确展示。请在操作前通读本文档。

---

## 目录

1. [仓库结构与角色分工](#1-仓库结构与角色分工)
2. [哪些内容会被自动改写](#2-哪些内容会被自动改写)
3. [新增站点完整流程](#3-新增站点完整流程)
4. [截图命名规则](#4-截图命名规则)
5. [分类与 Pack 目录对应关系](#5-分类与-pack-目录对应关系)
6. [README 条目格式规范](#6-readme-条目格式规范)
7. [本地预览与验证](#7-本地预览与验证)
8. [常见问题处理](#8-常见问题处理)
9. [已知遗留问题清单](#9-已知遗留问题清单)

---

## 1. 仓库结构与角色分工

本仓库（`AwesomeSites`）是 **索引/展示仓库**，不包含任何站点的源文件。它的职责是维护一份可视化的站点画廊（README.md）和配套截图。

```
AwesomeSites（本仓库）
├── README.md          ← 英文首页，包含画廊索引（手动维护）+ Daily Show（CI 改写）
├── README_cn.md       ← 中文首页，仅包含简介和联系方式（不含画廊）
├── screenshot/        ← 所有站点缩略图（129 张 .jpg + 4 张 .png）
├── autoreadme/        ← CI 自动化脚本（index.js），每日运行
├── .github/workflows/ ← GitHub Actions 定时任务配置
└── title.gif          ← 首页横幅动画
```

站点的实际文件（HTML、JS、CSS、资源等）存放在独立的 **Pack 仓库** 中：

| Pack 仓库 | 说明 |
|-----------|------|
| `AwesomeSites-Pack01` ~ `AwesomeSites-Pack06` | 编号分组，每个仓库内按分类建子目录 |
| `AwesomeSites-<站点名>` | 部分站点有独立仓库（未纳入 Pack 编号） |

**核心原则：本仓库只维护"目录"（索引），不维护"书"（站点文件）。** 新增站点时两边都要操作。

---

## 2. 哪些内容会被自动改写

### CI 自动改写区域（不要手动编辑）

GitHub Actions 每天 UTC 16:00（北京时间 0:00）运行 `autoreadme/index.js`，会自动改写 README.md 中的以下内容：

| 区域 | 改写逻辑 | 你能做什么 |
|------|---------|-----------|
| 站点数量徽章 `Number of Sites-NNN-` | 根据 `screenshot/` 目录中的文件总数自动计算 | **不要手动改数字**。只要截图文件数量对了，数字会自动更新 |
| `## Daily Show` 与 `## Index` 之间的所有内容 | 随机从 `screenshot/` 中选一张截图，替换展示图和链接 | **这个区域内不要放任何需要保留的内容**。每天会被整体替换 |

CI 改写后会由 Actions 自动 commit 到 main 分支。

### 安全区域（CI 不碰，可以放心手动编辑）

| 区域 | 说明 |
|------|------|
| `## Index` 及以下的所有分类列表 | Car、Exhibition、Portfolio 等所有分类的表格条目，完全手动维护 |
| `screenshot/` 目录 | CI 只读取，不增删文件。截图由你手动添加/删除 |
| `README_cn.md` | CI 脚本只操作 `README.md`，不涉及中文版 |
| Packs 区域 | Pack 仓库链接列表，手动维护 |

### 关键提醒

> 如果你编辑了 Daily Show 区域（`## Daily Show` 到 `## Index` 之间），下次 CI 运行时你的改动会被覆盖。如果你想调整 Daily Show 的行为，需要修改 `autoreadme/index.js` 脚本本身，而不是直接改 README。

---

## 3. 新增站点完整流程

以下是新增一个站点备份并让它在首页正确展示的端到端步骤。

### Step 1：将站点文件放入 Pack 仓库

1. 选择目标 Pack 仓库（通常按编号顺序填入下一个有空位的仓库）
2. 在 Pack 仓库中，按站点分类创建或找到对应子目录（如 `game/`、`portfolio/`）
3. 将站点文件放入该子目录
4. 子目录名一般使用站点域名或项目短名（如 `choochooworld.com`、`slowroads`）
5. 提交并推送到 Pack 仓库

> **注意**：Pack 仓库中的子目录名和 README 中的分类不完全一致（详见[第 5 节](#5-分类与-pack-目录对应关系)）。Pack 目录名记录的是"站点放在哪个仓库的哪个文件夹"，README 分类记录的是"站点属于什么类型"。

### Step 2：准备截图并放入本仓库

1. 截取站点首页的全屏截图
2. 按[第 4 节命名规则](#4-截图命名规则)命名文件
3. 文件格式：除 Only4Mobile 分类用 `.png` 外，其余一律用 `.jpg`
4. 将文件放入 `screenshot/` 目录
5. **截图文件名必须在整个 screenshot/ 目录中唯一**，不能有重名

### Step 3：在 README.md 的 Index 区追加条目

1. 打开 `README.md`，找到 `## Index` 以下的对应分类 heading（如 `### Game`）
2. 在该分类表格的最后一行之后追加新行
3. 每行固定 **4 列**，格式如下：

```markdown
| [![](./screenshot/截图文件名)](Pack仓库目录URL) | [![](./screenshot/截图文件名)](Pack仓库目录URL) | [![](./screenshot/截图文件名)](Pack仓库目录URL) | [![](./screenshot/截图文件名)](Pack仓库目录URL) |
```

4. 链接目标为 Pack 仓库中站点对应目录的 GitHub URL，格式为：
   - Pack 仓库站点：`https://github.com/ezshine/AwesomeSites-PackNN/tree/main/分类目录/站点目录`
   - 独立仓库站点：`https://github.com/ezshine/AwesomeSites-仓库名`

5. **不要插到已有行中间**，追加在表格末尾即可，避免破坏已有排版

### Step 4：提交并验证

1. 提交本仓库的改动（截图 + README 改动）
2. 推送后在 GitHub 上查看画廊渲染是否正常
3. 站点数量徽章会在下次 CI 运行后自动更新（无需手动改数字）

### 替换已有站点

如果需要替换一个已有站点（更新备份文件）：

1. 在 Pack 仓库中替换对应目录的文件
2. 如需更新截图，替换 `screenshot/` 中的同名文件（文件名不变）
3. README 条目无需修改（文件名和链接都没变）

---

## 4. 截图命名规则

当前 `screenshot/` 目录中有 133 个文件，命名没有强制规范但存在明确的事实惯例。**新增截图请遵循以下规则：**

### 基本规则

| 规则 | 示例 | 反面示例 |
|------|------|---------|
| 全小写 | `bruno-simon.jpg` | `BrunoSimon.jpg` |
| 用连字符 `-` 分隔词 | `colorfulnight-pha5e.jpg` | `colorfulnight_pha5e.jpg` |
| 优先用项目名/品牌名短名 | `slowroads.jpg` | `slowroads.io.jpg` |
| 域名中的 `.` 改为 `-` 或省略 | `bfcm-shopify-com.jpg`、`labs-otherlife-xyz-virtualcar.jpg` | `bfcm.shopify.com.jpg` |
| 文件扩展名统一小写 | `.jpg` | `.JPG`、`.JPEG` |

### 命名模式参考

根据现有文件，常见的命名模式有：

| 模式 | 示例 | 适用场景 |
|------|------|---------|
| `项目名.jpg` | `choochooworld.jpg`、`slowroads.jpg` | 项目名本身简短有辨识度 |
| `品牌名-子项目.jpg` | `giftfinder-dolcegabbana.jpg` | 品牌下某个具体项目 |
| `项目名-创作者.jpg` | `colorfulnight-pha5e.jpg`、`alexanderperrin-shorttrip.jpg` | 需要标注创作者 |
| `域名转换.jpg` | `bfcm-shopify-com.jpg`、`labs-otherlife-xyz-virtualcar.jpg` | 以域名为主，`.` 替换为 `-` |
| `packNN-名称.jpg` | `pack01-lamborghini.jpg` | 早期命名，现已不常用 |

### PNG vs JPG

- **Only4Mobile 分类**用 `.png`（当前 4 个 PNG 文件全部属于该分类）
- **其他所有分类**用 `.jpg`

### 命名冲突处理

如果新截图文件名与已有文件重名，在文件名末尾追加区分后缀（通常是创作者名或域名片段），例如：
- 已有 `orion.jpg` → 新文件命名为 `orion-adrianred-com.jpg`

---

## 5. 分类与 Pack 目录对应关系

### README 中的分类列表

README.md 的 Index 区域目前有 **9 个分类**，按出现顺序：

| 分类 | heading | 大致内容 |
|------|---------|---------|
| Car | `### Car` | 汽车品牌体验站（Lamborghini、Toyota、Renault、小米 SU7 等） |
| Exhibition | `### Exhibition` | 虚拟展览、展厅 |
| Portfolio | `### Portfolio` | 创意开发者/设计师个人作品集 |
| Metaverse | `### Metaverse` | 虚拟世界、元宇宙体验 |
| Room | `### Room` | 交互式 3D 房间/建筑体验 |
| E-Commerce | `### E-Commerce` | 品牌购物体验（Gucci、Fendi、L'Oréal 等） |
| Game | `### Game` | 浏览器游戏、互动游戏 |
| Space | `### Space` | 太空相关体验（NASA、SpaceX 等） |
| Others | `### Others` | 其他不好归类的站点 |

另外还有 `## Only4Mobile`（作为顶级分区使用 `##`，与其他顶级分区如 `## Packs` 一致），专门放仅移动端可用的站点。

### Pack 仓库中实际使用的子目录名

Pack 仓库内的子目录名 **并不完全统一**，存在以下变体：

| 标准分类 | Pack 中出现的子目录名 | 说明 |
|---------|---------------------|------|
| Game | `game/`、`games/` | Pack06 使用 `games/`，其他 Pack 使用 `game/` |
| Others | `other/`、`others/` | 不同 Pack 用不同形式 |
| E-Commerce | `e-commerce/` | 较统一 |
| Car | `car/` | 较统一 |
| Portfolio | `portfolio/` | 较统一 |
| Metaverse | `metaverse/` | 较统一 |
| Room | `room/` | 较统一 |
| Space | `space/` | 较统一 |
| Exhibition | `exhibition/` | 较统一 |
| — | `minisite/` | Pack04 使用，跨多个分类 |
| — | `tool/`、`tools/` | Pack04/Pack06 使用 |

### 分类判断原则

1. **README 分类以站点的主要功能/体验类型为准**，不完全取决于 Pack 仓库中的目录名
2. **Pack 目录以实际存放为准**，同一个分类的站点可能分散在不同 Pack 的不同子目录中
3. 已有约 18 个条目存在"README 分类与 Pack 子目录名不对应"的情况（详见[第 9 节遗留问题](#9-已知遗留问题清单)），这 **不是错误**，而是两边各自演化的结果
4. 新增站点时：
   - 在 Pack 仓库中选择语义最接近的子目录放入
   - 在 README 中按站点实际体验类型归入对应分类
   - 如果实在拿不准分类，放入 **Others**

### 独立仓库站点

部分站点不在 Pack 编号仓库中，而是有独立的 `AwesomeSites-<站点名>` 仓库。这类站点的 README 链接格式不同：
```
https://github.com/ezshine/AwesomeSites-站点名
```
注意前缀是 `AwesomeSites-`（带 s），不要写成 `AwesomeSite-`。

---

## 6. README 条目格式规范

### 表格格式

每个分类使用一个 Markdown 表格，**固定 4 列**：

```markdown
### 分类名

|||||
|-|-|-|-|
| [![](./screenshot/a.jpg)](URL1) | [![](./screenshot/b.jpg)](URL2) | [![](./screenshot/c.jpg)](URL3) | [![](./screenshot/d.jpg)](URL4) |
| [![](./screenshot/e.jpg)](URL5) | [![](./screenshot/f.jpg)](URL6) | [![](./screenshot/g.jpg)](URL7) | [![](./screenshot/h.jpg)](URL8) |
```

格式要点：

| 规则 | 说明 |
|------|------|
| 每行以 `\|` 开头和结尾 | 不能省略首尾的 `\|` |
| 固定 4 列 | 每行必须有 4 个单元格，不足 4 个时用空单元格补齐：`\| \|` |
| 表头 `\|\|\|\|\|` + 分隔行 `\|-\|-\|-\|-\|` | 保持原样不动 |
| 图片 alt 留空 | 用 `[![](...)](...)` 而非 `[![./screenshot/xxx.jpg](...)](...)` |

### 图片链接格式

标准格式：
```markdown
[![](./screenshot/截图文件名.jpg)](目标URL)
```

目标 URL 分两种：

| 类型 | URL 格式 | 示例 |
|------|---------|------|
| Pack 仓库中的站点 | `https://github.com/ezshine/AwesomeSites-PackNN/tree/main/子目录/站点目录` | `https://github.com/ezshine/AwesomeSites-Pack01/tree/main/game/choochooworld.com` |
| 独立仓库站点 | `https://github.com/ezshine/AwesomeSites-仓库名` | `https://github.com/ezshine/AwesomeSites-themagicalpantry.com` |

### heading 层级

Index 下的所有分类 heading 统一使用 `###`（三级标题）：

```markdown
### Car
### Exhibition
### Portfolio
### Metaverse
### Room
### E-Commerce
### Game
### Space
### Others
```

Only4Mobile 使用 `##`（二级标题），与 Packs 等同属顶级分区：

```markdown
## Only4Mobile
## Packs
```

> 当前 README 中原有的 `## Space` 和 `## Others` 已修复为 `###`，与其他分类对齐。

### Only4Mobile 特殊处理

Only4Mobile 分类的表格使用 **2 列**（因为条目很少），且截图为 PNG 格式：

```markdown
## Only4Mobile

|||
|-|-|
| [![](./screenshot/xxx.png)](URL1) | [![](./screenshot/yyy.png)](URL2) |
```

---

## 7. 本地预览与验证

### 提交前检查清单

在推送改动之前，逐项确认：

- [ ] `screenshot/` 中的新截图文件存在，文件名拼写正确
- [ ] 截图文件名在整个 `screenshot/` 目录中唯一（无重名）
- [ ] README 中的图片路径 `./screenshot/xxx.jpg` 与实际文件名完全匹配（包括大小写、扩展名）
- [ ] README 中的链接 URL 可以访问（对应 Pack 仓库目录确实存在）
- [ ] 新增行格式正确：4 列、首尾有 `|`、图片 alt 为空
- [ ] 新增条目追加在对应分类表格末尾，没有插入已有行中间
- [ ] **没有手动修改 Daily Show 区域和站点数量徽章数字**

### 快速检查命令

```bash
# 确认截图文件存在
ls screenshot/你的截图文件名.jpg

# 检查是否有重名（应该只返回 1 个结果）
find screenshot/ -name "你的截图文件名.*"

# 检查 README 中引用了该截图的行
grep "你的截图文件名" README.md
```

### GitHub 预览

推送到分支后，在 GitHub 仓库页面查看 README 渲染效果：
- 截图是否正常显示（无裂图）
- 表格是否对齐
- 点击链接是否跳转到正确的 Pack 仓库目录
- 站点数量徽章会在下次 CI 运行后自动更新

---

## 8. 常见问题处理

### 缺截图

**截图是必须的。** CI 的 Daily Show 功能会从 `screenshot/` 目录中随机选取一张截图，然后在 README 中查找对应的链接。如果截图文件存在但 README 中没有对应条目，CI 脚本会因为找不到匹配链接而报错。

处理方式：
- 新增站点时必须同时提供截图
- 如果暂时没有合适截图，先不要在 `screenshot/` 目录放文件，等截图准备好再一起提交

### 分类拿不准

判断顺序：
1. 站点的主要交互体验是什么类型？
   - 汽车品牌 → Car
   - 虚拟展览/展厅 → Exhibition
   - 个人作品集 → Portfolio
   - 虚拟世界/多人空间 → Metaverse
   - 3D 房间/建筑漫游 → Room
   - 品牌购物互动 → E-Commerce
   - 可玩游戏 → Game
   - 太空主题 → Space
2. 如果以上都不合适 → **Others**
3. 如果站点只能在手机上运行 → **Only4Mobile**

### 截图文件名重名

`screenshot/` 目录中不能有两个同名文件。如果新站点与已有站点截图重名：
- 在新文件名末尾追加区分信息（创作者名、域名片段等）
- 例如已有 `portfolio.jpg`，新文件命名为 `portfolio-studioXYZ.jpg`

### README 中出现重复引用

同一个截图文件名不应该出现在 README 的多处（Daily Show 除外，因为 Daily Show 是 CI 动态生成的）。如果发现重复引用：
- 检查是否为复制粘贴错误
- 如果确实是不同站点用了同一张截图，需要为其中一个重新截图并用不同文件名

### 想要回退

- 如果改动已推送但未合并：直接关闭 PR，删除分支
- 如果已合并到 main：使用 `git revert` 生成反向提交
- **注意**：CI 每天会自动改写 Daily Show 区域，所以 revert 后该区域可能和 revert 前不完全一致，这是正常现象
- 如果误删了截图：从 git 历史恢复（`git checkout HEAD~1 -- screenshot/文件名`）

### 替换已有站点

1. 在 Pack 仓库中更新站点文件（路径不变）
2. 如需更新截图：直接替换 `screenshot/` 中的同名文件（保持文件名不变）
3. README 条目无需修改
4. 如果站点 URL 或 Pack 路径发生变化：需要同时更新 README 中的链接

### 站点数量不更新

站点数量由 CI 根据 `screenshot/` 目录文件数自动计算。如果数字不对：
- 检查 `screenshot/` 目录中是否有多余或未清理的文件
- 等待下次 CI 运行（每天北京时间 0:00），或在 GitHub Actions 中手动触发 `workflow_dispatch`
- **不要手动改 README 中的数字**，改了也会被下次 CI 覆盖

---

## 9. 已知遗留问题清单

以下是截至本次整理时，README.md 中存在的已知不一致问题。记录在此供后续修复参考，**请勿在未确认的情况下批量修改**。

### 9.1 heading 层级不一致

已修复：`## Space` → `### Space`，`## Others` → `### Others`。

### 9.2 锚点链接与 heading 不匹配

已修复：导航行中 `[Other](#Other)` → `[Others](#Others)`。

### 9.3 URL 拼写错误

已修复：两处 `AwesomeSite-`（缺少 s）→ `AwesomeSites-`。
- `AwesomeSite-persepolis.getty.edu` → `AwesomeSites-persepolis.getty.edu`
- `AwesomeSite-dddance.party` → `AwesomeSites-dddance.party`

### 9.4 导航行格式问题

已修复：`[· Car](#Car)` 中连字符被包在链接文本内 → `· [Car](#Car)`。

### 9.5 表格格式问题

已修复以下格式问题（补齐首尾 `|`、统一列数为 4）：

| 位置 | 原问题 | 修复方式 |
|------|--------|---------|
| Car 表格最后一行 | 缺少行尾 `\|` | 已补齐 |
| Exhibition 表格最后一行 | 仅 2 列 | 补齐至 4 列（空单元格填充） |
| Portfolio 第 2 行 | 缺少行尾 `\|` | 已补齐 |
| Portfolio 第 4 行 | 缺少行尾 `\|` | 已补齐 |
| Portfolio 倒数第 2 行 | 缺少行首 `\|`，仅 3 列 | 已补齐首尾 `\|`，补至 4 列 |
| Metaverse 表格最后一行 | 仅 3 列 | 补齐至 4 列 |
| Game 第 2 行 | 缺少行首 `\|` | 已补齐 |
| Game 第 6 行 | 缺少行尾 `\|` | 已补齐 |
| Game 表格最后一行 | 仅 3 列 | 补齐至 4 列 |
| Space 第 1 行 | 缺少行尾 `\|` | 已补齐 |
| Space 表格最后一行 | 仅 3 列 | 补齐至 4 列 |
| Others 第 1 行 | 有 5 列 | 移除溢出单元格（见下方说明） |
| Others 第 3 行 | 有 5 列 | 移除溢出单元格（见下方说明） |
| Others 倒数第 3 行 | 缺少行首 `\|` | 已补齐 |
| Others 倒数第 2 行 | 缺少行首 `\|` | 已补齐 |
| Others 最后一行 | 仅 1 列且缺少行首 `\|` | 已补齐至 4 列 |
| Only4Mobile 两行 | 缺少行尾 `\|` | 已补齐 |

#### 修复过程中移除的条目

在修复表格列数时，发现以下溢出单元格需要移除（5 列 → 4 列必须去掉 1 列）：

| 被移除内容 | 原位置 | 原因 |
|-----------|--------|------|
| `windflower.jpg` → `wildflower.resn.co.nz` | Others 第 1 行第 5 列 | 与第 2 行第 4 列完全相同（复制粘贴重复），截图文件保留在第 2 行 |
| `design-next-iphone.jpg` → `neal.fun:design-the-next-iphone` | Others 第 3 行第 5 列 | 溢出列，无法在不改动其他行内容的前提下插入表格。**如需恢复，请手动确认应放在 Others 表格的哪个位置后再添加** |

### 9.6 重复引用

| 截图文件 | 出现位置 | 说明 |
|---------|---------|------|
| `giftfinder-dolcegabbana.jpg` | Daily Show 区 + E-Commerce 表格 | Daily Show 的引用由 CI 动态生成，属正常；E-Commerce 中的引用也是正常的 |
| `windflower.jpg` | Others 表格中连续出现两次 | 两行链接目标相同（`wildflower.resn.co.nz`），疑为复制粘贴错误。**已修复**：表格修复时移除了第 1 行中的溢出重复项，保留第 2 行中的引用 |

### 9.7 截图文件与 README 引用不匹配

| 情况 | 文件/引用 | 说明 |
|------|----------|------|
| 文件存在但 README 中未引用 | `bidsforsurvival.jpg` | 孤儿截图，可能是遗漏或已删除的站点残留 |
| 图片 alt 文本异常 | `microwaver59.jpg` | alt 为完整路径而非空。**已修复**：alt 已清空，与其他图片一致；同时补齐了该行缺失的行首 `\|` |

### 9.8 截图文件名与引用不一致

| README 引用 | 实际文件名 | 说明 |
|------------|----------|------|
| `activetheory.jpg`（Portfolio 表格，指向 `logartis.info`） | `activetheory.jpg` 存在 | 截图文件名暗示是 Active Theory 的作品，但链接指向的是 logartis.info，需确认截图内容是否正确 |
| `logartis.info.jpg`（Portfolio 表格，同样指向 `logartis.info`） | `logartis.info.jpg` 存在 | 同一站点出现两张不同截图，需确认是否重复 |

### 9.9 Pack 子目录名与 README 分类不对应

以下条目的 README 分类与 Pack 仓库中的实际子目录名不一致。这 **不一定是错误**（参见[第 5 节说明](#5-分类与-pack-目录对应关系)），但列出供参考：

| 站点 | README 分类 | Pack 子目录 |
|------|------------|------------|
| vrshow-oss-dt-space | Exhibition | Pack02/car/ |
| af1hotel-koikreative | Exhibition | Pack04/minisite/ |
| anumberfromtheghost | Exhibition | Pack05/room/ |
| akinokogomi | Portfolio | Pack03/others/ |
| webgi-jewelry | E-Commerce | Pack02/other/ |
| gleec | E-Commerce | Pack01/other/ |
| vrseat | E-Commerce | Pack02/room/ |
| spaceforce | Space | Pack04/minisite/ |
| sigmasoftwarelabs | Space | Pack03/others/ |
| expmylittlestorybook | Others | Pack01/game/ |
| atmosleeroy | Others | Pack01/portfolio/ |
| blues-d | Others | Pack01/portfolio/ |
| renaudrohlinger | Others | Pack03/portfolio/ |
| thewebshowcase-withgoogle | Others | Pack04/minisite/ |
| girlswhocodegirls | Others | Pack04/tools/ |
| fwa100-jam3 | Others | Pack05/portfolio/ |
| membersexperience-create-lacoste-com | Others | Pack06/tool/ |
| ellometay33art | Only4Mobile | Pack02/room/ |

### 9.10 Pack06 的 game/games 不一致

Pack06 使用 `games/`（复数），其他 Pack 均使用 `game/`（单数）。新增 Game 分类站点时需注意对应仓库使用的是哪个目录名。

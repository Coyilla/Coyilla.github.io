---
share: true
title: 如何创建obsidian工作流
date: 2026-12-01T20:04:27+08:00
draft: false
category: tech
tags:
  - obsidian
slug: 2026_12_how_to_build_obsidian_workflow
---
我在创建obsidian工作流，希望能将笔记与资料整理、项目、个人博客、文献等诸多内容联系起来，这里主要是探索到底要如何建立起这个完整连套的工作流，而不是放那里吃灰。
## 一些参考
看了挺多人如何搭建工作流：
[用 Obsidian + WorkBuddy 搭建自生长的个人知识库](https://my.feishu.cn/docx/ZZKUdr6wdoO9fgxpjBocoI3qnae)
‌​⁢⁣​​​⁡⁣‌⁡‍​⁢‬﻿⁤‬‌‬⁢‬⁤‬⁤⁣‬⁤⁢⁢⁢​‍​‌​⁣⁣‍‍​⁢⁣⁣​​‍​​⁡用 Obsidian + WorkBuddy 搭建自生长的个人知识库 - 飞书云文档
日常学习工作流 - CS自学指南
3000+小时积累的学习工作流 - 少数派
## PARA结构
ai推荐在Obsidian中采用 **PARA 方法**作为骨架，再加一个专门的“发布出口”。
```
你的 Obsidian 库/
├── 0-Inbox/          # 闪念、剪藏、任何没想清楚的东西，先扔这里
├── 1-Projects/       # 有明确截止日期的“产出型”工作（如：写某篇博客、做某个项目）
├── 2-Areas/          # 需要长期维护的领域（如：编程、健康、笔记系统本身）
├── 3-Resources/      # 你的“加工资产”：文献笔记、读书笔记、主题资料、课程笔记
├── 4-Archive/        # 已完成的项目、不再活跃的笔记
└── _publish/         # ⭐ 发布出口：只有“准备给博客看”的草稿放这里
```
目前来看这个PARA确实不错（主要是看到了很好的示例 [PARA整理术](https://www.bilibili.com/video/BV13YEMzBEbs/) ）

## Projects里，代码项目长什么样
提了一个问题：如何在obsidian里管理笔记Project和代码工程Project（**工程资产**）
建议是：代码工程、编译产物、二进制文件、依赖包，全部留在 Git / 开发目录里。Obsidian 只负责记录“它们在哪里、是什么版本、为什么这样做、我从中理解了什么” 。
```
1-Projects/
└── my-app/
    ├── my-app 总览.md        # 项目的入口页：目标、技术栈、仓库地址、当前状态
    ├── 决策记录/             # Architecture Decision Records (ADR)
    │   ├── 001-选择状态管理方案.md
    │   └── 002-放弃REST改用GraphQL的原因.md
    ├── 开发日志/             # 按日期或阶段记录，不是 Git log 的复述
    │   └── 2026-10-28-认证模块踩坑.md
    ├── 问题追踪/             # 值得复盘的 Bug，不是所有 Bug
    │   └── 内存泄漏-WebSocket重连未清理.md
    └── 灵感与待探索/         # 还没动手但值得记下的想法
        └── 离线优先同步方案调研.md
```
这个文件夹**不存放任何代码文件**。作用是：当你或未来的协作者打开这个项目页时，能在 30 秒内理解项目的来龙去脉，并且知道去哪里找真正的代码。
```
---
project: my-app
github_url: https://github.com/你的用户名/my-app
default_branch: main
status: active
tech_stack: [Flutter, Dart, Riverpod]
---
```
正文里可以写项目的一句话定位、当前迭代目标，然后用 `[[链接]]` 指向具体的决策记录或踩坑笔记。
### 三类值得单独成篇的项目笔记

不需要为每一次提交、每一个小问题都写笔记，那样很快就会放弃。把精力集中在三种“代码本身不会告诉你”的内容上：

**① 决策记录（ADR 风格）**  
记录“为什么选 A 不选 B”。格式可以很轻：背景是什么、考虑了哪些选项、最终选了哪个、代价是什么、什么情况下应该重新考虑。这种笔记在三个月后你（或面试官）问起“这个技术选型怎么想的”时，价值巨大。

**② 开发日志 / 阶段复盘**  
不要写成 Git log 的复述。可以固定三行：今天想达成什么、实际发生了什么偏离、下一步调整什么。如果某个问题卡了很久，就单独抽出来写成一篇“问题复盘”，重点是根因和排查路径，而不是“我改了哪一行代码”。

**③ 项目专属的“领域概念”笔记**  
你在开发这个 app 时新学到的、但不只属于这个项目的知识（比如“Riverpod 的 provider 生命周期”），不应该锁死在项目文件夹里。把它放进 `3-Resources/` 或 `2-Areas/`，然后在项目总览里链接过去。项目笔记记录“这个项目发生了什么”，资源笔记沉淀“我从中学会了什么”，两者各归其位。[重新规划我的 Obsidian](https://www.felix-fang.life/2026/05/06/obsidian-knowledge-project-asset-planning/#content)

### 两层链接：归档层 vs 输出层
在`3-Resources` 里，每一篇剪藏笔记都应该同时携带两个链接字段：
```
---
title: "原文标题"
source_url: "https://原始网址.com/..."
archive_url: "https://web.archive.org/web/2026.../https://原始网址.com/..."
clipped: 2026-10-28
---
```
- **`source_url`**：原始网址，是“引用”时的首选。
- **`archive_url`**：存档快照链接，是“原文已死”时的兜底。
### 归档自动化：Wayback Archiver 插件

手动把每篇文章提交到 Wayback Machine 太琐碎。Obsidian 社区插件 Wayback Archiver 可以扫描你笔记中的链接，自动提交到 Internet Archive 的 Wayback Machine，并把归档链接插入到原链接的紧后面。

它的一个关键特性是：如果一个链接后面紧邻（300 字符以内）已经存在归档链接，它会跳过，避免重复。这意味着在每周整理 Inbox 时，对 `3-Resources` 中新增的剪藏笔记跑一次“归档当前笔记中的所有链接”，或者配置它做 vault 级别的批量归档，让 `source_url` 对应的快照逐步补齐。对于 Wayback Machine 没有收录的链接，它还支持 fallback 到 **[archive.today](https://archive.today/)**，进一步提高归档覆盖率。

## 阅读其他格式的文件
发现obsidian无法显示查看其他格式的文件（比如txt），于是火速去查了几个插件。
- **TXT Viewer**：如果你只需要**查看**而不需要编辑，这款插件是更好的选择，它提供了行号、搜索等只读浏览功能。
- **EPUB Viewer**：同上，不过针对的是电子书格式的文件
顺带一提，插件市场基于github，所以......懂吧。
## 如何分类
	在为inbox里的内容分类的时候我一直有些问题：纠结的具体的文件是要按领域分类还是事项分类，比如一本书《认知破局》，这本书是要作为归入“电子书”，还是“认知”、“自我成长”？

而ai给我的回答打破了我原来的认知困境：
PARA 的核心是“行动导向”而非“学科导向”。PARA 强调按照你“当前需要做什么”来分类。如果《认知破局》你只是作为参考资料收藏，它应该进 Resources。如果你正在针对它写一篇读书笔记投稿，那它现在就是一个 Project。
#### 具体实操方法
还是以《认知破局》这本电子书为例子。
##### 1.  物理文件存放（按事项/类型）
因为它是电子书（PDF/EPUB），建议在 `3-Resources` 下建一个专门放附件的目录：
- `3-Resources/01_电子书库` （专门存放所有的 PDF/EPUB 原文件）
- `3-Resources/02_读书笔记` （存放写的 Markdown 笔记）
##### 2. 建立知识节点（用标签和链接定义领域）
针对这本书写一篇笔记或摘录时，把它放在 `02_读书笔记` 中。  
在这篇笔记的顶部（YAML 区域或正文开头），打上标签：
- `#资源/书籍`
- `#主题/认知科学`
- `#主题/个人成长`
目标是通过标签和链接来为文件的知识类型分类。

#### 行动轨迹
1. 它是原文件还是文本笔记？
    - 原文件（PDF/视频/图片） -> 丢进 `3-Resources/01-电子书库`（或统一的附件库）。
    - 纯文本（Markdown） -> 进入下一步。
2. 它对我现在的行动有帮助吗？
    - 是 -> `1-Projects`。
    - 长期关注 -> `2-Areas`，并用**标签**指明它的属性。比如在 `机器学习` 文件夹下的某篇课程笔记开头写上：`tags: [#类型/课程, #主题/机器学习]`。
    - 只是收藏 -> `3-Resources`。
#### 具体类别场景

###### 1. 电子书/阅读笔记

- **原书 PDF/EPUB**：扔进 `3-Resources/01-电子书库`。
- **你的读书笔记（MD）**：如果是长期关注的领域，放 `2-Areas`，并打上标签 `#主题/认知`；如果只是随感，放 `3-Resources/02-读书笔记`。
- _原则：书和笔记分离，用双链连接。_
##### 2. 具体的课程资料

- **正在学**：建个文件夹放 `1-Projects`，学完直接整个拖进 `4-Archive`。
- **囤积的课件/参考书**：扔进 `3-Resources/03-课程资料`。
- **做成笔记了**：放 `2-Areas/机器学习`，顶部写 YAML：`type: 课程`。
##### 3. 指南/手册/攻略
- 它们属于 Resources。去 `3-Resources` 下新建一个 `06-指南与攻略` 或 `01-文档与资料库`，直接扔进去。
- 如果和某个领域强相关，在原文件上打 `#主题/算法` 的标签。
##### 4. 摘录的 MD 文章

- **绝对不要**和自己的原创笔记混在一起。
- 统一扔进 `3-Resources/06-文章剪藏`。
- 顶部加上 YAML（作者、来源、状态）。
- 如果你想在某个 `2-Areas` 主题下用到它，用双链 `[[文章名]]` 引用它，千万别把文件移过去。
##### 5. 已经学完的课程
- 直接拖进 `4-Archive`。不用加前缀，不用管它。
## 图片整理
obsidian默认的插入图片，会将图片直接保存在根目录下，这样会导致文件管理十分混乱。这里我们使用**Custom Attachment Location** 插件，设置图片保存路径为 `./_assets/${noteFileName}`。
##### 1. 安装插件
- Custom Attachment Location : 核心插件
- Advanced Rename and Delete Handler ：上面这个插件的扩展插件，负责管理笔记移动/重命名时同步搬迁附件的功能。两者一体，这个插件没装上面的也没法工作。
安装完插件之后记得启用。
（清理未引用或重复图片：**Media Toolkit**，可以试试，还没试过）
##### 2. 插件设置与图片管理
Custom Attachment Location 插件设置
- **设置附件路径**：在插件设置中，将附件路径模板设为 **`./_assets/${noteFileName}`**。这表示每篇笔记的附件，都会存入笔记所在目录下一个名为 `assets` 的文件夹中，再以笔记名作为子文件夹。
- **修改 Obsidian 核心设置**：进入 设置 → 文件与链接，找到 “内部链接类型”，选择 “基于当前笔记的相对路径”。
**`Move/renames`** 选项卡中，
- **“应重命名附件文件夹” (Should rename attachment folder)**：**务必开启**。当笔记文件名改变时，插件会据此自动将对应的附件子文件夹也重命名，保持名称同步。
- **“附件重命名模式” (Rename attachment files mode)**：建议选择 “全部” (All)。这样，所有新添加的附件都会按照你设定的规则重命名。
- **“重复文件名分隔符”**：保持默认即可，当出现同名文件时，插件会自动添加后缀来区分。
-  **“从附件收集中排除路径”**：填入 `resource/`（或其他全资源文件夹路径）。

 `Advanced Rename and Delete Handler` 插件设置
- **`Should handle renames`（应处理重命名）**：这是总开关。必须打开它，插件才会介入笔记的移动和重命名操作。
- **`Should rename attachment folder`（应重命名附件文件夹）**：这个开关确保当你重命名笔记时，对应的 `assets/笔记名` 文件夹也会同步改名。

##### 3. 隐藏图片文件夹
每个笔记如果有图片，插件会在当前路径下自动创建`./_assets/${noteFileName}`文件夹来存放图片。但是这样会导致每个文件下都多一个_assets文件夹，很碍眼。所以我们使用 CSS 隐藏 `_assets` 文件夹。

- 打开 Obsidian 设置 → 外观 → 找到 “CSS 代码片段”，点击右侧的文件夹图标，打开片段文件夹。
- 新建一个css文件，命名为 `hide-assets-folder.css`。
- 复制代码并保存启用。
下面这段代码能折叠_assets文件夹为看不见的高度，当选中文件夹文件时_assets文件夹才会打开。
```
/* 折叠隐藏所有名为 _assets 的文件夹 */
.nav-folder:has(> .nav-folder-title[data-path$="_assets"]) {
    max-height: 1px; /* 折叠时的高度，几乎不可见 */
    overflow: hidden;
    transition: max-height 500ms ease-in-out;
}

/* 当文件夹内的文件被聚焦时，自动展开 */
.nav-folder-children:has(> * > .is-active) > .nav-folder:has(> [data-path$='_assets']) {
    max-height: 150px; /* 展开时的高度，根据需要调整 */
}
```
如果想要直接不在obsidian中完全不显示_assets文件夹可以使用这段代码：
```
/* 彻底隐藏所有名为 _assets 的文件夹 */
.nav-folder:has(> .nav-folder-title[data-path$="_assets"]) {
	display: none !important;

}
```
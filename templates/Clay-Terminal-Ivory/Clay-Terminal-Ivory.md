# Clay-Terminal-Ivory

> 来源：https://claude.com/product/claude-code （仅作风格来源注记；本文档与组件库中的文案、产品名、模型名均为重写的测试数据）

## 基本信息

| 属性 | 值 |
|------|-----|
| 风格ID | `Clay-Terminal-Ivory` |
| 显示名称 | Clay Terminal Ivory |
| 模式 | Light（象牙纸底）+ 局部 Dark 区块（终端/Newsletter/页脚） |
| 字体类型 | serif（展示）+ sans-serif（正文）+ mono（代码） |
| 描述 | 象牙暖纸底上的赤陶黏土点缀，衬线大标题与手绘线稿图标，黑色胶囊按钮与深色终端剧场，安静克制的开发者工具书卷气。 |

## 布局创意 (Layout Ideas)

### Header（固定双层导航）
顶部固定象牙白导航条：左侧星芒 logo + 衬线品牌字，中部无衬线小字号下拉菜单（Product / Developers / Enterprise / Resources / Pricing），右侧 Login 文字链 + 米色描边胶囊"Contact sales" + 黑色胶囊主按钮。下方紧贴一条更浅的面包屑副条（`Product / Demo Code` + 右侧 "Explore here ⌄"），两条之间用 1px 暖灰细线分隔。加载时整条导航以 1s ease-out-power2 从 -20px 滑落入场。

### Hero（左文右窗，非对称 5:7）
左列：超大衬线标题（64px/500），下方 19px 无衬线灰段落（行高 1.6），再往下是**全宽黑色胶囊下载按钮**（带平台图标）+ 米色次按钮"Read documentation ↗"，底部一行 12px 灰字可用性说明。右列：一个**高保真桌面应用窗口模型**——白色圆角 12px 卡片带柔和阴影，内部左侧 260px 侧栏（New/Projects/Artifacts 菜单 + Pinned/Scheduled/Recents 分组列表 + 底部用户头像行），右侧会话面板（项目名面包屑、浅蓝用户气泡、灰色助手正文、行内代码芯片、底部输入框与模型选择行）。窗口右下角一枚**逐帧旋转的星芒精灵**表示"工作中"。Hero 下方一行"Other ways to use"平台图标 tiles（8 个 88px 米色圆角方块：Terminal/Web/iOS/Android/GitHub/VS Code/JetBrains/Slack）。

### Logo Wall（信任条）
一行 4-6 个灰色客户 logo，均匀分布，上下细线分隔区块，无卡片无阴影。

### Pricing（居中衬线标题 + 双卡）
手绘线稿小图标（盆栽/店面）居中于衬线大标题上方。标题下是一个**胶囊分段切换器**（Team & Enterprise / Individual，白底选中片 + 米色轨道）。两张等宽白色圆角 16px 卡片：线稿图标、衬线卡名（32px）、灰色说明、大号价格（$20）+ 小字计费说明、全宽黑色胶囊按钮。卡片下方一条米色圆角横幅列出 ✓ 特性清单。切换分段时卡片以 0.4s cardRaise（16px 上浮淡入）重新入场。

### Changelog（sticky 左栏 + 右侧条目流）
左栏手绘三角纸屑图标 + 衬线标题"Latest feature announcements" + 米色"View changelog ↗"按钮，**position:sticky 吸附**；右栏垂直排列 3 条公告：粗体词引导的衬线混排段落 + 底部"Blog · 日期"元信息行，条目间细线分隔。

### Feature Terminal（深色终端剧场，theme-accent）
纯白背景区块，居中手提箱线稿图标 + 衬线大标题 + 灰色副文案，下方**黑色胶囊按钮 + 等宽安装命令芯片**（`irm https://… | iex` + 复制图标）组合 CTA。再往下左侧是**深色终端窗口**（#262624 圆角 12px，三个 mac 圆点标题栏，等宽字体回放一段脚本化会话：用户提示符 ❯、星芒工作图标、逐字打字输出、Markdown 渲染段落），右侧三个功能说明段（衬线小标题 + 灰正文）。终端上方三个胶囊 Tab（Onboarding / Triage issues / Migrate code）切换不同会话脚本，切换即重置并重新打字回放。

### Media Row（三张插画媒体卡）
居中浏览器窗口线稿图标 + 衬线标题"Meets you where you code"。三张等宽卡片，上半部是**赤陶橙 / 暖米色 / 天蓝色**底的插画舞台（内嵌深色终端/编辑器/白色应用窗口模型，边缘有手绘弧线纹理），下半部白底：衬线卡题 + 灰说明 + 命令芯片或平台小胶囊按钮。

### CTA Banner（白色圆角横幅）
全宽白色大圆角 24px 横幅：左侧双气泡线稿图标 + 衬线标题，右侧米色主按钮 + 白色描边次按钮。

### Testimonials（细线分隔的引言流）
居中衬线大标题"What developers are saying"。每条引言一行两列：左列客户 logo，右列大号引文（19px，行高 1.6）+ 署名小字 + "Read story"小描边胶囊。条目间 1px 暖灰细线。

### Integrations（米色圆角 logo 板 + 右文）
左侧大块米色（#f0eee6）圆角 24px 面板内 2 列 × 6 行工具 logo；右侧衬线标题 + 灰段落。

### FAQ（居中手风琴）
问号圆圈线稿图标 + 衬线"FAQ"标题。8 条问题行：衬线问题 + 右侧 "+" 号，细线分隔，点击展开答案（高度过渡）。

### Resources（文档卡片网格）
分子结构线稿图标 + 衬线标题"Get the technical rundown"。3×2 白色圆角 12px 卡片：衬线卡题 + 底部"Developer docs / Blog"元信息行，hover 时边框加深。

### Newsletter（theme-dark 深色区块）
近黑（#141413）背景：左列白色衬线双行大标题 + 灰副文案 + 白色胶囊按钮与命令芯片；右列深灰（#1f1e1d）圆角卡片：邮箱线稿图标 + 衬线标题 + 灰说明 + 深色输入框（右侧圆形提交钮）+ 小字隐私说明。

### Footer（theme-dark 多列）
近黑背景，星芒 logo + 白色衬线品牌字，下方一个"How can I help you today?"深色提问输入框（赤陶圆形提交钮）。5-6 列链接矩阵（灰色分组小标题 + 白色链接），底部品牌字标 + 版权行，最底行社交图标 + 语言切换胶囊。

---

## 完整提示词 (Full Prompt)

# 设计风格：Clay-Terminal-Ivory

## 设计哲学

### 核心原则

把开发者工具做成一本**温暖的书**：象牙纸底色、衬线展示标题、手绘线稿图标，让命令行工具带上出版物的安静与可信。技术感只出现在它该出现的地方——深色终端窗口与等宽代码芯片，像书页里嵌入的一块黑板。色彩极度克制：整页只有一种强调色（赤陶黏土橙），其余全部是暖灰阶。

### 视觉气质

**情感关键词**：
- *书卷气 (Bookish)* — 衬线大标题 + 象牙纸底，像技术出版社的精装手册
- *温暖克制 (Warm restraint)* — 21 级暖灰阶梯承担全部层次，赤陶橙只做点睛
- *工匠手感 (Handcrafted)* — 手绘线稿图标与插画卡片边缘的弧线纹理，抵消软件界面的冷感
- *安静专业 (Quiet competence)* — 无渐变、无霓虹、无夸张阴影，动效短促克制

**此设计不是什么**：
- 不是冷白冷灰的通用 SaaS（所有中性色都带暖黄底）
- 不是暗黑霓虹黑客风（终端只是嵌入的深色组件，页面主体是亮色纸面）
- 不是渐变玻璃拟态（零渐变、零毛玻璃，表面全靠纸色分层与细线）
- 不是大字重营销风（标题字重仅 500，正文 400，靠字号与衬线对比建立层级）

### 此风格的 DNA

#### 1. 象牙暖灰阶梯
从 #faf9f5 到 #141413 的 21 级暖灰（黄底灰），背景/边框/文字全部取自同一阶梯，保证整页温度一致。

#### 2. 衬线展示 + 无衬线正文 + 等宽代码三件套
大标题一律衬线 500 字重（64px→52px→32px 阶梯），正文无衬线 400，代码与命令芯片等宽。衬线只用于"说人话"的标题，技术内容交给等宽。

#### 3. 赤陶黏土单点缀
#d97757 赤陶橙是唯一强调色：星芒 logo、终端提示符、插画卡片底色、深色区提交钮。hover 加深为 #c6613f。

#### 4. 手绘线稿图标系统
每个区块标题上方一枚 1.5px 描边的手绘线稿小图标（盆栽、手提箱、浏览器窗口、问号圆圈、分子结构、双气泡），灰描边无填充，像钢笔速写。

#### 5. 深色终端剧场
#262624 深灰终端窗口嵌入亮色页面，mac 圆点标题栏 + 等宽打字回放 + 逐帧旋转星芒，是页面的"技术锚点"。

#### 6. 黑色胶囊按钮 + 双环 hover
主按钮近黑底象牙字全圆角，hover 时外侧浮现 2px 描边环（box-shadow 0 0 0 2px），像钢笔在按钮外又画了一圈。

---

## 设计 Token 系统（DNA）

### 色彩策略

**色彩聚焦**：单一暖灰阶梯 + 单一赤陶强调 + 三个低饱和品牌粉彩（仅用于插画卡片与徽章）。

| Token | 值 | 用法与上下文 |
|:------|:------|:----------------|
| `--bg-primary` | `#faf9f5` | 页面主背景（象牙纸） |
| `--bg-secondary` | `#f5f4ed` | 次级区块背景、命令芯片底 |
| `--bg-tertiary` | `#f0eee6` | 三级背景、hover 面板、logo 板 |
| `--bg-overlay` | `#ffffff` | 卡片、应用窗口、横幅 |
| `--fg-primary` | `#141413` | 标题、主按钮底 |
| `--fg-secondary` | `#30302e` | 正文强调 |
| `--fg-tertiary` | `#5e5d59` | 正文灰、说明文字 |
| `--fg-muted` | `#87867f` | 元信息、占位符 |
| `--border-primary` | `#b0aea5` | 输入框描边 |
| `--border-secondary` | `#d1cfc5` | 卡片 hover 边框 |
| `--border-tertiary` | `#e8e6dc` | 默认细线、分隔线 |
| `--accent-clay` | `#d97757` | 星芒 logo、提示符、点缀 |
| `--accent-clay-hover` | `#c6613f` | 强调色 hover、clay 按钮底 |
| `--accent-clay-dark` | `#c46849` | 聚焦环 |
| `--brand-cactus` | `#bcd1ca` | 粉彩绿（插画/徽章） |
| `--brand-sky` | `#6a9bcc` | 粉彩蓝（插画卡片底） |
| `--brand-heather` | `#cbcadb` | 粉彩紫灰 |
| `--brand-peach` | `#ebc9b7` | 粉彩桃色 |
| `--terminal-bg` | `#262624` | 终端窗口底 |
| `--dark-bg` | `#141413` | Newsletter/页脚底 |
| `--dark-surface` | `#1f1e1d` | 深色区卡片 |
| `--user-bubble` | `#dbeafe`（浅蓝） | 会话用户气泡 |
| `--error` | `#bf4d43` | 错误状态 |

**签名渐变**：无。整页零渐变（实测 gradients=[]），层次全靠纸色分层。

### 字体系统

**字体配对**：
- **展示字体**：`"Source Serif 4", Georgia, serif` — 全部标题与卡题，500 字重，出版物气质
- **UI/正文字体**：`"Inter", system-ui, sans-serif` — 正文、按钮、导航，400/500
- **等宽字体**：`"JetBrains Mono", ui-monospace, monospace` — 终端、命令芯片、行内代码

**字号阶梯与用法**（clamp 流式缩放，320px→1440px）：

| 元素 | 尺寸 | 字体 | 字重 | 行高 | 备注 |
|:--------|:-----|:-----|:-------|:---------|:------|
| Hero 标题 (display-1) | clamp(42px, …, 72px)，实测 64px | serif | 500 | 1.1 | 字距 normal |
| 区块标题 (display-2) | clamp(36px, …, 64px)，实测 52px | serif | 500 | 1.2 | 居中 |
| 卡片标题 (headline-3) | clamp(28px, …, 36px)，实测 32px | serif | 500 | 1.1 | |
| 小节标题 (headline-5) | 20→25px，实测 25px | serif | 500 | 1.2 | changelog 条目 |
| 大正文 (body-large-1) | 22→24px | sans | 400 | 1.6 | Hero 副文案、引言 |
| 正文 (body-2) | 17px | sans | 400 | 1.6 | 默认正文 |
| 小正文 (body-3) | 15px | sans | 400 | 1.6 | 卡片说明、导航 |
| 标签/元信息 (caption) | 12px | sans | 400 | 1.6 | 日期、署名、脚注 |
| 代码 | 13-14px | mono | 400 | 1.6 | 终端与命令芯片 |

### 间距与布局

- **区块间距**：底部统一 128px（--section-spacing-lg 8rem），主区块间 96px，页首留白 192px
- **容器宽度**：max 1440px（90rem），页边距 clamp(32px, …, 64px)；正文限宽 60ch，标题限宽 30ch
- **网格间隙**：16px 常规 / 24px 卡片 / 48px 大区块
- **非对称模式**：Hero 左文 5 : 右窗 7；changelog 左 sticky 4 : 右流 8；integrations 左板 7 : 右文 5

**常见间距值**：4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 / 128px

### 边框、表面与阴影

**圆角策略**：按钮全圆角胶囊（999px）；卡片 12-16px；大横幅/插画舞台 24px；命令芯片 8px；输入框 8px。

**边框**：默认 1px #e8e6dc 细线；强调描边 1.5-2px；卡片 hover 边框升为 #d1cfc5。

**阴影系统**（极克制，实测仅两级）：

| Token | 值 | 用法 |
|:------|:------|:------|
| `--shadow-sm` | `0 2px 8px rgba(0,0,0,0.04)` | 芯片、小浮层 |
| `--shadow-md` | `0 4px 20px rgba(0,0,0,0.04)` | 卡片 |
| `--shadow-lg` | `0 4px 16px rgba(0,0,0,0.10)` | 应用窗口模型 |
| 双环 hover | `0 0 0 1px #f5f4ed, 0 0 0 2px #e8e6dc` | 次按钮 hover 描边环 |

**纹理与图案**：插画卡片舞台边缘的手绘弧线（SVG 描边纹理）；无噪点、无点阵。

---

## 组件样式与交互

### 按钮

**主按钮（黑胶囊）**：
- 背景 #141413，文字 #faf9f5，字重 480-500，padding 12px 24px，圆角 999px
- 悬停：外侧浮现 `box-shadow: 0 0 0 2px #141413` 描边环（实测）
- 激活：环收紧；禁用：opacity 0.4

**次按钮（米色胶囊）**：
- 背景 #e8e6dc，文字 #4d4c48，hover 文字变 #141413 + 双环 box-shadow（实测）

**描边按钮（白底）**：
- 白底 + 1px #d1cfc5 边框，hover 边框加深

**clay 按钮（深色区）**：
- 背景 #c6613f，白字，用于深色 Newsletter 的圆形提交钮

### 卡片
- 白底、圆角 12-16px、1px #e8e6dc 边框、shadow-md
- hover：边框色→#d1cfc5（实测）；带图案层的卡片图案 opacity 0→1 + scale→1（实测 CSS 规则）
- 定价卡：渲染/切换时 0.4s cardRaise 入场（16px 上浮淡入，实测）

### 输入框
- 白底、1px #b0aea5 边框、圆角 8px、占位符 #5e5d59
- 聚焦：2px #c46849 赤陶聚焦环
- 深色区输入框：#262624 底、#3d3d3a 边框、右侧内嵌圆形提交钮

### 导航
- fixed 双层：主条 88px + 面包屑副条 45px，象牙底细线分隔
- 链接 15px 无衬线 #30302e，hover #141413；下拉项 hover 背景 #f0eee6（实测）
- 移动端：clip-path 垂直开合面板 + 条目 20px 上浮淡入

### 徽章/标签
- 小圆角 4-6px 芯片：浅蓝底蓝字（"New"）、米色底灰字（平台名）
- 行内代码芯片：#f5f4ed 底、等宽 13px、圆角 4px

### 分段切换器（Tabs）
- 米色轨道胶囊 + 白色选中片（圆角 999px），aria-selected 驱动
- 切换触发内容区 cardRaise 重新入场（实测）

### 终端窗口
- #262624 底、圆角 12px、标题栏三圆点（#5e5d59）
- 等宽 13px，提示符赤陶色 ❯，工作星芒 ✳ 逐帧旋转
- 会话回放：JS 打字机逐字输出，Tab 切换重置重播（实测）

### FAQ 手风琴
- 衬线问题行 + 右侧 "+"，1px 细线分隔，点击展开（高度过渡，实测 +106px）

---

## "大胆要素"（签名元素）

1. **21 级暖灰阶梯**：全部中性色带黄底（#faf9f5→#141413），杜绝冷灰，整页温度统一。
2. **衬线 500 大标题**：不用粗黑 sans 而用中等字重衬线做 64px 大标题，书卷气来源。
3. **手绘线稿区块图标**：每个区块标题上方一枚 1.5px 钢笔速写风 SVG 图标（盆栽/手提箱/问号/分子/气泡）。
4. **逐帧星芒精灵**：✳ 星芒用 steps(84) 5.04s 精灵条带旋转（app shell）与 steps(8) 1.2s（终端欢迎），不用 CSS rotate——保留手绘逐帧质感。
5. **深色终端剧场 + 脚本化打字回放**：亮色页面嵌入 #262624 终端，三个 Tab 切换三段脚本会话，JS 逐字回放。
6. **双环 hover 描边**：按钮 hover 不位移不变色，而是外圈浮现 1-2px box-shadow 环，像钢笔补描一圈。
7. **赤陶橙单点缀**：整页唯一彩色强调 #d97757，只出现在 logo、提示符、插画底、提交钮。
8. **sticky changelog 左栏**：公告列表滚动时左侧标题栏吸附不动（实测 top 恒 224px）。

---

## 效果与动画

**运动哲学**：短促、克制、纸面感。入场只有导航滑落与定价卡上浮；持续动效只有星芒逐帧旋转与工作点闪烁；无滚动视差、无通用 reveal、无跑马灯（勘察实测确认）。技术演示的"动"集中在终端打字回放这一处剧场。

**交互状态矩阵**（实测）：

| 组件 | Hover | Focus | Active | 时长/缓动 |
|:------|:------|:------|:-------|:----------|
| 主按钮（黑） | 外环 0 0 0 2px #141413 | 赤陶环 | 环收紧 | ~0.2s ease-out（推断时长） |
| 次按钮（米色） | 文字→#141413 + 双环 1px/2px | 赤陶环 | — | ~0.2s（推断） |
| 导航下拉项 | bg→#f0eee6，字→#141413 | 同上 | — | ~0.15s（推断） |
| 卡片 | 边框→#d1cfc5，图案层浮现 scale 1 | — | — | ~0.2s（推断） |
| 播放徽章 | scale(1.05) | — | — | ~0.2s（推断） |
| 富文本链接 | 下划线与文字→#141413 | — | — | ~0.15s（推断） |

**入场与滚动驱动**：
- 导航 navSlideDown：加载触发，opacity 0→1 + translateY(-20px)→0，**1s cubic-bezier(0.25,1,0.5,1)**（实测）
- 定价卡 cardRaise：渲染/Tab 切换触发，opacity 0→1 + translateY(16px)→0，**0.4s cubic-bezier(0.25,1,0.5,1)**（实测）
- changelog 左栏 sticky：滚动 400px 后 viewport top 恒 224px（实测）
- **无滚动视差、无通用 IO reveal**（实测：滚动前后 section opacity 恒 1）

**持续与签名动效**：
- 星芒精灵 shell-spark-spin：infinite，**5.04s steps(84, jump-none)**，translateY 精灵条带 -1032→-1632px/1.5s（实测）
- 终端欢迎星芒 welcomeGlyph：infinite，**1.2s steps(8)**（实测）
- 工作点 row-dot-blink：infinite，**1.2s ease-in-out**，opacity 0.3↔1（实测）
- 终端会话回放：JS 打字机，Tab 点击重置（3234→949 字符）后逐步增长（实测重置；增长曲线见 motion_inventory probe3）
- 欢迎打字 welcomeType：clip-path inset(0 100% 0 0)→inset(0)；光标 welcomeCaret opacity→0.3；微光 welcomeShimmer background-position 300%→-300%（keyframes 实测）

**过渡默认**：
- 标准：`transition: color .2s cubic-bezier(.19,1,.22,1), background-color .2s cubic-bezier(.19,1,.22,1), box-shadow .2s`（缓动族实测，时长推断）

**关键帧动画**：
```css
@keyframes navSlideDown { from { opacity:0; transform:translateY(-20px);} to { opacity:1; transform:translateY(0);} }
@keyframes cardRaise { from { opacity:0; transform:translateY(16px);} to { opacity:1; transform:translateY(0);} }
@keyframes sparkSpin { to { transform: translateY(calc(-100% * (var(--frames) - 1) / var(--frames))); } }
@keyframes dotBlink { 0%,100% { opacity:.3;} 50% { opacity:1;} }
@keyframes welcomeType { from { clip-path: inset(0 100% 0 0);} to { clip-path: inset(0);} }
```

**降级**：`prefers-reduced-motion: reduce` 时所有 animation/transition 停用，终端回放直接呈现完整文本，星芒静止。

---

## 响应式策略

**断点哲学**：1024px 收起非对称双列为单列，768px 全面移动化；标题用 clamp 流式缩放而非跳变。

- **Hero**：≤1024px 左文右窗变上下堆叠，应用窗口模型可横向滚动或缩尺
- **Pricing**：双卡 ≤768px 变单列
- **Media Row**：三卡 ≤1024px 变单列纵排
- **Changelog**：sticky 左栏 ≤1024px 变普通块级标题
- **导航**：≤1024px 汉堡菜单 + clip-path 开合面板
- **平台 tiles**：8 个 ≤768px 变 4×2

**关键适配**：
- 标题 clamp(42px→72px) 自动缩放；区块间距 128px→64px→48px
- 装饰线稿图标保留但缩至 40px；插画舞台纹理简化

---

## 可访问性与最佳实践

**色彩对比**：#141413 on #faf9f5 ≈ 17:1；#5e5d59 on #faf9f5 ≈ 6.5:1；赤陶 #d97757 仅用于装饰与大字，不作小字正文色。

**聚焦状态**：2px #c46849 聚焦环（--color-focus），skip-link 置顶。

**触控目标**：按钮最小高度 44px；平台 tiles 88px。

**运动**：prefers-reduced-motion 全量降级；终端回放提供完整文本兜底。

---

## 实现说明

- **组件结构**：单文件 HTML + 原生 CSS 变量 + 原生 JS（IO/rAF/setInterval），零构建
- **CSS 自定义属性**：`:root` 落地全部 Token；深色区块用 `.theme-dark` 局部覆盖，不做全局深色模式（源站为亮色主体 + 固定深色区块）
- **字体加载**：Google Fonts CDN — Source Serif 4 (500)、Inter (400/500/600)、JetBrains Mono (400)；Georgia/system-ui 兜底
- **动画库**：无需外部库；星芒精灵用 CSS steps() + SVG 条带，打字回放用原生 JS 定时器
- **合规**：所有产品/模型名用 Demo 前缀测试名，文案重写，页脚资质行用 `测试备案号 00000000000000`
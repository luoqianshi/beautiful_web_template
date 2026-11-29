# Coze-Serif-Cream

> 来源：https://www.coze.cn/overview（风格参考注记；本文档与配套组件库中的产品名、文案、备案信息均为测试数据）

## 基本信息

| 属性 | 值 |
|------|-----|
| 风格ID | `Coze-Serif-Cream` |
| 显示名称 | Coze Serif Cream |
| 模式 | Light（暖纸浅色为主，尾部暗色极光 CTA 收束） |
| 字体类型 | serif（思源宋体标题）+ sans-serif（正文）+ mono（数据） |
| 描述 | 暖纸奶油底色上的宋体大标题与自播放 Agent 演示：彩色徽章头像组、黑胶囊按钮、滚动文字聚焦与暗色极光收尾的职场 AI 落地页风格。 |

## 布局创意 (Layout Ideas)

### Hero（#FAFAF9）

居中单列。顶部 72px 固定导航（左 logo、中三链接、右黑胶囊下载钮）。主视觉是一行 7 枚重叠圆形徽章头像（3px 彩色描边、-12px 水平叠压），其下两行宋体大标题（58px/600/-3.2px），再下 20px 灰色副文案（max-width 820px），黑胶囊主按钮 + 白胶囊次按钮并排（各带左侧设备图标与右侧箭头），底部两行 12-13px 弱灰辅助文字与文字链。区块垂直内边距约 92-112px。

### Agent 演示区（奶油 #F0EFE7）

左对齐宋体区块标题（48px）+ 一行含 mono 数字的统计副文案。下方一张超宽圆角产品演示卡（24px 圆角、black/9% 描边、暖灰大阴影）：左侧 430px 会话列表侧栏（#EEECE6），右侧自播放的 Agent 会话流——消息逐条上移、spinner 旋转、进度卡切换。这不是截图，是活的 DOM 演示。

### 设备执行区（#FAFAF9）

居中标题 + 副文案 + 黑胶囊下载钮，下方大型桌面应用 UI mockup（浅绿/白纸配色，圆角 7-16px 嵌套卡片），展示 Agent 操作设备的任务流。

### 三卡特性区（奶油 #F0EFE7）

左对齐标题 + 副文案，下排三等分卡片（gap 16px）：每张卡上部奶油白文字区（21px/500 标题 + 15px 灰正文，padding 24-32px），下部粉彩媒体区（暖灰手机 mockup / 蓝灰云盘 UI / 灰绿日程 UI），卡片 16px 圆角、hairline 描边、媒体区出血到卡边。

### 移动场景区（#FAFAF9）

居中标题 + 黑胶囊按钮，下方双栏媒体：左 2/3 暖灰底手机 mockup，右 1/3 奶油底集成消息卡列表。区内文字行带滚动聚焦动效（未入视口 35%-55% 透明度，进入后点亮）。

### 方案三卡区（奶油 #F0EFE7）

左对齐标题 + 副文案，三等分方案卡：卡头 24px/600 标题 + 14px 说明，中部重叠小头像组 + 粉彩标语面板（粉 #F4E4EA / 灰 #EEECE8），下部勾选特性列表，底部黑胶囊 CTA。

### 暗色极光 CTA + Footer（#171715）

整幅暗色背景图（长曝光光带：炭黑底 + 青/橙/绯红斜向光脊），居中白色宋体大标题（58px），白实底胶囊主按钮 + 两枚玻璃描边胶囊次按钮（white/24% 底、white/12% 边）。下方 hairline（white/12%）分隔的页脚：左 logo +  slogan + 三枚圆形社交钮，右产品链接列；最底法律信息行（弱灰 12px）。

---

## 完整提示词 (Full Prompt)

# 设计风格：Coze-Serif-Cream

## 设计哲学

### 核心原则

把「职场 AI」讲成一份安静的纸面提案：暖纸底色、宋体标题、克制的粉彩媒体区，让产品演示自己开口说话。装饰极少，层级靠底色交替（#FAFAF9 ↔ #F0EFE7）与字重对比建立。唯一的戏剧性留给结尾——整幅暗色极光把浅色长卷收束成一个电影镜头。

### 视觉气质

**情感关键词**：
- *纸感温润* — 奶油与米白交替，阴影带暖褐色调，像哑光纸上的印刷品
- *编辑气质* — 宋体大标题 + 负字距，报刊社论式的权威与从容
- *克制的活泼* — 彩色只出现在徽章头像组与粉彩媒体区，面积小、饱和适中
- *电影收尾* — 暗色极光 CTA 与全页浅色形成一次性强对比

**此设计不是什么**：
- 不是玻璃拟态/霓虹科技风（无毛玻璃堆叠、无辉光）
- 不是冷灰 SaaS（底色全部偏暖，黑也是暖黑 #171715）
- 不是大渐变英雄区（浅色区无渐变，渐变只属于结尾极光图）
- 不是粗野主义（圆角柔和、描边极细、阴影弥散）

### 此风格的 DNA

#### 1. 重叠徽章头像组
7 枚 56px 圆形徽章以 -12px 叠压排成一行，每枚 3px 彩色描边（粉/薰衣草/ tan /灰绿/黑/橙/青灰），内嵌简笔表情或符号。出现在 Hero 顶部与方案卡中部（缩小版）。它是全页唯一的多彩焦点。

#### 2. 宋体负字距大标题
思源宋体 SemiBold，58px/-3.2px 与 48px/-2.6px 两档，行高 1.06-1.1。中文衬线笔画与暖纸底构成编辑感签名。

#### 3. 自播放 Agent 演示
产品区不是静态截图：消息流每 0.62s 上移 72px、spinner 1s 旋转、会话卡 0.38-0.52s 切换进场。演示即内容。

#### 4. 滚动文字聚焦
移动区文字行初始 opacity 0.35-0.55，滚入视口后 0.5s 点亮到 1。阅读节奏由滚动驱动。

#### 5. 暖纸双色交替
#FAFAF9 与 #F0EFE7 逐区交替，无需分隔线即完成分节。

#### 6. 黑胶囊按钮体系
主按钮暖黑 #171715 全圆角，图标 + 文字 + 箭头三段式；hover 变亮为 #242421。次按钮白底 + inset hairline 环。

#### 7. 暗色极光收尾
炭黑 #171715 上斜向青橙绯红光带图，白色宋体标题与玻璃胶囊按钮，页脚同色延续。

---

## 设计 Token 系统（DNA）

### 色彩策略

**色彩聚焦**：90% 面积为暖纸中性色，彩色仅作点缀（徽章描边、粉彩媒体、成功绿）。暗色只在结尾出现一次。

| Token | 值 | 用法与上下文 |
|:------|:------|:----------------|
| `bg-page` | `#FAFAF9` | Hero/白区底色、固定导航底 |
| `bg-cream` | `#F0EFE7` | 交替区块底色（演示/三卡/方案） |
| `bg-card` | `#F7F6F2` | 卡片与 mockup 纸面 |
| `bg-aside` | `#EEECE6` | 演示侧栏、灰面板 |
| `surface-white` | `#FFFFFF` | 次按钮、消息气泡、嵌套卡 |
| `ink` | `#1C1917` | 主文字/主色（暖黑） |
| `ink-button` | `#171715` | 主按钮底、页脚底 |
| `ink-hover` | `#242421` | 主按钮 hover |
| `text-body` | `#242421` | 正文 |
| `text-secondary` | `#4F4E4A` | 副文案 |
| `text-muted` | `#78716C` | 辅助说明 |
| `text-faint` | `#87847C` | 最弱文字/法律行 |
| `border` | `#E7E5E4` | 通用 hairline |
| `border-warm` | `#DCDAD4` | 白按钮 inset 环、卡描边 |
| `border-black-9` | `rgba(0,0,0,0.09)` | 演示大卡描边 |
| `media-sage` | `#E9EEE9` | 粉彩媒体区（绿系） |
| `media-sage-deep` | `#DFE9DC` | 媒体区深一档 |
| `media-blue` | `#E5ECF3` | 粉彩媒体区（蓝系） |
| `media-pink` | `#F4E4EA` | 粉彩媒体区（粉系） |
| `media-warm` | `#EEECE8` | 手机 mockup 暖灰底 |
| `success` | `#397357` | 完成态文字/图标 |
| `success-bg` | `#DCFCE7` | 完成态浅底 |
| `ring-pink` | `#F55787` | 徽章描边 1 |
| `ring-lavender` | `#AAA6C8` | 徽章描边 2 |
| `ring-tan` | `#D7B982` | 徽章描边 3 |
| `ring-sage` | `#A7B6AA` | 徽章描边 4 |
| `ring-ink` | `#171717` | 徽章描边 5 |
| `ring-orange` | `#D97745` | 徽章描边 6 |
| `ring-slate` | `#4D5B65` | 徽章描边 7 |
| `dark-line` | `rgba(255,255,255,0.12)` | 暗区 hairline/玻璃边 |
| `glass-bg` | `rgba(255,255,255,0.24)` | 暗区玻璃按钮底 |

**签名渐变**（仅暗色极光背景，浅色区禁用渐变）：
```css
/* 极光图不可用时的 CSS 兜底 */
background:
  radial-gradient(120% 90% at 85% 20%, rgba(217,119,69,.55), transparent 55%),
  radial-gradient(100% 80% at 70% 80%, rgba(180,60,50,.45), transparent 60%),
  radial-gradient(90% 70% at 30% 30%, rgba(64,140,150,.4), transparent 55%),
  linear-gradient(115deg, #0d0f10 0%, #171715 45%, #241a14 100%);
```

### 字体系统

**字体配对**：
- **展示字体**：`"Source Han Serif CN", "Noto Serif SC", "Songti SC", serif`（ SemiBold 600）— 中文宋体大标题，编辑感
- **UI/正文字体**：`-apple-system, "PingFang SC", "Microsoft YaHei", Arial, sans-serif` — 干净中性
- **等宽字体**：`"Geist Mono", "JetBrains Mono", Consolas, monospace` — 统计数字、代码与 ID

**字号阶梯与用法**：

| 元素 | 尺寸 | 字体 | 字重 | 字距 | 备注 |
|:--------|:-----|:-----|:-------|:---------|:------|
| Hero 标题 | 58px | serif | 600 | -3.2px | 行高 1.06，两行 |
| 区块标题 | 48px | serif | 600 | -2.6px | 行高 1.1 |
| 暗区 CTA 标题 | 58px | serif | 600 | -3.2px | 白色 |
| 方案卡标题 | 24px | sans | 600 | -0.6px | 行高 36px |
| 特性卡标题 | 21px | sans | 500 | -0.35px | 行高 28px |
| 副文案 | 20px | sans | 400 | -0.2px | 行高 32px，#4F4E4A |
| 正文 | 16px | sans | 400 | normal | 行高 24px |
| 卡内正文 | 15px | sans | 400 | -0.2px | 行高 24px |
| 辅助/导航 | 14px | sans | 500 | normal | 行高 20px |
| 弱注/法律 | 12-13px | sans | 400 | normal | #87847C |
| 统计数字 | 16-20px | mono | 500 | 0.15px | 表格数字 |

### 间距与布局

- **区块间距**：垂直内边距 92-128px（`py-24`~`py-32`），Hero 92px 上/112px 下
- **容器宽度**：max-width 1280px 居中，水平 padding 40px（移动端 20px）
- **网格间隙**：三卡 gap 16px；按钮组 gap 12px；列表 gap 8px
- **非对称模式**：演示区侧栏 430px + 流式主区；移动区 2:1 双栏

**常见间距值**：4 / 8 / 12 / 16 / 24 / 28 / 32 / 40 / 48 / 96 / 128px

### 边框、表面与阴影

**圆角策略**：按钮全圆角（9999px）；大演示卡 24px；特性/方案卡 16px；嵌套 UI 卡 13px；小元素 6-8px；消息气泡 10px。

**边框**：一律 1px hairline；浅色区 #E7E5E4 / black 9%，白按钮用 inset ring 代替外边框；暗区 white/12%。徽章描边例外为 3px 彩色。

**阴影系统**（全部暖褐色调）：

| Token | 值 | 用法 |
|:------|:------|:------|
| `shadow-card` | `0 24px 60px rgba(75,69,62,0.09)` | 大演示卡 |
| `shadow-media` | `0 22px 55px rgba(74,68,61,0.09)` | 媒体 mockup |
| `shadow-button` | `0 10px 24px rgba(17,17,15,0.16), inset 0 1px 0 rgba(255,255,255,0.16)` | 主按钮 |
| `shadow-pill-white` | `inset 0 0 0 1px #DCDAD4, inset 0 1px 0 #FFFFFF, 0 5px 14px rgba(17,17,15,0.055)` | 白胶囊次按钮 |
| `shadow-sm` | `0 3px 9px rgba(66,61,55,0.06)` | 消息气泡/小卡 |
| `shadow-lift` | `0 12px 30px rgba(54,49,44,0.16)` | 悬停抬升 |

**纹理与图案**：无噪点无点阵；纸感来自底色本身。暗区纹理由极光图提供。

---

## 组件样式与交互

### 按钮

**主按钮（黑胶囊）**：
- 背景：#171715；文字：#FAFAF9 14px/500
- 圆角：9999px；padding 12px 24px；结构 = 左图标 + 文字 + 右箭头（gap 8px）
- 阴影：`shadow-button`
- 悬停：背景变亮 #242421（0.2s cubic-bezier(0,0,0.2,1)），箭头右移 2-4px（推断）
- 激活：scale 0.98（推断）

**次按钮（白胶囊）**：
- 背景：#FFFFFF；文字：#242421；inset hairline 环 #DCDAD4 + 顶部 1px 白高光
- 悬停：底色微灰（black/4.5% 叠加，实测幽灵体系）

**幽灵按钮/导航链接**：
- 透明底 pill；hover → black/4.5%；再深一档 black/8%（实测）

**暗区玻璃按钮**：
- 背景 white/24%（或 8%），边 1px white/12%，文字白；hover 提亮（推断）

**禁用**：opacity 0.4 + pointer-events none（推断，源站未采样）

### 卡片
- 特性卡：16px 圆角，1px black/9% 边，上文字区 #F7F6F2（padding 24-32px）+ 下粉彩媒体区出血；hover 抬升 `shadow-lift`（推断）
- 演示大卡：24px 圆角，`shadow-card`，侧栏 #EEECE6 + 主区白纸
- 方案卡：16px 圆角，白底，内嵌粉彩标语面板（10px 圆角）

### 输入框
- 源站无表单；按体系推导：白底、1px #E7E5E4、13px 圆角、focus 环 2px black/20%（推断）

### 导航
- 固定 72px，底 #FAFAF9 无阴影（滚动不变，实测）；左 logo（圆形图标 + 16px/600 字标），中间 14px/500 链接 pill，右黑胶囊

### 徽章/标签
- 徽章头像：56px 圆，3px 彩色环，-12px 叠压；小版 28px
- 状态标签：10px 圆角，成功绿字 #397357 / 浅绿底 #DCFCE7，12px/500

### 页脚
- 暗色 #171715 延续 CTA；hairline white/12% 分隔；圆形社交钮 40px（white/8% 底）；法律行 12px white/40%

---

## "大胆要素"（签名元素）

1. **重叠徽章头像组**：7 色 3px 环圆形徽章 -12px 叠压，全页唯一多彩焦点（Hero 与方案卡复现）
2. **宋体负字距大标题**：58px/-3.2px 中文衬线，暖纸上的社论气质
3. **自播放 Agent 演示**：消息流 0.62s 上移 72px 循环 + spinner + 会话切换 enter，产品区是活演示而非截图
4. **滚动文字聚焦**：文字行 0.35→1 opacity 点亮（0.5s），滚动即阅读节奏
5. **暖纸双色交替分节**：#FAFAF9 ↔ #F0EFE7，无分隔线
6. **暖黑胶囊三段按钮**：图标+文字+箭头，hover 变亮而非变暗
7. **暗色极光电影收尾**：长曝光光带图 + 白宋体标题 + 玻璃胶囊，一次性强对比

这些元素定义此实现并防止通用输出。

---

## 效果与动画

**运动哲学**：页面级克制（无入场位移堆叠），把动效预算集中给「产品自演示」与「滚动聚焦」两处叙事；hover 只做 0.15-0.2s 的底色微变。

**交互状态矩阵**（实测）：

| 组件 | Hover | Focus | Active | 时长/缓动 |
|:------|:------|:------|:-------|:----------|
| 导航链接 pill | bg → black/4.5% | 未采样 | 未采样 | 0.15s cubic-bezier(0.4,0,0.2,1) |
| 幽灵按钮 | bg black/4.5% → black/8% | 未采样 | 未采样 | 0.15s 同上 |
| 黑胶囊主按钮 | bg #171715 → #242421 | 未采样 | scale 0.98（推断） | 0.2s cubic-bezier(0,0,0.2,1) |
| 白胶囊次按钮 | 微灰叠加（推断） | 未采样 | 未采样 | 0.15s |

**入场与滚动驱动**：
- 滚动文字聚焦（实测）：IO/滚动监听，行初始 opacity 0.35/0.40/0.55 → 进入视口 1，0.5s（个别 0.7s）cubic-bezier(0.4,0,0.2,1)，一次性
- 区块级入场：源站未测到大位移 reveal；复刻时通用入场保持 2-8px 克制级别（IO 触发）

**持续与签名动效**（实测，必须复刻）：
- Agent feed 循环：`.agent-feed-shift` translateY 0 → -72px，0.62s cubic-bezier(0.22,1,0.36,1)，JS 周期重放（约 2-3s 一拍，推断节奏）
- spinner：18-26px SVG rotate 360°，1s linear infinite
- 会话切换：`.agent-session-change` 0.52s / `.agent-progress-change` 0.38s，cubic-bezier(0.16,1,0.3,1) 淡入上移
- 设备区进场：0.46/0.48s 同缓动（幅度推断 8-16px）
- 无 canvas/WebGL/跑马灯/视差（勘察确认）

**过渡默认**：
- 标准：`color/background-color/border-color/opacity/box-shadow/transform 0.15s cubic-bezier(0.4,0,0.2,1)`
- 按钮抬升：`transform/box-shadow/background-color 0.2s cubic-bezier(0,0,0.2,1)`

**关键帧动画**：
```css
@keyframes feed-shift { from { transform: translateY(0); } to { transform: translateY(-72px); } }
@keyframes spin { to { transform: rotate(360deg); } }
@keyframes session-enter { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: none; } }
```

**降级**：`prefers-reduced-motion: reduce` 时停用 feed 循环/spinner/聚焦过渡，所有文字直接 opacity 1，演示呈现静态最终态。

---

## 响应式策略

**断点哲学**：1280 容器 → 1024 三卡保持 → 768 单列堆叠；Tailwind 式 sm/md/lg/xl 递进。

- **Hero**：标题 58px → 移动端约 34-40px；按钮组横排 → 纵排拉伸（max-width 520px）
- **演示区**：侧栏 430px 在 <lg 隐藏（源站 aside `hidden lg:flex`，实测类名）
- **三卡区**：3 列 → 1 列，媒体区高度自适应
- **移动区**：2:1 双栏 → 单列
- **导航**：中间链接 <md 隐藏（`hidden md:flex`），保留 logo + 下载钮

**关键适配**：
- 区块 padding 128px → 56-64px（`py-14`）
- 水平 padding 40px → 20px
- 徽章组整体缩放 0.8

---

## 可访问性与最佳实践

**色彩对比**：正文 #242421 / #FAFAF9 ≈ 15:1；副文案 #4F4E4A ≈ 7.6:1；弱注 #87847C ≈ 3.9:1（仅小字辅助，谨慎用于关键信息）；暗区白字 / #171715 ≈ 16:1。

**聚焦状态**：建议 2px black/30% 外环 + 2px offset（源站未采样，按体系推导）。

**触控目标**：按钮高度 ≥44px（padding 12px + 20px 行高）；导航 pill ≥40px。

**运动**：全部动效实现 `prefers-reduced-motion` 降级；滚动聚焦在降级时直接点亮。

---

## 实现说明

- **组件结构**：单文件 HTML + 原生 CSS/JS，零构建；`:root` Token 全量落地
- **CSS 自定义属性**：色彩/圆角/阴影/字体/时长全部变量化；暗区用局部 `.dark-stage` 覆盖而非全局主题
- **字体加载**：思源宋体可用 CDN（如 `fonts.loli.net` 的 Noto Serif SC 600）或系统宋体回退；正文系统栈；mono 用 Geist Mono CDN 或 Consolas 回退
- **动画库**：无需第三方库——feed 循环用 rAF/setInterval 重挂类名，滚动聚焦用 IntersectionObserver，spinner 用 CSS keyframes
- **图片**：暗色极光优先用 text_to_image 生成图；不可用时用本文档签名渐变兜底；产品 mockup 一律 DOM 搭建
- **合规**：示例文案与名称均为测试数据（Demo 前缀产品名、测试备案号 00000000000000），不复刻源站品牌 slogan 与资质编号
# Desktop Agent UI

> 现代桌面 Agent / AI 应用的设计规范、交互物理学与深度工程实践指南。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Skill: Agent UI](https://img.shields.io/badge/Skill-Desktop%20Agent%20UI-emerald.svg)](SKILL.md)

---

## 📖 项目简介

**Desktop Agent UI** 是一套专为现代桌面 AI / Agent 应用打造的设计系统与工程避坑规范。

在桌面大屏、长文本会话流、异步工具调用与复杂多面板工作台的场景下，传统的 Web 聊天界面往往会遭遇严重的阴影裁切、滚动性能瓶颈、输入法误触与状态机死锁。本项目沉淀了业界经过大规模生产验证的深度交互物理学、CSS 规范标准与自动化验收工具，帮助开发者打造丝滑、可控且坚固的桌面级 Agent 用户体验。

---

## ⚡ 核心工程亮点

1. **Zero-JS 纯 CSS 滚动渐变遮罩（Scroll-Driven Animations）**：
   - Chromium 115+ 环境下利用 CSS Houdini `@property` 与 `animation-timeline: scroll()` 在合成器线程驱动；
   - 达成 **0.0% CPU 占用** 与 **0ms 主线程阻塞**，彻底消除长列表滚动卡顿。
2. **CJK 输入法 500ms 伴生 Enter 幽灵键精密守卫**：
   - 监听 `compositionend` 时间戳，精准拦截中文拼音选词确认瞬间伴生的冒充 Enter；
   - 拦截后立即复位时间戳，保证正常连续击键畅通无阻，杜绝消息误发。
3. **分栏拖拽（18%/82% 折叠吸附）与 Escape 取消状态机闭环**：
   - 双栏工作台边缘自适应吸附折叠；
   - 捕获拖拽中途的 `Escape` 键，执行安全的三步状态机复位，防止手柄 DOM 卸载导致界面死锁。
4. **内外分层的阴影与裁切规约 + 自动化审计脚本**：
   - 严格遵循 `offset + blur + spread` 物理外扩余量与内外分层（内层圆角、外层投影）；
   - 内置 [`scripts/clip-audit.js`](scripts/clip-audit.js)，一键在 DevTools / 浏览器环境中自动化遍历所有祖先容器，以 `cut === 0` 作为交付硬性门禁。
5. **智能自适应增高输入框（Composer）与局部滚动条收敛**：
   - 结合 `field-sizing: content` 与尺寸监听的弹性高度过渡；
   - 达到最大高度后局部消除粗糙的灰色系统滚动条外观，同时完整保留原生滚动语义与可访问性。
6. **多窗口状态一致性与工作区写锁（Broker-Replica）**：
   - 主窗口权威 Broker 与弹出子窗口 Replica 订阅不可变状态流，通过乐观基线锁仲裁并发冲突。
7. **骨架屏（Skeleton）双模动效与 105° 扫光物理学（Issue #25）**：
   - 对齐官方 `@ant/desktop 3.6556.2` 生产真值，采用 2.0s、105° 线性倾角扫光（RTL 下精确翻转至 255°）；
   - 大卡片/Hero 采用 `[data-motion="wave"]` 配合 `--cds-skel-i * 90ms` 级联延迟；密集列表采用 `[data-motion="lockstep"]` 同步微呼吸；
   - 配合 `data-hold` 延迟揭示防闪烁机制与系统级减弱动效双层守卫。
8. **附件卡片原生视图过渡（Attachment View Transitions）**：
   - Composer 附件卡片增删换位全面接入现代 Chromium 原生 View Transitions API，结合 `@starting-style` 进场与 `cds-attachment-out` 退场，达成零复杂 JS 的平滑重排物理流动。
9. **界面排版、文案与视觉精致度八大铁律（UI Refinement & Craftsmanship）**：
   - 彻底禁用中点 “·” 分隔符，改用布局留白或极细分隔线；
   - 剔除弄脏 UI 界面的冗余副标题与解释性文字，让布局结构自我说明（Let the layout do the explaining）；
   - 界面文案贴合受众，通俗易懂但不口语化，长短精准匹配控件，杜绝生造词；
   - 追求视觉重心光学对齐，嵌套容器严格落实同心圆圆角计算（$R_{inner} = \max(0, R_{outer} - padding)$）；
   - 统一采用 0.5px 精细微边框，高分屏下呈现轻盈通透质感；
   - 全页字号阶梯严格收敛至 3~4 种，坚守 12px 最小文字门禁，优先借由字重与灰阶表达主次；
   - 收敛交互决策负荷，必要选项就近上下文呈现，信息按优先级秩序化重构；
   - 克制设定圆角与阴影，坚决封杀卡片左边缘带颜色线条（彩条卡片）的陈旧装饰反模式；
   - 动态数值全量锁死等宽数字（`tabular-nums`），彻底消除 Agent 思考计时与 Token 速率跳动时的左右乱颤；
   - 标题文本启用 `text-wrap: balance` 防孤字成行，深色模式（Dark Mode）下字重自动下调一档以抵消人眼光晕效应发胖；
   - 出海多语言短词膨胀保护（顶栏按钮不写死固定像素宽度），阿语 RTL 下终端代码块、运行日志与进度条强制保持 LTR，多语言文本行高 $\ge 1.5$ 防音标削顶。
10. **去 AI Slop 极简哲学、按钮完整态与 AX 协作防稀释（EP20–24）**：
   - **Linear / Apple Notes 极简与 UX × DX × AX 三效协同**：删除多余标语与辅助说明，让布局自身自解释；低频提示用 `Tooltip`/`Alert` 按需折叠，文案书面严谨；
   - **全局变量圆角、连续圆角与 4px 对称网格**：色彩与圆角收敛为全局 Token；间距采用 4 的倍数且嵌套四边内边距一致；参考业界组件语义库建立 Do/Don't 范例；
   - **按钮 6 种完整状态（EP24）**：完整覆盖 Default/Hover/Active 下沉/Disabled/**Loading（转圈+锁点击防重复触发）**/**Focus-visible（Tab 聚焦外框，禁删 `outline`）**；
   - **AI 长窗口防注意力稀释协议（EP21/22）**：外置 Design Tokens 真源、复用现成组件组装、单窗连续修改超 5 轮跑偏果断开新窗并只喂最小切片。
11. **表单原子三分法、光学/深色/阴影精微规范与标准区块术语（EP25/27/28/29/30/32）**：
   - **Switch / Checkbox / Radio 严格三分（EP25）**：拨即生效用 Switch（禁入需点保存表单、标签正向陈述禁问句）；多选与协议确认用 Checkbox（默认不勾、点击文字联动、支持半选 `indeterminate`）；2+ 互斥项用 Radio（必设默认项或“不需要”）；
   - **光学居中三处修正（EP27）**：播放三角按视觉重心右移约 $w/6$、圆/方混排视觉过冲、按钮文字用 `text-box: trim-both cap alphabetic` 裁切上下余白；
   - **深色模式四铁律与浮层阴影四参数（EP28/29）**：深灰底非纯黑、越靠前越亮、语义色单独配暗版（$\ge 4.5:1$）、白底图压暗；浮层阴影全页单一顶部光源（X=0, Y>0）、Blur > Y、Spread $\le 0$、单层黑不透明度 $\le 20\%$ 或底色降明度；
   - **加载/空态边界与语义化区块术语（EP30/32）**：整页用骨架屏、局部用转圈、`< 1s` 无 loading、`> 10s` 用进度条、空状态严禁一片空白；产品页对齐 10 大标准区块与 HTML 语义标签以消除人机对话指代歧义。
12. **液态玻璃分层、右键上下文菜单与输入键语义（EP33/36/37）**：
   - **玻璃只给控件与导航层（EP37）**：侧栏、工具栏、浮动输入框外壳与弹层可用玻璃，会话消息、产物卡片、代码块保持纯平；玻璃上文字随底图保证可读，尊重系统降低透明度设置并回退实底；
   - **右键上下文菜单（EP33）**：只放与对象相关的操作，常用操作在工具栏、菜单栏或命令面板也能找到；
   - **输入框回车键语义（EP36）**：触屏场景下 Composer 声明 `enterkeyhint="send"`、搜索框 `search`；验证码 `text + numeric + one-time-code`，不用 `type="number"`。
13. **输入框权限档位、发送停止同位与排版词汇（EP39 · 社区）**：
   - Safari 回车补判 `keyCode === 229`；发送键原地变停止键；权限档位常驻输入框、自动执行换色；禁用入口说明还差什么；
   - 亲密性、多行与中间截断、相对时间、附件 `+N`、头像叠排、并排卡片底对齐；每次更新按 [`docs/update-standard.md`](docs/update-standard.md) 收录与去重。

---

## 💡 设计系统与技术栈边界（Framework & Design System Agnostic）

- **不强制绑定特定组件库**：本 Skill **不设定、不限定任何特定 UI 库**（无论您的项目使用 `shadcn/ui`、`Ant Design`、`Radix UI`、`Tailwind CSS` 还是原生自绘，本规约均 100% 适用）；
- **不包含预制代码模板**：本 Skill **不包含任何预制的设计系统模板或样式代码包**。它的核心定位是桌面 Agent 场景下的**底层交互物理学、状态机设计原则、输入法防误触与自动化避坑验收门禁**；
- **Agent 执行决策流**：
  1. **已有项目**：Agent 优先自动检测项目环境，**严格沿用项目既有的成熟设计系统与组件库**，严禁引入重复依赖；
  2. **从零起步**：若未检测到既定设计系统，Agent 会主动询问您是否有指定的组件库偏好；
  3. **若需使用 Claude 设计系统风格**：若您希望复用或参考 Claude 的桌面设计系统（Claude Design System），可直接前往上游 [Open Claude UI](https://github.com/Caho1/open-claude-ui) 与 [在线文档](https://openclaudeui.com/) 获取其完整的 Design Tokens 与组件源码。

---

## 📂 仓库结构

```text
desktop-agent-ui/
├── SKILL.md                          # Skill 入口定义与推荐工作流
├── README.md                         # 仓库介绍与使用说明
├── LICENSE                           # MIT 开源协议
├── references/
│   ├── open-claude-manual.md         # 现代桌面体系导读与核心工程机制
│   ├── desktop-pitfalls.md           # 桌面工程避坑指南（阴影、IME、焦点、滚动跳动）
│   ├── agent-interaction.md          # Agent 交互结构、生命周期与 RICH 委托控制权
│   ├── components-motion.md          # 核心组件实现、自适应高度配方与动效物理学
│   ├── acceptance.md                 # 质量验收清单与 clip-audit 审计指南
│   └── sources.md                    # 架构分类与技术参考索引（ENG-01 ~ ENG-17）
└── scripts/
    └── clip-audit.js                 # 阴影与祖先裁切自动化计算脚本
```

---

## 🚀 使用方法

### 作为 Agent Skill 使用
将本仓库放置或链接至您的 Agent 技能目录（如 `~/.agents/skills/desktop-agent-ui` 或 `~/.gemini/antigravity-cli/skills/desktop-agent-ui`），Agent 在处理桌面端应用、AI 对话工作台或修复窗口裁切问题时将自动选用并遵照规范执行。

### 运行自动化阴影裁切审计
在浏览器控制台或自动化测试脚本（Puppeteer / Playwright）中运行内置的 [`scripts/clip-audit.js`](scripts/clip-audit.js)：
```javascript
// 在无边框透明窗口下进行全量审计
const audit = (/* 将 clip-audit.js 内容粘贴于此 */);
const result = audit({ viewport: true, tol: 1 });
console.log(result); // 确保 result.cut === 0
```

---

## 🙏 致谢（Acknowledgments）

本项目深度参考、吸收并致敬以下优秀的上游开源工作与技术成果：

1. **Anthropic**：致谢 Anthropic 团队打造了卓越的 Claude 桌面端与 Web 客户端体验，其在设计系统（Claude Design System）、人机交互物理学与精致桌面工程标准上的深厚造诣，为整个 AI Agent 桌面应用领域树立了标杆；
2. [**Open Claude UI 手册** (`Caho1/open-claude-ui`)](https://github.com/Caho1/open-claude-ui)（在线文档：[openclaudeui.com](https://openclaudeui.com/)）：感谢上游手册项目对现代桌面级 Agent 客户端界面拓扑、设计令牌体系、原子控件与架构细节的系统性拆解与开创性整理；
3. [**REA（Reverse Engineered Artifacts）仓库** (`morluto/rea`)](https://github.com/morluto/rea)：感谢 REA 项目提供的底层精度审计、深入逆向洞察与生产级架构参考实现支持；
4. 感谢社区相关桌面设计规范与动效物理学 Skill 的启发与贡献。

---

## 📄 开源许可证

本项目采用 [MIT 许可证](LICENSE)。

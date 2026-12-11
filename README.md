# Minimal UI Decider — UI 设计 Skill

一个给 AI 编码 Agent 用的专业 UI 设计 skill。不是单文件的品味注入，而是一套可检索的设计知识库：页面配方定结构，风格库定气质，组件库定构成，规范层定底线，验收层定交付标准。

## 它解决什么问题

AI 生成的界面有默认坏习惯：紫蓝渐变、三等分图标卡、标题上方的大写小标签、编造的数据和评价。这个 skill 把专业设计师的判断拆成 Agent 能执行的流程和条目：

- **判断层**：编码前先定任务、行业门控、首屏形态分流、写设计计划、给候选方向做差异检验
- **检索层**：9 种页面配方、14 个风格原型、158 条长尾母题词表、29 条组件（含智能体界面组），每条标明适用与禁用场景
- **规范层**：14 份 references，色彩（Radix UI Colors）、排印与文案、布局、动效、组件、细节、行业与证据、周边表面、平台实现、Figma、既有系统与注册表、智能体界面行为，全部可判定、带数值，数值单点权威、别处只引用
- **验收层**：55 条反 AI 味清单、165 项交付前自检、四档宽度渲染检查、收尾减法遍与打磨环

共 78 个文件。全目录一行式索引见 `llms.txt`，结构与条目以它为准，本文件不重复登记。

## 怎么用

把本仓库放进 Agent 的 skills 目录，或在对话中引用 `SKILL.md`。提出 UI 需求时，Agent 会判断模式（新建、打磨、审计、换风格），检索页面配方定结构，检索风格给 2 到 3 个候选，选定后把决策落成项目 `DESIGN.md`，按区块检索组件实现，交付前过自检清单并报告结果。其他 Agent 先读 `llms.txt` 定位，再按需抓取单条，不必拉全量。也可以直接报风格名（如「暖纸编辑」「午夜精密」）或母题词（如「玻璃拟态」）跳过候选直接命中。

搭配建议：本 skill 管设计判断（选什么），[Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance) 管平台实现深度（怎么正确实现）。

## 设计立场

- 先结构后皮肤，克制是默认
- 不用什么和用什么同等重要，禁用场景是硬约束
- 真实内容优先，不编造数据、评价和用户数
- 效果有配额：一页氛围效果最多一个
- 自检靠流程不靠自觉

## 维护（维护本 skill 时）

发布或大批增删条目后做完整性对账，不过不发布：每个类别目录条目文件数、对应 INDEX 条目行数、llms.txt 链接行数三者相等；母题表内行数与标题、README、llms 标注一致；计数由脚本从文件系统重算，不手改总数蒙混。字段级对账：同一字段在索引、llms、条目正文、README 四处取值一致，抽查每类至少两条，漂移以条目正文为准修派生清单。条目文件是事实，索引与 llms 是派生。时效性表述（Baseline 分级、工具免费与版本、规范 alpha 状态、注册表现行来源）带核查日期，发布前复核。规则反例自查：每条可执行规则配故意违规反例，检查对反例必挂、对合规必过；skill 自身文档与示例过 anti-slop 与令牌规则，豁免打印且清掉后加回归检查。

自身评测：固定任务集与提示词存档，装与不装两臂同模型同版本同参数；真实渲染多档视口加无障碍扫描加核心交互点测；指标分开报不揉总分，逐任务报不只报均值；评分量表与自家 checklist 不得同源，至少一半来自外部标准或盲评；满分先怀疑量表太松；报告随模型、版本、日期、任务集存档，换模型或大改后旧分数作废。横评简报逐字相同、独立上下文、对照组禁读 skill；改判断层的证明对象是上一版 skill 不是无 skill；声称上下文文件有效用有无对照生成；fixture 与期望分带锁基线，判断分与确定分分开报永不平均。

## 来源与致谢

在学习以下资源后蒸馏写成，条目为原创表述，出处在各条目中标注。风格与提示词：Refero Styles、Superdesign、StyleKit。组件：Uiverse、Aceternity UI、React Bits、BoardUI、snapcn。已有设计 skill：Impeccable、Taste Skill、getdesign.md、ui-ux-pro-max、oil-ui、Anthropic 与 Gemini frontend-design、website-rebuild-skill、ibelick/ui-skills 与 ibelick/skills、uikits.tech（其自报数据未采信）、hallmark、emilkowalski/skills、jakubkrehel、vercel web-design-guidelines、interface-design、huashu-design、google-labs-code/design.md、wondelai/skills、MengTo/Skills、greensock/GSAP-skills。灵感与趋势：美叶、MotionSites、Dribbble、Awwwards、Designeer、Inspora、Variant、向阳乔木 UI 学习工具、video-shotcraft。平台实现：Modern Web Guidance（Google Chrome 团队，guide 内容 CC BY 4.0，平台层为其要点的原创蒸馏并署名）。2026-12-11 另学 40 个来源：中文 B 端与社区实测（linux.do 三帖、b-end-design-system-skill、Semi Design 与 semi-design-guide、动廊）、设计 skill 与判断（qiaomu-design、GOATED-UI-SKILL、addyosmani 两套、Owl-Listener 两套、ckw-design-skill、better-design、Light-UI-UX、bencium-marketplace、design-taste、icons8/agent-skills、ui-craft、frontend-design-pro、Codex Build Web Apps）、组件与注册表（shadcn/ui 官方 skill 与 MCP、Vercel AI Elements、assistant-ui、shadcn-layouts、Layout.design、transitions.dev、Stageshow）、参考与证据（Mobbin、lazyweb-skill、motionspec.dev、OpenDesign.cc、Meez、BuildPromptKit、VibeFather、awesome-b2bdesign-md）、提取与验收（extract-design-system、design-extract、AccessLint/skills）。2026-12-11 第二轮深学 23 个来源并机制摘录 13 个：存量改造与发散（unslop，作者 Damir Sokolovsky，CC BY 4.0，https://github.com/heydamir/unslop ；antialgorithm、gradientdeck）、官方与平台（google-labs-code/stitch-skills、dickwu/apple-design-skill、LottieFiles motion-design-skill、Astryx、Ant Design 官方 agent 层、material-design-3-ui-skill、M3E Canvas、Automattic design-skills 只学机制）、品类纵深（scroll-craft、Appllama skills、dashboard-design-skill）、验收与契约（plugin87 gates、styleseed 机制、unslop-anything、flawless-ui-ux、Strict、CSS Crème）、流程与协议（Trystan-SA product-engineer-skills、Generative UI 协议栈 assay）、抽取与生产（design-dna、hue、figwright、design.how、tinte、dembrandt-skills）、画布与门禁（Wonderblok、OpenPencil、AgentDesign、1DesignTool、Claude Design、connected canvas 对照）、参照与选色（UISpell、doudou-color 只学机制）。2026-12-11 X 与 Reddit 站内补扫另学：nexu-io/open-design（Apache-2.0，只摘派生文件纪律）、JCodesMore/ai-website-cloner-template（MIT，只摘观察纪律）、Motion AI Kit（Motion 官方 skill 与 MCP，只学选型机制）、tanglele110-hash/levision-website-reproduction（木渡川，MIT，只摘机制）、vercel.com/design.md（Vercel 官方品牌规范，只学纪律写法，不搬品牌数值）、umitkaanusta/humanize-ui（MIT）、alexiseverage/aesthetic-frontend-skills（MIT，学机制并挑长尾母题）、maxbogo/awesome-ai-tools-for-ui（只作母表）、themesberg/flowbite-mcp（MIT）、magicuidesign/magicui（MIT，只摘演示型证明与跑马灯规格）。2026-12-11 即刻候选 A 组另学：oxmumu3/ui-deslop（MIT，中英双语 UI 异味审计，只摘诊断与豁免机制）、op7418/dsh-guizang-design（AGPL-3.0，只学多出口与标注渲染机制，不搬主题与代码）、better-auth/better-icons（MIT，只学图标检索纪律）。2026-12-11 小红书候选组核对：figma-implement-design（openai/skills，只摘 MCP 转译纪律）、vercel-labs/agent-browser 与 microsoft/playwright-cli（Apache-2.0，只摘浏览器验收证据纪律）、AnxForever/stylekit-skill（StyleKit skill 版，只摘规格同源验收机制，风格本体已学）、SiteInspire 与 Curated Design（只摘画廊收录利益关系判读）；蜗牛快跑 9 个场景 skill 核实即已深学的 Leonxlnx/taste-skill 家族，不重复学；卡兹克 AGENTS.md 约束句与任天真规范指令未取到原文，其方法论已被现有完成门与账本覆盖。2026-12-11 即刻候选 B 组清单与工具复核：VoltAgent/awesome-claude-design（MIT，与已学 awesome-design-md 同源双生，只作母表）、bergside/awesome-design-skills（MIT，67 风格逐条核对，只摘抖动半调变体并入孔版印刷母题）、bergside/design-md-chrome（MIT，提取机制已被覆盖，只登记）、design.vibec.pro（97 风格货架，与已学品牌库同源且有 TODO 残留，只登记）、colaskill.com（聚合货架，只摘其收录的 yetone/kill-ai-slop 扫描器纪律进 anti-slop）。2026-12-11 即刻候选 C 组设计工具：OpenCoworkAI/open-codesign（MIT，只摘连通原型、源码绑定调参、布尔逐维一致性与有界旅程自检等机制）、superdesigndev/superdesign（已停维护的 IDE 扩展前身，现行产品即上文 Superdesign，只摘探索沙盒与迭代谱系）。

## License

MIT

---

# UI Design Skill (English)

A professional UI design skill for AI coding agents: a retrievable design knowledge base, not a single-file taste injection. Page recipes define structure, 14 style prototypes plus a 158-entry motif glossary define character, 29 components define composition, 14 reference files define the floor, and a 55-item anti-slop list with a 165-item pre-delivery checklist defines what "done" means. 78 files in total; see `llms.txt` for the full one-line catalog. Place the repository in your agent's skills directory or reference `SKILL.md`; the agent picks a mode (create, refine, audit, restyle), retrieves a recipe and 2 to 3 style candidates, records the decision in a project `DESIGN.md`, builds section by section, and reports checklist results before delivery. Pair with Modern Web Guidance for platform implementation depth. Sources and acknowledgements are listed in the Chinese section above; entry text is original. MIT licensed.

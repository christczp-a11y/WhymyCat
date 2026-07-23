# WhymyCat 🐱

> 一个非诊断、有记忆、会引用文献的**猫咪养育 AI 伴侣**(网页形态,面向北美市场)。
> 用 AI 在人和猫之间搭一座桥,解决养猫时的**焦虑感和不知所措**——不是替代兽医,而是帮主人**知道该注意什么、该问什么、什么时候该去看兽医**。

---

## 这个项目从哪来(0 → 1)

WhymyCat 不是凭空冒出来的想法,而是从一段完整的调研 + 头脑风暴对话里逐步收敛出来的。完整脉络见 [`docs/CONVERSATION-LOG.md`](docs/CONVERSATION-LOG.md),一句话版本:

> 从"想找类似 Starter Story 的网页工具变现数据" → 冒出"给猫做一个养育专家 Agent"的点子 → 三轮全网深度调研(市场收入 / 竞品格局 / 兽医交接与合规)+ 两次产品重构 → 收敛为一个**非诊断、有猫咪专属档案、能向兽医交接病史小结、以引用文献让主人自行决策**的网页产品。

背后的真实动机(origin story):创始人养过的两只猫——
- **布偶(4 岁离世)**:腿骨骨折没被及时发现,因为猫极能忍痛;
- **银渐层**:6–7 个月大时奶头变大被当成"小奶猫正常",后来才发现是怀孕。

两次都**不是"没带去看医生"的失败,而是"不知道该注意什么"的知识+注意力盲区**。这正是 WhymyCat 要解决的问题,也决定了它的定位:**不做诊断,做观察与提醒的桥梁。**

---

## 文档地图

| 文档 | 内容 |
|---|---|
| [`docs/CONVERSATION-LOG.md`](docs/CONVERSATION-LOG.md) | **0→1 完整对话脉络**:每一步怎么想的、为什么转向 |
| [`docs/00-origin-and-vision.md`](docs/00-origin-and-vision.md) | 起源故事、要解决的痛点、产品定位与一句话价值主张 |
| [`docs/01-market-research-monetization.md`](docs/01-market-research-monetization.md) | 网页工具变现真实收入台账(第一轮调研):真实案例、数据源、变现基准 |
| [`docs/02-competitive-landscape.md`](docs/02-competitive-landscape.md) | 竞品格局 + 竞品对拆表(Catwise / VetMew / CatsMe / 11pets / Cornell CatGPT 等) |
| [`docs/03-feasibility-and-compliance.md`](docs/03-feasibility-and-compliance.md) | 可行性判定 + 北美合规安全区(AVMA teleadvice/teletriage、VCPR、免责话术) |
| [`docs/04-vet-handoff.md`](docs/04-vet-handoff.md) | "见真兽医能否交接"研究:宠物病历互通现状、交接先例、能做到哪一层 |
| [`docs/05-product-architecture.md`](docs/05-product-architecture.md) | 三层架构(情感/数据/专业)+ 逐功能技术可行性 |
| [`docs/06-mvp-and-roadmap.md`](docs/06-mvp-and-roadmap.md) | MVP 建设顺序、定价、护城河、变现、下一步 |
| [`docs/07-sources.md`](docs/07-sources.md) | 全部引用来源清单(按主题 + 可信度标注) |
| [`docs/08-gstack-review.md`](docs/08-gstack-review.md) | 用 gstack(YC CEO Garry Tan 的开源工序包)方法论做的项目评审:六问答卷、发现清单、两道验证门 |
| [`docs/09-triage-question-tree.md`](docs/09-triage-question-tree.md) | 引导式出事记录的分诊问题树 v1:18 个入口、8 个完整追问流、红旗规则表(每条带出处)、等待期观察工具箱、合规话术护栏 |
| [`docs/10-vet-handoff-template.md`](docs/10-vet-handoff-template.md) | 就诊前小结模板 v1:兽医信任研究、一页纸英文模板、两个填充示例、兽医访谈工具包(验证门 1 的交付物) |

---

## 核心结论速览

- **可行,但来晚了一点**:同定位竞品(Catwise)2026 年 4-5 月刚上线,窗口不大,必须靠差异化取胜。
- **合规安全区已被官方精确划定**:非诊断的行为/养育/选品建议 + 分诊提示,落在 AVMA **teleadvice + teletriage**,**不需要 VCPR**、不触发兽医执业法。红线是 **diagnose / prescribe**。
- **护城河不在 AI(已被商品化),在三处**:① 兽医真的爱看的**交接小结质量**;② 猫专属的**行为/养护深度**(含真实 Reddit 调研素材);③ **Reddit 社区分发** + cat-only 内容 SEO。
- **"交接"能做到 PDF/摘要级**(诊所已接受,有 Vetster/Digitail/11pets 先例),但做不到写进兽医 EHR(全行业无 HL7/FHIR 级标准)。
- **网页形态在现阶段是优势**:避开 App Store 医疗审查/30% 抽成/审核周期,天然吃 SEO;竞品多困在 App 里。
- **变现锚点**:订阅 $99–132/年(Pawp/Dutch 已验证)+ 订阅/credits 混合;留存是 AI App 头号风险,靠"纵向档案+交接"这种越用越有用的设计对冲。

---

## 当前状态

📄 **构思与调研阶段**——本仓库目前是**产品文档 + 调研成果**,尚无代码。下一步见 [`docs/06-mvp-and-roadmap.md`](docs/06-mvp-and-roadmap.md)。

> ⚠️ 合规提醒:本产品定位为**非诊断的养护信息与教育工具**,不提供兽医诊断/开药,不替代执业兽医。任何功能上线前都需带明确免责声明并把用户引导至兽医。详见 [`docs/03-feasibility-and-compliance.md`](docs/03-feasibility-and-compliance.md)。

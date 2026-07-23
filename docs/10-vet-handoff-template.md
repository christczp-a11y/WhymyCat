# 10 · 就诊前小结模板 v1(Vet Handoff Sheet)与设计依据

> **本文是什么**:护城河 #1("兽医真的爱看的交接小结")的第一件实物——可打印的一页纸模板 v1、两个完整填充示例、以及拿去给 5–10 位真兽医做验证访谈的工具包。
> **为什么现在做**:[`08-gstack-review.md`](08-gstack-review.md) 判定"护城河 #1 零验证"为 CRITICAL GAP,验证门 1 = "doc 04 草图 → 真模板 → 5–10 位兽医的真实反应"。本文就是过门的那件交付物。
> **上游依据**:[`04-vet-handoff.md`](04-vet-handoff.md) 的 7 段式草图、[`03-feasibility-and-compliance.md`](03-feasibility-and-compliance.md) 的合规红线与免责话术。
> ⚠️ 研究说明:本轮网络环境对绝大多数站点禁止抓取全文(代理策略 403),**本文所有新增引用均基于搜索摘要,统一标注"未抓取全文"**;结论以多来源交叉为准,访谈前建议抽查原文。

---

## 一、研究:兽医想看什么(带出处)

### 1.1 SOAP:兽医病历的通用语法,以及一个值得点破的战略巧合

兽医病历的行业标准格式是 **SOAP**——Subjective / Objective / Assessment / Plan,四段含义([S1][S2][S3][S4],未抓取全文):

| 段 | 内容 | 谁有资格写 |
|---|---|---|
| **S** ubjective | 主诉与病史:**宠主的观察和描述**、无法直接测量的上下文 | 来源就是宠主 |
| **O** bjective | 可测量的客观数据:体温、心率、呼吸、体重、检查所见 | 测量者(诊所内=兽医团队) |
| **A** ssessment | 临床判断:鉴别诊断、诊断、病情评估 | **只有兽医** |
| **P** lan | 处置:用药、检查、转诊、随访 | **只有兽医** |

**WhymyCat 的就诊前小结 = 只做 S + 家庭侧 O,页面上物理性不存在 A/P 栏位。**

这里有一个应该在产品叙事里点破的巧合:AVMA/州法划定的无照行医红线是两个动词——**diagnose 和 prescribe/treat**([`03`](03-feasibility-and-compliance.md)),而它们恰好就是 SOAP 的 **A 和 P**。也就是说:

> **合规红线和兽医病历的段落边界是同一条线。** 把小结做成"只有 S/O、没有 A/P"的文档,等于把合规从一句政策承诺变成**纸面结构**:这页纸不是"克制地不诊断",而是**从格式上没有放诊断的地方**。同时,它把 A/P 的空白明晃晃地留给兽医——这既是法律姿态,也是对专业主权的礼让(1.5 节会看到,这正是赢得兽医信任的关键手势)。

旁证:Vetster 自家远程问诊病历用 **DAP** 模板(Data/Assessment/Plan),把 S+O 合并为 "Data"([S5],未抓取全文)——宠主侧信息在兽医语境里本来就统称"数据"。我们的小结就是一份干净的 D,A 和 P 留白。

### 1.2 兽医/兽医技师问诊标准采集什么(history-taking checklist)

综合兽医技师问诊教程、教科书章节与临床问诊指南([S6][S7][S8][S9][S10][S40],均未抓取全文),标准病史采集覆盖:

| 类别 | 具体项 | 对模板的含义 |
|---|---|---|
| **Signalment** | 年龄、物种、品种、性别+绝育状态(+体重、毛色) | 置顶一行,兽医读任何记录的第一眼 |
| **主诉** | 用**主人自己的话**描述来意;先开放后聚焦 | REASON FOR VISIT 用引号保留原话 |
| **现病史** | 起病时间(onset)、持续(duration)、频率(frequency)、严重度(severity)、**"最后一次正常是什么时候"(last normal)** | 时间线必须带日期、可计数;设 "last normal" 锚点 |
| **生理机能** | 食欲、饮水、排尿、排便、呕吐、步态/姿势 | 打卡数据的直接映射;没变化也要写"没变化" |
| **饮食** | 品牌、量、零食、**近期换粮** | RECENT CHANGES 单列 |
| **用药/预防** | 现用药+补充剂、驱虫/体外驱、疫苗史、已知过敏 | MEDICAL SNAPSHOT 区 |
| **环境** | 室内/外、同住动物、家庭变动、旅行史、毒物接触可能 | RECENT CHANGES + SNAPSHOT |
| **既往史** | 既往疾病/手术、上次就诊、旧病历在哪家诊所 | SNAPSHOT 注明"records at ___" |
| **在家已尝试** | 已试过的家庭处理/停喂/换碗等(sick-visit 表单标准项,[S10][S11]) | **docs/04 草图漏了这一段,v1 补上** |

尤其值得注意的是猫科教科书的这条(Veterian Key《Deciphering the Cat》,[S7],未抓取全文):

> 如果主人无法清楚回答问诊,兽医的标准建议是**"记一本日历/日记:症状哪天出现、一天几次、排出/呕出的东西长什么样"**;对间歇性行为则建议**拍视频**带来。

**→ 兽医要求主人做的事,恰好就是 WhymyCat 打卡+事发记录+附件系统的输出。** 这份小结不是给兽医添的新东西,而是把他们本来就想要、但主人从来交不出来的作业写完。

### 1.3 病历记录规范要点(AAHA / AAVSB)

- AAHA 认证覆盖 900+ 标准,病历要求 **"任何兽医都能读懂"**、采用 SOAP 或 POMR(问题导向病历)格式([S12][S13],未抓取全文)。POMR 的 **master problem list 放在病历最前面当"目录"**([S14],未抓取全文)——本模板的 AT A GLANCE 区就是给这页纸做的"目录"。
- AAVSB《病历保存示范条例》:记录须含客户完整身份 + 动物的名字、年龄、物种、品种、性别、毛色([S15],未抓取全文)——即表头 signalment 行的字段依据。
- **AAHA 自己就发布过"主人在家记录表"**:糖尿病猫的 Home Care Diary(每日格子记录食欲/饮水/尿量/血糖等)([S16],官方 PDF,未抓取全文)。→ "兽医协会设计给主人填的结构化家庭观察表"有正式先例,示例二的监测表格式直接向它看齐。

### 1.4 现成先例长什么样

| 先例 | 形态 | 对 v1 的启示 | 出处 |
|---|---|---|---|
| **Digitail Tails AI 预问诊** | 就诊前最多 3 天,App 里对话式自适应追问(提到呕吐→追问细节;提到用药→追问剂量频率),**自动汇总进 SOAP 病历,兽医开诊即见** | 证明"事发引导式问答→自动汇总给兽医"整条链在诊所侧已被接受;差别只在它锁在自家 PIMS、诊所发起 | [S17][S18],未抓取全文 |
| **Vetster 病历分享** | 问诊后**宠主发起**、免费把病历发给自家常去诊所;每只宠物可绑不同诊所 | client-driven 是行业已接受的模式原型(docs/04 已论证);v1 页脚保留"owner-controlled link"位 | [S5][S19][S20],未抓取全文 |
| **VCA 对"带旧病历"的建议** | 主动建议首诊前把旧病历发给新兽医;点名收据式记录缺"既往发现+讨论过的顾虑"的叙事 | "NORMAL FOR THIS CAT"基线区就是在补这个叙事缺口,是纵向档案独占的差异化 | [S21](docs/04 已引) |
| **急诊 intake 表** | 主人填:主人信息、宠物信息、病史、**当前紧急情况描述** | 急症场景下表单更短、事件更聚焦;v1 的复诊/事件变体参考 | [S22],未抓取全文 |
| **VetRecap / VetRec 病历摘要工具** | 兽医侧付费工具:把几百页转诊记录 AI 压成 **"1 页执行摘要"**(Banfield 式长记录被从业者点名嫌弃) | **兽医愿意为"一页"付钱**——一页不是审美偏好,是被验证的需求;超过一页=进入"待会儿再看"堆 | [S23][S24],未抓取全文 |
| **AAHA 糖尿病猫家庭日记** | 日期 × 参数的格子表 | 复诊/监测场景用表格而非叙事时间线 | [S16],未抓取全文 |

### 1.5 关键研究题:什么让兽医信任 vs 直接无视一份主人/AI 生成的文档

这是全篇最重要的一节。先摆证据,再提炼原则,并如实区分"有直接证据"和"由证据推断"。

**反感/无视侧的证据:**

- 跨国同行评议研究(Animals, 2022;奥地利/丹麦/英国 n≈600+):**70–80% 的兽医"时常被客户拿网上信息挑战自己的建议"**;约 75% 认为**至多 40% 的客户真正读懂了**他们查到的东西;48.8% 估计 40–79% 的客户在网上查宠物医疗信息([S25],同行评议,未抓取全文)。→ 兽医对"主人带来的资料"的默认警惕,根源是**被挑战权威 + 错误信息 + 纠错耗时**。
- 德国研究(Frontiers in Vet Sci, 2021):兽医普遍担心**未过滤的信息让主人焦虑**,不少人因此劝阻自我教育([S26],同行评议,未抓取全文)。
- AI 下结论的可靠性数据:AVMA 报道的研究中,GPT-4 的第一诊断与最终诊断一致率仅 **39%**(前若干鉴别中含正确诊断 64%)([S27],行业官方媒体,未抓取全文)。→ **AI 的"结论"在兽医眼里天然不可信;AI 整理的"事实"是另一回事。**
- 时间约束:英国第一意见小动物门诊研究:约**半数门诊只排 15 分钟、39% 仅排 10 分钟**,且约半数超时([S28],经检索摘要引用,原始文献编号待核)。→ 长文档在物理上没有被阅读的时间预算;VetRecap 的存在([S23])反证"几百页"是兽医的噩梦。

**信任/欢迎侧的证据:**

- 同一批德国研究:**几乎全部受访兽医认为"主人关心宠物健康信息"本身是好事**;超过 2/3 认为自我教育**提升整体护理质量与主人执行医嘱/后续护理的质量**([S26],同行评议,未抓取全文)。姊妹研究进一步发现:兽医对"自我教育型主人"的态度直接影响共同决策质量([S29],同行评议,未抓取全文)。
- AVMA 对 ChatGPT 的报道明确写到正面用法:聊天机器人可以帮主人**"向兽医提供具体细节,促成就诊中更聚焦的对话"**;并记录了主人把 AI 提示的可能性转告兽医、经兽医检查确诊救回狗的 Sassy 案例——注意路径:**AI→主人→兽医验证**,而非 AI 直接下结论([S27],未抓取全文)。
- 行业观察(2025–2026):诊所营销方 Digital Empathy 称,兽医注意到**引用过 AI 的客户"更了解情况、更投入、更愿意接受诊断检查"**([S30],厂商内容,未抓取全文)。
- 兽医给主人的备诊建议(多家诊所/公益组织):**"写下症状、何时开始、如何演变;列出用药并带包装;间歇性症状拍视频"**;有诊所明说"你带着清晰的笔记来,兽医就能把时间花在检查而不是拼凑残缺信息上"([S31][S32][S33][S34],从业者内容,未抓取全文)。
- 兽医自己已在用 AI 记录工具(39.2% 用 AI;UC Davis 用 AI scribe 生成 SOAP)([`04`](04-vet-handoff.md) 已验证)。→ "AI 生成的结构化记录"对兽医不是异物。
- 猫科特有的放大器:猫会隐藏病痛,**细微行为变化往往只有主人在家能观察到**(Cornell Feline Health Center 观点,经诊所内容转述,[S35][S36],二手引用未抓取全文)。→ 主人的居家纵向观察是兽医在诊室里**拿不到**的数据,天然有价值。

**没找到的东西(如实报告):** 未检索到直接测量"兽医如何对待**主人/AI 生成的书面小结**"的研究——学界测的是"客户口头引用网络信息"的效应。**这个空白恰好就是本次 5–10 人访谈要补的那块**;也意味着下面的原则 P1 属于"多股证据的收敛推断",不是已被论文直接证实的结论。

**提炼:七条设计原则(P1–P7)**

| # | 原则 | 依据 | 性质 |
|---|---|---|---|
| **P1** | **只写观察,不写结论**:整页无诊断猜测、无病名推断,A/P 物理缺席 | 挑战权威是反感首因[S25];AI 结论一致率仅 39%[S27];而"具体细节"被点名欢迎[S27] | **推断**(三股证据收敛) |
| **P2** | **带日期、可量化、有"last normal"锚点**:onset/frequency/severity 是问诊原生语法 | 问诊清单[S6][S8];兽医主动建议主人记日记+计次[S7] | 直接证据 |
| **P3** | **一页,30 秒可扫**:AT A GLANCE 置顶,超一页的内容进链接/附件 | 10–15 分钟门诊[S28];兽医为"1 页摘要"付费[S23][S24] | 直接证据 |
| **P4** | **出处透明**:标明 owner-prepared、AI-assisted;每条数据带溯源标签(owner-measured / owner-reported / photo #n);空字段写 "Not recorded" 而非编造 | 兽医接受 AI 记录的前提是知道它是什么[S27+docs/04];编造一处=整页作废 | 推断 |
| **P5** | **红旗克制**:▲ 标记"事实模式"+一行触发日志,不用红色警报框、不写病名 | 未过滤信息引发焦虑是兽医的明确顾虑[S26];teletriage 合规同构([`03`](03-feasibility-and-compliance.md)) | 推断 |
| **P6** | **用兽医的分类学排版**:signalment 置顶、Hx 分区、SOAP-adjacent 顺序 | "任何兽医都能读懂"[S12];master problem list 当目录[S14] | 直接证据 |
| **P7** | **把评估权明文归还兽医**:页脚写明 "Assessment and plan are intentionally left to the examining veterinarian" | 兽医态度决定共同决策质量[S29];对冲 Dr. Google 式越位[S25] | 推断 |

> 一句话版:**这页纸必须读起来像"一位做了完美功课的主人",而不是"一个想当医生的 AI"。** 它交出的是兽医问诊清单的"完成态答卷",并把批改权完整留给兽医。

---

## 二、模板 v1

### 2.1 版面与 30 秒扫描层级

单页(US Letter),自上而下即扫描优先级;设计目标:**10 秒读完表头+AT A GLANCE,30 秒读完时间线,3 分钟读完全部**。

```
┌───────────────────────────────────────────────────────────────┐
│ ⓪ 表头带:文档身份声明 + Visit type + Signalment 一行         │ ← 10 秒层
│    PATIENT / OWNER / PREPARED+覆盖区间                        │
├───────────────────────────────────────────────────────────────┤
│ ① REASON FOR VISIT(主人原话,1–2 行)                        │ ← 10 秒层
│ ② AT A GLANCE(3–6 条要点,▲=触发过就医提示的事实)          │ ← 10 秒层
│ ③ NORMAL FOR THIS CAT(这只猫的基线,2–3 行)                 │
│ ④ TIMELINE OF OBSERVATIONS(主体:日期行,含 last normal)    │ ← 30 秒层
│    (复诊/监测场景:替换为 MONITORING LOG 日期×参数表)       │
│ ⑤ RECENT CHANGES(换粮/环境/家庭变动)                        │
│ ⑥ HOME CARE ALREADY TRIED(在家已尝试)                       │
│ ⑦ MEDICAL SNAPSHOT(用药/驱虫/疫苗/既往/常规饮食 小表)      │
│ ⑧ ATTACHMENTS(编号附件清单)  ⑨ OWNER'S QUESTIONS(≤5)     │
├───────────────────────────────────────────────────────────────┤
│ ⑩ 页脚:固定免责声明 + 溯源 + 生成日期 + 可控链接             │
└───────────────────────────────────────────────────────────────┘
```

### 2.2 模板正文(英文)与逐字段中文注释

以下为模板骨架。`{...}` 为填充位;`[遇空规则]` 见 2.3。

---

**⓪ 表头带**

```
PRE-VISIT SUMMARY — owner-prepared, AI-assisted
Owner observations and home records only. Contains no diagnosis.

Visit type: [ ] First visit   [ ] Problem visit   [ ] Recheck / follow-up

PATIENT   {Name} · Feline, {breed, coat/color} · {sex, intact/neutered-spayed}
          · DOB {mon yyyy} ({age}) · {x.x kg / y.y lb} ({scale type}, {date})
          · Microchip: {no. | Not recorded}
OWNER     {name} · {phone} · {email}
PREPARED  {date} · covers {date range} · WhymyCat record #{id}
```

- **文档身份声明**(第 1–2 行):第一眼就自报家门——谁做的(主人+AI 辅助)、是什么(观察记录)、不是什么(无诊断)。P4 透明原则:**信任来自诚实,不来自伪装专业**。字体小于标题、大于正文。
- **Visit type**:三选一勾选。让兽医立即选对阅读模式(首诊=通读;问题就诊=直奔时间线;复诊=直奔监测表)。来自先例研究(Vetster/VCA 都区分场景,[S19][S21])。
- **PATIENT 行**:完整 signalment,字段与顺序按 AAVSB/问诊惯例([S15][S6]):名、种、品种毛色、性别+绝育、出生月+换算年龄、体重。**体重必须带称量方式与日期**("home scale, Jul 21")——P4 溯源;北美市场 kg/lb 双写、温度 °F/°C 双写。
- **PREPARED 行**:生成日期 + **数据覆盖区间**(告诉兽医这页纸的"取景框")+ 记录编号(诊所归档可引用)。

---

**① REASON FOR VISIT**

```
REASON FOR VISIT (owner's words)
"{1–2 sentences, quoted verbatim from the owner}"
```

- SOAP 的 S 段惯例就是记录主人原话([S1][S8]);**加引号**是关键设计:引号=这是主诉不是判断,AI 只做删减不做转写。主诉写"猫怎么了",不写"猫得了什么"。

---

**② AT A GLANCE**

```
AT A GLANCE
▲ {flagged factual pattern, with dates and counts}
▲ {flagged factual pattern}
• {other key fact}
• {negative finding worth knowing, e.g. "water & litter box: no change noticed"}

▲ = entry that triggered WhymyCat's "consider a veterinary visit" notice
    (shown to owner {date}). Notice log, not a medical opinion.
```

- 这页纸的 master-problem-list式"目录"([S14]):3–6 条,全部是**带日期/数字的事实**。
- **红旗的克制呈现(P5)**:不用红框、不用 "RED FLAG" 字样、不写病名。▲ 只标记"触发过 App 就医提示"的条目,并用固定脚注句解释 ▲ 是**提示日志**(它记录"我们对主人说过什么"这个事实),不是医学意见。这样红旗信息完整传达,姿态却是"向兽医报告我们的分诊动作",与 teletriage 合规同构。
- **阴性发现也要写**("饮水/猫砂没变化"):问诊清单标准项([S6]),而且"知道什么没发生"最能省兽医时间。

---

**③ NORMAL FOR THIS CAT**

```
NORMAL FOR THIS CAT (owner-recorded baseline)
{2–3 lines: usual appetite & portions · usual behavior/routine ·
 weight trend from home logs · known quirks}
```

- **本模板最差异化的一段**:VCA 点名的"叙事缺口"——收据式记录反映不了这只猫平时什么样([S21],docs/04 金句)。竞品(Vetster 绑问诊、Digitail 绑 PIMS)都给不了跨场景的纵向基线;WhymyCat 档案+打卡天然产出。
- 对兽医的价值:时间线里的"吃一半""躲床底"只有对照"平时秒光碗""从不钻床底"才可解读。猫会藏病,基线偏移是主人独有的观测数据([S35][S36])。

---

**④ TIMELINE OF OBSERVATIONS**(问题就诊主体)

```
TIMELINE OF OBSERVATIONS
{Mon dd}   Last day everything seemed usual: {facts}.
{Mon dd}   {dated, quantified observation; provenance tags as needed:
            (home scale) (measured) (photo #1) (owner estimate)}
{Mon dd} ▲ {observation that triggered the notice}
{Mon dd}   Morning of visit: {facts}.
```

- 升序排列(起病→现在),因为兽医的现病史思维是 onset→progression([S8])。
- **第一行固定为 "last normal" 锚点**([S6]):兽医问诊必问,主人当场最难答,提前写好=最省时的一行。
- 每条 = 日期 + 事实 + 量化(克数、次数、时刻、时长)+ 溯源标签。**相对时间一律转绝对日期**(不写 "yesterday")。
- 措辞纪律见 2.4:写 "vomited once, yellow foam, ~7 am",不写"疑似胃炎"。

**④′ MONITORING LOG**(复诊/监测场景替换 ④)

```
MONITORING LOG (owner-recorded, per discharge instructions from {clinic})
Date     Temp °F(°C)   Water/24h   Urine   Stool   Appetite   Activity & notes
{...}    {...}         {...}       {...}   {...}   {...}      {...}

WATCH-FOR LIST (entered from the clinic's discharge sheet, attachment #1):
{items} — {"none observed as of {date}" | list what was observed, with dates}
```

- 格式向 AAHA 糖尿病家庭日记看齐([S16]):监测场景下**日期×参数表格**比叙事时间线扫得快。
- **WATCH-FOR LIST 的溯源必须是诊所自己的出院医嘱**(主人录入,标明出处)——WhymyCat 只"渲染"诊所已给的清单并对照记录,不自造阈值。这是"渲染层法则"([`05`](05-product-architecture.md))在专业层的应用。

---

**⑤ RECENT CHANGES**

```
RECENT CHANGES (last ~30 days)
Diet:        {change + date | "None reported"}
Household:   {moves, new pets/people, renovation, travel | "None reported"}
Environment: {litter brand, bowls, products, outdoor access | "None reported"}
```

- 问诊清单标准区([S6][S10]);换粮/环境变动是兽医追问高频项,单列免得埋没在时间线里。三行固定,空则写 "None reported"。

---

**⑥ HOME CARE ALREADY TRIED**

```
HOME CARE ALREADY TRIED
{action + date + amount + observed result, facts only | "None"}
```

- sick-visit 表单标准项([S10][S11]),**docs/04 草图缺失,v1 新增**。兽医需要它避免重复处理/剂量叠加;"结果"只写观察("ate ~half portion"),不写疗效判断("didn't work")。

---

**⑦ MEDICAL SNAPSHOT**

```
MEDICAL SNAPSHOT (owner records)
Medications now:   {name, dose, since | "None reported"}
Preventatives:     {flea/tick/heartworm product, last applied date | "Not recorded"}
Vaccines:          {vaccine, date — per owner records | "Not recorded"}
Known conditions:  {chronic issues | "None reported"}   Allergies: {…| "None known"}
Spay/neuter:       {year, source of record}
Usual diet:        {brand, form, daily amounts, treats}
Prior vet:         {clinic name, last visit — "full records held at clinic"}
```

- 问诊清单的"既往+用药+疫苗+饮食"区([S6][S10]);全部标注 "owner records"(P4)。
- **Prior vet 行是交接的礼貌**:明示这页纸不冒充正式病历,完整记录在原诊所(呼应 VCA 建议的旧病历转移流程,[S21])。

---

**⑧ ATTACHMENTS**

```
ATTACHMENTS (referenced above by number)
#1  {type} — {date, time} — {one-line factual caption}
#2  {…}
Full-resolution files: {owner-controlled link}
```

- 兽医建议主人拍视频记录间歇性症状([S7][S32]);**编号让口头讨论可指认**("看下 #2 那个视频")。说明文字只写拍到了什么,不写照片"说明"了什么。
- 打印版附缩略图或仅列清单+链接,访谈中验证哪种更好(见第五节)。

---

**⑨ OWNER'S QUESTIONS**

```
OWNER'S QUESTIONS (max 5)
1. {question}
2. {…}
```

- 保留 docs/04 草图第 6 段,但**置底、限 5 条**:它是主人的议程,不是病史;放底部不干扰临床扫描,又促成 AVMA 说的"聚焦对话"([S27])。AI 只做措辞收敛,问题必须源自主人真实输入。

---

**⑩ 页脚(固定,不可被用户编辑)**

```
────────────────────────────────────────────────────────────────
This summary was prepared by the owner using WhymyCat, an AI-assisted
cat-care journal, from the owner's observations, home measurements, and
uploaded records. It contains NO diagnosis and NO treatment recommendation,
and it is not a substitute for an in-person veterinary examination. Use of
WhymyCat does not create a client-professional relationship. All entries are
owner-reported unless otherwise noted. Assessment and plan are intentionally
left to the examining veterinarian.
Generated {date} · WhymyCat v1 · Full log & photos: {short link} (owner-
controlled) · Not affiliated with this clinic.
```

- 逐句对应 [`03`](03-feasibility-and-compliance.md) 免责话术模板:AI 依据宠主输入生成 / 仅供参考 / 不含诊断 / 不替代面诊 / 不构成 client-professional 关系。
- 最后一句 "Assessment and plan are intentionally left to the examining veterinarian" 是 P7 的落地:**免责声明同时是姿态声明**——把这页纸的未完成性明示为对兽医的尊重。
- "Not affiliated with this clinic":防止诊所误以为是某家远程平台的拉客材料(Vetster 式联想),访谈中验证是否必要。

### 2.3 字段级规范

数据来源词表:**档案**(猫咪档案)/ **打卡**(日常打卡流)/ **事发问答**(episodic 引导式记录,Digitail 式自适应追问,[S17])/ **上传**(照片/视频/文件)/ **自由文本**(主人原话)/ **系统**(日期、编号、触发日志、排版)。

空值三态(P4 的数据诚实规则,**严禁 AI 补写**):
- `None reported` = 问过,主人明确答"无";
- `Not recorded` = 没问到/主人跳过——**空着比编着可信**;
- 整段隐藏 = 该段全部为空且非必填(仅限 ⑧⑨)。

| 区块 | 字段 | 来源 | 必填 | 为空时 |
|---|---|---|---|---|
| ⓪ | 猫名/物种/性别绝育 | 档案 | ✅ | 无此三项不生成小结 |
| ⓪ | 品种/毛色 | 档案 | 选 | 写 "domestic shorthair/longhair, {color}" 兜底 |
| ⓪ | DOB/年龄 | 档案 | ✅ | 允许 "~{yyyy} (est.)";完全未知写 "DOB unknown" |
| ⓪ | 体重+方式+日期 | 打卡/事发问答 | 选 | `Not recorded`(不留空行,兽医会当场称) |
| ⓪ | 芯片号 | 档案 | 选 | `Not recorded` |
| ⓪ | Visit type | 事发问答 | ✅ | 默认 Problem visit |
| ⓪ | 覆盖区间 | 系统 | ✅ | 自动=最早引用数据日→生成日 |
| ① | 主诉原话 | 自由文本 | ✅ | 无主诉不生成;AI 仅删减,保留第一人称 |
| ② | 要点 3–6 条 | 系统(从④聚合) | ✅ | 至少 1 条;▲ 脚注句固定不可删 |
| ③ | 基线 | 档案+打卡 | 选 | 数据不足 30 天→整段替换为 "Baseline data: less than {n} days of records" |
| ④ | last normal 行 | 事发问答 | ✅(问题就诊) | 主人答不出→ "Last normal day: not recalled by owner"(这本身是信息) |
| ④ | 时间线条目 | 事发问答+打卡+上传 | ✅ ≥1 条 | — |
| ④′ | 监测表 | 打卡(监测模式) | ✅(复诊) | 缺测的格子写 `—`,不插值 |
| ④′ | watch-for list | 事发问答(主人录出院医嘱) | 选 | 无出院医嘱→整块隐藏(**绝不由 AI 自拟阈值**) |
| ⑤ | 三行变化 | 事发问答+打卡 | ✅ | 每行 `None reported` |
| ⑥ | 已试措施 | 事发问答 | ✅ | `None` / 跳过则 `Not recorded` |
| ⑦ | 用药/驱虫/疫苗/既往/饮食 | 档案 | ✅(区块) | 逐行 `None reported` / `Not recorded` 按三态 |
| ⑦ | Prior vet | 档案 | 选 | `No prior clinic on file` |
| ⑧ | 附件 | 上传+系统编号 | 选 | 无附件→整段隐藏 |
| ⑨ | 问题 ≤5 | 自由文本 | 选 | 无→整段隐藏 |
| ⑩ | 免责+溯源 | 系统 | ✅ | 固定文案,用户不可改 |

格式硬规则:相对时间一律转绝对日期;单位双写(kg/lb、°C/°F);人名电话按主人档案;**一页放不下时优先砍 ⑨→⑧缩略图→③**,时间线永不砍(转"最近 14 天+'earlier entries in full log'")。

### 2.4 措辞纪律:观察,不是结论

生成层的硬约束(与 [`03`](03-feasibility-and-compliance.md) 红线、[`05`](05-product-architecture.md) 渲染法则同构):

**禁用**:疾病名作为陈述(gastritis、acne、hyperthyroidism…)、诊断动词(diagnosed/suspected/likely/probably/consistent with)、临床判断词(dehydrated、in pain、improving/worsening、lethargic 作结论用)、任何治疗建议。
**改写规则**:症状→可观察行为+日期+量;程度→与这只猫的基线对比;趋势→并列数字让事实自己说话。

| ❌ 结论式(会触发 Dr. Google 防御) | ✅ 观察式(v1 标准) |
|---|---|
| "Suspected gastritis after food change" | "Vomited once, yellow foam, ~7 am Jul 21 (photo #1). Dry food switched Jul 15 (see Recent changes)." |
| "She seems dehydrated" | "Drank ~40 ml over 24 h (usual ~100 ml, fountain log)." |
| "In pain, hiding" | "Under the bed most of Jul 22 (unusual — see Normal for this cat); declined wand toy (video #2)." |
| "Getting better" | "Temp readings (owner-measured): 102.6 → 101.5 °F over Jul 19–22." |
| "Probably the new food" | (不写;因果留给兽医。换粮事实已在 ⑤) |

例外:⑨ OWNER'S QUESTIONS 里允许主人以**疑问句**提及病名("Could this be related to the food switch?")——那是主诉的一部分(S 数据),且保持疑问语气。

### 2.5 相对 docs/04 七段式草图的改动清单

| docs/04 草图段 | v1 处置 | 理由 |
|---|---|---|
| 1 猫咪档案 | 拆为 ⓪ 表头 signalment 一行 + ⑦ MEDICAL SNAPSHOT | signalment 是兽医第一眼([S6][S15]);药物/疫苗/既往归 history 区,分层扫描更快 |
| 2 就诊原因+症状时间线 | 拆为 ① 主诉(原话加引号)+ ② AT A GLANCE + ④ 时间线(新增 last normal 锚点) | 主诉用原话是 SOAP-S 惯例[S1];10–15 分钟门诊需要 10 秒层[S28];last normal 是问诊必问[S6] |
| 3 红旗高亮 | **降格**为 ▲ 行内标记 + AT A GLANCE 汇总 + 固定脚注"提示日志,非医学意见" | 克制:70–80% 兽医被网络信息挑战过[S25]、担心放大焦虑[S26];红框像"AI 的意见",▲ 像"被标注的事实"+我们分诊动作的透明记录 |
| 4 相关变化记录 | 保留为 ⑤,固定三行(饮食/家庭/环境);**新增 ⑥ 在家已试**(草图缺失) | "在家试过什么"是 sick-visit 表单标准项[S10][S11],直接影响兽医处置 |
| 5 照片/视频 | 保留为 ⑧,编号+日期+事实性说明,正文以 (photo #1) 引用 | 兽医建议拍视频[S7][S32];编号可指认;说明词不做解读 |
| 6 该问兽医的问题 | 保留为 ⑨,置底、限 5 条、必须源自主人输入 | 促成聚焦对话[S27];但它是主人议程,不能挤占临床扫描区 |
| 7 AI 标注 | **升格**为表头身份声明 + ⑩ 固定页脚(docs/03 五要素)+ 全文溯源标签体系(owner-measured/owner records/photo #n)+ 空值三态 | 透明是信任前提(P4);"标注"从一行字变成贯穿全页的数据诚实制度 |
| (新增) | ③ NORMAL FOR THIS CAT 基线区 | VCA 叙事缺口=纵向基线,竞品结构性给不了([S21]+docs/04 白地判断) |
| (新增) | Visit type + ④′ 复诊监测表变体 + watch-for list(仅渲染诊所医嘱) | 复诊/监测是真实场景(示例二);AAHA 家庭日记先例[S16];渲染法则进专业层 |

---

## 三、完整填充示例

### 3.1 示例一:Milk(问题就诊,产品内分级为黄色"建议尽快就诊")

> 场景:银渐层 Milk,2 岁绝育母猫,4.2 kg。7/15 换主粮;7/20 起食量约减半;7/21 晨呕吐一次(黄色泡沫);7/22 起躲床底、互动减少。产品于 7/22 向主人推送"建议尽快约诊"(黄色档),主人预约 7/23 下午就诊,生成本小结。

```
PRE-VISIT SUMMARY — owner-prepared, AI-assisted
Owner observations and home records only. Contains no diagnosis.

Visit type: [ ] First visit   [X] Problem visit   [ ] Recheck / follow-up

PATIENT   Milk · Feline, British Shorthair (silver shaded) · Female, spayed
          · DOB Mar 2024 (2 y 4 m) · 4.2 kg / 9.3 lb (home scale, Jul 21)
          · Microchip: Not recorded
OWNER     C. Zhang · (415) 555-0182 · c.zhang@email.com
PREPARED  Jul 23, 2026 · covers Jul 15 – Jul 23, 2026 · WhymyCat record #M-0412

REASON FOR VISIT (owner's words)
"She's been eating about half of what she normally does for three days,
threw up once, and since yesterday she hides under the bed and won't play."

AT A GLANCE
▲ Eating ~50% of usual amounts for 3+ days (since Jul 20)
▲ Hiding under bed + declining play since Jul 22 (unusual for this cat)
• Vomited once — Jul 21, ~7:00 am, yellow foam, no food or hair (photo #1)
• Dry food brand switched Jul 15 (abrupt, no transition period)
• Water intake & litter box: no change noticed (not measured)

▲ = entry that triggered WhymyCat's "consider a veterinary visit" notice
    (shown to owner Jul 22). Notice log, not a medical opinion.

NORMAL FOR THIS CAT (owner-recorded baseline)
Usually finishes ~55 g dry + one 85 g wet pouch daily within minutes of
serving; greets owner at the door; sleeps on the bed, hides only during
thunderstorms or visitors. Weight 4.1–4.3 kg across 6 home weigh-ins since
Jan 2026.

TIMELINE OF OBSERVATIONS
Jul 15    Dry food switched from Purina ONE Indoor to Blue Buffalo Wilderness
          Chicken (abrupt switch, old bag ran out) — logged at the time.
Jul 19    Last day everything seemed usual: finished breakfast, evening play
          as usual.
Jul 20    Ate roughly half of usual (~25–30 g of ~55 g dry; wet pouch left
          half-finished, owner estimate). Behavior otherwise usual.
Jul 21    Vomited once ~7:00 am — yellow foam, no food, no hair (photo #1).
          Ate a few treats midday; ~half portion at dinner.
          Weighed 4.2 kg / 9.3 lb on home scale (Jun 30 baseline: 4.3 kg).
Jul 22  ▲ Under the bed most of the day; declined wand toy she usually
          chases (video #2). Ate ~half portion. One formed stool of usual
          appearance seen in litter box.
Jul 23    Morning of visit: ate ~1/3 of breakfast; seen drinking at fountain
          (amount not measured).

RECENT CHANGES (last ~30 days)
Diet:        Dry food brand switched Jul 15 (see timeline)
Household:   None reported
Environment: None reported

HOME CARE ALREADY TRIED
Offered previous dry food again from Jul 21 dinner onward — ate ~half
portion each time. Warmed wet food Jul 22 — a few bites. No medications,
supplements, or home remedies given.

MEDICAL SNAPSHOT (owner records)
Medications now:   None reported
Preventatives:     Revolution Plus, last applied Jul 3 (owner log)
Vaccines:          FVRCP + rabies, Nov 2025 — per owner records
Known conditions:  None reported          Allergies: none known
Spay:              2024 (shelter paperwork)
Usual diet:        ~55 g dry + one 85 g wet pouch/day; occasional treats
Prior vet:         Sunset Veterinary Clinic, SF — annual exam Nov 2025;
                   full records held at clinic

ATTACHMENTS (referenced above by number)
#1  Photo — Jul 21, 7:04 am — vomit on kitchen floor, yellow foam
#2  Video, 22 s — Jul 22, 6:10 pm — under bed, wand toy offered, no chase
Full-resolution files: wmc.at/s/8k3q (owner-controlled)

OWNER'S QUESTIONS (max 5)
1. Could the Jul 15 food change be related? Should we transition back?
2. What should we measure or watch at home this week?
3. At what point would this become urgent?
4. Her weight read 4.2 kg vs 4.3 kg last month on our home scale — worth
   watching?

────────────────────────────────────────────────────────────────
This summary was prepared by the owner using WhymyCat, an AI-assisted
cat-care journal, from the owner's observations, home measurements, and
uploaded records. It contains NO diagnosis and NO treatment recommendation,
and it is not a substitute for an in-person veterinary examination. Use of
WhymyCat does not create a client-professional relationship. All entries are
owner-reported unless otherwise noted. Assessment and plan are intentionally
left to the examining veterinarian.
Generated Jul 23, 2026 · WhymyCat v1 · Full log & photos: wmc.at/s/8k3q
(owner-controlled) · Not affiliated with this clinic.
```

**示例一的措辞纪律注释:**
- 全页没有出现任何病名或原因推断:呕吐只写"一次、黄色泡沫、约 7 点、无食物无毛"(时刻+性状+计数);换粮只作为事实并列,**因果问题被移到 ⑨ 里以主人疑问句出现**——这正是"S 数据"的合法形态。
- "躲床底"之所以有意义,靠 ③ 基线区的"只在打雷/来客时躲"托底——演示纵向档案如何把一条普通观察变成有效信号。
- "水和猫砂没变化 (not measured)":阴性发现照写,并诚实标注它是"没注意到变化"而非"测过没变化"。
- ▲ 出现在食欲下降和行为改变上,呕吐单次未标 ▲(产品分诊逻辑示意:单次呕吐+进食尚可未达提示阈值;此逻辑本身不上纸,纸上只呈现提示这个**事实**)。

### 3.2 示例二:Mango(中暑急症后的复诊/监测场景)

> 场景:5 岁绝育公猫 Mango,7/18 困在封闭阳光房约 3 小时后出现张口呼吸、流涎、步态不稳,当天送急诊处理,当晚出院,诊所要求 3–4 天后回诊复查血液。主人按出院医嘱在家监测 4 天,7/22 复诊时携带本小结。演示"等待期/复诊"用法:监测表 + 出院医嘱对照 + 恢复轨迹,全部只写观察。

```
PRE-VISIT SUMMARY — owner-prepared, AI-assisted
Owner observations and home records only. Contains no diagnosis.

Visit type: [ ] First visit   [ ] Problem visit   [X] Recheck / follow-up

PATIENT   Mango · Feline, domestic shorthair (orange tabby) · Male, neutered
          · DOB May 2021 (5 y 2 m) · 5.1 kg / 11.2 lb (home scale, Jul 20)
          · Microchip: 985113004521766 (owner record)
OWNER     C. Zhang · (415) 555-0182 · c.zhang@email.com
PREPARED  Jul 22, 2026 · covers Jul 18 – Jul 22, 2026 · WhymyCat record #M-0413

REASON FOR VISIT (owner's words)
"Recheck after his heat emergency on Jul 18 treated at Bayview Emergency
Vet — we were asked to come back in 3–4 days for follow-up bloodwork."

AT A GLANCE
• Temp (owner-measured, rectal): 102.6 → 101.5 °F (39.2 → 38.6 °C), Jul 19–22
• Water intake logged: ~40 → ~90 ml/day, Jul 19–21
• Urination observed every day; no red/brown tint on towel check (Jul 20)
• Appetite: 1/3 of usual Jul 19 → full portions since Jul 21
• Activity: mostly lying + wobbly Jul 19 (video #2) → near-usual routine Jul 22
• Clinic watch-for list: none of the listed items observed as of Jul 22

No ▲ flags active during this monitoring window.
▲ = entry that would trigger WhymyCat's "consider a veterinary visit"
    notice. Notice log, not a medical opinion.

NORMAL FOR THIS CAT (owner-recorded baseline)
Free-choice dry + two 85 g wet meals/day; drinks mainly at the fountain;
"morning zoomies" most days; indoor-only. Weight 5.0–5.2 kg across home
weigh-ins this year.

EVENT & TREATMENT TO DATE (owner-reported)
Jul 18, ~2 pm — found in enclosed sun porch (~3 h; outdoor high 96 °F /
36 °C). Open-mouth breathing, drooling, unsteady gait. Cooled with damp
towel + fan ~10 min, then taken to Bayview Emergency Vet (~3 pm). Treated
same afternoon (IV fluids per discharge sheet, attachment #1); discharged
~8 pm with home-monitoring instructions. Full visit records held at
Bayview Emergency Vet.

MONITORING LOG (owner-recorded, per discharge instructions)
Temperatures taken rectally with a pet digital thermometer, as instructed.

Date    Temp °F (°C)          Water/24h            Urine        Stool   Appetite       Activity & notes
Jul 19  102.6 (39.2) 8 am     ~40 ml; refused      1 small      none    1/3 wet meal;  Mostly lying; wobbly
        102.2 (39.0) 8 pm     syringe water ×2     clump                refused dry    walking to litter box
                                                                        (video #2, 9 am)
Jul 20  101.8 (38.8) 8 am     ~70 ml (incl. 30 ml  2 clumps,    1       ~half          Walked to window;
                              mixed into food)     usual size;  small,  portions       short grooming session
                                                   no tint on   firm
                                                   towel check
Jul 21  101.6 (38.7) 8 am     ~90 ml               2 clumps,    1,      full           ~2 min wand play;
                                                   usual        usual   portions       slept more than usual
                                                                                       (photo #3, 3 pm)
Jul 22  101.5 (38.6) 7 am     fountain use seen;   1 by 11 am   —       full           Near-usual morning
                              not measured                              breakfast      routine; no zoomies yet

WATCH-FOR LIST (entered from the clinic's discharge sheet, attachment #1)
"Return immediately if: repeated vomiting · no urination >24 h · temp
103.5 °F or higher, or below 99 °F · worsening lethargy or wobbliness."
None of these observed Jul 19–22 per the log above.

RECENT CHANGES (last ~30 days)
Diet:        Water added to wet food Jul 19–21 (per discharge instructions)
Household:   Sun porch now kept blocked off (since Jul 18)
Environment: Kept in air-conditioned room, 74 °F, since Jul 18; 3 water
             bowls + fountain placed

HOME CARE ALREADY TRIED
Per discharge instructions only: cool room, added-water feeding (above).
No medications were prescribed at discharge, and none were given.

MEDICAL SNAPSHOT (owner records)
Medications now:   None
Preventatives:     Revolution Plus, last applied Jul 6 (owner log)
Vaccines:          FVRCP + rabies, Feb 2026 — per owner records
Known conditions:  None reported          Allergies: none known
Neuter:            2021 (adoption paperwork)
Usual diet:        free-choice dry + two 85 g wet meals/day
Prior vet:         Bayview Emergency Vet (Jul 18, emergency) · regular care:
                   Sunset Veterinary Clinic, SF — full records at clinics

ATTACHMENTS (referenced above by number)
#1  Photo — Jul 18, 8:20 pm — discharge sheet from Bayview Emergency Vet
#2  Video, 20 s — Jul 19, 9:00 am — gait, living room
#3  Photo — Jul 21, 3 pm — resting posture, window perch
Full-resolution files: wmc.at/s/8k4r (owner-controlled)

OWNER'S QUESTIONS (max 5)
1. Today's bloodwork — what will it check, and when will we know results?
2. How long should we continue the added-water feeding?
3. Is he at higher risk in future heat? Any home temperature limit we
   should keep?
4. When can normal play and activity resume?

────────────────────────────────────────────────────────────────
This summary was prepared by the owner using WhymyCat, an AI-assisted
cat-care journal, from the owner's observations, home measurements, and
uploaded records. It contains NO diagnosis and NO treatment recommendation,
and it is not a substitute for an in-person veterinary examination. Use of
WhymyCat does not create a client-professional relationship. All entries are
owner-reported unless otherwise noted. Assessment and plan are intentionally
left to the examining veterinarian.
Generated Jul 22, 2026 · WhymyCat v1 · Full log & photos: wmc.at/s/8k4r
(owner-controlled) · Not affiliated with this clinic.
```

**示例二的措辞纪律注释:**
- 体温列只有数字序列,**没有"恢复正常/好转"字样**——102.6→101.5 °F 让兽医自己读趋势(措辞纪律表最后一行)。
- WATCH-FOR LIST 的四条阈值**全部来自诊所出院单**(附件 #1,主人录入)——WhymyCat 不自拟任何阈值,只把"诊所要求盯的项"与"实际记录"对照,这是渲染层法则在专业层的模板化;"none of these observed"是对照清单的事实陈述,不是健康结论。
- 尿液颜色用"白纸巾检查无红/棕色"这种**可执行的观察操作**表述(中暑后监测肾损伤迹象是出院单的要求),而不写"没有血尿"这种检验级判断;猫砂结团数量/大小代替无法测量的尿量。
- 急诊事件本身标注 (owner-reported)、注明完整病历在急诊诊所——这页纸不冒充 7/18 的医疗记录。
- 监测场景没有活动的 ▲,照样保留 ▲ 图例行:让兽医知道"这个系统有分诊提示机制且当前无提示",本身是信息。

---

## 四、兽医验证访谈工具包

> 用法:打印三件套——空白模板 + 示例一 + 示例二(各一页)。**先递纸,不解释**,让兽医按平时看转诊材料的方式看;前 60 秒只观察不说话。禁止说"我们的 AI 很准";全程记原话。每人 15–20 分钟,5–10 人(全科门诊为主,至少 1 位急诊、1 位猫专科更佳)。

**访谈问题(按顺序):**

1. **30 秒扫描测试**(递纸计时):请像平时接诊前翻材料一样看这页。30 秒后:你先看了哪里?现在能复述这个病人的什么?
2. 这页里哪些信息你**会真的用**?哪些是噪音、可以删?
3. **缺什么?**有没有你每次问诊都会追问、而这页没答的问题?
4. 和主人口头叙述相比,这页**省时间吗**?大概省几分钟?还是反而增加负担(比如要逐条核实)?
5. ▲ 标记和"App 曾于某日提示就医"那行,你觉得是有用的上下文,还是越界/添乱?(如果反感:去掉 ▲ 只留纯时间线会更好吗?)
6. **主人自测的数据**——家用秤体重、自测肛温、毫升级饮水量——你会怎么对待:采信数值、只看趋势、还是忽略?
7. **什么会让你不信任这份文档?**"AI 辅助生成"的标注会改变你读它的方式吗?怎么改变?
8. 你希望**什么时候、通过什么途径**拿到它:就诊前邮件给诊所、前台扫描进病历、还是诊室里主人递给你?你们前台现在会接收外部 PDF 吗?
9. (收尾)如果你的客户都带着这样一页来,你的门诊会变好还是变糟?**你会主动推荐客户用它吗?**为什么?

**只观察不提问的记录项:**
- 拿到纸的第一动作(先看表头?直奔时间线?翻背面?)——对照"30 秒层级"设计是否成立;
- 读到 ▲ 图例行、页脚免责时的表情/评论;
- **是否主动想把这页留下**(想留=想进病历=最强正信号);
- 他们用什么词称呼它("history"/"notes"/"printout"/"chart"——用"history"称呼=被当作临床材料);
- 对两个示例的反应差异(问题就诊 vs 复诊监测,哪个更被认可)。

**通过标准(建议,供创始人定夺):** ≥7/10 表示"比口头叙述省时间"且 ≥5/10 愿意主动推荐,则护城河 #1 成立,进入落地页/付费验证;若多数兽医对 ▲ 或 AI 标注表现出不信任,回到第五节的备选方案迭代 v2 再测。

---

## 五、未解决的设计问题

1. **红旗强度 A/B**:▲ 行内标记(现行)vs 独立高亮框。建议照现模板再印一版"红框版"做 A/B,访谈实测哪种被接受(P5 是推断,不是实证)。
2. **"App 曾提示就医"披露行**:增信(透明的分诊日志)还是越界(像 AI 在背书就诊必要性)?访谈问题 5 直测。
3. **主人自测数据的呈现层级**:若兽医普遍只当趋势参考(访谈问题 6),体温/毫升数应降级为趋势箭头+"数值见完整日志"。
4. **OWNER'S QUESTIONS 去留**:是被视为"聚焦对话的议程"还是"占地方的主人絮叨"?若反应差,移到独立的主人自留页。
5. **一页硬约束 vs 附件页**:照片缩略图印在第二页,还是只留链接/二维码?诊所环境里扫码习惯未知;链接的有效期与隐私控制(owner-controlled link 的权限模型)也未设计。
6. **免责声明的英文措辞需执业律师审**:docs/03 是中文提纲,本文页脚是首次英文落地;"does not create a client-professional relationship" 等句式要按目标州(先加州)校准。
7. **递送通道**:复诊变体是否支持"提前邮件发诊所"?ezyVet 能收外部 PDF(docs/04),但"主人邮件→前台→挂到病历"的现实工作流未验证——访谈问题 8 收集。
8. **分诊触发规则要不要在纸上注明依据**(如"per AAFP guideline …"):增信 vs 看起来像诊断依据,访谈定;当前 v1 选择不注明。
9. **示例里的真实品牌名**(Purina/Blue Buffalo):对兽医更真实,但正式产品模板中是否保留品牌名需考虑中立性;访谈版先保留。
10. **表头是否加保险信息/推荐人等行政字段**:ER intake 表含保险([S22]),但本模板定位是临床沟通件而非行政表格,v1 不含;若前台是主要接收者,可能要加。

---

## 六、来源清单

> 标注惯例沿用 [`07-sources.md`](07-sources.md):🟢 同行评议/官方 · 🟡 行业媒体/厂商/从业者内容 · 🔴 低可信。**本轮所有新增来源均为搜索摘要级引用(代理环境无法抓取全文),访谈前建议对 S25–S29 抽查原文。** docs/04、docs/07 已收录并验证过的来源(VCA、Digitail、Vetster、ezyVet、AAHA×Digitail 调研、UC Davis)不重复列出。

**SOAP 与病历规范**
- [S1] Weave — SOAP Vet Med — https://www.getweave.com/soap-vet-med/ (🟡 厂商内容,未抓取全文)
- [S2] DaySmart Vet — Ultimate Guide to Veterinary SOAP Notes — https://www.daysmart.com/vet/blog/the-ultimate-guide-to-writing-veterinary-soap-notes/ (🟡 厂商内容,未抓取全文)
- [S3] co.vet — What are veterinary SOAP notes? — https://co.vet/post/vet-soap-notes/ (🟡 厂商内容,未抓取全文)
- [S4] Talkatoo — Guide to SOAP Notes — https://talkatoo.com/blog/the-ultimate-guide-to-soap-notes/ (🟡 厂商内容,未抓取全文)
- [S12] Instinct Science — 10 Common Questions About Veterinary Medical Recordkeeping Standards(引 AAHA 标准)— https://instinct.vet/blog/10-common-questions-about-veterinary-medical-recordkeeping-standards/ (🟡 厂商内容,未抓取全文)
- [S13] dvm360 — 10 key rules for record keeping — https://www.dvm360.com/view/10-key-rules-record-keeping (🟡 行业媒体,未抓取全文)
- [S14] WSU College of Vet Med — Problem Oriented Medical Records — https://hub.wsu.edu/dc-student/during/problem-oriented-medical-records/ (🟢 兽医学院教学材料,未抓取全文)
- [S15] AAVSB — Model Regulations: Medical Recordkeeping (2025) — https://www.aavsb.org/wp-content/uploads/2025/08/2025-Model-Regulations-Medical-Recordkeeping_-1.pdf (🟢 官方示范条例,未抓取全文)
- [S16] AAHA — Diabetes Home Care Diary (Cat) — https://www.aaha.org/wp-content/uploads/globalassets/02-guidelines/diabetes/diabetes_homediary_cat_final.pdf (🟢 官方文件,未抓取全文)

**问诊清单**
- [S6] Veterian Key — History and Physical Examination — https://veteriankey.com/history-and-physical-examination/ (🟢 教科书章节,未抓取全文)
- [S7] Veterian Key — Deciphering the Cat: The Medical History and Physical Examination — https://veteriankey.com/deciphering-the-cat-the-medical-history-and-physical-examination-2/ (🟢 教科书章节,未抓取全文)
- [S8] Clinician's Brief — History-Taking: How to Obtain an Effective Patient History — https://www.cliniciansbrief.com/article/history-taking (🟢 临床继续教育媒体,未抓取全文)
- [S9] J Vet Med & Research — Review on Practical Guidance of Veterinary Clinical Diagnostic Approach — https://www.jscimedcentral.com/jounal-article-info/Journal-of-Veterinary-Medicine-and-Research/Review-on-Practical-Guidance-of--Veterinary-Clinical-Diagnostic-Approach-11600 (🟡 期刊可信度一般,未抓取全文)
- [S10] co.vet — Veterinary Patient History Form: Ready-To-Use Templates — https://co.vet/post/veterinary-patient-history-template/ (🟡 厂商内容,未抓取全文)
- [S11] ScribVet — Patient History Form template — https://scribvet.com/veterinary-templates/forms/patient-history-form (🟡 厂商内容,未抓取全文)
- [S40] VetTechPrep — Taking a Good History in the Exam Room — https://blog.vettechprep.com/vettech-taking-a-good-history-in-the-exam-room (🟡 教育机构博客,未抓取全文)

**先例**
- [S5] Vetster — Vetster's Medical Record: DAP Template — https://vetster.com/en/blog/for-vets/vetster-s-medical-record-dap-template (🟡 厂商内容,未抓取全文)
- [S17] Digitail Help Center — Tails AI Patient Intake — https://help.digitail.io/en/articles/8409582-tails-ai-patient-intake (🟡 厂商文档,未抓取全文)
- [S18] Digitail — Automated Patient Intake Is the New Veterinary Standard — https://digitail.com/blog/automated-patient-intake-is-the-new-veterinary-standard/ (🟡 厂商内容,docs/07 已收)
- [S19] Vetster — New Feature for Integrated Record Sharing — https://vetster.com/en/blog/for-vets/new-feature-for-integrated-record-sharing (🟡 厂商内容,docs/07 已收)
- [S20] Vetster — Introducing seamless medical records sharing — https://vetster.com/en/blog/company-and-culture/introducing-seamless-medical-records-sharing (🟡 厂商内容,未抓取全文)
- [S21] VCA — The Importance of Sharing Medical Records — https://vcahospitals.com/know-your-pet/the-importance-of-sharing-medical-records (🟢 头部连锁宠主教育库,docs/07 已收)
- [S22] Jotform — Veterinary Emergency Intake Form Template — https://www.jotform.com/form-templates/veterinary-emergency-intake-form (🟡 表单模板站,未抓取全文)
- [S23] VetRecap — Vet Patient History Summarizer("1-page executive summary")— https://vetrecap.com/ (🟡 厂商内容,未抓取全文)
- [S24] VetRec Help Center — Summarizing Prior Records with Records Recap — https://help.vetrec.io/en/articles/9745614-summarizing-prior-records-with-records-recap (🟡 厂商文档,未抓取全文)

**兽医信任研究(1.5 节核心证据)**
- [S25] Kogan et al. — Compete or Cooperate with 'Dr. Google'? Small Animal Veterinarians' Attitudes towards Clients' Use of Internet Resources(Animals, 2022)— https://pubmed.ncbi.nlm.nih.gov/36009707/ · https://doi.org/10.3390/ani12162117 (🟢 同行评议,未抓取全文;70–80% 被挑战、~75% 认为客户没读懂、48.8% 估计 40–79% 客户上网查,数字来自摘要与多方转述)
- [S26] Küper & Merle — Partners in Sickness and in Health? Relationship-Centered Veterinary Care and Self-Educated Pet Owners in Germany(Front Vet Sci, 2021)— https://pubmed.ncbi.nlm.nih.gov/33585596/ (🟢 同行评议,未抓取全文)
- [S27] AVMA News — Move over Dr. Google, hello ChatGPT(含 Sassy 案例与 GPT-4 诊断一致率 39%/64% 研究转述)— https://www.avma.org/news/move-over-dr-google-hello-chatgpt (🟢 行业官方媒体,未抓取全文)
- [S28] 英国第一意见小动物门诊时长研究(约 50% 排 15 分钟、39% 排 10 分钟、约半数超时)— 经检索摘要引用,候选原文:https://pmc.ncbi.nlm.nih.gov/articles/PMC4251166 · https://pmc.ncbi.nlm.nih.gov/articles/PMC3662429 (🟢 同行评议,**原文编号未核实**,访谈前建议核对)
- [S29] Küper & Merle — Attitude of Veterinarians Toward Self-Informed Animal Owners Affects Shared Decision Making(Front Vet Sci, 2021)— https://pubmed.ncbi.nlm.nih.gov/34746272/ (🟢 同行评议,未抓取全文)
- [S30] Digital Empathy — AI Is Reshaping Pet Owner Behavior — https://digitalempathyvet.com/ai-veterinary-client-behavior-trends (🟡 营销厂商观察,未抓取全文)
- 另:dvm360 — Is Dr. Google Coming Between You and Your Clients? — https://www.dvm360.com/view/is-dr-google-coming-between-you-and-your-clients (🟡 行业媒体,未抓取全文)

**给主人的备诊建议(佐证"兽医想要主人带清单")**
- [S31] AOL/PetHelpful — Veterinarian Lists 6 Things Pet Parents Can Do To Be Good Patients — https://www.aol.com/veterinarian-lists-6-things-pet-151500313.html (🟡 大众媒体转述兽医,未抓取全文)
- [S32] Not One More Vet — Pet Parents: How to Prepare for Vet Visits — https://nomv.org/2025/02/11/prepare-for-vet-visits/ (🟢 兽医公益组织,未抓取全文)
- [S33] Hometown Veterinary Partners — Preparing for Your Vet Appointment — https://hometownvetpartners.com/preparing-for-your-vet-appointment/ (🟡 诊所内容,未抓取全文)
- [S34] RexVet — Online Vet Appointment Checklist — https://www.rexvet.org/online-vet-appointment-checklist-what-to-prepare-before-you-book (🟡 从业者内容,未抓取全文)

**猫隐藏病痛与中暑监测(示例二背景)**
- [S35] VCA — Recognizing the Signs of Illness in Cats — https://vcahospitals.com/know-your-pet/recognizing-signs-of-illness-in-cats (🟢 宠主教育库,未抓取全文)
- [S36] McQueen Animal Hospital — Why Cats Hide Illness(转述 Cornell FHC 观点)— https://www.mcqueenanimalhospital.com/why-cats-hide-illness-subtle-signs-you-shouldnt-ignore/ (🟡 诊所内容,二手引用,未抓取全文)
- [S37] Wag! — Heatstroke in Cats(康复期监测,含尿血/肾损伤延迟显现提示)— https://wagwalking.com/cat/condition/heatstroke- (🟡 宠物内容站,未抓取全文)
- [S38] PetMD — Heatstroke in Cats — https://www.petmd.com/cat/conditions/systemic/heatstroke-cats (🟡 宠物医疗内容站,未抓取全文)
- [S39] PDSA — Heatstroke in cats — https://www.pdsa.org.uk/pet-help-and-advice/pet-health-hub/conditions/heatstroke-in-cats (🟢 兽医慈善组织,未抓取全文)

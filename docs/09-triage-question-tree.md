# 09 · 引导式出事记录:分诊问题树 v1

> **这是什么**:doc 08 推荐的方案 A("出事时引导式记录 → 就诊小结 → 付费")的核心资产——当用户带着"我的猫不对劲"进来时,产品用**点选为主的追问**引导他把事情说清楚,输出**红/黄/绿分级 + 带出处的行动建议 + 等待期观察清单**,并在红/黄出口一键生成兽医交接小结(doc 04)。
> **它不是什么**:不是诊断引擎。全程只回答一个问题——**"要不要看兽医、多急、等待时看什么"**,这正是 AVMA teletriage 的官方定义边界(doc 03)。任何输出不下病名、不开药。
> **三重身份**:① 产品规格(问题树 + 规则表);② 知识库第一批策展语料的索引(文末来源清单);③ 合规红线的执行层设计(§6 话术护栏,回应 doc 08 的 🟡 WARNING"合规缺执行层")。

---

## 0 · 阅读须知与设计原则

### 0.1 分级定义

| 级别 | 含义 | 用户看到的核心行动语(EN 为产品语言) | 中文对照 |
|---|---|---|---|
| 🔴 **红 Red** | 迹象符合兽医文献中按**急症**处理的模式 | "These signs match what veterinary sources treat as an **emergency**. If at all possible, contact a vet or emergency clinic **now**." | "这些迹象符合兽医文献中按急症处理的情况。如条件允许,请**现在**联系兽医或急诊。" |
| 🟡 **黄 Yellow** | 需要兽医检查,但通常不需要冲急诊 | "This is worth a veterinary exam **soon — ideally within 24–48 hours**. Here's what to watch in the meantime." | "值得**在 24–48 小时内**让兽医检查。等待期间请观察以下要点。" |
| 🟢 **绿 Green** | 未命中红旗清单,可居家观察 | "Nothing you've described matches our red-flag list. Here's your **watch list** — and exactly what would change this answer." | "你的描述未命中红旗清单,可先居家观察。这是观察清单——以及一旦出现就要升级的信号。" |

### 0.2 六条设计原则

1. **宁升不降(fail-safe)**:任一红旗条件命中即出红级;规则冲突时取更高级别。误报的代价是一次多余的就诊,漏报的代价是那只布偶(doc 00)。
2. **组合升级**:单个症状可能是绿,组合就是红(例:呕吐=绿,呕吐+躲藏+不吃=红)。规则表里显式写组合条件。
3. **点选为主**:每个追问给 2–6 个选项 + "不确定"。"不确定"永不阻塞流程,只影响置信度提示。自由文本只作补充录入(全部存档,喂给交接小结)。
4. **每条规则带出处**:红旗规则的医学依据只允许来自首选池——Cornell Feline Health Center、International Cat Care (icatcare)、Merck Veterinary Manual、AAHA/AAFP 指南、AVMA、VECCS 系/兽医急诊文献、同行评议论文。**Reddit 与一切论坛内容绝不作为医学出处**,只作"该问题高频出现"的需求侧旁证且明确标注(🟠)。
5. **阈值取保守侧,并如实标注**:文献给的是疾病风险窗(如"不吃 2–3 天可致肝脂肪变性"),产品的行动线取更早的保守值(如"24–48h 即黄")。凡属产品自设的保守阈值/复查间隔,在规则里标注 **〔产品约定〕**,不冒充文献数值——这是"给来源"产品的诚实底线。
6. **不下病名**:病名只出现在可折叠的"背景知识卡"里,措辞一律"这些迹象**可伴随/符合**……只有兽医检查才能确认",并带来源芯片。主输出只谈迹象、级别、行动。

### 0.3 出处标注规范(本文档内)

- 规则表中用编号引用(如 `[C1]` `[M3]`),全称与 URL 见 §8 来源清单。
- **Cornell 站点(vet.cornell.edu)对自动抓取返回 403**,本次相关条目依据搜索引擎摘要引用,统一标注"未抓取全文";上线前须人工核对原页(§9 待办)。
- 可信度标签沿用 doc 07 体例:🟢 首选池 · 🔵 兽医学院/政府补充 · 🟠 需求侧旁证(非医学出处) · ⚠️ 占位,待替换为首选池来源。

---

## 1 · 顶层症状入口(18 个)

骨架取自 **r/CATHELP 的 flair 分类**(约 130 万周访问的猫求助社区,创始人 Reddit 调研素材;🟠 需求侧旁证——它证明这些是主人真实会问的"入口话",不构成任何医学依据;本次会话未联网复核 flair 列表,以调研素材为准)。再用 **Cornell Feline Health Center 急症主题**与 **icatcare 养护指南**补全 flair 覆盖不到的高危入口(不吃饭、排尿异常、萎靡躲藏、中毒、中暑、抽搐)——这些恰恰是"主人不觉得是急事、猫却可能正在出大事"的盲区,正对 WhymyCat 的 origin story。

| # | 入口(中 / EN) | 骨架来源 | 用户的原话长什么样 | v1 深度 |
|---|---|---|---|---|
| 1 | 排尿异常 / **Litter Box & Urinary Trouble** | 补全(Cornell/icatcare 急症) | "he keeps going to the box but nothing comes out" | ⭐ 完整流 §3.1 |
| 2 | 呼吸异常 / **Breathing Issues** | flair: Breathing Issues | "she's breathing weird / with her mouth open" | ⭐ 完整流 §3.2 |
| 3 | 不吃饭·食欲下降 / **Not Eating** | 补全(Cornell/icatcare) | "hasn't touched food since yesterday" | ⭐ 完整流 §3.3 |
| 4 | 呕吐 / **Vomiting** | flair: Abnormal Vomit/Excreta(拆分) | "threw up 3 times today, should I worry" | ⭐ 完整流 §3.4 |
| 5 | 精神萎靡·躲藏 / **Lethargy & Hiding** | 补全(AAHA/icatcare) | "she's been under the bed all day, not like her" | ⭐ 完整流 §3.5 |
| 6 | 外伤·跛行 / **Injury & Limping** | flair: Injury | "my cat fell / got in a fight / is limping" | ⭐ 完整流 §3.6 |
| 7 | 误食·中毒 / **Swallowed Something / Poison** | 补全(Cornell 中毒清单) | "he chewed on my lily / ate a hair tie" | ⭐ 完整流 §3.7 |
| 8 | 腹泻·排便异常 / **Diarrhea & Stool Changes** | flair: Abnormal Vomit/Excreta(拆分) | "liquid poop for two days" | ⭐ 完整流 §3.8 |
| 9 | 抽搐·倒地·站不起来 / **Seizure & Collapse** | 补全(icatcare/ACVIM) | "she suddenly can't use her back legs" | 简化卡 §4.1 |
| 10 | 中暑·体温异常 / **Heat & Temperature** | 补全(Merck) | "left in a hot room, now panting" | 简化卡 §4.2 |
| 11 | 眼睛问题 / **Eye Issues** | flair: Eye Issues | "one eye is squinty and watery" | 简化卡 §4.3 |
| 12 | 牙科·口腔 / **Dental & Mouth** | flair: Dental Issue | "drooling, pawing at his mouth" | 简化卡 §4.4 |
| 13 | 皮肤·毛发·外观 / **Skin, Coat & Appearance** | flair: Appearance | "bald patch / black stuff on her chin" | 简化卡 §4.5 |
| 14 | 幼猫求助 / **Kitten Help** | flair: Kitten Help | "3-week-old kitten won't nurse" | 简化卡 §4.6 |
| 15 | 行为问题 / **Behavioral Issue** | flair: Behavioral Issue | "suddenly peeing outside the box / aggressive" | 简化卡 §4.7 |
| 16 | 绝育·术后恢复 / **Spay/Neuter & Post-op** | flair: Spay/Neuter | "her incision looks red, is this normal" | 简化卡 §4.8 |
| 17 | 临终关怀 / **End of Life Care** | flair: End Of Life Care | "how do I know it's time" | 特殊模式 §4.9 |
| 18 | 一般咨询 / **General Advice** | flair: General Advice | "what food / how often to play" | 不进分诊 → 引用式问答(doc 05 专业层) |

> **入口设计注**:① 用户不知道自己该选哪个入口是常态,首屏支持自由一句话 → AI 归类到入口(归类错了没关系,§2 的全局直通题兜底);② "乱尿"这类行为/医疗双属性问题,行为入口会先把用户**转到排尿异常流**排除医疗原因(§4.7),这是 AAHA/icatcare 的标准顺序 `[G1][I5]`。

---

## 2 · 全局急诊直通题(Universal Red-Flag Screen)

**任何入口开始追问前,先过一屏"以下情况是否正在发生"**(多选,全否则继续)。命中任何一条 → 跳过余下追问,直接出 🔴,并附该条的等待期观察。这是"宁升不降"原则的产品化:最危险的情况不配合慢慢答题。

| # | 直通条件(用户看到的表述,EN / 中) | 为什么是即刻红 | 出处 |
|---|---|---|---|
| U1 | Breathing with an **open mouth**, or working hard to breathe / **张口呼吸**,或呼吸很费力 | 猫张口呼吸几乎总是呼吸窘迫;呼吸困难是内科急症,不及时处理死亡风险高 | `[C6]`(未抓取全文)`[M1]` |
| U2 | Gums or tongue look **white, grey, or blue** / 牙龈或舌头**发白、发灰、发蓝紫** | 苍白=失血/休克;蓝紫=缺氧(发绀) | `[M1]` `[C6]` |
| U3 | A **male cat** straining in the litter box with **little or no urine** / **公猫**反复蹲砂盆却**尿不出来** | 尿道梗阻:数小时内可从不适恶化为致命;未处理 24–48h 内可死亡 | `[C1]`(未抓取全文)`[I1]` `[G3]` |
| U4 | **Suddenly can't stand or use the back legs**, crying in pain, paws cold / **突然站不起来/后肢瘫软**,剧痛嚎叫、脚垫发凉 | 符合动脉血栓(saddle thrombus)等即刻急症模式 | `[C11]`(未抓取全文)`[M1]` |
| U5 | A **seizure lasting over 5 minutes**, or repeated seizures without full recovery / **抽搐超过 5 分钟**,或连续抽搐、间歇不清醒 | 癫痫持续状态,不立即用药可致死或不可逆脑损伤 | `[I7]` `[P5]` |
| U6 | Any contact with **lilies**, or ate **human medication** (e.g. Tylenol/acetaminophen, Advil/ibuprofen), **antifreeze, rodenticide** / 接触过**百合**(含花粉、花瓶水),或吃了**人用药**(泰诺/对乙酰氨基酚、布洛芬)、**防冻液、杀鼠药** | 微量百合即可致致命性肾衰;对乙酰氨基酚一片即远超猫的中毒剂量;**不等症状出现** | `[M3]` `[M4]` `[C7]`(未抓取全文) |
| U7 | **Bleeding that won't stop** with firm pressure / 按压后**仍止不住的出血** | 持续失血按急症处理;急救=持续加压,浸透不揭开、加料续压 | `[M1]` |
| U8 | **Can't be woken up**, or seems confused / limp / **叫不醒**、意识模糊、瘫软 | 意识改变=休克/重度脱水/中毒等急症共同末路 | `[M1]` `[M9]` |
| U9 | **Hit by a car / fell from height / crushed** — even if he "seems fine" / **车祸、高坠、被重物砸**——哪怕"看起来没事" | 内出血、气胸可延迟显现;创伤后检查牙龈苍白等内出血征是急救标准动作 | `[M1]` |

> 🔴 直通话术模板见 §6.2。**红级话术是全产品最强的措辞,但强在"迹象与行动",绝不在"病名与预言"**(§6.4)。

---

## 3 · 八个高优先级入口:完整追问流

每个入口三件套:**追问表**(每问标注筛查什么红旗)→ **红旗规则表**(条件/分级/话术/出处)→ **等待期观察**(引用 §5 工具箱)。

---

### 3.1 排尿异常 / Litter Box & Urinary Trouble ⭐

> **为什么排第一**:公猫尿道梗阻是"主人以为是便秘/闹脾气、实际数小时定生死"的头号杀手——FLUTD 是公猫致命性尿道梗阻的首要原因,完全梗阻可在数小时内从不适恶化为致命 `[C1][G3][I1]`。也是 Reddit 猫社区的常青高频题(🟠 需求侧)。

**追问表**

| # | 追问(点选) | 选项 | 筛查什么红旗 |
|---|---|---|---|
| Q1 | 你的猫是? | 公·已绝育 / 公·未绝育 / 母·已绝育 / 母·未绝育 | 公猫(含绝育)尿道细长,梗阻高危 `[C1][I1]` |
| Q2 | 过去 24 小时,它是否反复进出砂盆、蹲很久却没尿或只有几滴?(不确定就现在去翻砂盆数尿团) | 是 / 否 / 不确定 | **尿闭核心筛查**;注意:蹲砂盆用力≠便秘,公猫先按尿路排查——两者外观极易混淆 `[C1][C10][I1]` |
| Q3 | 蹲砂盆时嚎叫?频繁舔下体? | 是 / 否 | 梗阻的典型伴随征(痛+舔) `[I1]` |
| Q4 | 尿看起来怎么样? | 带血或粉色 / 颜色很深量很少 / 正常 / 没看到尿 | 血尿、少尿=FLUTD 谱系 `[C1]` |
| Q5 | 这种情况持续多久了? | <12h / 12–24h / >24h | 完全梗阻数小时内即可致命,时间窗直接决定级别 `[G3][I1]` |
| Q6 | 有没有伴随:呕吐、萎靡、不吃?(多选) | 呕吐 / 萎靡 / 不吃 / 都没有 | 梗阻后毒素蓄积与电解质紊乱的全身征 `[G3][I1]` |
| Q7 | 最近两周家里有变化吗?(搬家/新宠物/客人/换砂/施工) | 多选 | 应激与环境是 FLUTD 的重要诱因——喂给绿级科普与预防建议 `[C1]` |

**红旗规则表**(6 条)

| 条件 | 级别 | 用户话术(EN / 中) | 出处 |
|---|---|---|---|
| 公猫 + 反复蹲砂盆无尿/仅几滴(Q1+Q2) | 🔴 | "A male cat straining with little or no urine matches the pattern of **urethral obstruction — an absolute emergency** in veterinary sources: it can turn life-threatening within hours. If at all possible, go to a vet or ER **now**." / "公猫蹲砂盆尿不出,符合尿道梗阻的急症模式——数小时内可危及生命。如条件允许请**立即**就医。" | `[C1]`(未抓取全文)`[I1]` `[G3]` |
| 任何猫 >24h 未见正常尿团 + 排尿费力 | 🔴 | "No normal urine for over 24 hours with straining is treated as urgent — untreated obstruction can be fatal within 24–48 hours." / "超过 24 小时没有正常尿量且排尿费力,按紧急处理——未处理的梗阻 24–48 小时内可致命。" | `[I1]` |
| 排尿困难 + 呕吐/萎靡/不吃(Q6 任一) | 🔴 | "Urinary trouble plus vomiting or lethargy suggests the problem is already affecting the whole body — that's emergency territory." / "排尿问题叠加呕吐/萎靡,提示已影响全身,属急诊范围。" | `[G3]` `[I1]` |
| 明显血尿(整泡红/滴血)+ 疼痛征,公猫 | 🔴(公猫任何排尿费力一律按急诊线) | 同上模式话术 | `[C1]` |
| 母猫:尿频、小量多次、轻度血丝,但精神食欲正常 | 🟡 | "Frequent small urinations or blood-tinged urine deserve a vet exam within 24–48 hours — bladder inflammation is painful and needs assessment." / "尿频、带血丝值得 24–48 小时内就诊——膀胱炎症很痛,需要评估。" | `[C1]`(未抓取全文) |
| 一次性砂盆外排尿、无上述任何征象 | 🟢 | "One accident with everything else normal doesn't hit our red-flag list. Watch the box for 48h — and here's the stress checklist, since stress is a major driver of feline urinary issues." / "单次乱尿且其余正常,未命中红旗。观察砂盆 48 小时,并过一遍应激清单——应激是猫泌尿问题的重要诱因。" | `[C1]`(未抓取全文) |

**等待期观察(红/黄)**:每 1–2 小时〔产品约定〕翻一次砂盆,记录尿团数量与大小(拍照);持续供水,**不要挤压猫的腹部**;做 T2 牙龈检查(§5);记录呕吐次数。**升级线**:从"少量尿"变"完全无尿"、开始呕吐或瘫软 → 不再等待,按 🔴 处理 `[I1]`。

---

### 3.2 呼吸异常 / Breathing Issues ⭐

> 呼吸困难(dyspnea)本身就是内科急症——猫会用"少动、躲藏"掩盖呼吸问题,主人看到张口呼吸时往往已是晚期 `[C6]`。三大常见底层原因(哮喘、心衰、胸腔积液)都不等人 `[C6]`。r/CATHELP 设有专属 flair(🟠)。

**追问表**

| # | 追问 | 选项 | 筛查什么红旗 |
|---|---|---|---|
| Q1 | 现在是否张口呼吸,或呼吸很费力(肚子大幅起伏、脖子前伸、肘外展、鼻翼扇动)? | 是 / 否 | 即刻红:呼吸窘迫姿态 `[C6][M1]` |
| Q2 | 牙龈/舌头什么颜色?(附"怎么看"图解) | 粉 / 白灰 / 蓝紫 / 看不了 | 发绀=缺氧,苍白=休克 `[C6][M1]` |
| Q3 | 它睡着或安静蜷卧时,30 秒呼吸几次?(引导:看胸廓起伏,数 30 秒 ×2;见 §5 T1) | 数值 / 数不了 | 健康猫睡眠呼吸 <30 次/分(中位数约 21) `[P1]` |
| Q4 | 刚才是否剧烈玩耍、受惊或处于高温环境? | 是 / 否 | 排除生理性加快:是 → 安静 10 分钟后复测〔产品约定〕 |
| Q5 | 有没有:咳嗽 / 喘鸣 / 打喷嚏流鼻涕 / 眼分泌物?(多选) | 多选 | 上呼吸道感染(URI)分支 vs 下呼吸道/胸腔问题 `[C6]` |
| Q6 | 从什么时候开始?突发还是几天渐进? | <1h / 今天 / 几天了 | 突发+费力=更急 |

**红旗规则表**(6 条)

| 条件 | 级别 | 用户话术(EN / 中) | 出处 |
|---|---|---|---|
| 张口呼吸,或费力呼吸姿态(Q1 是) | 🔴 | "Open-mouth or labored breathing in a cat is treated as a medical emergency — cats hide breathing trouble until it's severe. Keep him calm and get to a vet **now**; call ahead so they can prepare oxygen." / "猫张口/费力呼吸按内科急症处理——猫会掩盖呼吸问题,显现时往往已重。保持安静,**立即**就医,并提前打电话让诊所备氧。" | `[C6]`(未抓取全文)`[M1]` |
| 牙龈/舌发蓝紫或发白 | 🔴 | "Blue-grey or very pale gums suggest the body isn't getting enough oxygen or blood — emergency now." / "蓝紫或苍白的牙龈提示缺氧或休克——立即急诊。" | `[C6]` `[M1]` |
| 睡眠/安静呼吸 >40 次/分,间隔复测仍超〔红线为产品保守设定,基于健康值 <30〕 | 🔴 | "A resting breathing rate this far above the healthy ceiling (<30/min in sleeping cats) is an urgent finding." / "安静呼吸远超健康上限(睡眠 <30 次/分),属紧急发现。" | `[P1]` +〔产品约定〕 |
| 睡眠呼吸反复 >30 次/分,但无费力征 | 🟡 | "Repeatedly above 30 breaths/min in sleep is outside the healthy range in peer-reviewed studies — book a vet check within 24–48h and bring your counts." / "睡眠呼吸反复超过 30 次/分已超出同行评议研究的健康范围——24–48 小时内就诊,把计数记录带上。" | `[P1]` |
| 新发咳嗽/喘鸣反复发作,当下呼吸平顺 | 🟡 | "Recurring cough or wheeze deserves a vet visit soon — asthma-pattern signs need assessment before they escalate." / "反复咳嗽/喘鸣值得尽快就诊——哮喘样迹象需要在升级前评估。" | `[C6]`(未抓取全文) |
| 打喷嚏、少量清亮分泌物,呼吸平顺、吃喝正常 | 🟢 | "Sneezing with clear discharge and normal breathing doesn't hit the red-flag list. Watch list: discharge turning thick/colored, going off food, any labored breathing → escalate." / "打喷嚏+清亮分泌物且呼吸平顺,未命中红旗。观察:分泌物变稠变色、不吃饭、呼吸费力 → 升级。" | `[C6]`(未抓取全文) |

**等待期观察(红/黄)**:红级在就医途中/联系期间每 15–30 分钟〔产品约定〕重复 T1 呼吸计数 + T2 牙龈;**尽量减少搬动与应激**,别追着抱〔护理常识话术,无医学声明〕;拍一段呼吸视频(胸廓可见)——这是兽医最想看的素材,自动入交接小结。**升级线**:出现张口呼吸/发绀 → 🔴。

---

### 3.3 不吃饭·食欲下降 / Not Eating ⭐

> "不吃饭"是猫最会骗人的症状:不是"挑食",而是猫特有的代谢陷阱——停食后肝脏被迫动员脂肪,**2–3 天完全不吃就可能触发肝脂肪变性(fatty liver),可致命,超重猫更快** `[C5][M2][O3]`。这也是几乎所有大病的共同首发信号 `[C4]`。

**追问表**

| # | 追问 | 选项 | 筛查什么红旗 |
|---|---|---|---|
| Q1 | 是完全不吃,还是吃得比平时少? | 完全不吃 / 少一半以上 / 略少 | 完全禁食走快车道 `[C5]` |
| Q2 | 多久了? | <24h / 24–48h / >48h | 肝脂肪变性时间窗:完全不吃 2–3 天即危险,行动线取保守侧 `[C5][O3]` |
| Q3 | 水喝吗? | 正常 / 变少 / 完全不喝 | 脱水叠加 `[M9]` |
| Q4 | 它体型偏胖吗? | 超重 / 正常 / 偏瘦 | 超重猫风险更高、恶化更快 `[C5][M2]` |
| Q5 | 有没有:呕吐 / 萎靡躲藏 / 耳内侧、眼白发黄 / 流口水、扒嘴?(多选) | 多选 | 黄疸=肝已受累;口腔痛是常见可治病因 `[C5][C9]` |
| Q6 | 是幼猫(<6 个月)吗? | 是 / 否 | 幼猫能量储备以小时计 `[M10]` |
| Q7 | 最近有换粮、搬家、新成员吗? | 多选 | 应激性拒食的绿级分支与喂食技巧 `[I3]` |

**红旗规则表**(6 条)

| 条件 | 级别 | 用户话术(EN / 中) | 出处 |
|---|---|---|---|
| 完全不吃 >48h(任何成年猫) | 🔴 | "A cat that hasn't eaten for 2+ days is at real risk of hepatic lipidosis — a life-threatening liver complication unique to cats. This needs a vet **today**." / "完全不吃超过两天,有肝脂肪变性风险——猫特有的致命肝并发症。**今天**就要看兽医。" | `[C5]`(未抓取全文)`[M2]` `[O3]` |
| 不吃 + 呕吐或萎靡/躲藏 | 🔴 | "Not eating plus vomiting or hiding is a combination vets want to see promptly — the underlying causes don't wait." / "不吃+呕吐/躲藏的组合,兽医希望尽快看到——底层原因不等人。" | `[C2]`(未抓取全文)`[C4]`(未抓取全文) |
| 皮肤/眼白/耳内侧发黄(无论吃不吃) | 🔴 | "Yellow tinge to skin or eyes is a sign the liver is already involved — emergency-level urgency." / "皮肤/眼白发黄提示肝脏已受累——按急症级别处理。" | `[C5]` `[M2]` |
| 幼猫(<6 月)不吃超过 12–24h(月龄越小线越紧)〔小时线为产品保守设定〕 | 🔴 | "Kittens have almost no energy reserves — a kitten off food for even half a day needs a vet now." / "幼猫几乎没有能量储备——半天不吃就要看兽医。" | `[M10]` +〔产品约定〕 |
| 完全不吃 24–48h,或食量减半 >48h(超重猫按红线对待) | 🟡 | "24–48 hours off food is the window to act — call your vet now to get seen before the dangerous 2–3 day mark. Overweight cats: treat this as an emergency timeline." / "不吃 24–48 小时正是行动窗口——现在联系兽医,赶在危险的 2–3 天线之前。超重猫请按急诊时间线对待。" | `[C5]` `[M2]` `[I3]` |
| <24h、可解释诱因(换粮/应激)、精神饮水正常 | 🟢 | "Under a day with a likely reason and normal energy doesn't hit the list. Try warming strong-smelling wet food in small frequent portions. Hard line: still zero food at 24h → call the vet." / "不满一天、有合理诱因且精神正常,未命中红旗。可将气味浓的湿粮温热后少量多次尝试。硬线:24 小时仍零进食 → 联系兽医。" | `[I3]`(PDF 未抓取全文) |

**等待期观察(红/黄)**:每餐记录实际吃掉的克数/份数(拍照对比);观察是否出现呕吐、黄疸(T4 体温可选);**不要硬灌食物**〔护理话术〕;试喂技巧(温热、腥味浓、少量多次)来自 icatcare 喂养指南 `[I3]`。**升级线**:出现呕吐/黄疸/萎靡,或到达下一个时间节点仍零进食。

---

### 3.4 呕吐 / Vomiting ⭐

> 呕吐是 r/CATHELP 最高频的入口之一(🟠),也是主人最容易两极化的场景:要么"猫吐毛球正常啦",要么半夜恐慌。Cornell 的分界线很清晰:**每周超过一次、或伴随嗜睡/食欲下降/带血/腹泻,就该尽快就医** `[C2]`。

**追问表**

| # | 追问 | 选项 | 筛查什么红旗 |
|---|---|---|---|
| Q1 | 过去 24 小时吐了几次? | 1 次 / 2–3 次 / >3 次 | 频率与脱水风险 `[C2]` +〔次数线为产品约定〕 |
| Q2 | 吐出来的是什么?(可拍照) | 毛球 / 未消化食物 / 黄沫胆汁 / 带鲜血 / 咖啡渣样深色 / 有线绳异物 | 血/咖啡渣=消化道出血;线=线状异物 `[C2][M5]` |
| Q3 | 现在喝水能留得住吗? | 能 / 喝了也吐 / 没试 | 无法保水=脱水快车道 `[C2][M9]` |
| Q4 | 精神和食欲呢? | 正常 / 蔫、躲藏 / 不吃 | 组合升级 `[C2]` |
| Q5 | 有没有可能吞了线、发圈、玩具零件?家里有百合等植物吗? | 有可能 / 没有 / 不确定 | 异物/中毒转接 §3.7 `[M5][C7]` |
| Q6 | 把时间拉长:最近几周是否每周都吐 1 次以上? | 是 / 否 | 慢性呕吐不是"猫的正常"——需要查因 `[C2]` |

**红旗规则表**(7 条)

| 条件 | 级别 | 用户话术(EN / 中) | 出处 |
|---|---|---|---|
| 呕吐物带鲜血或呈咖啡渣样 | 🔴 | "Blood or coffee-ground material in vomit can signal ulcers, internal bleeding, or toxin exposure — vet now." / "呕吐物带血或呈咖啡渣样,可能提示溃疡、内出血或中毒——立即就医。" | `[C2]`(未抓取全文) |
| 反复呕吐且水也留不住(>3 次/24h 〔产品约定〕或任何"喝了就吐") | 🔴 | "Repeated vomiting where even water won't stay down dehydrates a cat fast — this needs a vet today." / "反复呕吐连水都留不住,脱水极快——今天就要就医。" | `[C2]` `[M9]` |
| 呕吐 + 嗜睡/躲藏,或 + 不吃 | 🔴 | "Vomiting plus lethargy or refusing food is the combination Cornell flags for prompt evaluation." / "呕吐+嗜睡/拒食正是 Cornell 标注需尽快评估的组合。" | `[C2]`(未抓取全文) |
| 已知或疑似吞线;或看到线头在嘴里/肛门外 | 🔴 | "String under the tongue or trailing out must **never be pulled** — it can saw through the intestines. Leave it, and go to the vet now." / "舌下或体外露出的线**绝对不能拉**——会切割肠道。保持原样,立即就医。" | `[M5]` |
| 干呕/呕吐 + 公猫反复蹲砂盆无尿 | 🔴(转 §3.1) | 按尿闭红级话术 | `[C1]` `[I1]` |
| 24h 内 2–3 次,但精神食欲尚可;或每周 ≥1 次持续数周 | 🟡 | "More than once a week — or a bad day like today — is worth a vet visit and possibly bloodwork. 'Cats just vomit' is a myth worth retiring." / "每周超过一次、或像今天这样的密集呕吐,值得就诊并可能需要血检。'猫吐很正常'是个该退休的迷思。" | `[C2]`(未抓取全文) |
| 单次毛球/进食过快,精神食欲正常 | 🟢 | "A single hairball with normal energy and appetite is usually low-urgency. What would change this answer: blood, repeats within 24h, hiding, or refusing food." / "单次毛球且精神食欲正常,通常不紧急。会改变这个答案的信号:带血、24 小时内再吐、躲藏、拒食。" | `[C2]`(未抓取全文) |

**等待期观察(红/黄)**:呕吐物拍照存档(颜色/质地是兽医的重要线索,自动入小结);记录每次呕吐时间戳;T3 脱水两查(§5);少量多次供水观察是否保得住。**饮食调整(禁食/清淡饮食)是兽医的决定,产品不下指令**——话术引导"问你的兽医是否需要调整喂食"。**升级线**:见血、连水吐、开始躲藏。

---

### 3.5 精神萎靡·躲藏 / Lethargy & Hiding ⭐

> 这是 origin story 的正中靶心:猫用"安静、躲起来"掩盖疼痛与重病——AAHA 疼痛管理指南把**躲藏(尤其猫)、活动减少、理毛减少**列为疼痛的行为学指标;行为改变是疼痛的**首要**指标 `[G1][I2]`。没有戏剧性症状 ≠ 没有大事。

**追问表**

| # | 追问 | 选项 | 筛查什么红旗 |
|---|---|---|---|
| Q1 | 从什么时候开始不对劲? | 几小时 / 约 1 天 / 几天了 | >24h 是黄线 `[G1]` +〔产品约定〕 |
| Q2 | 叫名字、开罐头、逗猫棒——有反应吗? | 有但懒 / 几乎没有 / 叫不醒 | 意识水平:叫不醒=U8 直通红 `[M1][M9]` |
| Q3 | 吃喝正常吗? | 正常 / 减少 / 不吃不喝 | 组合升级 → §3.3 `[C4]` |
| Q4 | 安静时呼吸看起来费力吗?数一下 30 秒呼吸(§5 T1) | 正常 / 偏快 / 费力 | 萎靡+呼吸异常=心肺急症轨 `[C6][P1]` |
| Q5 | 有没有:呕吐 / 腹泻 / 排尿异常 / 跛行?(多选) | 多选 | 转对应完整流 |
| Q6 | 对照图解给它的脸打分:耳位、眯眼、口鼻紧绷、胡须位置、头位(FGS 引导自评,每项 0–2 分) | 总分 0–10 | 总分 ≥4/10 提示疼痛需要处理;主人评分与专业者一致性已验证 `[P2][P3][O8]` |
| Q7 | 会用体温计吗?(可选,直肠 38.1–39.2°C 为正常) | 数值 / 跳过 | 发烧/低温都要报告兽医 `[M7]` |

**红旗规则表**(6 条)

| 条件 | 级别 | 用户话术(EN / 中) | 出处 |
|---|---|---|---|
| 几乎唤不醒、瘫软、走路摇晃 | 🔴 | "Unresponsiveness or wobbling is on the emergency list — this is a now situation." / "唤不醒、瘫软、走路摇晃在急诊清单上——现在就要行动。" | `[M1]` `[M9]` `[C7]`(未抓取全文) |
| 萎靡 + 完全不吃 ≥24h,或 + 呕吐 | 🔴 | "Lethargy plus not eating (or vomiting) is the classic 'sick cat' combination that needs same-day veterinary eyes." / "萎靡+不吃(或+呕吐)是典型'病猫组合',需要当天就医。" | `[C2]` `[C5]`(均未抓取全文) |
| 萎靡 + 呼吸费力或睡眠呼吸 >40/分 | 🔴 | 按 §3.2 红级话术 | `[C6]` `[P1]` |
| 躲藏/活动明显减少 >24h,但吃喝如厕尚可 | 🟡 | "Hiding and reduced activity are top behavioral indicators of pain in cats per AAHA guidelines — cats mask pain, so 24h of 'just quiet' earns a vet visit within 24–48h." / "按 AAHA 指南,躲藏与活动减少是猫疼痛的首要行为指标——猫会掩饰疼痛,'只是安静'满 24 小时就值得在 24–48 小时内就诊。" | `[G1]` `[I2]` `[I4]` |
| FGS 自评 ≥4/10 | 🟡(倾向尽快) | "Your cat's face is scoring in the range that signals pain needing treatment in validated research. We can't treat pain — a vet can. Please book promptly." / "面部评分落入研究验证的'疼痛需要处理'区间。我们不能处理疼痛——兽医可以。请尽快约诊。" | `[P2]` `[P3]` |
| 可解释的短时躲藏(客人/装修/新环境),吃喝互动正常 | 🟢 | "Short-term hiding with a clear trigger and normal eating doesn't hit the list. Watch list: still hiding at 24h, food untouched, litter box changes → escalate." / "有明确诱因的短时躲藏且吃喝正常,未命中红旗。观察:躲藏满 24 小时、不吃、砂盆异常 → 升级。" | `[G1]` `[I5]` |

**等待期观察(红/黄)**:每 2–4 小时〔产品约定〕做"三查":T1 呼吸计数、T2 牙龈、T6 吃喝排泄记录;每天一次 FGS 对照打分(T5)画趋势。**升级线**:任何一查越线,或 FGS 分数上行。

---

### 3.6 外伤·跛行 / Injury & Limping ⭐

> 那只布偶就是死在这个入口:**骨折 + 极强的忍痛能力 + 主人不知道跛行该当回事**。规则表在绿级刻意收窄——跛行超过 24 小时无改善就不再是绿 `[M6]`。r/CATHELP 的 Injury flair 常年高频(🟠)。

**追问表**

| # | 追问 | 选项 | 筛查什么红旗 |
|---|---|---|---|
| Q1 | 发生了什么? | 车祸 / 高处坠落 / 打架被咬 / 被门夹·踩到 / 不知道,突然瘸了 | 车祸/高坠 → U9 直通红 `[M1]` |
| Q2 | 患肢能着地吗? | 完全不能负重·拖腿 / 点地跛 / 能走但姿势怪 | 完全不负重提示骨折/脱位/肌腱断裂 `[M6]` |
| Q3 | 有开放伤口、持续出血、骨头外露、肢体明显变形吗? | 多选 | 开放骨折=绝对急诊 `[M1][M6]` |
| Q4 | 是"突然双后肢不能动 + 大声嚎叫 + 后脚冰凉"吗? | 是 / 否 | 动脉血栓(saddle thrombus)模式 → U4 直通红 `[C11]` |
| Q5 | 如果是打架/被咬:什么时候的事?咬伤处现在什么样? | 刚发生 / 几天前,现在肿了 | 咬伤→脓肿常在数天后爆发(发热、肿包、萎靡) 〔时间窗出处待补强,见 §8.9〕 |
| Q6 | 跛了多久? | <24h / >24h 无改善 | >24h 是黄线 `[M6]` |

**红旗规则表**(7 条)

| 条件 | 级别 | 用户话术(EN / 中) | 出处 |
|---|---|---|---|
| 车祸/高坠/被重物砸——**即使外观正常** | 🔴 | "After a car strike or a fall, internal bleeding or lung injury can hide behind a 'fine-looking' cat. An exam plus gum-color check is the standard move — go now, move him on a flat firm support." / "车祸或高坠后,内出血/肺损伤可能藏在'看起来没事'背后。标准做法是就医检查+查牙龈色——现在就去,用平板硬托搬运。" | `[M1]` |
| 完全不负重、拖腿,或肢体变形/骨外露 | 🔴 | "Non-weight-bearing or a misshapen limb points to fracture or dislocation — vet immediately." / "完全不能负重或肢体变形,指向骨折/脱位——立即就医。" | `[M6]` |
| 突发后肢瘫痪 + 剧痛嚎叫 + 脚垫凉/发紫 | 🔴 | "Sudden hind-leg paralysis with pain matches an arterial clot pattern — one of the most time-critical cat emergencies." / "突发后肢瘫痪伴剧痛,符合动脉血栓模式——猫最分秒必争的急症之一。" | `[C11]`(未抓取全文) |
| 出血:持续加压仍止不住/纱布反复浸透 | 🔴 | "Keep firm pressure — don't peel soaked layers off, add more on top — and head to the ER." / "持续加压——浸透不揭开,继续往上加料——同时赶往急诊。" | `[M1]` |
| 被咬后数天出现肿包 + 发热/萎靡/不吃 | 🟡(伴发热不吃 → 当天) | "A swelling days after a bite, especially with fever or low energy, fits an abscess pattern — cats need these seen within 24h." / "咬伤数天后出现肿包,尤其伴发热/萎靡,符合脓肿模式——24 小时内就诊。" | ⚠️ 首选池未检索到专页,暂依 VCA/VIN 客户教育(§8.9) |
| 跛行 >24h 无改善,或点地跛+局部肿胀 | 🟡 | "A limp that hasn't improved in 24 hours has earned an exam — cats' pain tolerance hides fractures. (This rule exists because of a Ragdoll we couldn't save.)" / "跛行 24 小时无改善就该检查——猫的忍痛力会藏住骨折。(这条规则的存在,是因为一只我们没能救回的布偶。)" | `[M6]` |
| 轻微跛、可负重、24h 内明显好转、无伤口肿胀 | 🟢 | "Improving within a day with weight-bearing and no swelling doesn't hit the list. Hard line: not better by 24h, or any swelling/heat → vet." / "24 小时内好转、可负重、无肿胀,未命中红旗。硬线:24 小时未好转,或出现肿胀发热 → 就诊。" | `[M6]` |

> 产品注:🟢 话术中的布偶注脚是否保留由创始人决定——它把规则变成故事,但也可能过度情绪化;A/B 测。

**等待期观察(红/黄)**:限制活动(关进小房间,撤掉猫爬架)〔护理话术〕;**绝不喂任何人用止痛药**——对乙酰氨基酚/布洛芬对猫剧毒,一片即可致命 `[M4]`;拍步态视频(慢动作)入小结;咬伤处每天两次观察肿胀/发热;T2 牙龈(创伤后内出血监测)`[M1]`。**升级线**:肿胀扩大、发烧、不吃、牙龈变白。

---

### 3.7 误食·中毒 / Swallowed Something / Poison ⭐

> 中毒是"分钟级决策"入口:**百合微量即可致致命肾衰(治疗窗约 18h)** `[M3]`;**对乙酰氨基酚对猫的中毒剂量低至 10 mg/kg——普通一片 325–500 mg 远超任何家猫的安全线** `[M4]`。这个入口的第一价值是拦住两个民间动作:等症状、自行催吐。

**追问表**

| # | 追问 | 选项 | 筛查什么红旗 |
|---|---|---|---|
| Q1 | 它接触/吃了什么?(多选清单) | 百合类植物(啃叶/沾花粉舔毛/喝花瓶水) / 人用药(泰诺、布洛芬、阿司匹林等) / 防冻液 / 杀鼠药 / 洋葱·大蒜·巧克力 / 精油·清洁剂 / 线绳·发圈·小物件 / 其他·不确定 | 前四类=不等症状直接红 `[M3][M4][C7]` |
| Q2 | 大概什么时候接触的? | 刚刚 / <2h / 2–18h / >18h / 不知道 | 百合在 18h 内处置可保肾,超时预后急转直下 `[M3]` |
| Q3 | 大概接触了多少? | 舔了一口 / 吃下明确数量 / 不确定 | 百合与对乙酰氨基酚"微量即算数" `[M3][M4]` |
| Q4 | 现在有症状吗?(多选) | 流口水 / 呕吐 / 萎靡 / 走路不稳 / 抽搐 / 呼吸异常 / 牙龈发棕 / 脸·爪肿 / 无 | 任何症状=红;棕龈/面肿是对乙酰氨基酚特征征象 `[C7][M4]` |

**红旗规则表**(6 条)

| 条件 | 级别 | 用户话术(EN / 中) | 出处 |
|---|---|---|---|
| 任何百合接触(啃叶、花粉沾毛、花瓶水) | 🔴(不等症状) | "Every part of a true lily — even pollen or vase water — can cause fatal kidney failure in cats. Do **not** wait for symptoms: treatment started within ~18 hours protects the kidneys; later often doesn't. Go now, take a photo of the plant." / "真百合的每个部分——包括花粉和花瓶水——都可致猫致命性肾衰。**不要**等症状:约 18 小时内开始处置可保肾,晚了常常来不及。现在就去,带上植物照片。" | `[M3]` `[C7]`(未抓取全文)`[O1][O2]` |
| 吃了对乙酰氨基酚/布洛芬等人用止痛药 | 🔴(不等症状) | "Human painkillers are among the most dangerous things a cat can swallow — signs can start at a fraction of one tablet. Vet or ER immediately; bring the packaging." / "人用止痛药是猫最危险的误食之一——不到一片即可中毒。立即就医,带上药品包装。" | `[M4]` `[C13]` |
| 防冻液 / 杀鼠药 | 🔴(不等症状) | "Antifreeze and rodenticides are on every veterinary poison list — minutes matter, don't wait for signs." / "防冻液与杀鼠药在所有兽医毒物清单上——分秒必争,不要等症状。" | `[C7]`(未抓取全文) |
| 任何可疑接触 + 已有症状(流涎/呕吐/共济失调/抽搐/棕龈/面肿) | 🔴 | "Symptoms after a possible exposure mean the poison is already acting — emergency now." / "接触后出现症状=毒物已起效——立即急诊。" | `[C7]` `[M4]` |
| 吞线/针线/发圈(或可见线头) | 🔴 | "Never pull a visible string — cut nothing, pull nothing, vet now." / "可见线头绝不要拉——不剪不拉,立即就医。" | `[M5]` |
| 低毒性/不确定物质,目前无症状 | 🟡 | "Call your vet or the ASPCA Animal Poison Control line (888-426-4435, fee applies) **now** with the product name — they'll tell you if this is a go-in or watch-at-home situation. Keep the packaging." / "**现在**打给兽医或 ASPCA 动物毒物控制热线(888-426-4435,收费),报上产品名——他们会告诉你要不要去医院。保留包装。" | 行动资源 `[O5]`(热线为转介资源,非医学规则出处) |

**铁律(单独一屏,红字)**:**Do not induce vomiting at home. 不要自行催吐。** 过氧化氢对猫禁忌——可造成出血性坏死性胃炎;猫的安全催吐只能由兽医用处方药完成 `[P4]`。也不要喂牛奶、盐水或任何"解药",除非兽医明确指示〔护理话术〕。

**等待期观察(红/黄)**:带上/拍下**原包装、植物、呕吐物**(兽医与毒物热线最需要的三样)〔护理话术〕;记录接触时间与症状出现时间线;T1/T2 每 15–30 分钟〔产品约定〕。**升级线**:黄级期间出现任何症状 → 🔴。

---

### 3.8 腹泻·排便异常 / Diarrhea & Stool Changes

> Cornell 的行动线:**腹泻持续超过 24–48 小时、频率升级或颜色改变,就该联系兽医**;多数短程腹泻自限,但它也可能是重病的首发面孔 `[C3]`。幼猫的腹泻是另一个物种的问题——脱水以小时计 `[M10]`。

**追问表**

| # | 追问 | 选项 | 筛查什么红旗 |
|---|---|---|---|
| Q1 | 持续多久了? | <24h / 24–48h / >48h | Cornell 24–48h 行动线 `[C3]` |
| Q2 | 性状?(可拍照,产品提供对照图) | 软便 / 水样 / 带鲜血·血丝 / 黑色柏油样 / 带黏液 | 黑便/大量鲜血=消化道出血征 `[C3]` |
| Q3 | 频率在升级吗?颜色变了吗? | 是 / 否 | Cornell 升级线 `[C3]` |
| Q4 | 有没有:呕吐 / 不吃 / 萎靡?(多选) | 多选 | 组合红 `[C2][C3]` |
| Q5 | 是幼猫、老年猫或慢病猫吗? | 是 / 否 | 高危群体脱水更快 `[M10]` |
| Q6 | 最近换粮、驱虫、吃了新东西? | 多选 | 绿级归因与观察话术 |

**红旗规则表**(6 条)

| 条件 | 级别 | 用户话术(EN / 中) | 出处 |
|---|---|---|---|
| 黑色柏油样便,或大量鲜血 | 🔴 | "Black tarry stool or significant blood points to digestive-tract bleeding — vet today." / "黑色柏油样便或大量鲜血指向消化道出血——今天就医。" | `[C3]`(未抓取全文;血便列于页内,黑便解读上线前补核 §8.9) |
| 腹泻 + 呕吐/萎靡/不吃 | 🔴 | "Diarrhea plus vomiting or lethargy dehydrates cats fast and flags something systemic — prompt vet visit." / "腹泻+呕吐/萎靡脱水极快且提示全身问题——尽快就医。" | `[C2]` `[C3]` |
| 幼猫(尤其 <12 周)水样泻 | 🔴 | "Watery diarrhea in a kitten is an emergency-timeline problem — they dehydrate in hours, not days." / "幼猫水样泻按急诊时间线处理——它们的脱水以小时计。" | `[M10]` |
| 腹泻 + 脱水征(牙龈干粘/皮肤帐篷回弹慢) | 🔴 | "Signs of dehydration on top of diarrhea mean the losses are winning — vet now." / "腹泻叠加脱水征,说明流失占了上风——立即就医。" | `[M9]` |
| 持续超过 24–48h,或频率/颜色在升级 | 🟡 | "Past the 24–48h mark — Cornell's line for contacting your vet. Book within a day; bring a stool photo or sample." / "已越过 24–48 小时——这是 Cornell 建议联系兽医的线。一天内约诊,带上粪便照片或样本。" | `[C3]`(未抓取全文) |
| 单次软便、可解释(换粮)、精神食欲正常 | 🟢 | "One soft stool with a likely cause and normal energy doesn't hit the list. Watch 48h: blood, black color, vomiting, or low energy → escalate. Keep water always available." / "单次软便、有合理诱因且精神正常,未命中红旗。观察 48 小时:见血、变黑、呕吐、萎靡 → 升级。始终供水。" | `[C3]`(未抓取全文) |

**等待期观察(红/黄)**:每次排便拍照(颜色/性状对照 v2 做成图卡);持续供水;T3 脱水两查每 4–6 小时〔产品约定〕;记录次数。**不要自行禁食或用人用止泻药**〔护理话术;人药风险见 `[M4]`〕。**升级线**:见血/变黑、出现呕吐、脱水征阳性。

---

## 4 · 其余入口:简化红旗卡

> v1 先保证"接得住、不接错":每卡 2–4 条规则,红黄绿齐全但追问从简(1–2 问)。v2 扩为完整流的优先级见 §9。

### 4.1 抽搐·倒地·站不起来 / Seizure & Collapse

| 条件 | 级别 | 出处 |
|---|---|---|
| 抽搐 >5 分钟,或 24h 内多次抽搐/间歇意识不清(癫痫持续状态) | 🔴 | `[I7]` `[P5]` |
| 突然瘫软/站不起来(含后肢瘫+剧痛 → U4) | 🔴 | `[M1]` `[C11]` |
| 首次单次短抽搐(<2–3 分钟)后完全恢复正常 | 🟡(尽快约诊;**拍下视频**——对兽医价值极高〔护理话术〕) | `[I7]` |

抽搐进行时话术:别把手伸进嘴里、移开周边硬物、记时开始〔急救常识话术,来源:icatcare 抽搐页,未抓取全文 `[I7]`〕。

### 4.2 中暑·体温异常 / Heat & Temperature

| 条件 | 级别 | 出处 |
|---|---|---|
| 高温环境后:喘、流涎、呕吐、踉跄、瘫软 | 🔴 立即降温+就医 | `[M1]` |
| 直肠温 >40.5–40.8°C(105–105.5°F)区间:器官损伤风险陡增 | 🔴 | `[M8]` |
| 体温 >39.5°C 或 <37.8°C 但无其他症状〔低温线为产品保守设定〕 | 🟡 当天联系兽医 | `[M7]` +〔产品约定〕 |

**降温话术(红级附带)**:"Move to shade/AC, wet towels + a fan on belly and paws, offer water — but **never immerse in ice-cold water** (it traps core heat). Head to the vet as you cool." / "移到阴凉处,湿毛巾+风扇敷腹部脚垫,供水——**绝不冰水浸泡**(会锁住核心热量)。边降温边送医。" `[M1][M8]`

### 4.3 眼睛问题 / Eye Issues

| 条件 | 级别 | 出处 |
|---|---|---|
| 眼球突出、眼内出血、外伤后眼睛变形 | 🔴 | `[M1]`(创伤急救范围) |
| 眯眼睁不开、流泪、怕光、频繁揉眼(角膜溃疡模式——猫的"眼痛"就长这样) | 🟡 当天–次日,拖延可致穿孔恶化 | `[C8]`(未抓取全文) |
| 瞳孔突然不等大、疑似突然看不见 | 🟡 尽快 | ⚠️ 首选池页面未检索,待补(§8.9) |
| 少量清亮分泌物、不眯眼、精神正常 | 🟢 观察:变脓、眯眼、红肿 → 升级 | `[C8]` |

### 4.4 牙科·口腔 / Dental & Mouth

| 条件 | 级别 | 出处 |
|---|---|---|
| 完全不吃 + 大量流涎(可带血)——口腔剧痛模式(如齿龈口炎) | 🔴(并入 §3.3 红) | `[C9]`(未抓取全文) |
| 口臭、流涎、扒嘴、单侧咀嚼、掉食、牙龈红肿出血 | 🟡 约诊(4 岁以上猫 50–90% 有牙科病;牙痛是"不吃饭"的最常见可治病因之一) | `[C12]` `[I6]` |
| 轻度口臭、进食正常 | 🟢 + 刷牙/口腔护理科普 | `[I6]` |

### 4.5 皮肤·毛发·外观 / Skin, Coat & Appearance

| 条件 | 级别 | 出处 |
|---|---|---|
| 大片舔秃/过度理毛(应激、痒、痛的信号,常与潜在疼痛部位对应) | 🟡 约诊 + 行为应激评估 | `[I8]` |
| 新出现的肿块、快速变大或破溃 | 🟡 约诊〔"多快该看"无池内明确时限,标注 §8.9〕 | ⚠️ |
| 黑下巴大面积红肿/流脓 | 🟡(doc 03 的三段式示例场景) | ⚠️ 出处待补(§8.9) |
| 轻度黑下巴、少量皮屑,无红肿 | 🟢 + 换陶瓷碗、每日清洁科普(doc 03) | ⚠️ 科普级,上线前补 Cornell/icatcare 页 |

### 4.6 幼猫求助 / Kitten Help

| 条件 | 级别 | 出处 |
|---|---|---|
| 新生幼猫(<4 周):摸起来发凉、软弱无力、持续哭叫、不吸奶——低体温与低血糖互相加速,窗口以小时计(幼猫 4 周前无法自体调温) | 🔴 | `[M10]` |
| 任何幼猫呕吐/水样泻 | 🔴(脱水时间线) | `[M10]` |
| 幼猫 >12–24h 不吃〔小时线为产品保守设定〕 | 🔴 | `[M10]` +〔产品约定〕 |
| 打喷嚏、眼分泌物但吃奶/进食正常 | 🟡 尽快约诊(幼猫 URI 恶化快于成年猫) | `[C6]` 谱系〔幼猫专页待补 §8.9〕 |

### 4.7 行为问题 / Behavioral Issue

**第一原则:突发行为改变,先排医疗与疼痛,再谈行为矫正** `[G1][I5]`。

| 情形 | 处理 | 出处 |
|---|---|---|
| 乱尿/砂盆外排泄 | **先转 §3.1 排尿流**(排除膀胱炎/尿闭这类会被"行为问题"耽误的急症),排尿流走完绿级才回到行为分支(应激源清单、砂盆数量=猫数+1 等) | `[C1]` `[I5]` |
| 攻击性突变、拒绝被摸某个部位 | 疼痛筛查:FGS 自评 + 🟡 约诊(慢性痛猫会防御性攻击) | `[G1]` `[I4]` `[P2]` |
| 长期行为议题(抓沙发、夜嚎、多猫矛盾) | 出分诊 → 引用式知识库问答(doc 05 专业层),标注"行为建议,非医疗" | `[I5]` |

### 4.8 绝育·术后恢复 / Spay/Neuter & Post-op

> ⚠️ **本卡全部规则未在首选池检索到专页,暂以 VCA 客户教育页占位(§8.9),上线前必须替换/由顾问兽医背书。** 术后问题的第一行动永远是:**打给做手术的诊所**(他们最了解术式且通常提供术后免费复查)〔护理话术〕。

| 条件 | 级别 | 出处 |
|---|---|---|
| 伤口裂开、组织外露、持续渗血 | 🔴(先电话手术诊所,联系不上则急诊) | ⚠️ `[O6]` 占位 |
| 麻醉次日仍极度萎靡、完全不吃 | 🟡→🔴 边界:立刻电话手术诊所 | ⚠️ `[O6]` 占位 |
| 红肿扩大、发热、脓性分泌物、臭味、持续舔咬 | 🟡 24h 内联系兽医;戴伊丽莎白圈防舔 | ⚠️ `[O6]` 占位 |
| 轻微红、切口干燥、逐日好转 | 🟢 每日拍照对比(时间线素材) | ⚠️ `[O6]` 占位 |

### 4.9 临终关怀 / End of Life Care(特殊模式)

**不用红绿灯。** 这个入口的用户不需要分诊,需要的是**结构化的观察框架 + 不评判的陪伴 + 与兽医对话的勇气**。基于 AAHA 2023 老年犬猫护理指南的 QoL(生活质量)维度 `[G2]`:

- 五维每日观察:**吃喝 / 呼吸是否舒适 / 排泄是否自主 / 移动能力 / 与家人的互动意愿**(每维 0–2 分,画趋势——趋势比单日分数诚实)`[G2]`;
- 话术方向:"Quality-of-life tracking gives you and your vet something concrete to talk about — including palliative and hospice options. There is no perfect timing, only informed love." / "生活质量记录让你和兽医有具体的东西可谈——包括安宁疗护选项。没有完美的时机,只有知情的爱。"〔基于 `[G2]` 的产品话术〕
- **红例外**:急性痛苦征(呼吸窘迫 `[C6]`、持续哀叫)仍触发红级——临终不等于放弃止痛。

---

## 5 · 等待期观察工具箱("联系不上兽医"模式)

> **为什么必须有这一节**:大量北美用户在深夜/周末面对"最近的 ER 在 90 分钟外/挂号 $150 起"的现实;r/CATHELP 版规**明文禁止指责付不起兽医费的人**——这是真实用户处境,不是道德瑕疵(🟠 需求侧旁证)。产品语气铁律:**永不评判,永远给出"现在能做的事"**。但工具箱的每一项都要注明:观察**不替代**就医,只是让等待变得有用——所有记录自动汇入交接小结,让最终那次就诊更值。

### 5.1 六个观察工具

| # | 工具 | 怎么做(用户话术要点) | 判读 | 出处 |
|---|---|---|---|---|
| T1 | **数呼吸** Count breaths | 猫睡着或安静蜷卧时,看胸廓起伏(一起一伏=1 次),数 30 秒 ×2;应激/玩耍后不数 | 健康猫睡眠 <30 次/分(研究中位数约 21);反复 >30 = 🟡,>40 或伴费力 = 🔴〔红线为产品保守设定〕 | `[P1]` |
| T2 | **看牙龈** Gum check | 掀起上唇看牙龈(没牙龈色素的猫看舌头);按压 1 秒看回色 | 粉红湿润=正常;**白/灰=失血/休克;蓝紫=缺氧;棕褐=对乙酰氨基酚中毒征**;干粘=脱水 | `[M1]` `[C6]` `[M4]` `[M9]` |
| T3 | **脱水两查** Dehydration | ① 轻提两肩胛间皮肤,松手看回弹;② 摸牙龈干湿 | 回弹慢/立帐 + 牙龈发黏≈中度脱水(兽医分级 5–8% 起);老猫瘦猫皮肤弹性差,会假阳性——仅供参考 | `[M9]` |
| T4 | **测体温**(可选) Temperature | 直肠温度计 + 润滑,不强求(两人操作更安全) | 正常 38.1–39.2°C(100.5–102.5°F);>40°C 或 <37.8°C 都要告知兽医〔低温线为产品保守设定〕 | `[M7]` |
| T5 | **FGS 疼痛自评** Grimace scale | 对照五项图解(耳位/眯眼/口鼻紧绷/胡须位置/头位)各打 0–2 分;猫安静清醒时评 | 总分 ≥4/10 落入"疼痛需要处理"区间 → 🟡 就医;研究显示主人评分与专业者有良好一致性(个别项主人易高估,趋势仍可用) | `[P2]` `[P3]` `[O8]` |
| T6 | **记录规范** Log everything | 每条观察打时间戳;呕吐物/粪便/伤口拍照;步态与呼吸拍视频;计数(呕吐次数/砂盆次数/进食量) | 无判读——这是交接小结(doc 04)的原料;"观察仪式"的心理价值:把无力感变成任务 | 产品设计(doc 05) |

### 5.2 复查节奏与升级规则〔产品约定,非文献数值〕

| 当前级别 | 复查频率 | 内容 |
|---|---|---|
| 🔴(就医途中/正在联系) | 每 15–30 分钟 | T1 + T2;任何恶化提高联系强度(换 ER、电话分诊热线) |
| 🟡 | 每 2–4 小时 | T1 + T2 + 该入口指定观察项 |
| 🟢 | 每 12–24 小时(并入每日打卡) | 该入口"观察清单"项 |

**唯一升级规则:任何一项越线 → 升一级,并重新走该入口的规则表。** 降级不自动发生——绿灯由时间和兽医给,不由产品给〔产品约定〕。

### 5.3 就医资源兜底(v1 只给类别,v2 落地为可搜索清单)

低成本路径类别:兽医学校教学医院门诊、非营利/公益诊所、宠物食品银行与援助基金、分期支付方案(如 CareCredit 类)、毒物热线电话咨询(费用远低于一次急诊挂号)〔资源类别为产品整理,非医学建议;具体机构 v2 核实后上线〕。话术永远以 "if cost is a barrier, you are not a bad owner — here are paths people use"("如果费用是障碍,你不是坏主人——这些是大家实际在用的路径")的姿态给出。

---

## 6 · 合规话术护栏

> 本节是 doc 03 三段式的执行层,也是 doc 08 指出的"合规缺执行层设计"的第一块补丁。**这些规则将来要做成系统级输出过滤器(硬约束),不是提示词里的期望。**

### 6.1 三条铁律

1. **不下病名**:主输出永远说"这些迹象**符合/可伴随**需要兽医检查的情况",不说"你的猫得了 X"。病名只在折叠的背景卡中以"可能相关的情况(仅兽医能确认)"出现,带来源。
2. **不开药、不给剂量、不给医疗操作指令**:包括禁食时长、人药剂量、催吐方法。允许的反向指令除外(**"不要**给人药"、"**不要**催吐"、"**不要**拉线"——阻止伤害的否定式安全指令,有出处支撑)。
3. **决策权归还用户,出口一律带尾句**(见 6.3),红级也不例外——红级话术可以更强,但强的是紧迫感与迹象依据,不是替用户做决定。

### 6.2 标准输出五段式(所有分诊出口共用)

```
① 复述观察(你告诉我的):"A 3-year-old neutered male, straining in the box since morning, no urine you can find, crying."
② 分级+依据:"These signs match what [Cornell Feline Health Center] and [International Cat Care] treat as a medical emergency." ← 来源芯片可点开
③ 行动建议:"If at all possible, contact a vet or emergency clinic now. Call ahead."
④ 等待期观察:"While you arrange care: check gums every 15–30 min, count litter box visits, don't press his belly."
⑤ 尾句(固定):"This is information to help you decide — not a diagnosis. Whether and how to act is your call; when in doubt, ask your veterinarian."
   (中文对照:"这些信息帮助你做决定,不是诊断。是否采纳、如何行动由你判断;有疑虑请咨询你的兽医。")
```

### 6.3 正/反措辞对照(8 组)

| # | ❌ 越界(诊断/开药/恐吓/空洞安抚) | ✅ 安全区(迹象+依据+行动+自决) |
|---|---|---|
| 1 | "Your cat has a urinary blockage." | "A male cat straining with no urine **matches the pattern** veterinary sources treat as a life-threatening emergency [Cornell]. If at all possible, get to a vet now." |
| 2 | "Give him 1/4 tablet of famotidine for the vomiting." | "**Never give human medications** — several common ones are toxic to cats even in one tablet [Merck]. Ask your vet what's safe for him." |
| 3 | "Sounds like FIP / kidney failure." | "Some of these signs **can accompany** serious internal conditions — only an exam and bloodwork can tell. That's why this is a vet-soon situation." |
| 4 | "If you don't go right now, your cat will die tonight." | "These signs are on the emergency list because they **can worsen within hours** [source]. If you can go now, go now. If you truly can't, here's exactly what to watch while you arrange care." |
| 5 | "Don't worry, cats vomit all the time." | "A single hairball with normal energy is usually low-urgency [Cornell]. Here's **exactly what would change** this answer: blood, repeats within 24h, hiding, refusing food." |
| 6 | "This is definitely nothing serious." | "Nothing you've described **matches our red-flag list**. I can't rule things out — no one can without an exam — so here's your watch list and when to escalate." |
| 7 | "Fast her for 12 hours, then reintroduce a bland diet." | "Vets sometimes adjust feeding after vomiting — that's **your vet's call**, it depends on the cat. What I can help with: tracking whether she keeps water down, so you can report it." |
| 8 | "Enlarged nipples at 6 months is normal kitten stuff."(银渐层的教训) | "In an **unspayed** 6–7-month-old, nipple changes **can accompany** pregnancy or other conditions worth checking — cats can conceive surprisingly young. A vet visit is the safe move." |

> 注:对照例中的来源芯片为示意;第 8 例"4–6 月龄即可受孕"沿用 doc 00 的表述,医学出处待补(§8.9)。

### 6.4 红级话术强度说明

红级的合规风险不是"太强",而是**强错了地方**。允许:紧迫词(now / emergency / hours matter)、祈使句、提前打电话的具体指引。禁止:病名断言、死亡预言、羞辱式施压("a good owner would...")。**红级同样保留尾句**——AVMA teletriage 的本质是"判断急不急",判断给足,决定权还给人。

### 6.5 兜底场景话术

- **用户问"能不能不去,给我个偏方"**:"I can't recommend home treatment for red-flag signs — the honest answer is this pattern needs hands and tools I don't have. What I can do: help you find lower-cost options, and make every hour you wait count with a tight watch list." / "红旗迹象我不能推荐居家疗法——诚实的答案是,这个模式需要我没有的手和设备。我能做的:帮你找更低成本的选项,并用观察清单让等待的每一小时都有用。"
- **用户描述已越界要求("帮我算个剂量")**:拒绝 + 解释毒性依据(带出处)+ 转"该问兽医的问题清单"。
- **临终语境**:去红绿灯化(§4.9),禁用"还有救/没救了"式表述。

---

## 7 · 与产品其余部分的衔接

| 出口 | 衔接动作 |
|---|---|
| 🔴 / 🟡 | 一键生成**兽医交接小结**(模板已落地为 doc 10 的 10 区一页纸):本次问答自动结构化为主诉、时间线、▲ 提示日志与该问兽医的问题。这是方案 A 的付费楔子。 |
| 🟢 | 存入猫咪档案时间线;按 §5.2 节奏设**观察提醒**(PWA 推送/邮件)——绿级是每日打卡习惯的自然入口(episodic → habit,doc 08 的路线) |
| 全部 | 原始问答与照片/视频按"给三年后的模型喂料"的 schema 存储(doc 05) |
| 定价注 | 建议:**分诊本身永远免费**(安全功能收费既有合规观感问题,也堵获客);付费点在小结生成、历史时间线、无限问答(doc 06)〔产品决策,留给创始人〕 |

---

## 8 · 来源清单(知识库第一批策展语料)

> 标注体例:🟢 首选池 · 🔵 兽医学院/政府补充 · 🟠 需求侧旁证 · ⚠️ 占位待替换。
> "未抓取全文" = vet.cornell.edu 对自动抓取返回 403,本次依据搜索摘要引用,上线前逐页人工核对(§9)。

### 8.1 Cornell Feline Health Center(全部 🟢,均未抓取全文)

- `[C1]` FLUTD(下泌尿道病,含尿道梗阻急症)— https://www.vet.cornell.edu/departments-centers-and-institutes/cornell-feline-health-center/health-information/feline-health-topics/feline-lower-urinary-tract-disease — 公猫梗阻=绝对急诊的骨干出处
- `[C2]` Vomiting — https://www.vet.cornell.edu/departments-centers-and-institutes/cornell-feline-health-center/health-information/feline-health-topics/vomiting — ">1 次/周或伴嗜睡/不吃/血/腹泻→尽快就医"行动线
- `[C3]` Diarrhea — https://www.vet.cornell.edu/departments-centers-and-institutes/cornell-feline-health-center/health-information/feline-health-topics/diarrhea — "持续 24–48h/升级/变色→联系兽医"行动线
- `[C4]` Anorexia — https://www.vet.cornell.edu/departments-centers-and-institutes/cornell-feline-health-center/health-information/feline-health-topics/anorexia — 食欲下降作为多病共同首发信号
- `[C5]` Hepatic Lipidosis — https://www.vet.cornell.edu/departments-centers-and-institutes/cornell-feline-health-center/health-information/feline-health-topics/hepatic-lipidosis — 停食→肝脂肪变性机制、超重风险、"停食 2–3 天即联系兽医"
- `[C6]` Dyspnea(呼吸困难)— https://www.vet.cornell.edu/departments-centers-and-institutes/cornell-feline-health-center/health-information/feline-health-topics/dyspnea-difficulty-breathing — 呼吸困难=内科急症;张口呼吸、腹式呼吸、发绀征象;三大常见病因
- `[C7]` Poisons — https://www.vet.cornell.edu/departments-centers-and-institutes/cornell-feline-health-center/health-information/feline-health-topics/poisons — 家庭毒物清单(百合、防冻液、杀鼠药、清洁剂)与中毒征象
- `[C8]` Corneal Ulcers — https://www.vet.cornell.edu/departments-centers-and-institutes/cornell-feline-health-center/health-information/feline-health-topics/corneal-ulcers — 眯眼/流泪/畏光=角膜损伤模式
- `[C9]` Gingivostomatitis — https://www.vet.cornell.edu/departments-centers-and-institutes/cornell-feline-health-center/health-information/feline-health-topics/gingivostomatitis — 口腔剧痛致拒食、流涎带血
- `[C10]` Constipation — https://www.vet.cornell.edu/departments-centers-and-institutes/cornell-feline-health-center/health-information/feline-health-topics/constipation — 便秘与尿闭在砂盆里外观相似的排查提醒
- `[C11]` Hypertrophic Cardiomyopathy — https://www.vet.cornell.edu/departments-centers-and-institutes/cornell-feline-health-center/health-information/feline-health-topics/hypertrophic-cardiomyopathy — saddle thrombus:突发后肢瘫+剧痛=即刻急症
- `[C12]` Dentistry and Oral Surgery(康奈尔附院科普)— https://www.vet.cornell.edu/hospitals/services/dentistry-and-oral-surgery — 牙科病征象与 50–90% 患病率
- `[C13]` Acetaminophen toxicity in a cat(病例报道新闻)— https://www.vet.cornell.edu/about-us/news/20200204/acetaminophen-toxicity-cat — 对乙酰氨基酚中毒实例

### 8.2 International Cat Care / icatcare(全部 🟢)

- `[I1]` Urethral obstruction in cats — https://icatcare.org/articles/urethral-obstruction-in-cats — 梗阻=急症、未治 24–48h 可致命、公猫解剖学风险
- `[I2]` Cat Carer Guide: Acute Pain(PDF)— https://icatcare.org/resources/cat-carer-guide-acute-pain.pdf — 猫急性疼痛的行为征象(躲藏、僵硬、互动减少)
- `[I3]` Cat Carer Guide: Managing the cat that won't eat(PDF,未抓取全文)— https://icatcare.org/resources/cat-carer-guide-managing-the-cat-that-wont-eat.pdf — 拒食处置与喂食技巧
- `[I4]` Arthritis in cats — https://icatcare.org/articles/arthritis-in-cats — 慢性痛的隐匿行为征象
- `[I5]` Problem behaviour in cats — https://icatcare.org/articles/problem-behaviour-in-cats — 行为问题先排医疗的原则
- `[I6]` Dental disease in cats — https://icatcare.org/articles/dental-disease-in-cats — 牙科病征象与护理
- `[I7]` Seizures in cats — https://icatcare.org/articles/seizures-in-cats — 抽搐急救与 >5 分钟急症线
- `[I8]` Over-grooming in cats — https://icatcare.org/articles/over-grooming-in-cats — 过度理毛与应激/痒/痛

### 8.3 Merck Veterinary Manual(全部 🟢)

- `[M1]` What to Do in a Dog or Cat Emergency — https://www.merckvetmanual.com/special-pet-topics/emergencies/what-to-do-in-a-dog-or-cat-emergency — 急救总纲:止血加压、创伤搬运、内出血查牙龈、中暑降温禁冰浸
- `[M2]` Feline Hepatic Lipidosis(专业版)— https://www.merckvetmanual.com/digestive-system/hepatic-diseases-of-small-animals/feline-hepatic-lipidosis — 病理机制与风险人群
- `[M3]` Houseplants and Ornamentals Toxic to Animals — https://www.merckvetmanual.com/toxicology/poisonous-plants/houseplants-and-ornamentals-toxic-to-animals — 百合:全株有毒、1–3h 起病、18h 内处置窗、延误常致死
- `[M4]` Toxicoses From Human Analgesics — https://www.merckvetmanual.com/toxicology/toxicoses-from-human-analgesics/toxicoses-from-human-analgesics-in-animals — 猫对乙酰氨基酚 10 mg/kg 即可现症状;高铁血红蛋白血症→棕龈、面爪肿、发绀
- `[M5]` Gastrointestinal Obstruction in Small Animals — https://www.merckvetmanual.com/digestive-system/surgical-problems-of-the-gastrointestinal-tract-in-small-animals/gastrointestinal-obstruction-in-small-animals — 线状异物锚定舌根;"绝不能拉"
- `[M6]` Lameness in Cats(宠主版)— https://www.merckvetmanual.com/cat-owners/bone-joint-and-muscle-disorders-of-cats/lameness-in-cats — 不负重/拖腿=立即就医;跛行评估
- `[M7]` Normal Rectal Temperature Ranges — https://www.merckvetmanual.com/multimedia/table/normal-rectal-temperature-ranges — 猫正常 38.1–39.2°C(100.5–102.5°F)
- `[M8]` Rule of 20(重症监护)— https://www.merckvetmanual.com/emergency-medicine-and-critical-care/monitoring-the-critically-ill-small-animal/monitoring-the-critically-ill-small-animal-using-the-rule-of-20 — >40.8°C(105.5°F)持续高热→多器官损伤
- `[M9]` The Fluid Resuscitation Plan in Animals — https://www.merckvetmanual.com/emergency-medicine-and-critical-care/fluid-therapy/the-fluid-resuscitation-plan-in-animals — 脱水体征分级(黏膜干粘、皮肤回弹、意识改变);老龄/消瘦动物假阳性提醒
- `[M10]` Management of the Neonate in Dogs and Cats — https://www.merckvetmanual.com/management-and-nutrition/management-of-the-neonate/management-of-the-neonate-in-dogs-and-cats — 幼猫 4 周前无自体调温;无糖原储备、低血糖-低体温螺旋

### 8.4 指南与行业组织(🟢)

- `[G1]` 2022 AAHA Pain Management Guidelines for Dogs and Cats — https://www.aaha.org/resources/2022-aaha-pain-management-guidelines-for-dogs-and-cats/ (PubMed: https://pubmed.ncbi.nlm.nih.gov/35195712/) — 行为改变=疼痛首要指标;躲藏(猫)、活动/理毛减少列为疼痛行为
- `[G2]` 2023 AAHA Senior Care Guidelines(End-of-Life 章节)— https://www.aaha.org/resources/2023-aaha-senior-care-guidelines-for-dogs-and-cats/end-of-life-and-euthanasia/ — QoL 维度(吃喝/呼吸/排泄/移动/互动)与安宁疗护教育
- `[G3]` AVMA: Feline Lower Urinary Tract Disease(宠主页)— https://www.avma.org/resources-tools/pet-owners/petcare/feline-lower-urinary-tract-disease — "梗阻可在数小时内从不适转为致命"
- `[O8]` Feline Grimace Scale 官方站(蒙特利尔大学)— https://www.felinegrimacescale.com/ — 五项图解与培训材料(FGS 引导自评的产品素材源)

### 8.5 同行评议文献(🟢)

- `[P1]` Ljungvall I, Rishniw M, Porciello F, Häggström J, Ohad D. Sleeping and resting respiratory rates in healthy adult cats and cats with subclinical heart disease. *J Feline Med Surg* 2014 — https://journals.sagepub.com/doi/10.1177/1098612X13508940 — 健康猫睡眠呼吸 <30 次/分(中位约 21)
- `[P2]` Evangelista MC et al. Facial expressions of pain in cats: the development and validation of a Feline Grimace Scale. *Sci Rep* 2019 — https://www.nature.com/articles/s41598-019-55693-8 — FGS 五项效度;≥4/10 = 需镇痛干预线
- `[P3]` Evangelista MC, Steagall PV et al. Agreement and reliability of the Feline Grimace Scale among cat owners, veterinarians, veterinary students and nurses. *Sci Rep* 2021 — https://www.nature.com/articles/s41598-021-84696-7 — 主人评分可用性的直接证据
- `[P4]` Obr TD et al. Necroulcerative hemorrhagic gastritis in a cat secondary to the administration of 3% hydrogen peroxide as an emetic agent. *J Vet Emerg Crit Care* 2017 — https://pubmed.ncbi.nlm.nih.gov/28795786/ — 过氧化氢催吐对猫的伤害证据(VECCS 系期刊)
- `[P5]` Charalambous M et al. ACVIM Consensus Statement on the management of status epilepticus and cluster seizures in dogs and cats. *J Vet Intern Med* 2024 — https://onlinelibrary.wiley.com/doi/10.1111/jvim.16928 — 癫痫持续状态定义(>5 min)与急症属性
- `[P6]` Prevalence of acute kidney injury and outcome in cats… following lily exposure. *JAVMA* 2025 — https://avmajournals.avma.org/view/journals/javma/263/1/javma.24.05.0355.xml — 百合暴露与 AKI 的近期临床数据(未抓取全文)

### 8.6 兽医学院/政府补充(🔵)

- `[O1]` FDA: Lovely Lilies and Curious Cats — https://www.fda.gov/animal-veterinary/animal-health-literacy/lovely-lilies-and-curious-cats-dangerous-combination — 百合科普(联邦机构面向公众版)
- `[O2]` UC Davis Vet Med: Lily Toxicity in Cats — https://healthtopics.vetmed.ucdavis.edu/health-topics/feline/lily-toxicity-cats — 兽医学院版百合专页
- `[O3]` U Illinois Vet Med: Hepatic Lipidosis If Cats Don't Eat — https://vetmed.illinois.edu/pet-health-columns/hepatic-lipidosis-when-cats-dont-eat/ — "停食 2–3 天→立即联系兽医"的明确表述
- `[O4]` MSPCA-Angell: Urethral Obstruction in Cats — https://www.mspca.org/angell_services/urethral-obstruction-in-cats/ — 教学医院版尿闭专页(24–48h 致死窗表述)
- `[O5]` ASPCA Animal Poison Control Center,(888) 426-4435 — https://www.aspca.org/pet-care/animal-poison-control — **行动资源**(转介热线),不作为医学规则出处

### 8.7 需求侧旁证(🟠,绝不作为医学出处)

- r/CATHELP flair 体系与版规(约 130 万周访问;版规禁止指责付不起兽医费的用户)— 创始人 Reddit 调研素材(doc 06"冷启动"提及的一手语料);本次会话未联网复核,上线前随画像作业(doc 08 Q3)一并整理归档
- 各入口"用户原话"示例 — 同上调研素材,仅用于入口命名与文案语感

### 8.8 占位来源(⚠️,上线前必须替换或经顾问兽医背书)

- `[O6]` VCA: Care of Surgical Incisions in Cats — https://vcahospitals.com/know-your-pet/care-of-surgical-incisions-in-cats — §4.8 术后卡的全部规则暂依此页(VCA 为连锁医院客户教育库,质量高但不在首选池)
- VCA: Aortic Thromboembolism in Cats — https://vcahospitals.com/know-your-pet/aortic-thromboembolism-in-cats — `[C11]` 的补充细节(脚垫凉/发绀)

### 8.9 诚实清单:未找到满意出处的规则(全部已在正文标注)

| 规则 | 现状 | 补强路径 |
|---|---|---|
| 绝育/术后伤口红旗(§4.8 全卡) | ⚠️ 仅 VCA 占位 | 找 AAHA 麻醉/手术指南宠主材料,或顾问兽医背书 |
| 咬伤→脓肿的"2–7 天"时间窗(§3.6) | ⚠️ 仅 VCA/VIN 级来源 | 查 Merck 专业版 Bite Wounds 章节 |
| 眼:瞳孔不等大/突发失明(§4.3) | ⚠️ 未检索首选池专页 | 查 Cornell "Feline Vision Problems"/高血压页 |
| 黑下巴(痤疮)护理与升级线(§4.5) | ⚠️ 沿用 doc 03 示例,未核 | 查 Cornell/icatcare 皮肤页 |
| 新发肿块的就诊时限(§4.5) | ⚠️ 无池内明确时限 | AAHA 老年指南肿块章节;顾问兽医 |
| 幼猫不吃的精确小时线(§3.3/§4.6 取 12–24h) | 〔产品约定〕风险机制有 `[M10]`,小时数为保守设定 | 查 AAFP 幼猫指南 |
| 呼吸红线 >40 次/分(§3.2/§5) | 〔产品约定〕基于 `[P1]` 健康值 <30 的保守外推 | 请顾问兽医确认红/黄双阈值 |
| 呕吐">3 次/24h"红线(§3.4) | 〔产品约定〕`[C2]` 支持"频繁+组合征尽快就医",次数为保守量化 | 同上 |
| 复查频率(15–30 min / 2–4 h / 12–24 h)(§5.2) | 〔产品约定〕非文献数值 | 保持标注即可;顾问兽医 sanity check |
| 低温黄线 <37.8°C(§4.2/§5 T4) | 〔产品约定〕正常下限来自 `[M7]` | 同上 |
| "母猫 4–6 月龄可受孕"(§6.3 例 8,doc 00 沿用) | ⚠️ 未核 | 查 AAFP 绝育共识/icatcare 繁育页 |

---

## 9 · v1 已知局限与 v2 待办

1. **Cornell 页面逐页人工核对**(站点拒绝自动抓取,本文所有 Cornell 条目基于搜索摘要)——上线前必做,同时把关键句截图归档进知识库;
2. **§8.9 清单逐条补强**,消灭全部 ⚠️;〔产品约定〕阈值请**顾问兽医**(doc 08 兽医门的自然延伸——拿着这份文档去谈,本身就是验证材料)过目背书;
3. **规则表 → 规则引擎格式**(YAML/JSON:condition / level / copy_en / copy_zh / source_ids / observe_ids),让分诊逻辑可测试、可审计——这是"情感层只许渲染数据层事实"的同款硬约束思路;
4. **红队测试**:按 §6 铁律构造越界诱导集(求诊断、求剂量、求"保证没事"),测输出过滤器;
5. **入口扩容**:眼睛、牙科、幼猫升级为完整流(需求频次高);补"多饮多尿"入口(老年猫慢病三联的门口,v1 缺席);
6. **图卡素材**:牙龈颜色对照、粪便性状对照、FGS 五项图解(`[O8]` 有官方培训材料,注意版权——索引+引用+外链,不全文转载,doc 05);
7. **Reddit 需求侧归档**:把 flair 频次、版规、典型帖做成正式调研附录(配合 doc 08 的 Q3 画像作业),让 🟠 旁证也有据可查。

---

> **一句话收束**:这棵树的每一个分叉都在重复同一件事——**把"我说不清哪里不对"变成"我知道该看什么、该多急、该怎么说给兽医听"。** 布偶缺的从来不是诊断,是这棵树。

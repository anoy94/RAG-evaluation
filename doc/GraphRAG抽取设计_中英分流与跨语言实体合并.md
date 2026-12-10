# GraphRAG 中英文实体、关系抽取与跨语言合并设计

**适用范围**　从中文、英文及中英混排文档中提取带方向和来源的事实，交付给实体检索、图投影和多级分区。沿用 `Mention → Entity`、`SourceAssertion → Statement → ProjectionEdge` 与不可变证据坐标。新增部分集中在语言路由、端点角色填充、身份裁决和质量监测。[已有数据模型与关系注册表](RAG优化设计_实体关系图构建与应用详细设计.md)

工作机报告英文抽取后有百分之七十几的实体孤立。当前仓库没有那次运行的快照、日志、人工标注或生产抽取代码。先绑定统计口径，再将该数字作为旧版基线。实施顺序为 **复现失点 → 双语关系规则 → 跨语言身份链接 → 同一语料影子回放**。真实孤立实体同样有保留和检索价值。

## 1. 先查英文关系丢在哪一步

在同一版本、租户、权限和时间范围导出三张表：提及及链接结果、候选断言及拒绝原因、发布的实体及投影边。实体的语言由可见的来源提及派生。用 `EN-only / ZH-only / both / undetermined` 互斥桶统计实体，另按**谓词所在证据分句的语言**报告抽取表现。一个实体同时有中英文提及时只在 `both` 桶计一次。混合/不确定语言、解析器失败和 OCR 噪声应单列。

**语义孤立率**取当前桶中无有效实体邻居的已发布实体数，除以该桶已发布实体总数。度数计算遍历当前授权范围内的其他桶，按不同邻居 ID 去重，忽略方向和自环。默认只用已接受、满足当前正向事实投影条件的实体间断言；文档包含、提及、别名、社区归属、数值属性和共现不贡献度数。另报“有任意已验语义断言”的覆盖率，以识别只有否定、条件或属性的实体。分母为零记 `N/A`；界面未绘制和只计算英文诱导子图的结果另列。

| 诊断位置 | 同一批来源留下的记录 | 异常形态与修复入口 |
| --- | --- | --- |
| 文本与窗口 | 正文/导航/表格占比，有可对齐证据的句数，按语种和格式切片 | 菜单产生大量名词、PDF 断行拆开谓词、关系跨窗口，查块角色、断句和原文映射 |
| 端点提及 | 金标端点被召回数量、跨度、类型、局部 ID | `Order Service` 只识别到 `Order`，普通名词泛化成实体。识别出谓词也无法恢复正确端点 |
| 谓词及角色 | 触发器命中数、双角色齐备数、无注册谓词候选；按 `rule_id / predicate / voice` 分桶 | 英文触发为零优先查词族；触发多、角色不齐则查被动、介词、关系从句、表头和并列 |
| 链接与验证 | 局部端点对、全局解析结果、`unknown_predicate / missing_endpoint / ambiguous_link / type_mismatch / span_mismatch / unsupported` 首失原因 | 核对大小写、括注、版本和实体 ID；未决链接保留句子和候选 |
| 发布与显示 | 支持断言、唯一有向事实、派生边各自的量；列出已接受而无有效投影的原因 | 过滤策略、不同快照、自环和别名错并会制造表观孤点。用稳定实体 ID 到事实表回查 |

句、提及、候选断言和唯一邻居是不同计数单位。对人工标出的关系用同一 `gold_id` 回放“双方提及命中 → 谓词与方向命中 → 身份链接 → 证据通过 → 发布”，统计可加总的**首失阶段**。给一次回放注入正确局部端点，另一次只纠正全局链接，比较各追回多少。抽查系统零候选的段落，以估计触发器本身的漏召回。

Microsoft GraphRAG 标准提示要求从已提取实体中寻找有明确关联的实体对；所核验版本按 `title,type` 归组实体，检查关系两端名称都存在。若工作机也按名称连接，应优先审计这一步的前后差值。本方案用局部提及 ID 贯穿关系抽取，再映射全局 ID。其 FastGraphRAG 快速模式将关系定义为同一文本单元内的共现，本项目仅将这种信号用于召回待读原文。[标准提示](https://github.com/microsoft/graphrag/blob/51363e0f7f32c0ae74d2c0e3d84f40c08676541d/packages/graphrag/graphrag/prompts/index/extract_graph.py) · [聚合及调用](https://github.com/microsoft/graphrag/blob/51363e0f7f32c0ae74d2c0e3d84f40c08676541d/packages/graphrag/graphrag/index/operations/extract_graph/extract_graph.py#L71) · [端点过滤](https://github.com/microsoft/graphrag/blob/51363e0f7f32c0ae74d2c0e3d84f40c08676541d/packages/graphrag/graphrag/index/operations/extract_graph/utils.py#L13) · [索引方法](https://microsoft.github.io/graphrag/index/methods/)

## 2. 按证据的语言分流，共用事实词表

1. **先按结构切块。** 保存不可变 Markdown 和 `[start,end)` Unicode 码点坐标。给 NLP 的可见文本视图保留链接显示名、跳过 URL、图片路径及导航；表格保留单元格、行头、列头和标题的原始坐标。PDF 去连字符、繁简映射和英文词形还原只发生在分析视图，每个 token 能指回原文一个或多个 span。
2. **按句或分句识别语法语言。** 文档语言作先验。判断时先遮盖 URL、代码、版本、型号和已知括注名称，综合功能词、谓词结构和语言识别分数，分别记录句法与提及语言。“OMS 由 Platform Team 维护”走中文语法，“OMS is maintained by 平台组”走英文语法。双语平行段落分别处理。短标题、单行型号及代码标 `und`，走结构/字典分支。不确定且有关系线索时两路发候选，按原文证据和角色去重。
3. **两套规则包，共用注册表。** 规则至少含 `rule_id, version, lang, block_role, trigger_lemmas, role_pattern, subject_types, object_types, predicate_id, qualifiers, positive_tests, negative_tests`。每次命中输出局部端点 ID、触发词和证据 span。词法、依存和模型补抽都写同一种候选，按语种/关系族/来源校准阈值。
4. **预算内升级。** 可信 ID/别名和句法规则先行。若有合理端点但规则未覆盖谓词、出现明确跨句指代、可解释表格或未注册领域关系，触发一次受限模型补抽。提供当前语言的带方向正反例、类型签名、局部可选端点及原文，允许输出空或 `unmapped`。抽查未触发句验证门控召回；超预算排队时记录原因。

Stanza 的依存处理器输出词的 `head` 和 `deprel`，可用作可替换的语言解析层。语言包、树库、分词/标签版本入 manifest；若用 spaCy 等其他标签体系，先映射到本项目的施事、受事和目标，再用本地金标验证。[Stanza 依存处理器](https://stanfordnlp.github.io/stanza/depparse.html) · [spaCy 依存匹配](https://spacy.io/usage/rule-based-matching#dependencymatcher)

## 3. 中文规则包

优先召回可信标识符、已审业务名及同文括注，再调用领域词典/中文 NER 和受约束名词短语。支持无空格边界和嵌套名词。“华东平台的订单服务”分出组织、服务及修饰语，隶属关系另验。“库存服务（INV）”保留两个 span。“系统”“方案”“服务”等普通词作角色占位，只有标题或指代能唯一落到实体时才填入断言。

下表中 A、B、T、C、S 均为原文提及，主客体类型服从关系注册表。每条规则先处理否定、情态、条件、引文及版本。

| 规则 | 原文与规范输出 | 约束与反例 |
| --- | --- | --- |
| ZH-DEP 依赖 | “A 在生产环境依赖 B” → `A DEPENDS_ON B`，环境=生产；“A、C 均依赖 B”分别出两条 | “A 与 B 分别依赖 C、D”仅在唯一配对时出 A→C、B→D；“不再依赖”保留否定/状态变化 |
| ZH-OWN 维护 | “T 负责维护 A”“A 由 T 维护” → `A MAINTAINED_BY T` | “A 已被维护”缺施事；“T 负责评审 A 的维护计划”“由 T 建议维护 A”缺维护方事实 |
| ZH-PART 组成 | “系统 S 由组件 C 组成”“C 是 S 的组成部分” → `C PART_OF S`，多个组件逐一定位 | “由 T 维护”不可复用“由…组成”的角色；“S 可能包含 C”保留情态 |
| ZH-RESULT 把字结果 | “T 已把组件 C 并入系统 S”按“并入”结果角色出 `C PART_OF S`，有效时间按来源 | “计划把 C 并入 S”只出计划，“把 C 和 S 列入清单”无组成事实。把字仅标角色 |
| ZH-STD 规范 | “服务 A 实现规范 B 的第 4 条” → `A IMPLEMENTS B`，范围=条款 4；“规范 B 适用于流程 P”可按注册表出 `B GOVERNS P` | “参考 B”“拟按 B 改造”不可填为已完整实现；“见 B”须有可识别的引用主体才出 `CITES` |
| ZH-TOPIC 主题省略 | “订单服务 A 部署在…；由 T 维护。”同段连续、仅 A 兼容时出 `A MAINTAINED_BY T`，绑定两处证据 | 中间另引入同类型服务、转入引文、切换标题/范围时留 `ambiguous_antecedent` 并列出候选 |

中文 UD 中，短被动的“被”可标 `aux:pass` 且没有显式施事，长被动可出现 `obl:agent`；把/將前置受事可标 `obl:patient`。这些是标注约定，实施时验证所选解析模型的实际输出，另配词序模板回退。[中文被动](https://universaldependencies.org/zh/dep/aux-pass.html) · [中文把字受事](https://universaldependencies.org/zh/dep/obl-patient.html)

## 4. 英文规则包

先用标识符及领域词典保护 `SP 800-207`、带连字符的产品名、大小写敏感符号和多词术语，再做英文分句、词形还原、NER 和依存短语。`Order Service` 按完整多词提及召回。句首大写、全大写和每个 noun chunk 各自只提供线索；普通名词 `service/team/model` 默认作角色或属性。行业规范、产品、私有系统须用词典和原文补充通用 NER 的盲区。

| 规则 | 英文原文与规范输出 | 特殊情况 |
| --- | --- | --- |
| EN-ACT 主动/介词 | “A **relies on** B”“A **depends on** B” → `A DEPENDS_ON B`；“Team T **maintains** A” → `A MAINTAINED_BY T` | 按 lemma 与补语介词定角色；`uses/calls` 须分别释义；“A depends on **whether** …”的从句不可自动实体化 |
| EN-PASS 被动/过去分词 | “A **is maintained by** T”及“A, **maintained by** T, …” → `A MAINTAINED_BY T` | 受事作该业务边主体；`by July` 是时间，`by using B` 是方法；缺施事保留未决。`developed by` 需单独开发关系 |
| EN-NOM 名词化/所有格 | “the **dependence of A on B**”“A's **dependence on B**” → `A DEPENDS_ON B` | “the **proposed** dependence …”保留建议；“maintenance of A”缺维护方；“A's API”单凭所有格不可判为 `PROVIDES` |
| EN-REL 从句/并列 | “Service A, **which implements** S, …” → `A IMPLEMENTS S`；“A and B **each implement** S”分两条 | 关系代词回连唯一先行词；并列谓词分别判边；`respectively` 且等长时按位置配对，避免笛卡尔积 |
| EN-PART 组成逆序 | “System S **consists of** components C and D” → `C PART_OF S, D PART_OF S`；“C is a component of S”同向 | “S is compatible with C”不构成组成；`includes` 遇到示例清单、成员或指标时按类型及上下文区分 |
| EN-X 跨句和模态 | “Acme operates Order Service. **This service is maintained by Platform Team.**”唯一兼容服务时，两 span 支持 `Order Service MAINTAINED_BY Platform Team` | “It **may** depend on B”“A **does not** depend on B”“If A depends on B …”分别保留可能、否定、条件；`it` 有多个兼容先行词时待复核 |
| TAB-OWNER 英中表格 | 表头 `Service / Maintenance team` 或“服务 / 维护团队”，同一行 A、T → `A MAINTAINED_BY T`，绑定表头及两个单元 | `Owner` 可表示产权、文档责任或维护，须先消歧。仅同一行、重复表头不能生成事实 |

英文 UD 的被动句中，`nsubj:pass` 标受事主语，`obl:agent` 可标由 `by` 引入的施事；语言主语需经谓词角色映射后决定规范边向。DocRED 的文档级任务包含需要多句联合证据的关系。首版可从同段当前句加前后各一句开始，有明确标题/指代线索再有界扩窗，跨标题须显式引用，窗口用本地语料调优。[英文被动主语](https://universaldependencies.org/en/dep/nsubj-pass.html) · [英文被动施事](https://universaldependencies.org/en/dep/obl-agent.html) · [DocRED 原论文](https://aclanthology.org/P19-1074/)

**可复核英文实例。** 本地 WildGraphBench 三分卷的 `WildGraphBench-main/corpus/technology/Steam(service)/Steam(service).txt`，UTF‑8 解码后原始 Markdown 的 `[21304,21530)` 句段中含 `service and storefront developed by [Valve]`，`developed by` 从码点 21440 开始，前半句明确写有 **Steam**。候选方向是 `Steam DEVELOPED_BY Valve`。按当前示例注册表应进入 `unmapped_predicate`；审批类型签名和方向后才出正式边。错映为 `MAINTAINED_BY` 会虚增关系。页首的 `Jump to content`、导航和语言清单适合作为“英文名词、无业务断言”的负例。原始 Markdown 偏移与清洗后的可见文本需要映射；这里记录的是前者。归档问答及其辅助的 `valid_triples.jsonl` 含 sentence、statement 和 citation 等字段，类型化关系评估仍须人工标出主客体、方向和证据。该实例不用于推断工作机的数据来源。[本地归档第一分卷](../data/WildGraphBench/WildGraphBench-main.zip.001)

## 5. 混合语言的身份裁决

“订单服务（Order Service，OMS）依赖 Inventory Service”和“Order Service depends on 库存服务”各自在原语上生成带证据的断言。若双方端点链接到同一对稳定实体 ID，且极性、时间、条件等相同，可共享同一 `Statement`；两份 `SourceAssertion` 各自保留。翻译/转载副本归入同一 `source_family_id`，避免累计独立支持。机器翻译只提供候选或审阅辅助，事实引文回指原语。

| 信号 | 作用域 | 决策 |
| --- | --- | --- |
| 两个名称对应同一可信目录唯一键、类型及版本兼容 | 同租户、同目录命名空间及有效期 | 自动链接同一 `entity_id`，保留不同语言的提及和别名 |
| 原文显式定义“库存服务（Inventory Service，INV）”或“Inventory Service (INV)” | 当前文档或章节内，重新定义时关闭旧区间 | 两种写法先归为同一**局部指称**；有可信全局 ID 才据此链接。升级为全局别名需注册记录、独立复核或已校准的跨文支持 |
| 汉英译名相近且上下文中接口、域或主管方一致 | 同可见业务空间内召回 top‑k，重排对比原文 | 词形、译名、上下文向量用于候选；类型兼容为前置条件。自动链接需满足校准后的同一性阈值及第一/二名差距；有矛盾或无校准时复核 |
| `OMS` 同时对应 Order Management System 和 Operations Monitoring Service | 文档内定义区间、项目、租户和身份版本 | 已知不同唯一键、互斥类型/版本直接阻断；没有唯一胜者则留 `unresolved`。允许原文检索 |
| “平台”和“平台组件”、产品家族和特定版本、品牌与运营公司 | 身份类型、版本粒度及来源 | 属于不同建模层次时保留独立 ID。“推出产品”“part of”之类关系不能直接作为同一性证据 |

候选按可信 ID、表面/翻译别名、多语言上下文三路取并集。启动配置每路最多 20 个，加 `NIL`（目录外对象）选项，按人工跨语对的 `Recall@k` 调预算。普通词可生成词形和折叠大小写检索键，产品代号按原始大小写复核。繁简、全半角、标点及空白只生成带版本检索键，不无条件删除名称中的数字、边界和版本后缀。邻接特征仅使用已经独立验证的关系，避免用待判别的边循环“证明”身份。mGENRE 研究了语言相关提及向既有多语知识库的链接，可参考其结合候选名称与上下文的思路；私有产品、内部项目仍需企业目录、作用域和库外出口。[mGENRE 原论文](https://aclanthology.org/2022.tacl-1.16/)

**阈值与决策顺序。** 冲突检查先于评分；确定性键命中后直接链接。其余候选以“类型兼容、同命名空间、名称关系、独立上下文一致及矛盾”作为可审计特征；同租户且候选召回为空时，可为有证据且类型可靠的真实对象创建新实体，泛名/来源不足先留待定。对非确定性候选，用锁定前的开发集找满足误合并成本的最低自动阈值，另设待复核下界。低于待复核下界时保持独立；第一、第二名差距不达标时即使分高也需复核。混排语种/缩写切片缺标注时只允许确定性自动合并。

**首次出现的实体也能建立关系。** 例如私有注册表中尚无“账务网关（Ledger Gateway）”和“支付路由器（Payment Router）”，而原文明说前者依赖后者。先在文档内形成两个指称簇，各簇含一对原文明定的中英文名称。两个端点即便都召回 NIL，只要各自通过类型、来源和新建门槛，就分配**两个**新实体 ID，再将同一条局部候选投影为两者之间的 `DEPENDS_ON`。不能因为两个端点都是 NIL 而吞掉关系，也不能因为同期出现四个名称就新建四个实体。新建时优先对可信目录键做唯一约束；无目录键时，对 `(tenant, namespace, revision, 簇内稳定锚点 span, type)` 做唯一插入并取回已有 ID，再以原始 span 作为别名和证据支持的幂等键。中文/英文分支在同一批次先汇合同文显式共指簇，再统一提交。不同来源并发、仅有译名相似时保留独立候选，经身份裁决再合并；旧版和新版对同一锚点得出不同簇时提交重分配事件。

**启动前登记领域谓词。** 从训练侧文档抽样双语触发词和未映射候选，按频率、端点类型与业务查询价值共同排优先级。例如软件的“由…开发 / developed by”、组织的“由…创立 / founded by”、作品的“由…作曲 / composed by”分别提议 `DEVELOPED_BY`、`FOUNDED_BY`、`COMPOSED_BY`。每条登记方向、允许主体/客体类型、领域包（如 MusicWork/Person）、主动被动与名词化变体、反例和生效版本，再由审批后的新注册表回放原 `unmapped_predicate` 记录。已有“维护”“发布”“表演”的边不自动转换。

**撤销和重放。** 保存 `mention_id, prior_entity_id, new_entity_id, decision, basis_span_ids, scope, identity_version, rule_or_model_version, reviewer`，受限别名和主来源保留 ACL。A≈B、B≈C 的软匹配不能自动传递；批准批合并前检查全簇的互斥 ID、类型、版本及命名空间。按受影响提及重算 Statement 键、独立来源、投影、自环、孤立率及分区归属。误合并可按支持证据回拆，关联断言回写到原来的两组 ID；并发决策使用期望身份版本，重复事件按键幂等。保留历史快照且读时执行当前授权。

## 6. 验收与回填

候选输出至少保存 `revision_id, window_id, language_route, block_role, local_subject_mention_id, local_object_mention_id, trigger_span_ids, evidence_span_ids, predicate_raw, predicate_id?, polarity, modality, qualifiers, valid_time, rule_id, parser/model_version, ontology_version`。缺端点时留下诊断记录。服务端依次校验原文坐标与引文、签名、角色、否定和模态、身份映射、来源支持。重叠窗口或两种语言规则对同一 span 和断言的命中只增加推导记录。

**最小验证集。** 开发集与锁定测试集按文档族切分，双语译本、转载、重叠片段和更新版归入同一侧。首轮可先标 300 个窗口（中文、英文、混合各 100）用于定位失点；稀有谓词、被动、否定、真无关系另补样。关系金标标局部端点、谓词、方向、限定和所有支持 span。身份金标标 mention 簇，含正确候选、同名非同义、库外和信息不足的例子。另分层抽样旧版孤立/非孤立实体、低置信和零候选段落，保留抽样率；富集样本的比例不能直接外推总体。双人独立标高风险项，仲裁争议。

| 项目 | 配对比较与建议门禁 |
| --- | --- |
| 提及与关系 | 按语种/谓词分别报提及跨度和类型 F1、端点正确的有向谓词 P/R/F1，再报要求限定、证据也正确的严格 P/R/F1。比较旧版、双语规则、加补抽、再加身份链接四档；全程记录同一 gold 的首失阶段 |
| 跨语合并 | 候选 Recall@k、自动链接精度/覆盖率，误合并/漏合并、库外识别，簇内按 mention 的 B³ precision/recall；列出最大错误簇。拆分报告缩写、同名跨项目、译本、低频名 |
| 结构与成本 | 语义孤立率、金标真实孤点占比、错实体占比、未注册关系积压、引文可定位率、模型调用/千窗口、时间和复核工时；同时给出合并前后实体数、自环和有效边数 |
| 发布阈值示例 | 英文有向关系召回提升至少 10 个百分点、精度下降至多 2 点；中文两项均不降超过 2 点；批准范围内的跨语自动链接精度单侧 95% 下界至少 98%。这是初始业务目标。按文档族估区间，测试样本不足时增加验证量，逐项复核严重误并或方向错误 |

工作机先导出旧版分层指标、匿名失点样本和规则/本体版本，固定快照和读取身份。回放同一批标注，优先重跑英文与混合样本，检查未登记的领域谓词、提及边界和解析器适配。通过锁定测试和影子回放后按文档族增量回填，再原子发布实体/事实/索引一致快照，触发受影响社区重算。若孤立率有所降低而人工英语关系召回没有上升，先拆开误合并、泛名过滤和分母变化的贡献再决定是否上线。真实无业务边实体交给分区的孤点策略。

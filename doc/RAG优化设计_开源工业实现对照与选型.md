# 多格式 RAG 切块：开源工业实现对照与选型

| 项目 | 说明 |
| --- | --- |
| 核验日期 | 2026-12-01 |
| 研究方式 | 实际读取开源仓库的解析/切块/检索源码、相关测试、许可证、发布记录与部署入口 |
| 交付范围 | 可复用设计与选型建议；本次没有部署这些项目，也未在业务文件上运行或复现其测试 |
| 配套文档 | [多格式详细设计](RAG优化设计_多格式文档解析与Chunk切块.md)、[论文与格式资料依据](RAG优化设计_多格式Chunk策略研究依据.md) |

## 1. 结论：已有可复用实现，可以以此为基础设计

有。最直接相关的是 **Docling、Unstructured、RAGFlow**；检索后上下文补全可参考 **LlamaIndex、Haystack**，广格式识别和服务化解析可参考 **Apache Tika**。

这些项目已提供解析 adapter、结构化表示、切块、来源关联、测试或服务部署等实际工程实现。本次没有核验它们在特定企业中的吞吐、可用性或 SLA，因此“有工业实现基础”不等于“无需验证即可满足所有生产要求”。本报告以可读代码、回归测试、发布和部署路径评价成熟度，不以 star 数或宣传中的“生产级”作为结论。

针对当前需求，建议先研究 **Docling 的文档表示和混合切块 + Unstructured 的表格/元素切分**。若需要整体替换或搭建知识库平台，再评估 RAGFlow；若只改已有 RAG 的导入和 chunk 逻辑，采用解析库加业务适配更容易控制改动范围。

## 2. 候选对比

| 项目 | 所在层 | 已核验的相关设计 | 最适合借鉴 | 需要另行验证/补齐 |
| --- | --- | --- | --- | --- |
| [Docling][D-REPO] / docling-core | 多格式解析、统一表示、切块 | 格式 backend；表格/图片/层级和 provenance；HybridChunker；重复表头；超宽表按列拆分和二维切分 | 作为多格式导入与 chunk 的基础 | 业务表头/单位、复制主体键、精确分片坐标、公式与缓存双视图 |
| [Unstructured][U-REPO] | 文档分解与元素级切块 | XLSX 子表识别；DOCX/PPTX partition；by-title；HTML 表格专用切分；表头重复；字符/token 模式 | 元素抽取、表格文本/HTML同步、切块回归样例 | 坐标保真、标题误判、超大元素的原始引用、业务 schema |
| [RAGFlow][R-REPO] | 完整 RAG 平台 | 按类型 parser/chunker、表格切分、位置传播、任务和部署配置 | 产品级导入到检索的组织方式，以及表格/页面专用策略 | 与本文预算契约的差异、解析 fallback、精确定位；核验版本见第 5 节 |
| [LlamaIndex][L-REPO] | 索引、检索与上下文补全 | HierarchicalNodeParser、AutoMergingRetriever、SentenceWindowNodeParser、metadata replacement | 小块检索后回取大块/邻句 | 最终上下文预算、证据去重、格式位置；框架开源不等于 LlamaParse 全部能力开源 |
| [Haystack][H-REPO] | 文档流水线与检索编排 | MarkdownHeaderSplitter、DocumentSplitter、层级 splitter、AutoMergingRetriever、XLSX converter | 标题层级、metadata 传播、显式可组合流水线 | token 模型匹配、真实页码映射、复杂 Excel 结构和完整表计算 |
| [Apache Tika][T-REPO] | 格式检测、解析基础设施 | 大量格式 parser、OOXML 入口、metadata、独立 Server/Docker 入口 | 广格式接入、旧格式解析候选和解析服务化 | 面向业务的 chunk、结构化表格语义、细粒度定位；新版本能力与已有稳定版需分别验收 |

表中是针对已读代码的评价，不表示对每个项目的全部功能做过审计。多个项目处于不同层，不能用一个“支持 XLSX”的勾选项直接比较优劣。

## 3. Docling：最接近上一轮的统一结构和混合切块设计

### 3.1 已有代码可以直接对照

| 入口 | 已实现的设计 | 如何借鉴 |
| --- | --- | --- |
| [DocumentConverter 格式路由][D-CONVERTER] | 根据格式选择 Excel/Word/PowerPoint/PDF 等 backend 与 pipeline，保留转换状态 | 外部统一 `parse` 接口，内部按格式适配；状态和错误不能被丢弃 |
| [msexcel_backend][D-XLSX] | 表区域、锚点、合并格跨度、TableCell、provenance、图片/批注等处理 | 先有结构与原始位置，再生成检索表示 |
| [mspowerpoint_backend][D-PPTX] | 原生 shape/文本/表格/图表等解析，图片、备注等对象处理 | PPTX 原生解析先行；不把全部内容交给 OCR |
| [msword_backend][D-DOCX] | Word 结构解析，包含样式/标题及额外 OOXML 对象处理 | 高层库接口之外仍需处理文档结构；不要只拼 paragraphs 和 tables |
| [HierarchicalChunker][D-HIER] | 利用文档结构，附带文档对象/标题等 metadata，支持表格序列化 | 将原始结构、来源引用和检索文本分开 |
| [HybridChunker][D-HYBRID] | 结构切块后做 token 约束、短块合并、重复表头与超宽表处理 | 在结构边界基础上管理模型长度 |

### 3.2 大表切成小表，已有相近实现

核验的 `HybridChunker` 中，`repeat_table_header=True`、`omit_header_on_overflow=False` 是默认配置。表格内容适用时，先提取 header/body；若数据行加表头超限，则进入 `_split_table_by_columns()`，按列片尝试装入全部数据行，仍超限时再按行分组。代码明确返回具有对应表头的 Markdown 子表。[D-HYBRID]、[D-COLS]

专项测试包括重复表头、所有块是有效 Markdown、超宽表按列切分、又高又宽的表、contextualized chunk 的 token 上限等。[D-TEST]

因此，上一轮“超宽表应考虑二维拆分”的建议已有可参考实现；不必从字符串切分器开始重写全部逻辑。

### 3.3 仍不能直接等同于业务完整方案

**按预算拆列，不自动等于按业务列族拆列。** 已读实现使用连续列片，`build_subtable()` 截取该片的列；不能据此认定每个片都会复制位于第一列的客户 ID、日期等主体键。我们需要显式的 `key_columns`、单位范围与业务列族配置。

**表格对象定位，不自动等于每个子表的精确来源范围。** 已读拆表函数返回文本片段，chunk metadata 保留文档对象关联；要提供 `A4:B5 + E4:F5` 这样的分片来源，仍需携带行/列选择映射，不应把整张表的 bbox 当作本片精确坐标。

**Excel bbox 不一定是页面视觉坐标。** `_cell_prov()` 使用从 0 起算的单元格单位，而不是本文统一的归一化图像 bbox；TableCell offset 又是表内偏移。接入时需要区分坐标系统，并结合表锚点恢复 A1 引用。[D-XLSX]

**表头识别仍有策略假设。** 已读的表构建路径以表内第 0 行设置 `column_header`，不能据此保证所有多行、跨列合并表头和表外单位都能正确识别。需要业务配置和复杂表样例。[D-XLSX]

**值提取不等于完整公式管理。** 已读 XLSX loader 使用 `data_only=True` 的缓存视图；若要同时保留公式、缓存、新鲜度和依赖，应另保留公式视图或 OOXML 信息，而非只存转换后的显示文本。

### 3.4 服务化基础

Docling 的部署资料给出了 `docling-serve`、Docker Compose、Local engine 和 Redis/RQ worker 等路径，可以参考“重解析离线执行、工作进程承担计算、结果由任务查询”的组织方式。[D-SERVE] 该资料说明部署方式，不构成本次对分布式吞吐、故障恢复或 SLA 的实测结论。

## 4. Unstructured：元素模型、表格专用切分和元信息保留

### 4.1 可以直接复用的设计

1. `partition_*` 将格式内容转成 `Title / NarrativeText / ListItem / Table` 等元素，随后再做 chunk，避免直接对整份纯文本盲切。[U-XLSX]、[U-PPTX]
2. XLSX 可以识别同 Sheet 的子表，也可以按 Sheet 产生表；`text_as_html` 保留行/单元格结构，metadata 记录 Sheet 名称等。[U-XLSX]
3. PPTX 使用原生对象区分表格、文本和图片等；图片可以接子解析器。代码也包含布局排序，说明工业实现需要超出 shape 原始序列。[U-PPTX]
4. `chunk_by_title` 按标题元素管理边界，长块再拆分。[U-TITLE]
5. `_TableChunker / _HtmlTableSplitter` 对 HTML 表格专门处理，尽量使文本与 HTML 同步，管理行、单元格和文字级拆分、重复表头及合并格等。[U-BASE]

### 4.2 对上一份资料的补充

上一份依据文档依据在线官方说明，强调了 `max_characters` 和长表回退；**本轮源码核验确认，还存在 `max_tokens + tokenizer`、`repeat_table_headers`、HTML 专用表切分**，不能把当前实现概括为“只有字符切分”。这些关键能力也在读取的 `0.27.38` release tag 对应文件中存在。[U-BASE]、[U-RELEASE]

默认字符模式与 token 模式的接口/互斥关系要明确；配置了 token 模式后，后续拼接文件名、标题、单位等附加上下文仍须重新检查最终 embedding 输入长度。

### 4.3 三个值得直接纳入设计的边界条件

**Excel 原始行号。** `open_excel_workbook()` 明确提醒：空行压缩适合子表发现，但若行坐标有意义就必须关闭。已读 `partition_xlsx` 的子表路径会使用该压缩方式；输出 Sheet metadata 不能替代单元格级原始定位。对用户要求的原始行号，不应直接把 DataFrame 行号导出，需要保留或补建原始映射。[U-XLSX]

**表头重复依赖表头已被识别。** `_leading_header_row_count` 读取连续起始 header 行；若上游没标对 header，切块层重复的可能不是所需的业务表头。XLSX `include_header` 的默认值和行为也要按模板验证。[U-BASE]、[U-XLSX]

**不能把 `.orig_elements` 当唯一证据存储。** 已读源码对非常大的元素设置重复携带原始 payload 的上限，某些拆分结果会省略 `.orig_elements` 以避免放大内存/输出；拆表 `table_id` 也有运行时 UUID。应另外保存不可变源对象和稳定 ID，chunk 只引用，不依赖每片重复携带整表。[U-BASE]

这类边界已有表头、rowspan、token 配置和大文件回归测试可参考。[U-TEST]

## 5. RAGFlow：完整处理流程的参考

RAGFlow 的价值在于可以同时研究导入、解析、按内容类型切块、位置传播和任务/部署配置。它适合评估完整知识库平台，或为已有系统提供端到端流程参照。

本次核验的是 2026-12-01 的固定 main commit。该版本目录/实现与常见旧版教程不同，不能把旧教程中的 `deepdoc/parser`、`rag/app` 路径与本文源码混用。此节核验结果见下方固定源码链接；没有将当前 main 的全部行为宣称为已发布稳定版保证。

### 5.1 可直接参考的实现

| 入口 | 已读代码行为 | 可借鉴内容 |
| --- | --- | --- |
| [XLSX parser][R-XLSX] | Excelize 读取 Sheet，保留原始行及 Sheet identity，构建位置矩阵 | 源身份必须在解析阶段保留并贯穿切块 |
| [大表切分][R-SPLIT] | 复制表头/caption，按完整数据行切分，处理 rowspan 和 merge geometry | 表格安全边界和继承上下文 |
| [TableChunker][R-TABLE] | 每数据行形成块，带投影表头；只有 spreadsheet identity 和行位置对齐时保留对应位置 | 小块自解释；不伪造缺失的行定位 |
| [PPTX parser][R-PPTX]、[PPTX IR][R-PPTX-IR] | 使用 native IR 处理文本、表格和图片，上游记录保留 slide_number | PPT 原生结构与媒体资产分别处理 |
| [DOCX parser][R-DOCX] | native IR、媒体引用、表题及相关配置 | 原始图像有独立 media_ref，而非只保留描述 |
| [HierarchyTitleChunker][R-HIER] | 标题树和子块祖先标题 | TXT/Markdown 的标题继承策略 |

### 5.2 预算契约与本文不同

`splitLargeTable` **只将数据行计入预算，重复表头和 caption 不计入**；超长单行或跨行合并组可能为了完整性而超预算。这是清晰的工程取舍，但不能直接满足本文“标题/表头/单位/正文的完整 embedding 输入硬上限”。接入时还需最终序列化检查、列族切分或明确的超限状态。[R-SPLIT]

### 5.3 PPT 粒度和降级路径必须看实际输出

已读 PageChunker 按上游 item 透传。PPTX 一张 slide 可以形成文本、表格等多个 item，共享 slide_number；专项测试中一张 slide 形成 3 个 chunk，因此不能概括为“始终一页一块”。若 IR 没有可用元素但全文仍可读，parser 还可能回退为整套 deck 的单个文字记录，逐页定位随之降级。[R-PAGE]、[R-PAGE-TEST]、[R-PPTX]

### 5.4 位置元数据需要标明精度

表格路径对无法可靠逐行定位的情况不伪造精确位置，这是值得借鉴的规则。但部分 PDF General chunk 的 bbox 切片按文本长度比例分配，测试也反映了这种近似分配。因此即便字段名是 position/bbox，也不能一律当成字符级视觉真值。[R-TABLE]、[R-POS-TEST]

### 5.5 工程形态与采用成本

当前固定版本为 Go 实现；部署说明包含 API、Ingestor、任务/存储等整套依赖，默认 profile 涉及 Elasticsearch、MySQL、MinIO、Kvrocks、NATS、ClickHouse 等。适合参考完整产品流程，但不是一个轻量 splitter 包。[R-DOCKER]

仓库有大表/merge geometry、Sheet identity 和 native/集成测试配置。[R-TABLE-TEST]、[R-SHEET-TEST]、[R-CI] 根 LICENSE 为 Apache-2.0；README 的部署指引涉及 `v1.0.0`，本轮没有独立读取该 tag 的完整源码/发布资产，所以不把 main 能力默认归属到该发行包。[R-LICENSE]、[R-README]

本次所读路径未证明完整解决单位作用域、公式缓存新鲜度、隐藏/筛选视图、跨 Sheet join、全表聚合等业务能力。媒体可回取也不等于图中箭头、趋势和数字已被正确理解。

## 6. LlamaIndex 与 Haystack：检索粒度和回答上下文可以不同

### 6.1 LlamaIndex 的父子块与句子窗口

[HierarchicalNodeParser][L-HIER] 可以构建不同大小节点的层级；[AutoMergingRetriever][L-MERGE] 根据召回子节点占比回取父节点，并替换相应子节点；[SentenceWindowNodeParser][L-WINDOW] 在句子节点 metadata 中保留邻句窗口；[MetadataReplacementPostProcessor][L-REPLACE] 可在后处理中换入相应 metadata 内容。

它们是“小单元用于找得准，大上下文用于解释完整”的实际实现。句子窗口还会设置 metadata 的 embedding/LLM 排除字段，说明索引用内容和备用上下文可以分开。

但父块自动合并按比例工作，不等于已经验证当前问题的充分证据，也不保证最终输入 token 上限。接入仍需在合并后去重、测量、补足或缩小上下文；文档存储中还要能回取父节点。层级块可以按长度生成，并不必然等于真实章节树。

该框架的开源许可证不能用来推断 LlamaParse 等企业产品的服务端和全部解析能力开源。核验时 README 还明确说明公司的重点向 LlamaParse 等方向调整；若采用开源框架，应评估当前版本维护方向，避免照搬多年以前的选型结论。[L-README]

### 6.2 Haystack 的显式流水线与标题切分

[MarkdownHeaderSplitter][H-MARKDOWN] 已有标题层级 metadata、围栏代码处理、可选二次拆分和 token 模式；[DocumentSplitter][H-SPLIT] 传播 `source_id`、`page_number`、split 信息；[HierarchicalDocumentSplitter][H-HIER] 和 [AutoMergingRetriever][H-MERGE] 提供层级拆分与父节点回取。

适合借鉴的设计是：不同职责显式连接，原文身份与拆分信息跟随数据传播。已有 Haystack 流水线时，可以直接扩展相应环节，无需为了多格式导入再引入另一套编排框架。

需注意：`page_number` 的一条生成路径是数输入文本的 `\f`，因此其精度取决于上游分页映射；它不能为普通 DOCX 自动创造真实页码。`split_idx_start` 也绑定输入文本，不能当原文件固定参考字符范围。[H-SPLIT]

[XLSXToDocument][H-XLSX] 能把 Sheet 转为 CSV/Markdown，并允许配置读取参数；源码文档同时提醒部分 `skiprows/index_col` 等配置可能改变行号或内容。它是格式转换入口，不是完整的 Excel 表头、公式、单位和全表计算引擎。

## 7. Apache Tika：广格式解析和服务化底座

Tika 有独立的格式检测/解析接口、Office/OOXML 解析入口、metadata、命令行和 Server/Docker 使用方式。[T-README]、[T-OOXML]、[T-SERVER]

可以作为混合格式语料的解析入口或旧格式解析候选，并借鉴将解析工作从在线问答隔离的方式。是否比“转换为 Open XML 再解析”更适合 DOC/XLS/PPT，要用相同文件做保真比较。

不能将“可提取文字”当作“已具备业务切块”。输出即便是 HTML/Markdown/JSON，也需要检查真实表头、合并关系、图像关联、原始位置和计算数据是否充分。此次读取的 main README 包含 4.x 的输出/进程隔离等设计，但没有通过 GitHub releases/latest 获取 Tika 的稳定发布版本；因此不把这些 main 特性归属到某个未经核验的已发布包，也不凭记忆给出最新版本号。

## 8. 针对当前项目的建议组合

### 8.1 已有自己的 RAG，主要优化导入和切块

建议采用下列路线，后端框架继续使用目标项目已有方案：

```mermaid
flowchart LR
    A[文件及不可变版本] --> B[Docling 原生与版面解析候选]
    A --> C[XLSX 精确单元格适配]
    B --> D[统一结构与来源映射]
    C --> D
    D --> E[结构及表格专用切块]
    E --> F[检索索引]
    D --> G[完整表与原始证据存储]
    F --> H[检索后补全与预算检查]
    G --> H
    H --> I[生成与引用]
```

- **Docling 作为首个解析 baseline**，比较其结构和多格式覆盖，复杂对象按能力矩阵判断。
- **XLSX 单独保留精确适配**：原始行列/合并区、公式与缓存、单位/期间、可见性和完整结构化表。可以利用 Docling 结构，但不要仅保留其文本导出。
- **Unstructured 作为对照 adapter**，尤其比较元素提取、表格 HTML、复杂表头和内存；不默认让所有文件同时跑两套重解析，按格式/质量选择 fallback。
- **父子/邻块回取借鉴 LlamaIndex 或 Haystack**，优先复用目标项目已有依赖；在最终上下文组装处统一测预算和记录真实输入。
- **全表计算保留独立受控路径**，不能让任意表格文本 splitter 代替完整数据查询。

### 8.2 希望直接采用完整知识库平台

优先做 RAGFlow 的小规模可部署版本验证。重点检查实际任务队列、chunk 预览/编辑、模型和存储集成、引用行为，以及平台的默认表格策略能否满足精确行号/计算需求。不能仅导入成功、能回答一个问题，就认为这些要求已满足。

若完整平台引入的依赖和运维负担过大，回到解析库组合方案。若只需要流程编排，Haystack 或现有框架更合适，无需为一项 chunk 优化迁移整个平台。

### 8.3 优先复用与保留自主设计的部分

| 能力 | 建议 |
| --- | --- |
| 原生格式读取、OCR/版面解析、通用表格结构、tokenizer 接入 | 优先复用并锁版本 |
| 结构化/混合切块、表格重复表头、标题层级、父子回取 | 优先配置现成实现，复杂规则再扩展 |
| 原始 Excel 坐标、主体键与列族、单位/期间作用域 | 作为业务数据不变量自行明确，验证 adapter 是否保持 |
| 公式状态、完整表统计、汇总去重与跨表键 | 保留独立结构化数据和计算设计 |
| source revision、稳定证据 ID、派生内容身份、预算和更新依赖 | 由本系统统一约束；不依赖某个库的临时 ID 或默认 metadata |
| 业务准确率、吞吐、成本和发布门槛 | 用本项目样例/题集验证，不能继承上游宣传数字 |

## 9. 成熟度如何实际验收

仓库有测试、CI 和 release，说明已有工程维护基础；并不说明我们已经运行这些测试或其全部通过。本轮看到的具体基础包括：

| 项目 | 可复核的工程基础 | 本轮没有证明的事项 |
| --- | --- | --- |
| Docling/core | backend、复杂 Office 样本/groundtruth、表格和 token 专项测试、CI、独立部署文档 | 中文业务文件保真、实际集群吞吐、全部复杂对象支持 |
| Unstructured | 格式 partition 与 chunk 测试、表头/rowspan/token/大文件样例、CI、发布 | 原始 Excel 坐标完整、全部元数据无损传播 |
| RAGFlow | 按类型处理路径、表格/位置专项测试、任务/容器配置 | main 到稳定部署的兼容性、本文预算约束、业务 SLA |
| LlamaIndex | 可读父子/窗口/后处理实现、公开包构建工作流与发布记录 | 所有集成插件同等稳定、企业解析产品服务端开源 |
| Haystack | splitter/retriever/converter、相关测试、测试工作流和发布 | 真实页码、业务表语义、仅由 framework 即保证的端到端质量 |
| Tika | parser/Server/容器入口、ASF 项目与发布渠道 | 某个版本对本业务结构语义和切块的完整支持 |

选型时至少用上一轮详细设计的验收矩阵验证以下六项：

1. **表头/单位/主体键**：每个片能独立解释；宽表中非首列片也能关联记录。
2. **精确位置**：含空行、隐藏行、多表、多 Sheet 时行号不漂移；坐标类型区分清楚。
3. **原始证据可回取**：超大表和图片不会因 chunk metadata 优化而失去源对象。
4. **最终输入预算**：标题、表头、单位、序列化和父块展开都计入；单行超限有明确状态。
5. **计算范围**：全表统计确实在完整、同版本数据上执行，明细和小计不重复。
6. **可运维性**：任务失败/重试、资源上限、部分成功、增量失效和版本回滚行为明确。

其中 1—5 决定内容是否可信，6 决定长期运行是否可控。通过这些样例后，再测实际吞吐、内存、存储与延迟，而不是只比较 README 的格式列表。

## 10. 核验版本、许可证与出处

### 10.1 版本快照

源码分析以下列 SHA 为准。release 列为本次读取 GitHub API 返回的 latest release，仅证明当时有该发布记录，不等于 SHA 与 release 内容完全相同；具体采用的功能须在所选 tag 再验收。

| 仓库 | 核验 SHA | 本次获取的发布记录 | 代码许可证 |
| --- | --- | --- | --- |
| docling-project/docling | `4335cd36b13d927a3d3bc71d6b08e351251e6ff4` | v2.155.0，2026-11-30 | MIT |
| docling-project/docling-core | `3638cd78043fb0f55c9f899de57695bc23add283` | v2.108.0，2026-11-20 | MIT |
| Unstructured-IO/unstructured | `ef797d631165af9a75cb95c3bc80b431fa5b600c` | 0.27.38，2026-11-24 | Apache-2.0 |
| infiniflow/ragflow | `8252d819aaf53ab25ec24b999e5698d453437e55` | 此次分析固定 main，发布情况见第 5 节 | Apache-2.0 |
| run-llama/llama_index | `cc0d8ed3aceb05055ccdf406e5e0756019923e2b` | v0.14.26，2026-11-13 | MIT |
| deepset-ai/haystack | `3b6328af650877e186e5c8b116c40528614fa4d7` | v3.5.0，2026-11-10 | Apache-2.0 |
| apache/tika | `7caa0d8346f2b21b432a189437ec590a1991ed2c` | 未从 GitHub latest release 获取，不能据 404 推断没有正式发布 | Apache-2.0 |

代码许可证来源：[Docling][D-LICENSE]、[docling-core][DC-LICENSE]、[Unstructured][U-LICENSE]、[RAGFlow][R-LICENSE]、[LlamaIndex][L-LICENSE]、[Haystack][H-LICENSE]、[Tika][T-LICENSE]。模型权重、可选依赖和托管产品适用各自条款，不能从主仓库许可证推断。实际接入锁定兼容的包/模型版本与镜像 digest，不直接追踪 main。

发布记录：[Docling v2.155.0](https://github.com/docling-project/docling/releases/tag/v2.155.0)、[docling-core v2.108.0](https://github.com/docling-project/docling-core/releases/tag/v2.108.0)、[Unstructured 0.27.38][U-RELEASE]、[LlamaIndex v0.14.26](https://github.com/run-llama/llama_index/releases/tag/v0.14.26)、[Haystack v3.5.0](https://github.com/deepset-ai/haystack/releases/tag/v3.5.0)。Docling-core v2.108.0 的拆列/重复表头、Unstructured 0.27.38 的 token/重复表头、Haystack v3.5.0 的 MarkdownHeaderSplitter 还额外读取了 tag 文件确认关键实现存在；这不表示对整个 release 做了测试。

CI/构建配置：[Docling](https://github.com/docling-project/docling/blob/4335cd36b13d927a3d3bc71d6b08e351251e6ff4/.github/workflows/checks.yml)、[docling-core](https://github.com/docling-project/docling-core/blob/3638cd78043fb0f55c9f899de57695bc23add283/.github/workflows/checks.yml)、[Unstructured](https://github.com/Unstructured-IO/unstructured/blob/ef797d631165af9a75cb95c3bc80b431fa5b600c/.github/workflows/ci.yml)、[LlamaIndex](https://github.com/run-llama/llama_index/blob/cc0d8ed3aceb05055ccdf406e5e0756019923e2b/.github/workflows/build_package.yml)、[Haystack](https://github.com/deepset-ai/haystack/blob/3b6328af650877e186e5c8b116c40528614fa4d7/.github/workflows/tests.yml)、[RAGFlow][R-CI]。仅核验了配置内容，未宣称对应测试运行结果。

### 10.2 源码与测试引用

文中源链接固定到已读取的 SHA；含行号的引用可直接检查具体实现。没有读取或返回 404 的路径不作为能力依据。

[D-REPO]: https://github.com/docling-project/docling
[D-CONVERTER]: https://github.com/docling-project/docling/blob/4335cd36b13d927a3d3bc71d6b08e351251e6ff4/docling/document_converter.py#L506-L528
[D-XLSX]: https://github.com/docling-project/docling/blob/4335cd36b13d927a3d3bc71d6b08e351251e6ff4/docling/backend/msexcel_backend.py
[D-PPTX]: https://github.com/docling-project/docling/blob/4335cd36b13d927a3d3bc71d6b08e351251e6ff4/docling/backend/mspowerpoint_backend.py
[D-DOCX]: https://github.com/docling-project/docling/blob/4335cd36b13d927a3d3bc71d6b08e351251e6ff4/docling/backend/msword_backend.py
[D-HIER]: https://github.com/docling-project/docling-core/blob/3638cd78043fb0f55c9f899de57695bc23add283/docling_core/transforms/chunker/hierarchical_chunker.py
[D-HYBRID]: https://github.com/docling-project/docling-core/blob/3638cd78043fb0f55c9f899de57695bc23add283/docling_core/transforms/chunker/hybrid_chunker.py#L330-L418
[D-COLS]: https://github.com/docling-project/docling-core/blob/3638cd78043fb0f55c9f899de57695bc23add283/docling_core/transforms/chunker/hybrid_chunker.py#L505-L696
[D-TEST]: https://github.com/docling-project/docling-core/blob/3638cd78043fb0f55c9f899de57695bc23add283/tests/test_hybrid_chunker.py
[D-SERVE]: https://github.com/docling-project/docling/blob/4335cd36b13d927a3d3bc71d6b08e351251e6ff4/docs/usage/api_server/deployment.md
[U-REPO]: https://github.com/Unstructured-IO/unstructured
[U-XLSX]: https://github.com/Unstructured-IO/unstructured/blob/ef797d631165af9a75cb95c3bc80b431fa5b600c/unstructured/partition/xlsx.py
[U-PPTX]: https://github.com/Unstructured-IO/unstructured/blob/ef797d631165af9a75cb95c3bc80b431fa5b600c/unstructured/partition/pptx.py
[U-TITLE]: https://github.com/Unstructured-IO/unstructured/blob/ef797d631165af9a75cb95c3bc80b431fa5b600c/unstructured/chunking/title.py
[U-BASE]: https://github.com/Unstructured-IO/unstructured/blob/ef797d631165af9a75cb95c3bc80b431fa5b600c/unstructured/chunking/base.py
[U-TEST]: https://github.com/Unstructured-IO/unstructured/blob/ef797d631165af9a75cb95c3bc80b431fa5b600c/test_unstructured/chunking/test_base.py
[U-RELEASE]: https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.38
[R-REPO]: https://github.com/infiniflow/ragflow
[R-XLSX]: https://github.com/infiniflow/ragflow/blob/8252d819aaf53ab25ec24b999e5698d453437e55/internal/parser/parser/xlsx_parser.go#L151-L187
[R-SPLIT]: https://github.com/infiniflow/ragflow/blob/8252d819aaf53ab25ec24b999e5698d453437e55/internal/ingestion/component/chunker/table_split.go#L27-L164
[R-TABLE]: https://github.com/infiniflow/ragflow/blob/8252d819aaf53ab25ec24b999e5698d453437e55/internal/ingestion/component/chunker/table.go#L133-L217
[R-PPTX]: https://github.com/infiniflow/ragflow/blob/8252d819aaf53ab25ec24b999e5698d453437e55/internal/parser/parser/pptx_parser.go#L96-L178
[R-PPTX-IR]: https://github.com/infiniflow/ragflow/blob/8252d819aaf53ab25ec24b999e5698d453437e55/internal/parser/parser/pptx_ir.go#L27-L108
[R-DOCX]: https://github.com/infiniflow/ragflow/blob/8252d819aaf53ab25ec24b999e5698d453437e55/internal/parser/parser/docx_parser.go#L26-L120
[R-HIER]: https://github.com/infiniflow/ragflow/blob/8252d819aaf53ab25ec24b999e5698d453437e55/internal/ingestion/component/chunker/hierarchy.go#L17-L38
[R-PAGE]: https://github.com/infiniflow/ragflow/blob/8252d819aaf53ab25ec24b999e5698d453437e55/internal/ingestion/component/chunker/page.go#L70-L96
[R-PAGE-TEST]: https://github.com/infiniflow/ragflow/blob/8252d819aaf53ab25ec24b999e5698d453437e55/internal/ingestion/component/chunker/page_pptx_cgo_test.go#L62-L73
[R-POS-TEST]: https://github.com/infiniflow/ragflow/blob/8252d819aaf53ab25ec24b999e5698d453437e55/internal/ingestion/component/chunker/general_positions_slice_test.go#L20-L44
[R-DOCKER]: https://github.com/infiniflow/ragflow/blob/8252d819aaf53ab25ec24b999e5698d453437e55/docker/README.md#L1-L32
[R-README]: https://github.com/infiniflow/ragflow/blob/8252d819aaf53ab25ec24b999e5698d453437e55/README.md#L143-L206
[R-TABLE-TEST]: https://github.com/infiniflow/ragflow/blob/8252d819aaf53ab25ec24b999e5698d453437e55/internal/ingestion/component/chunker/table_split_test.go#L53-L113
[R-SHEET-TEST]: https://github.com/infiniflow/ragflow/blob/8252d819aaf53ab25ec24b999e5698d453437e55/internal/ingestion/component/chunker/sheet_identity_test.go#L17-L145
[R-CI]: https://github.com/infiniflow/ragflow/blob/8252d819aaf53ab25ec24b999e5698d453437e55/.github/workflows/sep-tests.yml#L2048-L2073
[L-REPO]: https://github.com/run-llama/llama_index
[L-HIER]: https://github.com/run-llama/llama_index/blob/cc0d8ed3aceb05055ccdf406e5e0756019923e2b/llama-index-core/llama_index/core/node_parser/relational/hierarchical.py
[L-MERGE]: https://github.com/run-llama/llama_index/blob/cc0d8ed3aceb05055ccdf406e5e0756019923e2b/llama-index-core/llama_index/core/retrievers/auto_merging_retriever.py
[L-WINDOW]: https://github.com/run-llama/llama_index/blob/cc0d8ed3aceb05055ccdf406e5e0756019923e2b/llama-index-core/llama_index/core/node_parser/text/sentence_window.py
[L-REPLACE]: https://github.com/run-llama/llama_index/blob/cc0d8ed3aceb05055ccdf406e5e0756019923e2b/llama-index-core/llama_index/core/postprocessor/metadata_replacement.py
[L-README]: https://github.com/run-llama/llama_index/blob/cc0d8ed3aceb05055ccdf406e5e0756019923e2b/README.md
[H-REPO]: https://github.com/deepset-ai/haystack
[H-MARKDOWN]: https://github.com/deepset-ai/haystack/blob/3b6328af650877e186e5c8b116c40528614fa4d7/haystack/components/preprocessors/markdown_header_splitter.py
[H-SPLIT]: https://github.com/deepset-ai/haystack/blob/3b6328af650877e186e5c8b116c40528614fa4d7/haystack/components/preprocessors/document_splitter.py
[H-HIER]: https://github.com/deepset-ai/haystack/blob/3b6328af650877e186e5c8b116c40528614fa4d7/haystack/components/preprocessors/hierarchical_document_splitter.py
[H-MERGE]: https://github.com/deepset-ai/haystack/blob/3b6328af650877e186e5c8b116c40528614fa4d7/haystack/components/retrievers/auto_merging_retriever.py
[H-XLSX]: https://github.com/deepset-ai/haystack/blob/3b6328af650877e186e5c8b116c40528614fa4d7/haystack/components/converters/xlsx.py
[T-REPO]: https://github.com/apache/tika
[T-README]: https://github.com/apache/tika/blob/7caa0d8346f2b21b432a189437ec590a1991ed2c/README.md
[T-OOXML]: https://github.com/apache/tika/blob/7caa0d8346f2b21b432a189437ec590a1991ed2c/tika-parsers/tika-parsers-standard/tika-parsers-standard-modules/tika-parser-microsoft-module/src/main/java/org/apache/tika/parser/microsoft/ooxml/OOXMLParser.java
[T-SERVER]: https://github.com/apache/tika/blob/7caa0d8346f2b21b432a189437ec590a1991ed2c/tika-server/README.md
[D-LICENSE]: https://github.com/docling-project/docling/blob/4335cd36b13d927a3d3bc71d6b08e351251e6ff4/LICENSE
[DC-LICENSE]: https://github.com/docling-project/docling-core/blob/3638cd78043fb0f55c9f899de57695bc23add283/LICENSE
[U-LICENSE]: https://github.com/Unstructured-IO/unstructured/blob/ef797d631165af9a75cb95c3bc80b431fa5b600c/LICENSE.md
[R-LICENSE]: https://github.com/infiniflow/ragflow/blob/8252d819aaf53ab25ec24b999e5698d453437e55/LICENSE#L1
[L-LICENSE]: https://github.com/run-llama/llama_index/blob/cc0d8ed3aceb05055ccdf406e5e0756019923e2b/LICENSE
[H-LICENSE]: https://github.com/deepset-ai/haystack/blob/3b6328af650877e186e5c8b116c40528614fa4d7/LICENSE
[T-LICENSE]: https://github.com/apache/tika/blob/7caa0d8346f2b21b432a189437ec590a1991ed2c/LICENSE.txt

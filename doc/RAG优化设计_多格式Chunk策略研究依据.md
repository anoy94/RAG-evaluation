# 多格式文档 Chunk 策略：论文与官方资料核验

核验日期：2026-12-01。配套文件：[多格式文档解析与 Chunk 切块详细设计](RAG优化设计_多格式文档解析与Chunk切块.md)。

补充：[开源工业实现对照与选型](RAG优化设计_开源工业实现对照与选型.md)直接核验了源码、测试、发布与部署材料；其中修正/补充了仅凭在线文档难以判断的现成能力。

本文选取直接影响设计的论文和官方资料，区分三类结论：论文验证的方法、格式/工具已经提供的能力、面向目标项目提出的工程策略。本文未运行目标 RAG 项目，也未用业务数据复现论文效果。所查论文覆盖 2022—2025 年的相关工作，不构成截至核验日的穷尽综述。

## 1. 研究结果如何落到设计

| 设计问题 | 一手依据 | 可以采用的结论 | 仍需项目验证的部分 |
| --- | --- | --- | --- |
| 子块失去文档/章节背景 | Late Chunking [P1]；Contextual Retrieval [P7] | 块级表征需要考虑上下文，可比较标题继承、生成上下文和后置池化 | 哪种方法更适合业务，不能预设收益 |
| 长文档同时需要局部事实与整体主题 | RAPTOR [P2] | 层级摘要可以构建不同抽象层的检索入口 | 摘要事实错误、更新代价；是否优于简单结构父子块 |
| 大表无法整体放入模型 | TableRAG [P3] | schema/cell 检索帮助定位字段和值，再用程序访问表 | Excel 合并表头、列族、单位/公式状态和源坐标要另行设计 |
| 图片/图表的版式语义无法由文本完整表达 | ColPali [P4] | 可以直接基于页面图像做检索 | 视觉模型的领域适配、向量成本、检索后读图的准确性 |
| 截图图表要进行计算 | DePlot [P5] | 图表转结构化表，再进行推理，是可行分解 | 转换错误、坐标轴/颜色/图例丢失；不能代替全部图像理解 |
| 解析器需要怎样选型和验收 | OmniDocBench [P6]；Docling [P9] | 应按文字、公式、表格、阅读顺序和文档类型分别评估 | 数据域、版本和中文复杂版式仍需本地样例 |
| 现成结构切块如何实现 | Docling [D1]；Unstructured [D2] | 元素/章节结构、token-aware refinement、metadata 回溯已有可借鉴实现 | 默认参数不一定满足业务预算与表格完整性要求 |
| PPTX 是否只能 OCR | python-pptx [D5]；Microsoft Open XML [D6] | 原生文字、表格、受支持图表和图片资产可直接访问 | 阅读顺序、复杂图示、SmartArt、动画等需要补充验证 |
| XLSX 是否能直接获得最新公式结果 | openpyxl [D3] | 能读公式及已保存缓存；库不负责公式计算 | 缓存新鲜度和重算引擎兼容性需独立管理 |
| DOCX 是否天然存在稳定页码 | python-docx [D4] | 可读结构，库没有排版渲染能力 | 需要固定渲染环境后才能引用冻结页码 |

以下策略是本次综合提出的工程设计，并非某篇论文的原始结论：二维行窗口×列族切分、每片保留原始行号/表头/单位、分离原文与派生描述、按文件格式建立 locator、依赖图驱动增量更新、可见性贯穿派生产物、按多维预算组装最终证据。它们应通过详细设计第 15 节的验收规格验证。

## 2. 论文和作者/厂商一手方法说明

<a id="p1"></a>

### P1. Late Chunking: Contextual Chunk Embeddings Using Long-Context Embedding Models

- 作者：Michael Günther 等；2024。核验版本：arXiv v2，2024-10-02。
- [论文页](https://arxiv.org/abs/2409.04701)；[已读 HTML 全文](https://arxiv.org/html/2409.04701v2)。
- 阅读重点：第 3 节 Method、Algorithm 1、Long Late Chunking、chunk 大小与 contextual embedding 对比。

**论文做法：** 先让长上下文 embedding 模型处理长文本，得到具有上下文信息的 token 表征，再依据 chunk 位置对局部 token 池化，生成块向量。论文明确仍然需要 chunk 边界，并将字符边界映射到 token 边界。

**设计启示：** 可在已有结构边界上比较普通 embedding 与 Late Chunking，尤其关注跨段指代和实体上下文；原文 locator 与块的展示文本仍需保存。

**适用限制：** 它不是“多检索几个块后合并”，也不是“先检索再切块”；通常需要访问 token 表征和池化过程。只返回一个向量的封闭 embedding 接口未必可用。上下文仍受模型窗口限制，长文需分段处理；该方法不自动解决 XLSX 表格结构、PPT 图片和来源坐标。

<a id="p2"></a>

### P2. RAPTOR: Recursive Abstractive Processing for Tree-Organized Retrieval

- 作者：Parth Sarthi 等；2024。核验版本：arXiv v1，2024-01-31。
- [论文页](https://arxiv.org/abs/2401.18059)；[已读 HTML 全文](https://arxiv.org/html/2401.18059v1)。
- 阅读重点：第 3 节聚类/摘要/检索、第 4.1 节树结构消融、附录 E Hallucination Analysis。

**论文做法：** 对文本块递归进行 embedding、聚类和摘要，形成包含不同抽象层的检索树；查询时检索多个层次。

**设计启示：** 长报告可以有“章节/文档概览入口 + 原始证据子块”；对需要全局理解的问题，层级检索值得作为增强实验。

**适用限制：** 原文结构父子树与 RAPTOR 的聚类摘要树不是同一算法。本文推荐初期使用已有结构，后续再试 RAPTOR。生成摘要可能添加原文没有的事实：论文附录在其抽样的 150 个摘要节点中发现 6 个存在幻觉；该抽样比例不能外推为业务系统的错误率，也不能据其 QA 实验推断摘要无风险。设计中摘要只作导航/候选表征，并保留到原始子块的关联。

<a id="p3"></a>

### P3. TableRAG: Million-Token Table Understanding with Language Models

- 作者：Si-An Chen 等；2024，论文页标注 NeurIPS 2024。核验版本：v3，2024-12-26。
- [论文页](https://arxiv.org/abs/2410.04739)；[已读 HTML 全文](https://arxiv.org/html/2410.04739v3)。
- 阅读重点：第 3.3 节 query expansion、schema retrieval、cell retrieval、Program-Aided Solver；第 4 节实验；第 6 节限制。

**论文做法：** 检索表 schema 和单元格值，帮助语言模型找到需要的列、关键词及相关信息，再与可程序化访问表格的求解器结合，减少整表编码到提示词的需要。

**设计启示：** 大表应将“找到表和字段”与“对完整表进行计算”分开。行组 chunk 可以定位局部证据，但全局汇总、排序和筛选需要完整数据快照上的计算。

**适用限制：** 论文主要处理表格问答/验证，不是 Excel 文件解析论文，不为多级合并表头、隐藏行、公式缓存或坐标保真提供直接保证。论文也指出高基数/所有单元格值唯一时的最坏复杂度和截断损失问题。因此不默认向量化每个单元格，也不将频率截断后的值索引当全量数据。

<a id="p4"></a>

### P4. ColPali: Efficient Document Retrieval with Vision Language Models

- 作者：Manuel Faysse 等；2024。核验版本：v3，2024-10-07。
- [论文页](https://arxiv.org/abs/2407.01449)；[已读 HTML 全文](https://arxiv.org/html/2407.01449v3)。
- 阅读重点：ViDoRe benchmark、第 4 节视觉 late interaction、第 5.2 节延迟和内存、第 6 节消融。

**论文做法：** 利用视觉语言模型生成页面图像的多向量表示，使用 late interaction 将查询 token 与页面视觉 patch 进行匹配；不要求先把页面的全部视觉内容转成文本再检索。

**设计启示：** 对 PPT/PDF 的图表、版式和视觉关系，可以保留页面/区域图片并加入视觉检索通路，避免只依赖 OCR 和 caption。

**适用限制：** 论文主要论证检索，不等于端到端回答已经正确；命中相关页后仍需要模型读图和证据核验。多向量存储及检索资源不同于单向量文本索引，论文资源数字绑定其实现、模型和硬件，不能直接作为项目预算。注意此处的 late interaction 与 P1 的 Late Chunking 是两种机制。

<a id="p5"></a>

### P5. DePlot: One-shot visual language reasoning by plot-to-table translation

- 作者：Fangyu Liu 等；2022 预印本。核验版本：v1，2022-12-20。
- [论文页](https://arxiv.org/abs/2212.10505)；[已读 HTML 全文](https://arxiv.org/html/2212.10505v1)。
- 阅读重点：第 3 节 plot-to-table 标准化/模型及语言模型推理，第 6 节限制。

**论文做法：** 将图表图片转换为线性化表格，再由语言模型对转换结果推理。

**设计启示：** 对没有可用原生数据的统计图，将视觉识别与后续计算分开；保存图像、转换表和出处，有利于检查错误来自哪里。

**适用限制：** 论文指出结果高度依赖转换准确率，域外泛化仍存在问题；不适用于没有明确潜在文本表示的所有图像，并讨论了颜色、朝向等布局属性丢失。不能以该方法代替流程图、架构图、照片的统一理解，也不能把估读值当精确原生值。

<a id="p6"></a>

### P6. OmniDocBench: Benchmarking Diverse PDF Document Parsing with Comprehensive Annotations

- 作者：Linke Ouyang 等；2024 预印本。核验版本：v2，2025-03-25。
- [论文页](https://arxiv.org/abs/2412.07626)；[已读 HTML 全文](https://arxiv.org/html/2412.07626v2)。
- 阅读重点：第 3 节数据和标注、第 4 节评价、第 5 节按内容/文档类型的结果及失败分析。

**论文做法：** 提供多来源 PDF 解析 benchmark，区分文字、公式、表格、阅读顺序等对象，并进行端到端、单任务和属性层面的评价。

**设计启示：** 解析质量不能只用全文编辑距离或最终问答分数概括；应按格式、版式和对象类型诊断。表格结构正确、数字正确、阅读顺序正确、定位正确是不同检查。

**适用限制：** 排名绑定论文中的数据、模型和配置，不保证某工具在业务文件上最好。该 benchmark 面向 PDF 解析，不直接证明 XLSX 公式、DOCX 修订和 PPTX 备注的处理能力。

<a id="p7"></a>

### P7. Introducing Contextual Retrieval

- 来源：Anthropic Engineering，2024-09-19；**厂商工程实验文章，非同行评审论文**。
- [已读官方文章](https://www.anthropic.com/news/contextual-retrieval)。
- 阅读重点：为 chunk 生成上下文的 prompt、Contextual Embeddings/Contextual BM25、Methodology、reranking 和限制条件。

**文章做法：** 结合文档为每个 chunk 生成简短上下文，拼到 chunk 后进入 embedding 和 BM25 索引；文章示例上下文通常为 50—100 tokens，并实验重排。

**设计启示：** 缺少实体、期间或章节背景的块可以尝试上下文增强；标题、表头等确定性元数据应先使用，模型生成上下文作为单独实验。

**适用限制：** 文中 49%/67% 的失败率相对下降来自其语料、模型和检索配置；方法部分采用 `1-recall@20` 等口径，不是普适的回答准确率提升。生成上下文会增加构建/更新成本，也可能增加事实；不能直接复制为本项目收益承诺，更不能混入源文证据。

<a id="p8"></a>

### P8. Lost in the Middle: How Language Models Use Long Contexts

- 作者：Nelson F. Liu 等；2023 预印本。核验页面显示 v3，2023-11-20。
- [已读论文摘要与版本信息](https://arxiv.org/abs/2307.03172)。本条未将摘要页阅读描述为完整复现或全文核验。

**论文发现：** 在其多文档问答和键值检索实验中，相关信息的位置会显著影响模型表现；较长上下文不意味着模型稳定利用所有位置的信息。

**设计启示：** 父块展开要受预算控制；上下文排序、关键信息保留和实际输入记录应该进入评测。

**适用限制：** 不能据此断言所有当前模型都具有相同位置偏差，也不能直接得到某个通用最优 chunk 长度或排序规则。

<a id="p9"></a>

### P9. Docling Technical Report

- 作者：Christoph Auer 等；2024。核验论文页：v5，2024-12-09。
- [已读论文摘要与版本信息](https://arxiv.org/abs/2408.09869)。

**报告范围：** 摘要介绍以 DocLayNet 版面分析、TableFormer 表格结构识别等模型支持的 PDF 转换工具；论文页明确标注为 Docling v1 report。

**设计启示：** 可以将原生解析、版面、表格识别和统一文档表示组合到一个解析模块中，再独立做切块。

**适用限制：** 原始 PDF 技术报告不能作为当前 Docling 所有格式/功能的验证依据。当前 Document IR 和 chunker 的能力以 D1 的官方文档为依据，实际接入仍应固定版本并测样例。

## 3. 格式和工具官方资料

以下均实际读取官方页面。`stable/latest` 是核验时的在线文档入口；实施时必须把库和模型固定到具体版本，不能把这些动态 URL 当作构建版本。

<a id="d1"></a>

### D1. Docling：统一表示与结构化/混合切块

已读：

- [Docling Document](https://docling-project.github.io/docling/concepts/docling_document/)：`texts/tables/pictures`、正文/页眉页脚等结构、父子 JSON pointer、阅读顺序和 provenance。
- [Chunking](https://docling-project.github.io/docling/concepts/chunking/)：BaseChunker、HybridChunker、HierarchicalChunker、LineBasedTokenChunker、重复表头及 overflow 选项。

**可确认能力：** 文档统一表示可存文本、表格、图片及结构树；HybridChunker 在层级切块基础上按 tokenizer 拆分超大块，并可合并相同标题/题注的相邻短块；`contextualize()` 提供 metadata-enriched 序列化。文档还介绍了跨 chunk 重复表头的选项。

**设计边界：** 文档提供 `omit_header_on_overflow` 等选项不代表业务应启用。对于表头决定数值含义的场景，本设计选择缩小行/列范围或明确失败，避免静默丢表头。统一表示本身也不能保证解析产生的层级和阅读顺序正确。

<a id="d2"></a>

### D2. Unstructured：先 partition，再按元素切块

已读：[Chunking 官方文档](https://docs.unstructured.io/open-source/core-functionality/chunking)，重点为 Chunking Basics、basic/by_title、overlap、Recovering Chunk Elements。

**可确认能力：** 按文档元素切块，通常保持完整元素，单个元素超长时才字符串拆分；Table 独立于普通文本块；by_title 使用标题元素分节；`.metadata.orig_elements` 可找回原始元素和各自坐标等 metadata。

**设计边界：**

- `max_characters` 是字符限制，不是 embedding token 限制。
- 后续源码核验确认存在 `max_tokens + tokenizer` 模式、HTML 表格专用切分和 `repeat_table_headers`；不能将当前实现概括为只有字符切分。固定 SHA 与 release 依据见开源实现补充文档。
- 在线文档中的超长表格描述包括 text-splitting；源码依据 HTML/header 信息选择专用路径，没有结构或预算很小时仍可回退。表头重复并不证明业务多级表头已正确识别，也不保证列族、主体键和 Excel 原始行号保真。
- by_title 的小节合并配置可能合并短节；“按标题”并不意味着无需检查实际分节结果。
- chunk 聚合会损失不能压成单值的 metadata，因此必须保留原始元素引用。
- 超大元素拆分在已核验源码中可能主动省略 `.orig_elements` 以控制 payload，不能只靠每块附带原始元素作为唯一证据存储；应有独立源对象和稳定引用。

<a id="d3"></a>

### D3. openpyxl：XLSX 单元格、表格、公式与大文件

| 已读来源 | 已核验内容 | 对切块/计算的影响 |
| --- | --- | --- |
| [load_workbook](https://openpyxl.readthedocs.io/en/stable/api/openpyxl.reader.excel.html) | `data_only` 选择公式或已保存缓存值；read-only 读取 | 公式与缓存分开保存，不能推断缓存最新 |
| [Simple Formulae](https://openpyxl.readthedocs.io/en/stable/simple_formulae.html) | 明确说明 openpyxl 不计算公式 | 需要数值计算时采用独立引擎，不声称读取等于重算 |
| [Editing Worksheets](https://openpyxl.readthedocs.io/en/stable/editing_worksheets.html) | 合并单元格只有左上锚点有值；编辑不自动维护所有依赖 | 合并表头展平属于派生关系；不修改原表后假设公式依赖仍正确 |
| [Worksheet Tables](https://openpyxl.readthedocs.io/en/stable/worksheet_tables.html) | Table 名称、范围与 `ws.tables` | 显式逻辑表优先，但没有 Table 对象不代表没有业务表格 |
| [Cell](https://openpyxl.readthedocs.io/en/stable/api/openpyxl.cell.cell.html) | `coordinate`、1-based row/column、MergedCell | 保留 Excel 原始坐标，区分合并空位和真正空白 |
| [Optimised Modes](https://openpyxl.readthedocs.io/en/stable/optimized.html) | 惰性只读模式、需关闭文件、维度可能错误及修正方式 | 大表可流式；检查声明维度和实际数据，元信息读取需独立核验 |
| [Worksheet](https://openpyxl.readthedocs.io/en/stable/api/openpyxl.worksheet.worksheet.html) | 行遍历、合并区、重复打印标题行/列 | 打印标题可作表头候选，不能直接当业务 schema 真值 |

**来源未提供的保证：** 自动识别表头和单位、跨 Sheet 业务 join、Excel 全功能渲染、透视表刷新和公式完整计算。详细设计对这些功能单列状态与 adapter 能力验证。

<a id="d4"></a>

### D4. python-docx：顺序、表格、样式、图片和页码限制

| 已读来源 | 已核验内容 | 对设计的影响 |
| --- | --- | --- |
| [Document objects](https://python-docx.readthedocs.io/en/latest/api/document.html) | `iter_inner_content()` 按顺序输出顶层段落和表格；普通列表的修订/嵌套限制 | 保持交错顺序并递归；高层列表不是完整 OOXML 覆盖 |
| [Working with Tables](https://python-docx.readthedocs.io/en/latest/user/tables.html) | 合并格、布局网格、行首/尾省略格 | 不能把默认矩阵近似当作原始表格结构；省略格与空单元格分开 |
| [Working with Styles](https://python-docx.readthedocs.io/en/latest/user/styles-using.html) | 内置样式英文名、自定义样式和继承 | 标题识别使用样式/继承/outline/编号联合判断 |
| [Text-related objects](https://python-docx.readthedocs.io/en/latest/api/text.html) | Paragraph/Run 与 RenderedPageBreak；库没有 rendering function | saved page break 不构成稳定页码，页码引用需要固定渲染 |
| [Understanding pictures and other shapes](https://python-docx.readthedocs.io/en/latest/user/shapes.html) | 流式文本层、浮动绘图层和 inline picture 支持边界 | 浮动图、文本框等需补充解析或渲染检查 |

**设计边界：** `iter_inner_content()` 不是承诺覆盖所有修订视图、嵌套节点和图片位置的统一入口。脚注、文本框、公式、修订等须作为独立能力项核验，不能只因文件能打开就标完整。

<a id="d5"></a>

### D5. python-pptx：PPTX 原生对象与 shape 顺序

| 已读来源 | 已核验内容 | 对设计的影响 |
| --- | --- | --- |
| [Working with text](https://python-pptx.readthedocs.io/en/latest/user/text.html) | text frame、paragraph、run 及段落层级 | 原生文本直接读取；保留要点层级 |
| [Shapes](https://python-pptx.readthedocs.io/en/latest/api/shapes.html) | `has_table/has_chart`、Picture.image、GroupShape、位置；SlideShapes 为 z-order | 原生表格/图表和图片可访问；递归组对象；不能把遍历顺序当阅读顺序 |
| [Charts](https://python-pptx.readthedocs.io/en/latest/api/chart.html) | chart/plots/categories/series 以及受支持系列的名称和值 | 可读部分图表数据；能力受图表类型/实现限制 |
| [Working with Notes Slides](https://python-pptx.readthedocs.io/en/latest/user/notes.html) | `has_notes_slide`、`notes_text_frame`，部分 accessor 可创建 notes | 只读提取先检查已有备注，避免为了访问而修改文档结构 |

**设计边界：** “支持 PPTX”不能概括为支持全部 SmartArt、复杂组合、图表、嵌入对象、视频和动画。原生文字可读也不表示图片内容和视觉关系已经理解。

<a id="d6"></a>

### D6. Microsoft Open XML：格式结构的一手说明

已读：

- [Structure of a WordprocessingML document](https://learn.microsoft.com/en-us/office/open-xml/word/structure-of-a-wordprocessingml-document)：document/body/paragraph/run/text；header、footer、comment、footnote、endnote、text box 等不同内容区域。
- [Structure of a PresentationML document](https://learn.microsoft.com/en-us/office/open-xml/presentation/structure-of-a-presentationml-document)：presentation、slide、master/layout、shape、picture、table、notes 等不同 part/对象，以及动画/音视频等扩展内容。
- [Structure of a SpreadsheetML document](https://learn.microsoft.com/en-us/office/open-xml/spreadsheet/structure-of-a-spreadsheetml-document)：workbook/worksheet、table、pivot/cache、formula、shared string 等结构。

**可确认结论：** 这些格式包含原生结构，不应一律先转成没有来源关系的纯文本。主正文或单一对象集合不等于文件全部内容。

**设计边界：** 本组文档说明 Open XML，不证明旧二进制 `.doc/.xls/.ppt` 的转换无损，也不证明任何解析库已实现所有结构。固定转换环境、保留原件和做转换后验收，是本文的工程建议。

<a id="d7"></a>

### D7. pypdf：PDF 文字提取的范围与困难

已读：[Extract Text from a PDF](https://pypdf.readthedocs.io/en/stable/user/extract-text.html)，重点为提取困难、visitor、OCR、Digitally-born vs. Scanned PDF files。

**可确认结论：** PDF 的内容适合显示/打印，并不天然携带可靠语义结构；原生、扫描和带 OCR 层的 PDF 应区分；pypdf 不是 OCR 软件。表格、合并格、脚注、公式、空白和线性阅读顺序等都存在还原难题。

**设计启示：** 原生提取优先，但要检查质量；扫描区域用 OCR；混合页面按区域处理并去重；复杂表格结构和阅读顺序要单独验收。

<a id="d8"></a>

### D8. RFC 4180：CSV 引号、记录和字段

已读：[RFC 4180 原文](https://www.rfc-editor.org/rfc/rfc4180.txt)，第 2 节 Definition of the CSV Format 及第 3 节 charset/header 说明；Y. Shafranovich，2005，Informational RFC。

**可确认结论：** header 可选；引号字段允许包含逗号和换行，双引号以双写转义；实际实现存在差异，charset 和表头状态需明确。

**设计启示：** 先用适配 dialect 的 parser 形成逻辑记录，再按完整记录切块；逻辑记录编号与物理行号分开保存。RFC 4180 不是所有 TSV/分号 CSV/区域格式的统一保证，需要单独 profile。

## 4. 策略优先级和证据强度

| 级别 | 可以据此做什么 | 本设计中的例子 |
| --- | --- | --- |
| 格式/接口事实 | 作为 adapter 能力与限制的依据，锁版本后验收 | PPTX 原生文本读取、公式不计算、DOCX 不渲染、CSV 跨行字段 |
| 论文实验中的有效方法 | 建立候选方案并进行同预算对照 | Late Chunking、RAPTOR、TableRAG、ColPali、DePlot |
| 厂商工程实验 | 作为实现思路和可复现实验候选 | Contextual Retrieval；收益数字不移植为承诺 |
| 综合工程建议 | 写成明确接口、数据不变量和验收样例 | 标题/单位继承、二维表分片、原文定位、增量依赖、错误降级 |
| 待业务确认的参数 | 在开发集上选择，在保留集上报告 | chunk 大小、重叠、列族、展开深度、最终文本和视觉预算 |

建议先实现有明确格式依据且便于验收的结构提取、来源定位、表头/标题继承和完整表计算，再按实际失败类型选择研究增强。具体实施顺序和验收矩阵见配套详细设计。

[P1]: #p1
[P2]: #p2
[P3]: #p3
[P4]: #p4
[P5]: #p5
[P6]: #p6
[P7]: #p7
[P8]: #p8
[P9]: #p9
[D1]: #d1
[D2]: #d2
[D3]: #d3
[D4]: #d4
[D5]: #d5
[D6]: #d6
[D7]: #d7
[D8]: #d8

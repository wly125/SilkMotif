# SilkMotif

**中国传统丝绸纹样数据集及基准评测**  
*A Dataset and Benchmark for Traditional Chinese Silk Motifs*

<p align="center">
  <img alt="SilkMotif 数据集概览" src="assets/overview.png" width="86%">
</p>

<p align="center">
  <a href="#基元与基元-grounding">基元 Grounding</a> · <a href="#数据集">数据集</a> · <a href="#数据划分">数据划分</a> · <a href="#数据获取">数据获取</a> · <a href="#english-overview">English</a>
</p>

## 简介

SilkMotif 面向传统丝绸纹样的文化信息整理、视觉分析与设计复用，建立了融合历史图文资料、结构化文化语义、构图属性和基元位置标注的数据集。

数据集基于《中国古代丝绸设计素材图系》全十卷，通过图文配对、多模态模型辅助标注、人工核验及专业设计师复核构建。其中 1,392 幅纹样复原图经过基元实例标注，可用于单图无模板基元定位研究。

## 基元与基元 Grounding

**基元（Motif）** 是在给定设计层级下，主体及其必要构成关系完整、能够独立复用的局部纹样单元。例如缠枝花卉纹样中的花、叶和枝条若共同形成一个完整构图，则基元范围应覆盖其必要连接关系。每幅评测图像由设计师复核的参考基元确定参考设计层级。

**基元 Grounding（Motif Grounding）** 指从单幅纹样图像中定位符合该设计层级的完整基元实例。任务采用单图无模板设定，模型仅以纹样图像作为视觉输入，按优先级输出至多五个矩形候选框。参考基元用于确定标注层级和评价目标。人工确认框标记该层级下的有效实例。预测框可与同一图像的任一确认框匹配，定位准确性与排序表现使用 IoU 等指标评估。

## 数据集

| 数据组成 | 数量 |
| :--- | ---: |
| 全部图像 | **8,422** |
| 原书图像 | 3,035 |
| 参考基元裁图 | 1,392 |
| 派生裁图 | 3,995 |
| 纳入检测基准的纹样复原图 | **1,392** |
| 人工确认的实例框 | **9,668** |

基准中的每幅纹样复原图均关联设计师复核的参考基元、同一设计层级的实例位置及结构化属性，包括纹样类别、年代、构成结构、象征寓意和文化背景。图文记录保留原书卷册、页码及对应关系。

<p align="center">
  <img alt="数据集构建与标注流程" src="assets/dataset-construction.png" width="100%"><br>
  <em>SilkMotif 数据集的构建与标注概况（论文图 2）</em>
</p>

### 数据样例

<p align="center">
  <img alt="历史实物照片、纹样复原图、参考基元及结构化属性" src="assets/dataset-examples.png" width="100%"><br>
  <em>历史实物、复原图、参考基元及属性标注（论文图 9）</em>
</p>

绿色框表示部分人工确认的同一设计层级下的基元实例。

## 数据划分

按原书页分组进行数据划分，同一页图像均归入同一集合。

| 数据划分 | 纹样复原图 |
| :--- | ---: |
| 训练集 / Train | 809 |
| 验证集 / Validation | 271 |
| 测试集 / Test | 277 |
| 早期开发集 / Early development | 35 |
| **合计** | **1,392** |

## 数据获取

SilkMotif 按十卷独立组织，包含高清 PNG 图像、结构化属性 JSON、人工确认的 Grounding 坐标 CSV 和 JSON，以及派生裁图索引。**SilkMotif v1.0 数据包已发布。** 请在 [GitHub Release v1.0](https://github.com/wly125/SilkMotif/releases/tag/v1.0) 下载完整数据，或通过下表按卷下载。

| 卷册 | 原书图像 | 参考基元 | 派生裁图 | 确认框 | 数据包 |
| :--- | ---: | ---: | ---: | ---: | :--- |
| 暗花卷 | 337 | 146 | 571 | 1,223 | [SilkMotif-AH.zip](https://github.com/wly125/SilkMotif/releases/download/v1.0/SilkMotif-AH.zip) |
| 汉唐卷 | 305 | 150 | 557 | 1,561 | [SilkMotif-HT.zip](https://github.com/wly125/SilkMotif/releases/download/v1.0/SilkMotif-HT.zip) |
| 辽宋卷 | 232 | 108 | 321 | 541 | [SilkMotif-LS.zip](https://github.com/wly125/SilkMotif/releases/download/v1.0/SilkMotif-LS.zip) |
| 金元卷 | 280 | 126 | 411 | 2,252 | [SilkMotif-JY.zip](https://github.com/wly125/SilkMotif/releases/download/v1.0/SilkMotif-JY.zip) |
| 锦绣卷 | 346 | 170 | 399 | 501 | [SilkMotif-JX.zip](https://github.com/wly125/SilkMotif/releases/download/v1.0/SilkMotif-JX.zip) |
| 图像卷 | 505 | 181 | 650 | 1,054 | [SilkMotif-TX.zip](https://github.com/wly125/SilkMotif/releases/download/v1.0/SilkMotif-TX.zip) + [SilkMotif-TX-derived.zip](https://github.com/wly125/SilkMotif/releases/download/v1.0/SilkMotif-TX-derived.zip) |
| 小件绣品卷 | 283 | 141 | 39 | 143 | [SilkMotif-XJ.zip](https://github.com/wly125/SilkMotif/releases/download/v1.0/SilkMotif-XJ.zip) |
| 少数民族卷 | 292 | 145 | 398 | 1,595 | [SilkMotif-SM.zip](https://github.com/wly125/SilkMotif/releases/download/v1.0/SilkMotif-SM.zip) |
| 绒毯卷 | 172 | 83 | 213 | 293 | [SilkMotif-RT.zip](https://github.com/wly125/SilkMotif/releases/download/v1.0/SilkMotif-RT.zip) |
| 装裱锦绫卷 | 283 | 142 | 436 | 505 | [SilkMotif-ZB-base.zip](https://github.com/wly125/SilkMotif/releases/download/v1.0/SilkMotif-ZB-base.zip) + [SilkMotif-ZB-derived.zip](https://github.com/wly125/SilkMotif/releases/download/v1.0/SilkMotif-ZB-derived.zip) |
| **合计** | **3,035** | **1,392** | **3,995** | **9,668** | |

发布清单与校验文件

- [release-manifest.json](https://github.com/wly125/SilkMotif/releases/download/v1.0/release-manifest.json)
- [SHA256SUMS.txt](https://github.com/wly125/SilkMotif/releases/download/v1.0/SHA256SUMS.txt)

### 文件结构与标注格式

每卷文件夹包含：

- `原图+历史实物图/` — 纹样复原图及历史实物图。
- `基元图/` — 设计师确认的参考基元裁图。
- `数据增强图/` — 派生裁图，含完整基元裁图和互补裁图；图像卷及装裱锦绫卷分别提供主包和派生裁图包，两包解压至同一位置即可合并。
- `<卷名>.json` — 原文说明、图像路径、文化属性、图像关系及视觉属性。
- `<卷名>_坐标标注.csv` 与 `grounding.json` — 每条基元定位记录的图像路径、数据划分、宽高及全部确认框。
- `derived_index.json` — 派生裁图与原始 pair_id 的关联。

Grounding 框采用 0-based half-open 像素坐标 `[x1, y1, x2, y2]`，其中 `0 ≤ x1 < x2 ≤ width`，`0 ≤ y1 < y2 ≤ height`。坐标以 `grounding.json` 的 `benchmark_image` 为准；`reference_motif` 指向参考基元裁图，`reconstructed_image` 指向纹样复原图。`pair_id` 与 `chunk_id` 分别用于跨文件匹配和关联语义记录。

金元卷的 JY0051 另附论文评测使用的 930 × 658 历史输入快照，坐标与该快照匹配。原始复原图仍保留于数据集，此额外评测快照不计入 8,422 张图像。

原始图文资料来自《中国古代丝绸设计素材图系》（中国丝绸博物馆，2019，赵丰总主编，浙江大学出版社）。原书图版及相关出版资料的版权归相应权利人所有。数据包当前位于私有仓库，需获得访问权限方可下载。

## English overview

SilkMotif is a dataset and benchmark for the analysis and design-oriented reuse of traditional Chinese silk patterns. It integrates historical image-text correspondences, structured cultural and compositional attributes, reference motif crops reviewed by professional designers, and manually verified motif instances.

The collection comprises **8,422 images**. The template-free localization benchmark comprises **1,392 reconstructed patterns** and **9,668 verified instance boxes**. A **motif** is a structurally complete, independently reusable design unit at a specified design level. **Motif grounding** localizes complete instances that correspond to that level, given only a single pattern image. The designer-reviewed reference motif defines the target design level for annotation and evaluation. Models return up to five ranked rectangular candidates, which are compared against the verified instance boxes.

The benchmark is split by source page into 809 training, 271 validation, 277 test, and 35 early development images.

The ten volumes are packaged separately with PNG images, structured semantic JSON, grounding CSV/JSON annotations, and a derived-crop index. Grounding coordinates are zero-based, half-open pixel coordinates in xyxy format, relative to the benchmark image. Download information is provided in the Data Access section.

## 论文与引用 / Paper & Citation

**SilkMotif: A dataset and benchmark for traditional Chinese silk motifs**

Liuye Wang, Huanda Lu, Xin Yu, Meng Sun, Yuxuan Zhao, Dongming Lu, and Fangyu Wu.

正式出版信息将在论文发表后更新。项目相关问题可联系第一作者 Liuye Wang（Liuye.Wang24@student.xjtlu.edu.cn）。

# SilkMotif

**中国传统丝绸纹样数据集及基准评测**  
*A Dataset and Benchmark for Traditional Chinese Silk Motifs*

<p align="center">
  <img alt="SilkMotif 数据集概览" src="assets/overview.png" width="86%">
</p>

<p align="center">
  <a href="#数据集">数据集</a> · <a href="#数据划分">数据划分</a> · <a href="#数据获取">数据获取</a> · <a href="#english-overview">English</a>
</p>

## 简介

SilkMotif 面向传统丝绸纹样的文化信息整理、视觉分析与设计复用，建立了融合历史图文资料、结构化文化语义、构图属性和基元位置标注的数据集。基元指在给定设计层级下主体及其必要构成关系完整、能够独立复用的纹样单元。

数据集基于《中国古代丝绸设计素材图系》全十卷，通过图文配对、多模态模型辅助标注、人工核验及专业设计师复核构建。其中 1,392 幅纹样复原图经过基元实例标注，可用于单图无模板基元定位研究。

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

<p align="center">
  <img alt="题材与文化语义分布" src="assets/dataset-distribution.png" width="76%"><br>
  <em>纹样题材与文化语义分布（论文图 3）</em>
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

**发布状态：准备中。** 本仓库目前提供项目介绍与论文中的数据展示图。正式数据包、标注文件及基准划分的下载入口将在整理完成后更新于此。

原始图文资料来自《中国古代丝绸设计素材图系》（中国丝绸博物馆，2019，赵丰总主编，浙江大学出版社）。原书图版及相关出版资料的版权归相应权利人所有。正式发布时将在本节说明数据获取方式及使用条款。

## English overview

SilkMotif is a dataset and benchmark for the analysis and design-oriented reuse of traditional Chinese silk patterns. It integrates historical image-text correspondences, structured cultural and compositional attributes, reference motif crops reviewed by professional designers, and manually verified motif instances.

The collection comprises **8,422 images**. The template-free localization benchmark comprises **1,392 reconstructed patterns** and **9,668 verified instance boxes**. Each benchmark image is associated with a reference design unit and its instances at the same design level. The model receives a single reconstructed pattern and returns up to five ranked bounding boxes.

The benchmark is split by source page into 809 training, 271 validation, 277 test, and 35 early development images.

Data and download instructions are being prepared. This repository will be updated with the dataset access information and terms of use.

## 论文与引用 / Paper & Citation

**SilkMotif: A dataset and benchmark for traditional Chinese silk motifs**

Liuye Wang, Huanda Lu, Xin Yu, Meng Sun, Yuxuan Zhao, Dongming Lu, and Fangyu Wu.

正式出版信息将在论文发表后更新。项目相关问题可联系第一作者 Liuye Wang（Liuye.Wang24@student.xjtlu.edu.cn）。

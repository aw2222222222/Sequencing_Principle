# 测序原理动画课 · Sequencing Principle

从一条 DNA 分子出发，跟着动画看测序仪怎样产生数据。每个主题独立成课，可以逐步播放、暂停回看，也可以直接跳到感兴趣的环节。

## 课程目录

| 平台 | 主题 | 学习内容 |
| --- | --- | --- |
| Illumina | [桥式扩增与双端边合成边测序（SBS）](./illumina/paired-end-sbs/index.html) | 双链如何成簇？R1 和 R2 怎样选链？i7、i5 在哪里读取？为什么两端都会读到接头？ |
| Illumina | [从 Y 型接头到 FASTQ：测序原理十二问](./illumina/paired-end-sbs/qa.html) | 搜索问答、查看链方向图，拖动 PE150 滑块区分重叠与读穿，查阅 Trimmomatic 参数。 |

## 如何观看

**只看一课**　打开上表中的文件，在 GitHub 文件页点击 **Download raw file**，保存为 HTML，再用浏览器打开。当前课程可以离线播放。

**保存全部课程**　在仓库首页选择 **Code → Download ZIP**，解压后打开主题目录中的 `index.html` 观看动画，或打开 `qa.html` 阅读配套问答。

## 第一课：跟踪一个 DNA 簇

本课采用经典 MiSeq 双索引 Workflow A，跟踪同一个簇的四组读数。图中的插入片段只有 3 bp，方便逐个碱基核对方向。两条链都标出了 5′ 和 3′，读数栏始终按 5′ → 3′ 排列。

| 观察环节 | 试着回答 |
| --- | --- |
| 双链、捕获、成桥 | 为什么第一次解链会洗掉原始链，成桥后的两条链却都能留下？ |
| 选链、换向 | 看两个固定点上的切点符号。读 R1 时留下哪条链？读 R2 的模板从哪里来？ |
| i7、i5 | 看上方的文库地图。仪器怎样从不同位置开始读取两个样本索引？ |
| R1、R2 | 把每端读长从 3 bp 调到 4 bp。黄色碱基出现在原始读段的哪一端？ |

**核对读数**　把每端读长调到 6 bp。对照下表，检查两端各读入了几个接头碱基。

| 读段 | 插入片段 | 读入的接头 | 原始读段（5′ → 3′） |
| --- | --- | --- | --- |
| R1 | ACT | AGA | ACTAGA |
| R2 | AGT | AGA | AGTAGA |

示例索引为 I1（i7）`ACGA` 和 I2（i5）`GCTA`。这两个索引各有独立的读取窗口。不同平台的 i5 方向和读取顺序可能不同，具体说明见课程末尾。

## 新增和维护课程

按平台分目录，同一平台下按主题拆分。目录使用小写英文，多个单词用短横线连接。

```text
Sequencing_Principle/
├── README.md
└── illumina/
    └── paired-end-sbs/
        ├── index.html
        └── qa.html
```

1. **确定位置**。沿用已有平台目录，或新增平台。例如 PacBio HiFi 可放在 `pacbio/hifi/`，纳米孔测序可放在 `oxford-nanopore/nanopore-sequencing/`。
2. **保存课程**。统一用 `index.html` 作为入口。需要图片、脚本或视频时，放入该主题的 `assets/`，使用相对路径。资料较多时可在主题内增加 `README.md`。
3. **注明适用范围**。写清平台或机型、示例假设、图中省略的步骤和参考资料。涉及序列时标出 5′、3′ 和读取方向。
4. **更新总目录**。在上方课程表增加一行，链接到课程入口。提交前从本地打开页面，检查播放、跳转、示例读数和资源链接。
5. **更新已有课程**。直接修改原目录中的文件，用 Git 提交记录保留历史版本，方便已有链接继续使用。

## 第一课参考资料

- [Illumina · 双端测序中的索引读取流程](https://knowledge.illumina.com/library-preparation/general/library-preparation-general-reference_material-list/000002099)
- [Illumina · 不同文库的接头修剪序列](https://knowledge.illumina.com/library-preparation/general/library-preparation-general-reference_material-list/000001314)
- [表面固定寡核苷酸的选择性切除示例](https://patents.google.com/patent/US20190352327/en)

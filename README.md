[![YouTube English Channel](https://img.shields.io/badge/YouTube-InkStar%20Quant%20(EN)-red?style=for-the-badge&logo=youtube)](https://www.youtube.com/@InkStarQuant)
[![YouTube Chinese Channel](https://img.shields.io/badge/YouTube-%E5%A2%A8%E7%82%B9%E6%88%90%E6%98%9F%20%7C%20%E5%A4%A7%E9%98%9F%E9%95%BF%20(CN)-C8483B?style=for-the-badge&logo=youtube)](https://www.youtube.com/@InkIntoStarsCN)
[![Ink into Stars ML 108](https://img.shields.io/badge/Open%20Book-%E5%A2%A8%E7%82%B9%E6%88%90%E6%98%9F%E6%9C%BA%E5%99%A8%E5%AD%A6%E4%B9%A0108%E8%AE%B2-E3A857?style=for-the-badge&logo=github)](https://github.com/augustfu-droid/ml108)
[![Official Store](https://img.shields.io/badge/Official%20Store-kestreldevtools.site-0EA5E9?style=for-the-badge)](https://kestreldevtools.site/#books)

> 🎬 **作者官方视频频道（4K 手算推导与硬核产业架构解析）**：[YouTube 中文频道 (`@InkIntoStarsCN`)](https://www.youtube.com/@InkIntoStarsCN) ｜ [YouTube English (`@InkStarQuant`)](https://www.youtube.com/@InkStarQuant) ｜ 📖 [《墨点成星：机器学习一百零八讲》开源书稿 (`ml108`)](https://github.com/augustfu-droid/ml108) ｜ [《算法的结构与证明》62 页试读](https://kestreldevtools.site/sample/)

---

# 芯片产业链全栈技术图谱与演进架构

## The Semiconductor Full-Stack Technology Map

**v1.14 · 2026-12-03**　

从晶圆上的一个器件，到装有数十颗加速器的机架，全书沿同一条产业链讨论设计、制造、封装、存储、计算和软件。十卷涵盖第 0–39 章与附录 A–H。英文版按同一章节架构独立编写，含英文算例、图表解释和来源。

Across ten volumes, the book follows a chip from device physics to a working system. Both editions cover Chapters 0–39 and Appendices A–H. The English editorial edition includes worked examples, technical comparisons and source notes.

## 免费试读 / Free samples

- [中文试读 PDF · 19 页](芯片产业链全栈技术图谱_v1.14_免费试读样章.pdf)
- [English sample PDF · 18 pages](Semiconductor_Full_Stack_Map_v1.14_Free_Sample_EN.pdf)
- [四张精选架构图 / Four selected figures](figures/README.md)

两份试读均收录执行摘要、全书卷目，以及卷一和卷二的第 0–4 章。Both samples include the executive overview, the volume contents and the first five chapters on industry structure, design automation, IP and chiplets.

完整技术图谱包的价格、内容及当前交付版本见原商品页。For the full technical bundle and its delivery details, see the [Kestrel DevTools 书库 / bookstore](https://kestreldevtools.site/#books) · [Creem 商品页 / product page](https://www.creem.io/product/prod_35yiH6unmDrDY91mPxBdhO).

## 本版更新 / In this edition

- **先进制程与封装 / Logic and packaging.** 台积电披露，第三季度 2nm 工艺占其晶圆收入的 8%。芯片面积继续增大，CoWoS 供给也要分别跟踪中介层、基板和测试。TSMC reported that 2nm accounted for 8% of Q3 wafer revenue. The packaging chapter follows interposer supply, substrates and final test separately. [TSMC Q3](https://investor.tsmc.com/english/quarterly-results/2026/q3) · [GlobalFoundries](https://gf.com/news-and-events/news/globalfoundries-reaches-agreement-to-establish-us-based-supply-of-silicon-interposers-for-advanced-ai-packaging/)
- **HBM 与机架 / Memory and racks.** SK hynix 披露 HBM4 出货加快。HBM4E 的样品进展另列。第 22 章将 Vera Rubin 机架出货与 Oracle 云端可用性对照。SK hynix reported accelerating HBM4 shipments. Chapter 15 distinguishes HBM4 from HBM4E samples, and Chapter 22 follows Vera Rubin from shipment to cloud availability. [SK hynix Q3](https://news.skhynix.com/en/q3-2026-business-results/) · [Oracle Cloud](https://blogs.oracle.com/cloud-infrastructure/nvidia-vera-rubin-vera-cpus-oci)
- **资本开支 / Capital spending.** 附录 G 对齐四家云厂商的 7–9 月期间，逐项标注季度支出、全年指引和融资租赁。Appendix G compares the same July–September period for four cloud operators, with quarterly spending, full-year guidance and finance leases shown separately. [Microsoft FY2027 Q1](https://www.microsoft.com/en-us/investor/events/fy-2027/earnings-fy-2027-q1)
- **国产供应链 / Domestic suppliers.** 拓荆披露，Dione 300 eX 晶圆键合设备已通过客户验证。第 1 章说明后续验收和复购应查哪些记录。Piotech reported customer qualification of its Dione 300 eX wafer bonder. Chapter 1 shows how to follow that qualification through acceptance and repeat orders. [拓荆科技三季报 / Q3 filing, p. 2](https://static.cninfo.com.cn/finalpage/2026-10-29/1225636861.PDF)

附录 G 从技术性能和成本出发，依次核对客户验证、产能与良率、平均售价，再将收入和毛利与现金流对照。读者可以使用附录末尾的十二字段研究卡复核一个细分市场。Appendix G links performance and cost to qualification, capacity, yield and selling price, then reconciles revenue and margin with cash flow. Its twelve-field worksheet can be applied to a single market.

## 全书目录 / Contents

| 卷 / Volume | 章 / Ch. | 中文 | English |
|---|---:|---|---|
| **I** · 导论与全景框架 / Introduction and Industry Architecture | 0 | 导论：摩尔定律的系统级重构与全栈技术演进范式 | Beyond Geometric Scaling: A Full-Stack View |
|  | 1 | 半导体产业链全景图与价值链解构 | The Industry Map and the Distribution of Value |
| **II** · 上游基石——设计、IP 与 EDA / Design, IP, and EDA | 2 | 电子设计自动化（EDA）：算法、工具链与生态 | Electronic Design Automation: Algorithms and Ecosystems |
|  | 3 | 半导体 IP（知识产权）生态 | Semiconductor IP: Reusable Knowledge and Its Economics |
|  | 4 | Chiplet 与 UCIe：从单片 SoC 到芯粒生态 | Chiplets and UCIe: From Monolithic SoCs to Modular Systems |
| **III** · 底层物理与材料突破 / Physics and Materials | 5 | 硅基半导体的物理极限 | The Physical Limits of Silicon |
|  | 6 | 第三代半导体：宽禁带材料 SiC 与 GaN | Wide-Bandgap Semiconductors: SiC and GaN |
|  | 7 | 二维半导体与新材料体系 | Two-Dimensional and Emerging Materials |
|  | 8 | 硅基衬底与半导体材料供应链 | Wafers and the Semiconductor Materials Supply Chain |
| **IV** · 前道工艺与制造 / Front-End Manufacturing | 9 | 光刻：产业链的"皇冠明珠" | Lithography: Optics, Throughput, and Process Economics |
|  | 10 | 晶体管架构演进：从 Planar 到 CFET | Transistor Architecture: Planar, FinFET, Nanosheet, and CFET |
|  | 11 | 背面供电网络（BSPDN）：能量传输的革命 | Backside Power Delivery |
|  | 12 | 前道关键工艺设备 | The Core Front-End Equipment Set |
|  | 13 | 晶圆代工（Foundry）格局与技术节点 | Foundries and Technology Nodes |
| **V** · 中道与先进封装 / Advanced Packaging | 14 | 先进封装技术全景 | The Advanced-Packaging Landscape |
|  | 15 | HBM：高带宽存储的产业链革命 | HBM: Memory as a System Constraint |
|  | 16 | 共封装光学（CPO）与硅光产业 | Co-Packaged Optics and Silicon Photonics |
|  | 17 | 封测产业（OSAT）格局 | OSAT: Assembly, Test, and Integration Economics |
| **VI** · 互连与存储体系重构 / Interconnect and Memory | 18 | Die-to-Die（D2D）互连与片间互联标准 | Die-to-Die Links and System Interconnects |
|  | 19 | CXL 与存储分层重构 | CXL and Memory Hierarchies |
|  | 20 | 存储芯片产业全景 | DRAM, NAND, and Emerging Memories |
| **VII** · 下游计算节点 / Computing Architectures | 21 | 通用 CPU 架构演进 | General-Purpose CPUs |
|  | 22 | GPU 与 AI 加速器 | GPUs and AI Accelerators |
|  | 23 | ASIC 与 TPU：超大客户的"专属硅" | Custom ASICs and Cloud Accelerators |
|  | 24 | 边缘 NPU 与端侧 AI | Edge NPUs and On-Device AI |
|  | 25 | 晶圆级与数据流引擎 | Wafer-Scale and Dataflow Engines |
|  | 26 | 类脑计算（Neuromorphic）与脉冲神经网络 | Neuromorphic Computing and Spiking Networks |
|  | 27 | 光子计算与下一代范式 | Photonic Computing |
|  | 28 | 量子计算的产业图景（前瞻篇） | Quantum Computing: An Industrial Perspective |
| **VIII** · 软件栈与软硬协同 / Software and System Enablement | 29 | AI 编译器与运行时 | AI Compilers, Libraries, and Runtimes |
|  | 30 | 操作系统、固件与安全 | Operating Systems, Firmware, and Security |
| **IX** · 应用驱动与终端市场 / Applications and End Markets | 31 | AI 数据中心：超级算力底座 | AI Data Centers |
|  | 32 | 智能驾驶与汽车电子 | Automotive Electronics and Automated Driving |
|  | 33 | 手机/PC/可穿戴/AR/VR | Phones, PCs, Wearables, and Spatial Computing |
|  | 34 | 工业、机器人与边缘智能 | Industry, Robotics, and Edge Intelligence |
|  | 35 | 通信与卫星 | Communications and Satellites |
| **X** · 地缘政治与产业框架 / Geopolitics and Research Practice | 36 | 全球半导体地缘格局 | The Geopolitical Structure of Semiconductors |
|  | 37 | 供应链风险与重构 | Supply-Chain Risk and Reconstruction |
|  | 38 | 产业研究方法论与跟踪框架 | A Research and Monitoring Framework |
|  | 39 | 产业研究方法论 | Sources, Tools, Fieldwork, and Research Discipline |
| **附录 / Appendices** | A | 核心术语词汇表（中英对照） | Core Terminology |
|  | B | 关键路线图汇总 | Roadmaps as Evidence Tables |
|  | C | 半导体产业链代表环节与公开观察对象 | Representative Industry Roles |
|  | D | 关键会议与时间窗口日历 | Conferences and Observation Windows |
|  | E | 阅读清单 | A Reading Program |
|  | F | 综合参考文献库 | Reference Library and Source Roles |
|  | G | 从技术地图到财报与估值地图 | From Technology to Financial Statements and Valuation |
|  | H | 关键事实与信源说明 | High-Impact Claims and Evidence Boundaries |

## 版本记录 / Edition history

- **v1.14（2026-12-03）**　新增中英文版、秋季产业披露和双语精选图。Both language editions cover the December evidence cutoff.
- **v1.13-public（2026-09-04）**：填补 ASIC 设计服务商章节，补全主要设计服务与 EDA 厂商公开财报数据口径及 143 页 A4 排版 QA 复核。 Added ASIC design services, reconciled vendor financial measures and checked the 143-page Chinese edition.
- **v1.12-public（2026-08-27）**：更新最新一代 AI 算力节点量产证据与光互连交付信号。 Updated production evidence for AI systems and optical-interconnect deliveries.
- **v1.11-public（2026-08-14）**：回填 HBM4 量产/出货与 HBM4E 样品进度及主要云厂商公开资本开支口径。 Recorded HBM4 shipments, HBM4E samples and cloud capital-spending definitions.
- **v1.10-public / v1.9-public（2026-07 / 08）**：重建 154/147 页 A4 排版，引入 13 张高清架构图谱与 F/A/J 证据分层框架。 Introduced 13 architecture figures and an evidence framework for facts, assumptions and judgments.
- **v1.0 – v1.8（2026-06）**：初版公开发布、清理全部证券标识、增补 13 张图表与韬（τ）定律一手文献核验。 Published the first editions, added 13 figures and checked the primary reference for the tau law.

[v1.13 中文试读 / Archived Chinese sample](芯片产业链全栈技术图谱_v1.13_免费试读样章.pdf)

## 使用说明 / Use

本报告用于工程研究与学习。公开试读及精选图欢迎署名引用。相关公司均为产业案例。Readers may quote the samples and figures with attribution. Company examples illustrate technology and industry economics. This publication provides no securities recommendations.

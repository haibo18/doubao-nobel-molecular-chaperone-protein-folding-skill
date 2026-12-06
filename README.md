# 分子伴侣介导的蛋白折叠：Hsp70/DnaK 与 GroEL–GroES 伴侣素折叠机器

- 日期 / date: 2026-12-06 19:09 (Asia/Shanghai)
- 学科 / field: 化学（Chemistry）— 生物化学 / 细胞内蛋白折叠机器
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

蛋白质必须折叠成特定三维结构才能发挥功能。1950 年代 Christian Anfinsen 的经典实验表明，纯化蛋白在去除变性剂后可在试管中自发复性，一级氨基酸序列包含形成天然结构所需的信息；这一结论长期被推广为“胞内折叠同样可自发完成”。

1989 年前后，F. Ulrich Hartl（当时在慕尼黑大学，后任职马普生物化学研究所）与 Arthur L. Horwich（耶鲁大学医学院）在酵母线粒体突变体中发现：前体蛋白能够成功跨膜导入线粒体，却不能正确折叠与组装；对应的突变基因编码线粒体热休克蛋白 Hsp60，属于与细菌 GroEL 同源的伴侣素（chaperonin）家族。这是首个直接证据，表明活细胞内的蛋白折叠需要结合蛋白——即分子伴侣（molecular chaperone）——的协助，而并非单纯自发过程。

公开研究脉络的里程碑包括：

- Cheng, Hallberg, Horwich（1989），Nature 337, 620–625：线粒体热休克蛋白 Hsp60 对导入酵母线粒体的蛋白组装是必需的。
- Ostermann, Horwich, Neupert, Hartl（1989），Nature 341, 125–130：线粒体蛋白折叠需要与 Hsp60 形成复合物并依赖 ATP 水解；以导入线粒体的二氢叶酸还原酶（DHFR）为模型确立了单体多肽的协助折叠原理。
- Langer, Lu, Echols, Flanagan, Hayer, Hartl（1992），Nature 356, 683–689：DnaK（Hsp70 家族）、DnaJ 与 GroEL 沿伴侣介导的折叠途径先后作用。
- Houry, Frishman, Eckerskorn, Lottspeich, Hartl（1999），Nature 402, 147–154：鉴定了 GroEL 在体内的蛋白底物群体。

已确立的两套主要伴侣系统为：Hsp70（细菌中为 DnaK，辅因子 DnaJ/GrpE）结合新生链或非天然链暴露的疏水片段，防止分子间聚集并辅助折叠；伴侣素 GroEL–GroES 构成双环笼状机器，把底物包裹在隔离腔内，通过 ATP 水解驱动构象循环，为多肽提供一次不受分子间聚集干扰的折叠尝试；线粒体 Hsp60–Hsp10 是同源系统。

认可记录：Hartl 与 Horwich 共享 2011 年拉斯克基础医学研究奖；Hartl 获 2020 年生命科学突破奖，表彰其发现分子伴侣在介导蛋白折叠与防止蛋白聚集中的功能。截至本仓库建立，分子伴侣折叠机器这一方向尚未获得诺贝尔化学奖或生理学或医学奖。

## 待解命题

核心开放问题：能否从多肽序列、共翻译环境与胞内组分，定量预测其折叠路径、对哪一套伴侣系统（Hsp70 或伴侣素）的依赖，以及在何种条件下进入聚集或被质控网络降解？

朴素表述：给定一条新生或变性多肽，是否存在一套可推广的规则，预测它会结合哪些伴侣、经历怎样的 ATP 依赖构象循环、能否在胞内拥挤环境中到达天然态，而不必逐一在细胞内实验试错？

形式化目标（对应 Topic.lean 中的开放命题 stub）：将“存在一套由序列与胞内环境到伴侣协助折叠结果的可预测规则”记为 candidateStatement；当前仅有定性机制图景、局部动力学模型与体外重构结果，完整、可外推的定量规则尚未建立，故命题以 open goal 标记。

## 预期贡献

- 理论层面：连接多肽折叠热力学、胞内大分子拥挤与 ATP 驱动的构象循环，理解蛋白如何在复杂细胞环境中而不是在稀溶液中到达天然态。
- 应用层面：为重组蛋白复性与生产、伴侣辅助折叠制剂、以及错误折叠相关疾病的干预方向提供机理基础；具体疗法仍需独立临床验证。
- 方法层面：折叠路径与底物选择性规则可与计算结构预测、单分子观测和高通量体内实验结合，缩小“体外可折叠”与“胞内可折叠”之间的差距。

## 局限与风险

- 证据强度：胞内折叠高度拥挤，存在共翻译折叠、多结构域分步折叠、辅因子/配体/膜结合等影响；体外重构体系与真实细胞环境存在差异，定量外推须谨慎。
- 仍未解决：伴侣底物的选择性、结合与释放的定量动力学、不同伴侣系统之间的分工与接力规则尚未完全闭合；不得把定性机制表述为普适定量定律。
- 疾病关联：错误折叠与聚集与神经退行性等疾病相关，但伴侣系统在具体疾病中的因果角色与干预窗口仍有未解之处，不写成已证实的临床结论。
- 本仓库不把任何药物、工艺或产品作为已验证结论；应用场景仅为方向性说明。

## 关键资料 References

1. Lasker Foundation, 2011 Basic Medical Research Award: Chaperone-assisted protein folding（Hartl 与 Horwich；含 1989/1992 里程碑论文列表）: https://laskerfoundation.org/winners/chaperone-assisted-protein-folding/
2. Breakthrough Prize 2020, F. Ulrich Hartl（分子伴侣介导折叠与防聚集）: https://breakthroughprize.org/Laureates/2/L3865
3. Ostermann, Horwich, Neupert, Hartl (1989), Protein folding in mitochondria requires complex formation with hsp60 and ATP hydrolysis, Nature 341, 125–130, DOI 10.1038/341125a0: https://www.nature.com/articles/341125a0
4. Cheng, Hallberg, Horwich (1989), Mitochondrial heat-shock protein hsp60 is essential for assembly of proteins imported into yeast mitochondria, Nature 337, 620–625, DOI 10.1038/337620a0: https://www.nature.com/articles/337620a0
5. Hartl, F. U. (2011), Chaperone-assisted protein folding: the path to discovery from a personal perspective, Nature Medicine 17, 1206–1210: https://www.nature.com/articles/nm.2467
6. Molecular Mechanism of Protein Folding in the Cell（Hsp70 与 GroEL–GroES 系统综述）, Cell, 2011: https://www.cell.com/fulltext/S0092-8674(11)01011-7

## 仓库结构

- README.md：本中文摘要。
- README.en.md：与中文章节逐条对齐的英文摘要。
- Topic.lean：Lean 4 开放命题 stub（namespace NobelDaily）。
- lakefile.toml：Lake 工程配置，defaultTargets 与 lean_lib 名为 NobelDaily。
- lean-toolchain：固定 Lean 4 工具链版本。
- .gitignore：忽略构建产物与清单文件。
- CHANGELOG.md：版本变更记录（中英双语）。

## 生产与应用场景说明（方向性）

- 研究/复性路线：重组表达蛋白在包涵体中变性后，可在氧化还原缓冲液与伴侣/折叠辅助因子存在下进行体外复性；伴侣系统作为协助折叠的工具被引入复性体系，具体条件须以实验优化为准。
- 应用方向：重组蛋白与酶制剂生产、生物制药中的蛋白质量控制、以及错误折叠相关疾病的机理研究与干预探索；不代表已获批或已临床验证的疗法。

## 诚实边界

- “有望获奖”是基于公开研究热度、影响力与既有里程碑的选题判断，不构成获奖预测，也不代表本仓库提出了原创科研成果。
- 云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 标记开放目标，不代表已完成证明。
- 本仓库不存储、不提交任何凭证、token 或密码。

## 许可 / License

Apache-2.0。详见仓库内许可声明；文献与第三方资料版权归原作者所有。

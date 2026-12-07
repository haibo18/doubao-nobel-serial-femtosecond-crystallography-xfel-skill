# XFEL 串行飞秒晶体学（Serial Femtosecond Crystallography, SFX）

- 日期 / date: 2026-12-07 19:09 (Asia/Shanghai)
- 学科 / field: Chemistry（化学 / 结构生物学方法）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

传统 X 射线晶体学需要生长足够大、能在辐射损伤前承受 X 射线剂量的单晶；膜蛋白等难结晶样品长期受限于此。X 射线自由电子激光（XFEL，如 SLAC 的 LCLS）产生极亮、飞秒级硬 X 射线脉冲；串行飞秒晶体学让全水化纳米/微晶流体射流逐颗穿过光束，每颗晶体只产生一次衍射“快照”，再把成千上万张图样索引、合并为三维数据集。

核心原理为“diffraction before destruction”：脉冲时长短于多数辐射损伤过程的时间尺度，在样品被库仑爆炸或电子损伤破坏之前记录到衍射信号；可在室温、近生理条件下解析结构，并通过 mix-and-inject 等泵浦方式捕捉反应中间体。

### 里程碑证据

- Chapman, H. N.; Fromme, P.; Barty, A.; White, T. A.; Kirian, R. A.; Aquila, A.; Hunter, M. S.; Schulz, J.; DePonte, D. P.; Weierstall, U.; … Neutze, R.; … Spence, J. C. H. 等，“Femtosecond X-ray protein nanocrystallography”, Nature 470:73–77 (2011), DOI 10.1038/nature09750：在 LCLS 用光合系统 I 纳米晶体（约 200 nm–2 μm）收集超过 300 万张衍射图样并组装三维数据集。
- Boutet, S. 等，“High-Resolution Protein Structure Determination by Serial Femtosecond Crystallography”, Science 337(6092):362–364 (2012), DOI 10.1126/science.1217737：溶菌酶微晶高分辨结构，与同步辐射数据吻合。

### 关键研究者与机构

- Henry N. Chapman：DESY 自由电子激光科学中心（CFEL）创始主任，汉堡；2015 年德国研究联合会（DFG）Gottfried Wilhelm Leibniz 奖；2020 年当选英国皇家学会会士；2021 年与 Janos Hajdu、John C. H. Spence 共获瑞典皇家科学院 Gregori Aminoff 晶体学奖。
- Petra Fromme：亚利桑那州立大学（ASU）Regents Professor，Biodesign 应用结构发现中心主任，NSF BioXFEL 科技中心科学主任；2021 年获 Protein Society Anfinsen 奖。
- Richard Neutze：哥德堡大学化学与分子生物学系教授（曾任 Chalmers 理工学院），理论论证了损伤前衍射的可行性；2026 年 5 月逝世。
- John C. H. Spence：ASU，BioXFEL 科学主任；2021 年逝世；与 Hajdu、Chapman 共获 2021 Aminoff 奖。
- Janos Hajdu：乌普萨拉大学；2021 年 Aminoff 奖共享者。

截至建仓，SFX/XFEL 结构生物学方法尚未获得诺贝尔化学奖；2017 年冷冻电镜、2024 年蛋白结构预测 AI 属不同技术路线。

## 待解命题

开放目标：把“飞秒脉冲在辐射损伤时间尺度之前记录有效衍射”这一原理，形式化为可检验的命题（衍射信号存活窗口与脉冲时长、剂量率、损伤动力学之间的关系），并在 Lean 4 中以开放 stub 记录。本仓库仅给出形式化占位，不包含已完成证明。

## 预期贡献

- 为难结晶膜蛋白、GPCR、光合与呼吸复合体、时间分辨反应中间体提供室温结构解析路线，支撑药物靶点结构与分子机制研究。
- 时间分辨 SFX（mix-and-inject、泵浦-探测）有望记录酶催化、配体结合等动态过程的分子“电影”。

## 局限与风险

- SFX 依赖大型 XFEL 装置，机时稀缺、数据量大，图样索引与相位求解仍具挑战；纳米晶生长、样品递送（微射流/喷膜）的背景噪声影响分辨率。
- 室温结构、时间分辨中间体的归属与动力学解释仍需实验与计算交叉验证；本课题不把任何结构结论表述为已证实结果。
- 开放命题的形式化尚未完成；云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过。

## 关键资料 References

- Chapman et al., Femtosecond X-ray protein nanocrystallography, Nature 470:73–77 (2011): https://www.nature.com/articles/nature09750 ；https://doi.org/10.1038/nature09750
- Boutet et al., High-Resolution Protein Structure Determination by Serial Femtosecond Crystallography, Science 337:362–364 (2012): https://www.science.org/doi/abs/10.1126/science.1217737 ；全文 PMC: https://pmc.ncbi.nlm.nih.gov/articles/PMC3788707/
- IUCr 讣告 John C. H. Spence（2021 Aminoff Prize 与 BioXFEL 历史）: https://journals.iucr.org/m/issues/2021/05/00/me6143/
- IUCr 2015 Leibniz Prize for DESY scientist Henry Chapman: http://journals.iucr.org/s/issues/2015/01/00/me0561/
- ASU Biodesign CXFEL / Petra Fromme: https://biodesign.asu.edu/cxfel/research/
- BioXFEL — Petra Fromme: https://bioxfel.org/content/article/63
- Göteborgs universitet, In memoriam Richard Neutze: https://www.gu.se/kemi-molekylarbiologi/in-memoriam-richard-neutze

## 仓库结构

- README.md：中文摘要（本文件）
- README.en.md：英文摘要，与中文章节逐条对齐
- Topic.lean：Lean 4 开放命题 stub（namespace NobelDaily）
- lakefile.toml：Lean 工程配置，lean_lib 名为 NobelDaily
- lean-toolchain：leanprover/lean4:v4.37.0-rc1
- .gitignore：忽略 .lake、*.olean、*.ilean、lake-manifest.json、.lakebuild
- CHANGELOG.md：版本变更记录（中英双语）

## 诚实边界

- “有望获奖”是基于公开研究热度、影响力与既有里程碑的选题判断，不构成获奖预测，也不代表原创科研成果。
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 不代表已完成证明。
- 本仓库不存储、不提交任何凭证、token 或密码。

## 许可

Apache-2.0 License。

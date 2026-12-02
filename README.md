# 碱基编辑与先导编辑：精准基因组编辑（诺奖候选课题）

- 日期 / date: 2026-12-03 07:10 (Asia/Shanghai)
- 学科 / field: Chemistry（化学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved
- 语言 / languages: [中文 README](./README.md) · [English README](./README.en.md)

## 研究背景

2012 年 CRISPR/Cas9 问世后，基因组编辑通常依赖 DNA 双链断裂（DSB），再由细胞的非同源末端连接或同源重组修复完成改写；这一路径伴随插入缺失、脱靶与基因组毒性等问题。第二代精准编辑工具在此基础上绕开双链断裂。

**碱基编辑（Base editing）**：2016 年，Komor 等（David R. Liu 实验室）将切口酶 Cas9（nCas9）与胞嘧啶脱氨酶融合，构建胞嘧啶碱基编辑器（CBE），实现 C•G → T•A 的直接转换；2017 年 Gaudelli 等经定向进化得到腺嘌呤脱氨酶融合的腺嘌呤碱基编辑器（ABE），实现 A•T → G•C 转换。两类编辑器合起来可纠正四类转换型点突变，而不产生 DNA 双链断裂。

**先导编辑（Prime editing）**：2019 年，Anzalone 等在 Liu 实验室报道先导编辑系统（PE），将逆转录酶与 nCas9 融合，由扩展向导 RNA（pegRNA）携带目标序列直接复制到靶位点；无需双链断裂、无需供体 DNA 模板，理论上可实现碱基转换、颠换、插入与缺失。

**转化进展**：碱基编辑器构建体已通过 Addgene 分发给全球数千家实验室；2026 年 10 月，Prime Medicine 宣布利用先导编辑技术首次在人体内直接编辑 DNA，治疗一名威尔逊病患者，首批临床试验结果预计 2027 年公布。Clarivate 引文桂冠类预测名单曾把 David Liu 的碱基编辑与先导编辑工作列为化学奖候选方向之一（第三方预测，非官方结论）。

## 待解命题

核心开放问题（朴素表述）：在不引入 DNA 双链断裂的前提下，编辑器能否在指定基因组位点以高效率、高序列选择性完成目标碱基替换/插入/缺失，并把脱靶编辑与副产物控制在可接受范围内？

形式化目标（Lean 4 stub，见 `Topic.lean`）：在抽象的「编辑器—靶序列—修复结果」模型中陈述「目标位点被唯一定向改写」这一性质；当前仅为开放目标，以 `sorry` 标注，未完成证明。

尚未解决的难点包括：部分靶点编辑效率偏低；RNA 脱靶与 DNA 脱靶的评估；体内递送载体的装载与组织特异性；大片段插入与临床长期安全性。

## 预期贡献

若效率、特异性与递送问题进一步突破，可能为单基因遗传病（如血红蛋白病、代谢类遗传病）提供不依赖双链断裂的治疗路径；并在作物种质改良、模型动物构建与基础研究中扩展精准改写能力。

## 局限与风险

- 「有望获诺奖」是基于公开研究热度、引用影响力与第三方候选名单的选题判断，**不构成获奖预测**，也不代表本仓库取得原创科研成果。
- 2020 年诺贝尔化学奖已授予 CRISPR/Cas9 基础发现；碱基编辑、先导编辑属于其后的第二代工具，奖项归属与是否获奖仍存在不确定性。
- 临床证据仍在早期：人体直接编辑案例刚出现，长期疗效与安全性需等待试验随访数据。
- 云端环境无 Lean 工具链与 Mathlib 预编译缓存；`Topic.lean` 以核心库可表述为限，**不保证 `lake build` 通过**，`sorry` 不代表已完成证明。

## 关键资料 / References

1. 华东师范大学：新一代精准安全的腺嘌呤碱基编辑器 ABE9（CBE/ABE 谱系与脱靶问题综述）. https://www.ecnu.edu.cn/info/1094/61204.htm
2. 先导编辑词条：2019 年 PE 系统；2026 年 10 月 Prime Medicine 人体内直接编辑（威尔逊病），首批结果预计 2027 年. https://m.baike.com/wiki/%E5%85%88%E5%AF%BC%E7%BC%96%E8%BE%91/7702336109128974363
3. 刘如谦词条：2016 年碱基编辑、2019 年先导编辑、Addgene 分发与应用概况. https://m.baike.com/wiki/%E5%88%98%E5%A6%82%E8%B0%A6/19897166
4. Chemistry World：Clarivate 年度引文桂冠名单，碱基编辑、自组装单分子层、蛋白质电子转移入选预测. https://www.chemistryworld.com/news/who-will-in-the-2026-nobel-prize-in-chemistry/4024197.article
5. 《大学化学》：2020 年诺贝尔化学奖回顾——Liu 等将 dCas9/nCas9 与脱氨酶、逆转录酶融合的技术路线. https://www.dxhx.pku.edu.cn/article/2020/1000-8438/20201219.shtml
6. 中国科技网：基因编辑的精准之旅（第二代碱基编辑与引导编辑）. https://www.stdaily.com/web/zhuantiji/content_272556.html

## 仓库结构

```
├── README.md          # 中文摘要
├── README.en.md      # English abstract
├── Topic.lean        # Lean 4 开放命题 stub
├── lakefile.toml
├── lean-toolchain
└── CHANGELOG.md
```

## 许可

文档与代码以 Apache-2.0 分发；Lean 4 与 Mathlib 版权归各自权利人所有。

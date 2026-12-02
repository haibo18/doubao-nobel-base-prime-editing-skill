# Base Editing and Prime Editing: Precision Genome Editing (Nobel-track Topic)

- Date: 2026-12-03 07:10 (Asia/Shanghai)
- Field: Chemistry
- Status: Open — formal statement, NOT proved
- Languages: [中文 README](./README.md) · [English README](./README.en.md)

## Background

After CRISPR/Cas9 emerged in 2012, genome editing typically relied on a DNA double-strand break (DSB), after which cellular non-homologous end joining or homologous recombination repaired the site; this path carries insertions/deletions, off-target edits and genome toxicity. Second-generation precision editing tools bypass the DSB.

**Base editing**: In 2016 Komor et al. (David R. Liu lab) fused a Cas9 nickase (nCas9) to a cytosine deaminase to build a cytosine base editor (CBE) for direct C•G → T•A conversion. In 2017 Gaudelli et al. used directed evolution to obtain an adenine deaminase fusion, the adenine base editor (ABE), for A•T → G•C conversion. Together the two editors address the four transition-type point mutations without producing a DNA DSB.

**Prime editing**: In 2019 Anzalone et al. in the Liu lab reported the prime editor (PE), fusing a reverse transcriptase to nCas9; an extended guide RNA (pegRNA) copies the intended sequence directly into the target site, with no DSB and no donor DNA template, in principle enabling substitutions, transversions, insertions and deletions.

**Translation**: Base editor constructs have been distributed via Addgene to thousands of laboratories worldwide. In October 2026 Prime Medicine announced the first direct in-vivo DNA editing in a human body using prime editing, treating a Wilson disease patient; first clinical trial results are expected in 2027. Clarivate citation-laureate prediction lists have named David Liu's base/prime editing work among candidate directions for the chemistry prize (third-party prediction, not an official statement).

## Proposition

Core open question (plain language): without introducing a DNA DSB, can an editor perform the intended base substitution/insertion/deletion at a specified genomic site with high efficiency and sequence selectivity, keeping off-target edits and by-products within an acceptable range?

Formalization target (Lean 4 stub, see `Topic.lean`): state the property that the target locus is uniquely and directionally rewritten, inside an abstract "editor–target sequence–repair outcome" model. It is currently an open goal marked with `sorry`; no proof is completed.

Unresolved points include: low editing efficiency at some loci; evaluation of RNA and DNA off-target effects; in-vivo delivery carrier loading and tissue specificity; large-fragment insertion and long-term clinical safety.

## Expected Contribution

If efficiency, specificity and delivery are further solved, the approach may offer a DSB-independent therapeutic path for monogenic diseases (e.g., hemoglobinopathies, metabolic genetic disorders), and extend precise rewriting in crop improvement, model-animal construction and basic research.

## Limits and Risks

- "Nobel-track" is a topic judgment based on public research visibility, citation impact and third-party candidate lists. It is **not an award prediction**, nor an original research result of this repository.
- The 2020 Nobel Prize in Chemistry recognized the foundational CRISPR/Cas9 discovery; base editing and prime editing are second-generation tools that followed, and attribution and award likelihood remain uncertain.
- Clinical evidence is still early: direct in-vivo editing cases have only just appeared; long-term efficacy and safety await follow-up trial data.
- The cloud runtime has no Lean toolchain or prebuilt Mathlib cache; `Topic.lean` is limited to what the core library can express, `lake build` is **not guaranteed to pass**, and `sorry` does not denote a completed proof.

## References

1. East China Normal University: next-generation precise and safe adenine base editor ABE9 (CBE/ABE lineage and off-target review). https://www.ecnu.edu.cn/info/1094/61204.htm
2. Prime editing entry: 2019 PE system; October 2026 Prime Medicine direct in-vivo editing (Wilson disease); first results expected 2027. https://m.baike.com/wiki/%E5%85%88%E5%AF%BC%E7%BC%96%E8%BE%91/7702336109128974363
3. David Liu entry: 2016 base editing, 2019 prime editing, Addgene distribution and applications. https://m.baike.com/wiki/%E5%88%98%E5%A6%82%E8%B0%A6/19897166
4. Chemistry World: Clarivate annual citation-laureate list — base editing, self-assembled monolayers, protein electron transfer. https://www.chemistryworld.com/news/who-will-in-the-2026-nobel-prize-in-chemistry/4024197.article
5. University Chemistry: 2020 Nobel Chemistry retrospective — Liu et al. fusing dCas9/nCas9 with deaminases and reverse transcriptase. https://www.dxhx.pku.edu.cn/article/2020/1000-8438/20201219.shtml
6. Science and Technology Daily: the precision journey of genome editing (second-generation base and prime editing). https://www.stdaily.com/web/zhuantiji/content_272556.html

## Repository Layout

```
├── README.md          # 中文摘要
├── README.en.md       # English abstract
├── Topic.lean         # Lean 4 open-goal stub
├── lakefile.toml
├── lean-toolchain
└── CHANGELOG.md
```

## License

Documentation and code distributed under Apache-2.0; Lean 4 and Mathlib belong to their respective rights holders.

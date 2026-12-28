Automated weekly literature sweep **2026-W53** (2026-12-14 to 2026-12-28).

11 papers were new to the atlas and were screened from title and abstract by `claude-opus-5-5`: **9** exclude, **1** include, **1** preprint_hold.

This is phase 1 of `WEEKLY_SWEEP_PLAN.md`, so no atlas rows are added. Screened includes and holds go to `pending_review.tsv`, exclusions go to `excluded_*.tsv`, and every screened DOI goes to `sweep_state/seen.tsv`.

**To review:**

- Check the papers below that the model kept.
- Skim the exclusions.
- Fix any decision you disagree with by moving the line between files in this PR.
- Merge.

## Kept for a person to look at

| decision | paper | species | why |
|---|---|---|---|
| `include` | [Postlarval Vaccination of Transgenerationally Primed Litopenaeus vannamei Improves Resistance to Vibrio paraha](https://doi.org/10.15578/iaj.21.2.2026.137-147) | Litopenaeus vannamei | Crustacean vaccine priming (broodstock and postlarval) followed by a live Vibrio parahaemolyticus (AHPND) immersion challenge at DOC 30 with survival measured; all four criteria hold, consistent with Zhu_2026b and BermeoCapunong_2026 |
| `preprint_hold` | [Two-year preconditioning to stable thermal regimes in Pocillopora acuta: contrasting outcomes across thermal t](https://doi.org/10.21203/rs.3.rs-11713737/v1) | Pocillopora acuta | Qualifies on criteria 1-4 (two-year 29 vs 26 C thermal preconditioning followed by prolonged heat stress at 33 C, CBASS ED50 assays on adults and recruits, and four months of post-stress monitoring), but it is a Research Square preprint, so it is held until a peer-reviewed version appears |

<details><summary>Excluded (9)</summary>

- [Analysis of mitochondrial DNA sequence variation and heteroplasmy in Apostichopus japonicus based on mitochond](https://doi.org/10.1080/24701394.2026.2781337) — Echinoderm (sea cucumber) mitochondrial genome resequencing and mtDNA inheritance study; no sublethal priming exposure and no later-life or offspring stress outcome (fails criterion 2)
- [Buoyancy and mussel feeding responses to microplastics coated with inactivated Vibrio harveyi.](https://doi.org/10.1016/j.marpolbul.2026.120748) — Mussel microplastic exposure study with clearance, ingestion and elimination measured during or straight after the MP/MP-Vh exposures. The inactivated-Vibrio coating is a particle treatment, not an immune priming exposure followed by a live challenge or later-life assessment (fails criteria 2 and 3).
- [Fabrication of Bioinspired TiC/Ti Metal-Ceramic Composites with Brick-and-Mortar Structure: Effects of Process](https://doi.org/10.21203/rs.3.rs-9558955/v1) — Materials-science study of nacre-inspired TiC/Ti metal-ceramic composites; pearl oyster nacre is only design inspiration, with no marine invertebrate studied (fails inclusion criterion 1) and no priming exposure or later assessment; preprint hold not applicable since it would be excluded anyway
- [Temperature-dependent phage-bacterium coexistence strategy mediates the intestinal microbial community diversi](https://doi.org/10.1186/s40168-026-02550-2) — Phage-Vibrio parahaemolyticus interaction study under concurrent temperature treatments, with intestinal microbiota measured during exposure; there is no sublethal priming exposure followed by a later challenge or later-life outcome (fails criteria 2 and 3)
- [Cell type-specific rearrangement of perisomatic inhibition in the valproate mouse model of autism.](https://doi.org/10.1186/s11689-026-09736-7) — Mouse (mammal) prenatal valproate model of autism - not a marine invertebrate, fails inclusion criterion 1 despite a prenatal-exposure-then-offspring-assessment design
- [Culturally adapted home-based intervention to improve child's development in Arab toddlers in Israel: study pr](https://doi.org/10.1186/s13063-026-10034-9) — Human clinical trial protocol of a home-based developmental intervention for toddlers - not a marine invertebrate (fails inclusion criterion 1); a study protocol with no results and no priming exposure or later assessment
- [Environment-Driven Phenotypic Plasticity Explains Seedling Trait Divergence in Anemone shikokiana: A Reciproca](https://doi.org/10.3390/plants0004681226) — Terrestrial plant (Anemone shikokiana, a herb, not a sea anemone) reciprocal transplant study - not a marine invertebrate, fails inclusion criterion 1; provenance contrast with responses measured in the garden environment, no priming exposure followed by later assessment
- [Seasonal effects on oxidative stress biomarkers in acclimated Lake Baikal amphipods (Amphipoda, Crustacea) of ](https://doi.org/10.5281/zenodo.25550734) — Freshwater amphipods from Lake Baikal and the Angara River fail the marine/estuarine inclusion criterion 1. The design is also seasonal biomarker monitoring after laboratory acclimation, with no deliberate priming exposure followed by a later challenge.
- [Tecendo relações entre memórias, saberes e fazeres tradicionais dos pescadores (as) artesanais de Vigia, Pará.](https://doi.org/10.70860/ufnt.rbec.e19976) — Human oral-history and education study of artisanal shrimp fishers in Vigia, Pará; the subjects are people, not marine invertebrates, so it fails inclusion criterion 1. There is no priming exposure or later assessment, and the 'intergenerational transmission' is cultural knowledge, not parental conditioning.

</details>

<sub>Tokens: 9,936 input, 475,610 cached, 2,098 output. Run files: `sweep_runs/2026-W53/`.</sub>

🤖 Generated with [Claude Code](https://claude.com/claude-code)

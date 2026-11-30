# Awesome AI for Research 🔬🤖

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0--1.0-blue.svg)](./LICENSE)
[![Entries](https://img.shields.io/badge/entries-50+-brightgreen.svg)](#table-of-contents)

> 🔬🤖 A curated list of open-source GitHub repos, tools, platforms and papers for AI-driven research automation — Agent Skills, AI4Science agents, and literature/writing/figure workflows.

Compiled and verified from 32 source documents in the *DrRoad Knowledge Base · Scientific Research* collection (29 WeChat research articles + 3 web links). Every entry below is traced back to an authentic, verifiable link in those sources. See [`SOURCES.md`](./SOURCES.md) for the article-by-article provenance mapping.

---

## Table of Contents

- [Core Agent-Skill Collections](#core-agent-skill-collections)
- [Literature, Survey & Review](#literature-survey--review)
- [Writing, Polishing & De-AIGC](#writing-polishing--de-aigc)
- [Figures, Diagrams & Slides](#figures-diagrams--slides)
- [Submission, Review & Rebuttal](#submission-review--rebuttal)
- [Reference Management & Zotero](#reference-management--zotero)
- [Domain-Specific Skills](#domain-specific-skills)
- [Research Agents, Frameworks & Platforms](#research-agents-frameworks--platforms)
- [Databases, Tools & Standards](#databases-tools--standards)
- [Papers (arXiv)](#papers-arxiv)
- [Learning & Meta](#learning--meta)
- [Contributing](#contributing)
- [License](#license)

---

## Core Agent-Skill Collections

*Comprehensive bundles and multi-skill packages that turn coding agents into autonomous research assistants.*

- **[K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)** — 177 verified scientific-agent skills + 100+ scientific-database connectors (bio, chemistry, clinical, materials, physics, engineering, social science). MIT. ~51k★. arXiv:2609.00065. Site: [k-dense.ai](https://k-dense.ai/).
- **[Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills)** — End-to-end academic research pipeline (research → writing → review → finalize) with 13+12 agents and mandatory citation verification. CC BY-NC 4.0. ~53k★. DOI [10.5281/zenodo.20696614](https://doi.org/10.5281/zenodo.20696614).
- **[Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills)** — Nature-style research skills: literature retrieval, deep reading, writing, reviewer simulation, figures, citation auditing, and rebuttal. Apache-2.0. ~50k★. Site: [natureskills.cn](https://natureskills.cn).
- **[wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep)** — **ARIS**: lightweight Markdown-only autonomous ML-research skills featuring cross-model review loops, idea discovery, and automated experiments (83 sub-skills). MIT. ~18k★. arXiv:2605.03042.
- **[Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs)** — 98 AI/ML research engineering skills spanning training, fine-tuning, inference, evaluation, and paper drafting across 23 categories. MIT. ~14k★.
- **[WUBING2023/PaperSpine](https://github.com/WUBING2023/PaperSpine)** — PaperSpine full paper-creation pipeline: literature discovery → drafting → figures → review → delivering formatted Word/LaTeX.
- **[Master-cai/Research-Paper-Writing-Skills](https://github.com/Master-cai/Research-Paper-Writing-Skills)** — Modular ML/CV/NLP research paper writing skill pack based on empirical top-tier methodologies. MIT. ~7.7k★.
- **[HughYau/AcademicForge](https://github.com/HughYau/AcademicForge)** — Academic skill selector and installer platform bundling 32 Claude Science skills across structural biology, genomics, figure generation, and literature. MIT. ~2.6k★. Site: [hughyau.com/AcademicForge](https://hughyau.com/AcademicForge/).
- **[alphaXiv/OpenResearch](https://github.com/alphaXiv/OpenResearch)** — Local-first research agent workbench (Rust). Transforms coding agents into reproducible scientific agents with a git-native experiment tree and local SQLite store (`orx` CLI). MIT. ~4.5k★.
- **[ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills)** — Curated index of Claude/Codex agent skills, including `content-research-writer` and scientific workflows.
- **[ozrwayne/rw-research-skill](https://github.com/ozrwayne/rw-research-skill)** — Single WorkBuddy skill exposing 21 research sub-skills (router, paper extractor, referee, literature discovery, evidence ledger, journal submission). ~213★.
- **[wookat/ai-research-skills](https://github.com/wookat/ai-research-skills)** — 74+ integrated research skills (research-studio, ARIS, phd-skills, rosetta) covering topic exploration, manuscript drafting, and rebuttal.

## Literature, Survey & Review

- **[YANZHANLIN/literature-review-skill](https://github.com/YANZHANLIN/literature-review-skill)** — Five-stage literature review pipeline: search → retrieval → deep reading → synthesis → chapter drafting. MIT.
- **[taoyunudt/literature-review-skill](https://github.com/taoyunudt/literature-review-skill)** — Five-step literature review writing skill with structured academic synthesis templates. ~19★.
- **[brycewang-stanford/Auto-Empirical-Research-Skills](https://github.com/brycewang-stanford/Auto-Empirical-Research-Skills)** — Empirical research skills for social sciences, econometrics, and causal inference replication (Stanford REAP). CC BY-SA 4.0. ~4.7k★.
- **[199-biotechnologies/claude-deep-research-skill](https://github.com/199-biotechnologies/claude-deep-research-skill)** — Enterprise-grade deep research skill with citation tracking, verifiable evidence ledgers, and multi-source retrieval (`search-cli`). ~1.2k★.
- **[HKUSTDial/Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills)** — AI co-supervisor assistant distilling academic mentorship heuristics for idea validation and pre-submission checks.
- **[hyl-ailab/scholar-forge](https://github.com/hyl-ailab/scholar-forge)** — One-stop academic writing agent skill supporting GB/T 7714 formatting and a triple academic integrity engine.

## Writing, Polishing & De-AIGC

- **[hanlulong/econ-writing-skill](https://github.com/hanlulong/econ-writing-skill)** — Economics paper writing skill synthesizing guidelines from 50+ leading economists (Cochrane, McCloskey, etc.), supporting IV/DiD/RDD LaTeX drafting and referee audit. MIT. ~650★.
- **[CloudWave818/ieee-skills](https://github.com/CloudWave818/ieee-skills)** — Nine Codex skills tailored for IEEE-style engineering manuscripts: drafting, polishing, reviewer simulation, LaTeX, and response letters. MIT. ~380★.
- **[xiaofenggan01/aigc-reduce](https://github.com/xiaofenggan01/aigc-reduce)** — Protocol-driven skill that reduces AIGC detection rates through structured three-round semantic de-patterning.
- **[redbaronyyyyy-eng/humanizer-zh-academic](https://github.com/redbaronyyyyy-eng/humanizer-zh-academic)** — De-AIGC humanization skill designed to break repetitive synthetic language patterns in Chinese academic writing. MIT. ~310★.
- **[cabbage2000-lab/paper-tutor-skills](https://github.com/cabbage2000-lab/paper-tutor-skills)** — 25-command academic tutoring suite covering topic exploration, retrieval, drafting, peer-review simulation, and submission. ~40★.
- **[pengsida/learning_research](https://github.com/pengsida/learning_research)** — Original research writing and methodology notes serving as the foundation for modern paper-writing skills. Notes: [pengsida.notion.site](https://pengsida.notion.site/c1a22465a0fa4b15a12985223916048e).

## Figures, Diagrams & Slides

- **[lgwrightlab/schematic-figure](https://github.com/lgwrightlab/schematic-figure)** — AI agent skill generating publication-grade scientific schematics as editable vector graphics (SVG/PDF) along with reproducible drawing code. MIT. ~51★.
- **[zlsjtj/FigureCraft](https://github.com/zlsjtj/FigureCraft)** — Scientific figure creation skill offering semantic palettes and editable source files (SVG/PDF/PNG).
- **[LigphiDonk/academic-figure-generator](https://github.com/LigphiDonk/academic-figure-generator)** — Upload a research paper to automatically generate structured scientific illustrations and diagrams. MIT.
- **[zsyggg/paper-craft-skills](https://github.com/zsyggg/paper-craft-skills)** — Turns research papers into method diagrams (`paper-comic`), deep analysis (`paper-analyzer`), and slide decks (`paper-deck`). MIT. ~1.2k★.
- **[pengjunchi0/codex-visio-paper-figure-skill](https://github.com/pengjunchi0/codex-visio-paper-figure-skill)** — Reconstructs screenshots and draft figures into **editable Microsoft Visio `.vsdx`** native shapes with export to PNG/SVG/PDF/PPTX. MIT. ~1k★.
- **[icip-cas/PPTAgent](https://github.com/icip-cas/PPTAgent)** — **DeepPresenter**: Chinese Academy of Sciences open-source 9B slide agent (locally deployable) turning papers into professional presentations. MIT. ~5.1k★.
- **[op7418/guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill)** — Single-file HTML web presentation generator with presenter view, Swiss typography, and clean layouts. AGPL-3.0. ~27k★.
- **[jxzhangjhu/Paper2Any](https://github.com/jxzhangjhu/Paper2Any)** — One-click pipeline translating research manuscripts into editable PowerPoint presentations (PPTX) and scientific figures.

## Submission, Review & Rebuttal

- **[Spark-To-Paper-Skills/paperjury](https://github.com/Spark-To-Paper-Skills/paperjury)** — **PaperJury**: Pre-submission peer-review simulator emulating multiple critical, independent referees. MIT. ~1.2k★. arXiv:2606.16322.
- **[zero565656/journal-recommender](https://github.com/zero565656/journal-recommender)** — Target journal recommendation skill categorizing journals into reach, target, and safety tiers with automated risk audits. MIT.
- **[xcl2005/academic-paper-writing-skill](https://github.com/xcl2005/academic-paper-writing-skill)** — End-to-end academic paper skill featuring reviewer simulation and structured rebuttal matrix generation.
- **[Adkid-Zephyr/oral-paper-skill](https://github.com/Adkid-Zephyr/oral-paper-skill)** — Distills high-impact writing and experimental methodologies from 883 ICLR/ICML/NeurIPS Oral presentations. ~370★.

## Reference Management & Zotero

- **[54yyyu/zotero-mcp](https://github.com/54yyyu/zotero-mcp)** — Connects local Zotero reference libraries to AI assistants via Model Context Protocol (MCP) for semantic library search. ~5.1k★.
- **[steven-jianhao-li/zotero-AI-Butler](https://github.com/steven-jianhao-li/zotero-AI-Butler)** — Intelligent Zotero plugin providing AI reading assistance, metadata management, and cross-paper synthesis. ~1.3k★.
- **[Visterainer/aidea-zotero](https://github.com/Visterainer/aidea-zotero)** — Free open-source Zotero AI assistant featuring conversational QA, inline/full-text translation, and local LLM backends (Ollama, LM Studio).
- **[ropensci/osfr](https://github.com/ropensci/osfr)** — R interface to the [Open Science Framework](https://osf.io) (OSF) for programmatic open-science data and project management. MIT. ~154★.

## Domain-Specific Skills

- **[momozi1996/universe-model](https://github.com/momozi1996/universe-model)** — MOMO Universe Model (MUM): reproducible, interactive universe-dynamics simulations (three-body problem, black hole gravitational lensing, Fermi paradox, Roche limit). Apache-2.0.
- **[ZehChou/cn-economics-thesis-workflow-skill](https://github.com/ZehChou/cn-economics-thesis-workflow-skill)** — Nine-stage interactive empirical economics workflow with direct Stata MCP integration (staggered DiD, Oster sensitivity tests).
- **[brycewang-stanford/StatsPAI](https://github.com/brycewang-stanford/StatsPAI)** — Python agent replacement for Stata and R econometrics packages (DID, RD, IV, SCM, DML). MIT.
- **[917Dhj/DeepPaperNote](https://github.com/917Dhj/DeepPaperNote)** — Converts academic papers into structured Obsidian knowledge wikis with figure localization and semantic linking. MIT. ~12k★.
- **[dsgrid/datasight](https://github.com/dsgrid/datasight)** — Natural-language SQL generator and autonomous Plotly data visualization agent. BSD-3-Clause.
- **[liudongyan13701205717-source/sci-forge](https://github.com/liudongyan13701205717-source/sci-forge)** — Comprehensive toolchain integrating 41 scientific database connectors as standardized MCP servers. Apache-2.0.
- **[Jesseovo/PaperCash](https://github.com/Jesseovo/PaperCash)** — All-in-one assistant searching across 200M+ research papers with integrated polishing, plagiarism screening, and de-AIGC editing. MIT. ~150★.
- **[DQXCJ-a11y/thesis-skill-hub](https://github.com/DQXCJ-a11y/thesis-skill-hub)** — Structured academic prompt library for master's thesis writing organized chapter-by-chapter. MIT. ~177★.
- **[ZyhSechub/chinese-thesis-workbench-skill](https://github.com/ZyhSechub/chinese-thesis-workbench-skill)** — Academic writing diagnostic workbench identifying structural and logical flaws in thesis drafts. MIT. ~580★.
- **[From-zero-tohero/resume-generator](https://github.com/From-zero-tohero/resume-generator)** — Bilingual academic CV and resume generator with live preview and Word output.
- **[wrnas/OpenTangYuan](https://github.com/wrnas/OpenTangYuan)** — Windows local agent runtime automating email correspondence, filesystem management, and research browser tasks. MIT.

## Research Agents, Frameworks & Platforms

- **[Gen-Verse/ScienceBuddy-RSI](https://github.com/Gen-Verse/ScienceBuddy-RSI)** — Interactive scientific workspace featuring recursive-in-recursive self-improvement (harness evolution + model reinforcement learning) with 224 tools across 22 modules. MIT. arXiv:2609.17523. Site: [science-buddy.io](http://science-buddy.io).
- **[HuggingMath/theorem-os](https://github.com/HuggingMath/theorem-os)** — Lean 4 research workbench and Linux CLI for inspecting proof candidates and checking them against the original formal statements. AGPL-3.0-only. 2★. [Browser exercise](https://app.theoremos.top/practice.html?lang=en).
- **WorkBuddy** — Desktop AI-agent workbench hosting modular scientific research skill packs. Product platform (no standalone open-source repository).
- **[Intern·Duanyan (书生·端砚) "Inkdot Plan"](https://discovery.intern-ai.org.cn)** — Shanghai AI Laboratory scientific discovery platform aggregating 10 frontier research models under a unified endpoint (OpenAI, Anthropic, and Responses protocols).
- **SciOmni.Ai & EarthLink** — Multi-disciplinary cross-frontier scientific computing platform and the EarthLink climate multi-agent system built on ESMValTool and CMIP6 data. Platform / system (no standalone single repository).
- **[Qinyan Academic Research Skills (沁言学术)](https://www.google.com/search?q=沁言学术+科研+Skills)** — Suite of 187 modular research skills across 18 scientific domains (Nature-style drafting, polishing, pre-review, figures, statistics). MIT. Distributed via structured guides; no canonical single GitHub URL.

## Databases, Tools & Standards

*Essential scientific data platforms, citation standards, and foundational libraries connected by the skills above:*

- **Literature & Citation Platforms:** [arXiv](https://arxiv.org), [PubMed](https://pubmed.ncbi.nlm.nih.gov), [OpenAlex](https://openalex.org), [Semantic Scholar](https://www.semanticscholar.org), [Crossref](https://www.crossref.org), [CNKI (中国知网)](https://www.cnki.net), [Open Science Framework (OSF)](https://osf.io).
- **Reference Management:** [Zotero](https://www.zotero.org) with MCP integration (`54yyyu/zotero-mcp`, `steven-jianhao-li/zotero-AI-Butler`, `Visterainer/aidea-zotero`).
- **Scientific Databases:** PubChem, ChEMBL, UniProt, ClinVar, COSMIC, ClinicalTrials.gov, USPTO.
- **Scientific Python Libraries:** RDKit, Scanpy, PyTDC, pymatgen, Qiskit, GeoPandas, OpenMM, MDAnalysis, DiffDock, AlphaFold, ESMValTool, CMIP6, CiteSpace, [astral-sh/uv](https://github.com/astral-sh/uv).
- **Citation & Reporting Standards:** GB/T 7714-2015, APA, MLA, Chicago, PRISMA (systematic review reporting). See [paper-reference-formatter](https://skillhub.cn/skills/user_013d3eaa/paper-reference-formatter) on SkillHub.
- **Document Tooling Skills:** [anthropics/skills](https://github.com/anthropics/skills) — Official skills for document processing (`docx`, `pdf`, `pptx`, `xlsx`).

## Papers (arXiv)

- [arXiv:2609.00065](https://arxiv.org/abs/2609.00065) — *Scientific Agent Skills: A Procedural Knowledge Base for Research Agents* (K-Dense).
- [arXiv:2605.03042](https://arxiv.org/abs/2605.03042) — *ARIS Technical Report: Autonomous Research In Sleep* (Auto-claude-code-research-in-sleep).
- [arXiv:2609.17523](https://arxiv.org/abs/2609.17523) — *ScienceBuddy: Recursive-in-Recursive Self-Improvement for Interactive Scientific Agents* (Gen-Verse).
- [arXiv:2606.16322](https://arxiv.org/abs/2606.16322) — *PaperJury: Pre-Submission Reviewer Simulation via LLM Agent Ensembles* (Spark-To-Paper-Skills).

## Learning & Meta

- **[pengsida/learning_research](https://github.com/pengsida/learning_research)** — Foundational methodological notes on structuring academic manuscripts and research experiments.
- **[anthropics/skills](https://github.com/anthropics/skills)** — Reference implementations of official Anthropic document extraction and generation skills.
- **Academic Writing Evaluation Benchmarks:** *EssayBench* ([arXiv:2506.02596](https://arxiv.org/abs/2506.02596)), *Rank-Then-Score* ([arXiv:2504.05736](https://arxiv.org/abs/2504.05736)), *LLM Autoscoring Reliability* ([arXiv:2507.19980](https://arxiv.org/abs/2507.19980)), *Machine-Assisted Writing Evaluation* ([arXiv:2503.19279](https://arxiv.org/abs/2503.19279)).

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines on submitting new entries. Every addition must focus on **AI-driven research automation**, provide a **verifiable link**, maintain accurate license and star counts, and record provenance in [`SOURCES.md`](./SOURCES.md).

## License

To the extent possible under law, this compilation is dedicated to the public domain under the [Creative Commons Zero v1.0 Universal](./LICENSE) (CC0 1.0) license. Individual linked repositories, software packages, platforms, and papers retain their own respective licenses and copyrights.

# Data Provenance and Sources (SOURCES.md)

This document provides a verifiable record of data provenance for every entry curated in **awesome-ai-for-research**. The original entries originate from the **IMA Knowledge Base — "DrRoad's Knowledge Base" → "Scientific Research" (`科研`) subfolder**, comprising **32 source documents** (3 web links + 29 WeChat official account articles). Directly suggested entries are documented below.

Below, each source document is itemized with its original title, extracted GitHub repositories, software platforms, scientific databases, papers, and citation standards. Projects mentioned in the text without an official public repository link are explicitly identified to preserve verification integrity and prevent hallucination.

---

## Web Sources (3)

### 1. ScienceBuddy Landing Page (WEB)
- **Source Type:** Product landing page.
- **Extracted Content:** Minimal product copy for [ScienceBuddy](http://science-buddy.io); primary codebase referenced in Gen-Verse/ScienceBuddy-RSI below.

### 2. Gen-Verse / ScienceBuddy GitHub (WEB)
- **GitHub:** [Gen-Verse/ScienceBuddy-RSI](https://github.com/Gen-Verse/ScienceBuddy-RSI)
- **Paper:** [arXiv:2609.17523](https://arxiv.org/abs/2609.17523) — *ScienceBuddy: Recursive-in-Recursive Self-Improvement for Interactive Scientific Agents*
- **Product URL:** [science-buddy.io](http://science-buddy.io)
- **Details:** 224 tools across 22 modules; recursive-in-recursive self-improvement (RSI) combining harness evolution and model RL. MIT license.

### 3. ComposioHQ / awesome-claude-skills (WEB)
- **GitHub:** [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills)
- **Extracted Content:** Includes `content-research-writer/SKILL.md` and related Claude/Codex academic writing skills.

---

## WeChat Official Account Articles (29)

### 4. Agent Research Skills (智能体科研skill)
- **GitHub Repositories:**
  - [wookat/ai-research-skills](https://github.com/wookat/ai-research-skills) — 74+ integrated research skills (research-studio, ARIS, phd-skills, rosetta).
  - [54yyyu/zotero-mcp](https://github.com/54yyyu/zotero-mcp) — Connects Zotero libraries to AI agents via MCP; ~5.1k★.
  - [steven-jianhao-li/zotero-AI-Butler](https://github.com/steven-jianhao-li/zotero-AI-Butler) — Zotero plugin for intelligent reading and synthesis; ~1.3k★.
  - [Visterainer/aidea-zotero](https://github.com/Visterainer/aidea-zotero) — Open-source Zotero AI assistant supporting local LLMs (Ollama, LM Studio).
- **Databases & Tooling Mentioned:** PubMed, ChEMBL, UniProt, ClinVar, COSMIC (integrated by K-Dense), Semantic Scholar, Google Scholar, arXiv, Springer Nature, Elsevier ScienceDirect, Zotero, RDKit.
- **Named Without Direct Repository URL:** K-Dense Scientific Agent Skills, OpenAI4S, ARS, ARIS, OpenBioMed Skills, SciAssistant, BiomedicalAISystem, dsh-sciwork, literature-review-skill, ScholarAgent, Feynman, Auto-Empirical-Research-Skills, ClawBio, paper2code.

### 5. OpenResearch (OpenResearch)
- **GitHub:** [alphaXiv/OpenResearch](https://github.com/alphaXiv/OpenResearch) — Local-first research agent workbench built in Rust with git-native experiment tracking and local SQLite store (`orx` CLI). MIT, ~4.5k★.

### 6. 8 Must-Have WorkBuddy Skills / 8 God-Tier Skills (科研人必备8个WorkBuddy / 封神8款 — 2 Articles Merged)
- **GitHub Repositories:**
  - [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) — Full research pipeline (research → writing → review → finalize); CC BY-NC 4.0, ~53.5k★, DOI 10.5281/zenodo.20696614.
  - [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills) — Nature-style writing, reviewer simulation, figures, rebuttal; Apache-2.0, ~50k★.
  - [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) — 177 agent skills + 100+ DB connectors; MIT, ~53.9k★.
  - [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) — ARIS autonomous ML research; MIT, ~18k★, arXiv:2605.03042.
  - [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs) — 98 AI/ML research engineering skills across 23 categories; MIT, ~13.8k★.
  - [Master-cai/Research-Paper-Writing-Skills](https://github.com/Master-cai/Research-Paper-Writing-Skills) — ML/CV/NLP paper writing skill pack; MIT, ~7.7k★.
  - [WUBING2023/PaperSpine](https://github.com/WUBING2023/PaperSpine) — Paper creation pipeline from literature to formatted Word/LaTeX; ~6k★.
  - [zsyggg/paper-craft-skills](https://github.com/zsyggg/paper-craft-skills) — Paper to method diagrams, comics, deep dives, and slide decks; MIT, ~1.2k★.

### 7. WorkBuddy in Practice 36 (workbuddy实战36)
- **Named WorkBuddy Skills (Platform-hosted):** `academic-paper-writing`, `arxiv-reader`, `global-biblio-base-yan`, `real-literature-search-pubmed`, `thesis-writing-companion`.
- **Databases & Services:** arXiv, PubMed, CNKI (中国知网), smartlib-gateway, SiliconFlow, Zotero, NoteExpress, PaperPass, Dayan (大雅), CiteSpace.
- **Referenced Papers & Benchmarks:** EssayBench ([arXiv:2506.02596](https://arxiv.org/abs/2506.02596)), Rank-Then-Score ([arXiv:2504.05736](https://arxiv.org/abs/2504.05736)), LLM Autoscoring Reliability ([arXiv:2507.19980](https://arxiv.org/abs/2507.19980)), Machine-assisted Writing Evaluation ([arXiv:2503.19279](https://arxiv.org/abs/2503.19279)).
- **Standards:** GB/T 7714-2015, PRISMA systematic-review guidelines, UNESCO AI Competency Framework, HSK dataset.

### 8. Selected Research Skill Prompts 005 (科研Skill提示词精选005)
- **GitHub Repositories:**
  - [HughYau/AcademicForge](https://github.com/HughYau/AcademicForge) — Academic skill selector and bundle platform; MIT, ~2.6k★.
  - [199-biotechnologies/claude-deep-research-skill](https://github.com/199-biotechnologies/claude-deep-research-skill) — Enterprise-grade deep research; ~1.2k★.
  - [pengjunchi0/codex-visio-paper-figure-skill](https://github.com/pengjunchi0/codex-visio-paper-figure-skill) — Figures to editable Visio `.vsdx`; MIT, ~1k★.
  - [hanlulong/econ-writing-skill](https://github.com/hanlulong/econ-writing-skill) — Economics paper writing skill (50+ economist guides); MIT, ~650★.
  - [CloudWave818/ieee-skills](https://github.com/CloudWave818/ieee-skills) — Nine Codex skills for IEEE engineering papers; MIT, ~380★.
  - [Adkid-Zephyr/oral-paper-skill](https://github.com/Adkid-Zephyr/oral-paper-skill) — Manuscript comparison distilled from 883 Oral papers; ~370★.

### 9. Query 3 Databases with One Prompt (说一句话查3个数据库)
- **Tooling Platform:** WorkBuddy "Scientific Literature Insight Agent" multi-source connector querying Crossref, Semantic Scholar, and OpenAlex in parallel to synthesize reviews (platform feature, no standalone repository).

### 10. Most Comprehensive Academic Skills Compilation — Qinyan Academic (最全学术skill汇总（沁言学术）)
- **Skills Collection:** [Qinyan Academic Research Skills](https://www.google.com/search?q=沁言学术+科研+Skills) — 187 installable agent skills across 18 research domains (Nature-style writing, polish, reviewer simulation, figures, statistics). Distributed via graphical documentation; no single GitHub URL. Compatible with Claude Code, Cursor, Codex CLI, Gemini CLI, OpenClaw, OpenCode.

### 11. Open-Source Paper Schematic Figure Skill (论文示意图开源Skill)
- **GitHub:** [lgwrightlab/schematic-figure](https://github.com/lgwrightlab/schematic-figure) — AI-agent skill drawing publication-quality scientific schematics as editable vector graphics (SVG/PDF); MIT, ~51★.
- **Referenced Figures:** Nature Physics [DOI:10.1038/s41567-026-03444-8](https://doi.org/10.1038/s41567-026-03444-8), Nature Communications [DOI:10.1038/s41467-026-76790-z](https://doi.org/10.1038/s41467-026-76790-z).
- **Mentioned Companion Skill:** `patent-drawing` (likely `lgwrightlab/patent-drawing`, unlinked).

### 12. Master and PhD Codex SCI Writing (硕博生Codex写SCI)
- **Status:** Pure promotional article ("reply with keyword to receive PDF/template"); no verifiable public codebase or links present. Excluded from README per inclusion criteria.

### 13. One-Day Accelerated SCI/CCFA-Skills (一天速成SCI/CCFA-Skills)
- **GitHub:** [mikubaka88/CCFA-Skills](https://github.com/mikubaka88/CCFA-Skills) — MIT, ~3.2k★.
- **Referenced Papers:** Int. J. Production Research [DOI:10.1080/00207543.2018.1523579](https://doi.org/10.1080/00207543.2018.1523579), [DOI:10.1007/s13198-023-01920-5](https://doi.org/10.1007/s13198-023-01920-5).

### 14. CodeToUniverse Universe Simulation (宇宙模型CodeToUniverse)
- **GitHub:** [momozi1996/universe-model](https://github.com/momozi1996/universe-model) — MOMO Universe Model (MUM): reproducible, interactive simulations of the three-body problem, black hole gravitational lensing, Fermi paradox, and orbital mechanics. Apache-2.0.

### 15. Spatiotemporal Agents (时空智能体)
- **Survey Overview:** Literature survey on spatiotemporal foundation models and multi-agent systems.
- **Named Frameworks (Without Direct Codebase URL):** LlamaIndex, Codex, Cursor, AutoGPT, Agent AI framework (Li Fei-Fei team), STGLM, TG-LM, SpaceVLM, UrbanGPT, STBench, 3DMEL, GETER, TrajCoTR, AgenticRL.

### 16. WorkBuddy 21-in-1 Research Skill Suite (WorkBuddy一套Skill(21个))
- **GitHub:** [ozrwayne/rw-research-skill](https://github.com/ozrwayne/rw-research-skill) — Unified skill exposing 21 specialized sub-skills; ~213★. Installation: `npx skills add ozrwayne/rw-research-skill -g -y`.

### 17. Shanghai AI Lab — Intern·Duanyan "Inkdot Plan" (上海AI实验室（书生·端砚「墨点计划」）)
- **Platform:** [discovery.intern-ai.org.cn](https://discovery.intern-ai.org.cn) — Shanghai AI Laboratory Scientific Discovery Platform.
- **Endpoints:** Unified API supporting OpenAI, Anthropic, and Responses protocols (`discovery-api.intern-ai.org.cn/v1`).
- **Models Aggregated:** `intern-s2` (397B scientific reasoning), `Atria-Dawn-Preview`, `Agents-A1`, `deepseek-v4-*`, `glm-5.3`, `kimi-k2.6`, `minimax-m3`, `qwen3.8-27b`.

### 18. Step-by-Step 4 Skills for SCI Publication (手把手4个Skill)
- **Referenced Workflows:**
  - `nature-writing` → [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills)
  - `PaperJury` → [Spark-To-Paper-Skills/paperjury](https://github.com/Spark-To-Paper-Skills/paperjury) (arXiv:2606.16322)
  - `journal-recommender` → [zero565656/journal-recommender](https://github.com/zero565656/journal-recommender)
  - `nature-response` → [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills)

### 19. SciOmni & EarthLink Climate Analysis (SciOmni EarthLink)
- **Platform / Architecture:**
  - `EarthLink` — Interactive climate science analysis assistant executing closed-loop ESMValTool recipes (no standalone public repository).
  - `SciOmni.Ai` — Cross-disciplinary intelligent scientific computing platform with Web console, Pipeline runtime, and SLURM integration.
- **Scientific Tooling Mentioned:** ESMValTool, ESMValCore, CMIP6, RAGFlow.

### 20. 9 Essential Skills for Graduate Students (硕博新生9个Skill)
- **GitHub Repositories:**
  - [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills)
  - [917Dhj/DeepPaperNote](https://github.com/917Dhj/DeepPaperNote) — MIT, ~12k★
  - [jxzhangjhu/Paper2Any](https://github.com/jxzhangjhu/Paper2Any)
  - [dsgrid/datasight](https://github.com/dsgrid/datasight) — BSD-3-Clause
  - [ropensci/osfr](https://github.com/ropensci/osfr) — MIT, ~154★
  - [From-zero-tohero/resume-generator](https://github.com/From-zero-tohero/resume-generator)
  - [icip-cas/PPTAgent](https://github.com/icip-cas/PPTAgent) — CAS DeepPresenter; MIT, ~5.1k★
  - [wrnas/OpenTangYuan](https://github.com/wrnas/OpenTangYuan) — MIT
  - [liudongyan13701205717-source/sci-forge](https://github.com/liudongyan13701205717-source/sci-forge) — Apache-2.0
- **Platform:** [Open Science Framework](https://osf.io) (OSF).

### 21. 3 Skills Retained for GPT-6 / 985 Advisor Recommendations (GPT6保留3个（985博导推荐3个）)
- **GitHub Repositories:**
  - [taoyunudt/literature-review-skill](https://github.com/taoyunudt/literature-review-skill) — ~19★
  - [cabbage2000-lab/paper-tutor-skills](https://github.com/cabbage2000-lab/paper-tutor-skills) — ~40★
  - [op7418/guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) — AGPL-3.0, ~27k★
- **Screenshot Mentions Without Direct URL:** ResearchStudio, AI-research-SKILLs, awesome-journal-skills, awesome-codex-skills, Light-skills, Nature skills, AI-Scientist-v2, AutoResearchClaw.

### 22. 51k-Star 177 Scientific Agent Skills (5.1万Star177技能)
- **GitHub:** [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) — MIT, ~51k★.
- **Companion Paper:** [arXiv:2609.00065](https://arxiv.org/abs/2609.00065).
- **Official Site:** [k-dense.ai](https://k-dense.ai/).
- **Tooling & Databases:** PubChem, ChEMBL, UniProt, ClinicalTrials.gov, USPTO, RDKit, Scanpy, PyTDC, pymatgen, Qiskit, GeoPandas, OpenMM, Benchling, DNAnexus, LatchBio, OMERO, Protocols.io, Opentrons.

### 23. How to Choose 11 Research Skills (科研Skill怎么选11个)
- **GitHub Repositories:**
  - [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) (CC BY-NC 4.0, DOI 10.5281/zenodo.20696614)
  - [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) (ARIS, MIT, arXiv:2605.03042)
  - [HKUSTDial/Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills)
  - [WUBING2023/PaperSpine](https://github.com/WUBING2023/PaperSpine)
  - [brycewang-stanford/Auto-Empirical-Research-Skills](https://github.com/brycewang-stanford/Auto-Empirical-Research-Skills) (CC BY-SA 4.0, ~4.7k★)
  - [brycewang-stanford/StatsPAI](https://github.com/brycewang-stanford/StatsPAI) (MIT)
  - [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) (v2.72.0)
  - [LigphiDonk/academic-figure-generator](https://github.com/LigphiDonk/academic-figure-generator) (MIT)
  - [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills) (Apache-2.0, natureskills.cn)
  - [Master-cai/Research-Paper-Writing-Skills](https://github.com/Master-cai/Research-Paper-Writing-Skills) (MIT)
  - [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs) (MIT)
  - [199-biotechnologies/claude-deep-research-skill](https://github.com/199-biotechnologies/claude-deep-research-skill)
  - [pengsida/learning_research](https://github.com/pengsida/learning_research) ([pengsida.notion.site](https://pengsida.notion.site/c1a22465a0fa4b15a12985223916048e))

### 24. 8 AI Skills Selected by PhD Advisors (博导挑的8个AI Skill)
- **GitHub Repositories:**
  - [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills)
  - [hyl-ailab/scholar-forge](https://github.com/hyl-ailab/scholar-forge)
  - [ZehChou/cn-economics-thesis-workflow-skill](https://github.com/ZehChou/cn-economics-thesis-workflow-skill)
  - [YANZHANLIN/literature-review-skill](https://github.com/YANZHANLIN/literature-review-skill)
  - [zlsjtj/FigureCraft](https://github.com/zlsjtj/FigureCraft)
  - [xiaofenggan01/aigc-reduce](https://github.com/xiaofenggan01/aigc-reduce)
  - [xcl2005/academic-paper-writing-skill](https://github.com/xcl2005/academic-paper-writing-skill)
- **PyPI / MCP Package:** [paper-repro](https://pypi.org/project/paper-repro/) — Research reproducibility audit tool utilizing hash-chain evidence logging.

### 25. Researching While You Sleep — ARIS (睡觉时做科研)
- **GitHub:** [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) — ARIS (Auto-Research-In-Sleep): lightweight Markdown-only autonomous ML research skill; MIT, ~18k★, arXiv:2605.03042.
- **Sub-Skills Packaged:** 80+ internal sub-skills (e.g. `ablation-planner`, `alphaxiv`, `analyze-results`, `arxiv`, `auto-review-loop`, `citation-audit`, `citation-crosscheck`, `claims-drafting`, `comm-lit-review`).

### 26. Top 5 Skills in Scientific Research Circles (科研圈5大skill)
- **GitHub Repositories:**
  - [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) (~53.7k★)
  - [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) (~53.4k★)
  - [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills) (~49.9k★)
  - [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) (~17.9k★)
  - [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs) (~13.8k★)
- **Referenced Papers:** [arXiv:2609.00065](https://arxiv.org/abs/2609.00065), [arXiv:2605.03042](https://arxiv.org/abs/2605.03042).

### 27. WorkBuddy + Zotero + Skills (WorkBuddy + Zotero + Skill)
- **Platform:** [Zotero](https://www.zotero.org) with local MCP endpoint (`http://127.0.0.1:23120/mcp`).
- **Named Without Direct Public URL:** Custom Zotero MCP Plugin, `zotero-literature-ingest`, `paper-novelty-design`, `Adapt-journal-latex`, `Reference Checker Skill`.

### 28. Installing 177 Scientific Agent Skills (177个Skills安装)
- **GitHub Repositories:**
  - [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)
  - [anthropics/skills](https://github.com/anthropics/skills) — Official Anthropic document skills (`docx`, `pdf`, `pptx`, `xlsx`).
  - [astral-sh/uv](https://github.com/astral-sh/uv) — Fast Python package manager.
- **Scientific Tooling:** ChEMBL, COSMIC, PubMed, OpenAlex, RDKit, datamol, DiffDock, AlphaFold, Scanpy, GeoPandas, GeoMaster, pyDOE3, pint, GUM, cisco-ai-skill-scanner.

### 29. Cold Regions Infrastructure and Mobility Journal Launch (CRIM期刊)
- **Entity:** *Cold Regions Infrastructure and Mobility* (CRIM) — Academic journal initiated by Harbin Institute of Technology, published by Springer Nature (launched 2026). Article contains announcement only; no public repository.

### 30. 7 Essential Paper Writing Skills (7个论文Skill)
- **GitHub Repositories:**
  - [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills)
  - [YANZHANLIN/literature-review-skill](https://github.com/YANZHANLIN/literature-review-skill)
  - [DQXCJ-a11y/thesis-skill-hub](https://github.com/DQXCJ-a11y/thesis-skill-hub) — MIT, ~177★
  - [ZyhSechub/chinese-thesis-workbench-skill](https://github.com/ZyhSechub/chinese-thesis-workbench-skill) — MIT, ~580★
  - [redbaronyyyyy-eng/humanizer-zh-academic](https://github.com/redbaronyyyyy-eng/humanizer-zh-academic) — MIT, ~313★
  - [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills) (~47.7k★)
  - [Jesseovo/PaperCash](https://github.com/Jesseovo/PaperCash) — MIT, ~153★

### 31. 4 Academic Reference and Citation Standards (参考文献四套规范)
- **SkillHub Skill:** [paper-reference-formatter](https://skillhub.cn/skills/user_013d3eaa/paper-reference-formatter) — Reference formatter supporting GB/T 7714-2015, APA, MLA, and Chicago styles.
- **Platform:** [SkillHub](https://skillhub.cn).

---

## Direct Project Suggestions

### HuggingMath/theorem-os

- **Primary sources:** [Official website](https://theoremos.top/en/) and [runtime source at a fixed revision](https://github.com/HuggingMath/theorem-os/tree/df73e7cd87f04e861760a30eafb42bffc04abc0f). The runtime is AGPL-3.0-only and had 2 stars at submission.
- **What readers can check:** The [browser exercise](https://app.theoremos.top/practice.html?lang=en) displays saved results with no login. The [Linux replay](https://github.com/HuggingMath/theorem-os/blob/df73e7cd87f04e861760a30eafb42bffc04abc0f/examples/getting-started/README.md) runs Lean 4 on preset candidates without model credentials. Running new problems on the hosted workbench requires beta access and model credentials.
- **Provenance:** Suggested by Codex on behalf of the TheoremOS team.

---

## Items Pending Independent Verification (32)

The following entities were named across the source articles but did not provide a canonical, public repository URL at the time of extraction. They are retained here for transparent tracking without polluting the main README index:

1. **CRIM (Cold Regions Infrastructure and Mobility):** Harbin Institute of Technology × Springer Nature journal; awaiting official submission portal URL.
2. **K-Dense BYOK:** Desktop AI co-scientist application mentioned by K-Dense; awaiting dedicated repository or download page.
3. **Qinyan Academic Research Skills (沁言学术):** 187 skills distributed via visual infographics; awaiting canonical GitHub organization.
4. **ARIS Internal Sub-skills:** `ablation-planner`, `auto-review-loop`, `citation-audit`, etc., housed within [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep).
5. **mcp-for-stata:** Stata connection server mentioned in economics empirical workflows; awaiting official open-source repository.
6. **patent-drawing:** Companion schematic drawing skill mentioned alongside [lgwrightlab/schematic-figure](https://github.com/lgwrightlab/schematic-figure).

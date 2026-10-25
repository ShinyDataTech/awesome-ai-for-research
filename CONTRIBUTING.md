# Contributing to Awesome AI for Research

Thank you for helping curate and expand this collection of open-source resources, tools, and platforms for AI-driven research automation!

To maintain a high standard of usefulness, accuracy, and reliability, please review these guidelines before submitting a pull request.

---

## Scope & Focus

This repository is dedicated to **AI-driven scientific research automation**. Entries should directly facilitate one or more stages of the scientific research cycle:

- **Agent Skills & Skill Packs:** Modular capabilities designed for coding agents (Claude Code, OpenAI Codex CLI, Cursor, WorkBuddy, OpenClaw, etc.).
- **AI4Science Agents & Frameworks:** Autonomous or interactive scientific discovery agents, research workbenches, and self-improving experiment loops.
- **Scientific Workflow Tooling:** Automated literature retrieval, survey/review synthesis, paper writing, LaTeX/markdown formatting, academic polishing, de-AIGC humanization, publication-grade figures, slide generation, and peer-review simulation/rebuttal.
- **Reference Management & Database MCPs:** Integrations bridging local citation tools (Zotero) or scientific databases (PubMed, ChEMBL, UniProt, arXiv, OpenAlex) to AI agents.
- **Foundational Scientific Automation Papers:** Peer-reviewed papers or technical reports (e.g. arXiv) introducing novel research agent architectures.

**Out of scope:** Generic chat applications, commercial marketing wrappers with no open component, non-academic productivity apps, or tools unrelated to scientific workflows.

---

## Inclusion Criteria

Every contribution must satisfy the following strict criteria:

1. **Verifiable Link:** The project must have a publicly accessible, verifiable GitHub repository or official documentation website. Do **not** invent or guess owner/repo names, URLs, star counts, or licenses.
2. **No Pure Marketing:** Resources requiring users to "reply with a keyword on social media" to receive a PDF, template, or prompt table are strictly excluded. The resource must be inspectable and directly accessible.
3. **Accurate Metadata:** State the exact SPDX license identifier (e.g., `MIT`, `Apache-2.0`, `CC BY-NC 4.0`) and the approximate GitHub star count at the time of submission (e.g., `~1.2k★`). If the repository has no explicit license, state `License not specified`.
4. **Clean Categorization:** Place the item in the most appropriate section of [`README.md`](./README.md).

---

## Submission Format

Please format new entries in [`README.md`](./README.md) using the following convention:

```markdown
- **[owner/repo](https://github.com/owner/repo)** — One-line concise description of what the tool or skill accomplishes. License. ~Xk★. [Optional paper/site link].
```

For platforms, systems, or databases without a standalone GitHub repository, format as:

```markdown
- **Platform Name** — One-line concise description. License or access model. [Platform URL](https://example.com).
```

---

## Pull Request Checklist

When opening a Pull Request:

1. **Title:** Use a clear descriptive title, e.g., `add: owner/repo to Literature, Survey & Review`.
2. **Category:** Mention which section in `README.md` the item was added to.
3. **Provenance:** If the entry comes from an article, report, or benchmark (such as the *DrRoad Knowledge Base* articles), update or add a reference in [`SOURCES.md`](./SOURCES.md).
4. **Alphabetical / Significance Order:** Place the entry logically within its category.

---

## License Agreement

By contributing to this repository, you agree that your contributions will be released into the public domain under the [Creative Commons Zero v1.0 Universal](./LICENSE) (CC0 1.0) license.

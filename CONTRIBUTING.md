# Contributing to FDEHandbook

Thanks for considering a contribution. This handbook only works if practitioners share what they've learned.

This document covers:

- [What we accept](#what-we-accept)
- [What we don't accept](#what-we-dont-accept)
- [How to contribute, by contribution type](#how-to-contribute-by-contribution-type)
- [The PR process](#the-pr-process)
- [Style and quality bar](#style-and-quality-bar)
- [On AI-generated content](#on-ai-generated-content)
- [Governance](#governance)

## What we accept

- **Articles** describing patterns, problems, or playbooks you've encountered doing FDE work.
- **Templates** — reusable documents (questionnaires, scope docs, checklists) you've found useful with clients.
- **Case studies** — anonymized retrospectives of real projects, especially the ones that went wrong.
- **Corrections** — factual errors, outdated information, broken links.
- **Tool comparisons** — honest, experience-based comparisons of tools used in delivery work.
- **Translations** — see the translation section below.

## What we don't accept

- **Vendor pitches.** Even well-disguised ones. We notice.
- **Content you haven't lived through.** This isn't a place for hot takes on work you haven't done.
- **Pure tutorials for popular frameworks.** LangChain has its own docs. We cover the FDE-specific layer on top.
- **Generic "soft skills" content.** "Communicate clearly with stakeholders" is not an article. "Five questions to ask when a client says their data is clean" is an article.
- **Self-promotion.** Author bylines are fine and encouraged. Linking to your consulting business in every article is not.
- **LLM-generated content without editorial judgment added.** See the section on AI below.

## How to contribute, by contribution type

### Found a small mistake (typo, broken link, outdated fact)

- Open a PR directly. No issue needed.
- Keep the PR scoped to the fix.

### Want to propose a new article

1. Open an issue using the **"new topic"** template.
2. Describe: what problem the article addresses, who it's for, what your experience with this topic is, and a rough outline.
3. Wait for a maintainer to label it `accepted` (usually within a week) before writing the full article. This saves you effort if the topic doesn't fit.
4. Once accepted, draft the article in a PR. Reference the issue in the PR description.

### Want to revise an existing article

- Small revisions (clarifications, additional examples, minor corrections): open a PR directly.
- Major rewrites (changing the conclusions, restructuring the article): open an issue first to discuss with maintainers and the original author.

### Want to add a template

1. Open an issue describing the template, when you've used it, and how it differs from existing templates.
2. If accepted, submit the template as a PR. Templates must include a header explaining: when to use it, how to fill it in, and an example of a filled-in version.

### Want to add a case study

Case studies are the most valuable and the most sensitive content in the handbook. Requirements:

- **Anonymized.** Client name, industry vertical (broadly OK), specific technologies (OK), revealing details (no).
- **Honest about failure.** Case studies that are pure success theater are not useful. We especially want the ones that went sideways.
- **Permission-checked.** You are responsible for ensuring you have the right to share what you're sharing. If in doubt, change more details.
- Use the [case study template](case-studies/_template.md).

### Want to translate content

- Create a `<lang>/` directory at the repo root if it doesn't exist (e.g., `zh/`, `ja/`, `es/`).
- Mirror the structure of the English content under `handbook/`.
- Include a `<lang>/README.md` explaining the translation status and who's maintaining it.
- Maintainers do not actively maintain translations, but we'll merge organized translation PRs and protect the directory from breaking changes.

## The PR process

1. Fork the repo.
2. Create a branch with a descriptive name (`add-discovery-questionnaire`, `fix-broken-link-in-rag-article`, etc.).
3. Make your changes. Follow [`meta/style-guide.md`](meta/style-guide.md).
4. Open a PR. Fill in the PR template.
5. A maintainer will review within ~1 week. Expect editorial feedback — this handbook has a quality bar.
6. Revise based on feedback. Once approved, the maintainer will merge.

For substantial articles, expect 2–3 rounds of revision. This is normal and is how the handbook stays good.

## Style and quality bar

Before you submit, read [`meta/style-guide.md`](meta/style-guide.md). The short version:

- Write for a working engineer in a hurry. Get to the point.
- Show, don't tell. Concrete examples over abstract claims.
- Include the failure modes, not just the happy path.
- Cite sources when you're drawing on others' work.
- Keep articles under 1500 words. If you need more, the topic is probably two articles.

Articles will be rejected (kindly) if they:

- Could have been written by someone who hasn't done the work.
- Read like marketing copy.
- Make claims without examples or sources.
- Duplicate existing content without adding a new angle.
- Are 80% restating well-known information from official docs.

## On AI-generated content

We use AI tools ourselves. So do you. Pretending otherwise would be silly.

The rule is: **AI can help you collect, structure, and draft. It cannot replace your judgment.**

What's fine:

- Using an LLM to gather and summarize source material as a starting point.
- Using an LLM to draft an article that you then heavily edit and validate from your own experience.
- Using an LLM to clean up grammar or restructure a section.

What's not fine:

- Submitting LLM output verbatim or near-verbatim.
- Writing about topics you don't have firsthand experience with, even if the LLM sounds confident.
- Adding articles in bulk to inflate contribution counts.

If a maintainer suspects an article is uncritically AI-generated, they will ask. Be honest about your process — we're not against AI, we're against unedited slop.

## Governance

This project is currently led by a single maintainer (BDFL model). Decisions about scope, structure, and merging are made by the maintainer.

As the project grows, governance will evolve toward a more distributed model. See [`meta/governance.md`](meta/governance.md) for the current state.

If you disagree with a decision: open an issue and make your case. Disagreement is welcome; disrespect is not.

## Code of Conduct

See [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md). The short version: be a professional. We're all here to help each other do hard work better.

## Questions

If you're unsure whether something is worth contributing, open an issue using the **"discussion"** template. It's better to ask than to do a lot of work that doesn't land.

# Style Guide

This guide defines how content is written in the FDEHandbook. It exists so the handbook reads like one voice, not fifty.

If you're contributing, read this before you write. If you're maintaining, refer back when reviewing PRs.

## Audience and tone

### Who you're writing for

Assume your reader is:

- A working engineer who already builds software competently.
- Reading this between meetings, looking for an answer to a specific problem.
- Skeptical of marketing language and AI hype.
- Familiar with general LLM/ML terminology but not necessarily an ML researcher.

Write like you're explaining something to a colleague over lunch, not delivering a conference talk.

### Tone

- **Direct.** Get to the point in the first paragraph. State the conclusion early, then justify it.
- **Honest.** If a tool sucks, say it sucks. If a problem has no good solution, say so.
- **Specific.** "Use embeddings" is useless. "We used `bge-large-en-v1.5` for English technical documents; it outperformed OpenAI's `text-embedding-3-large` on our retrieval set" is useful.
- **Humble about uncertainty.** "In our experience" beats "always." "Most of the time" beats "definitively."

### What to avoid

- Marketing-speak: "leverage," "synergy," "robust solution," "cutting-edge," "best-in-class."
- LLM tells: "Let's dive in," "It's important to note that," "In conclusion," "Hope this helps!"
- Empty intros: "AI is changing the world. As engineers, we must adapt." Cut everything before the actual content.
- Hedging stacks: "It might possibly be the case that one could potentially argue..."
- Imperative bossiness: "You must always..." Prefer "We've found..." or "Consider..."

## Article structure

Every article should follow this skeleton, adapted as needed:

```
# Title (a specific problem or pattern, not a topic)

> One-sentence summary. Pull-quote style.

## The problem
What situation does this article address? Who hits this and why?

## When this applies (and when it doesn't)
Scope. Don't pretend your advice is universal.

## The approach
The actual content. Patterns, frameworks, scripts, whatever's appropriate.

## Failure modes
What goes wrong with this approach. Equally important as the approach itself.

## Related
Links to other handbook articles, external resources.
```

Not every article needs every section, but most articles need most of them. The "failure modes" section is what separates this handbook from generic blog posts — don't skip it.

## Article frontmatter

Every article must start with YAML frontmatter:

```yaml
---
title: "Five questions to ask when a client says their data is clean"
slug: clean-data-questions
section: client-engagement
tags: [discovery, data, anti-patterns]
status: draft   # draft | published | needs-review | deprecated
last_updated: 2026-05-21
contributors:
  - github_handle_1
  - github_handle_2
---
```

Field rules:

- `title`: Specific and search-friendly. Include the verb or noun that maps to a real user query.
- `slug`: kebab-case, used in URLs.
- `section`: One of: `foundations`, `client-engagement`, `technical`, `delivery-ops`, `references`.
- `tags`: 1–5 lowercase tags. See `meta/tags.md` for the canonical list — don't invent new tags without proposing them.
- `status`: Use `draft` for in-progress, `published` for ready, `needs-review` when content has aged, `deprecated` when superseded.
- `last_updated`: ISO date. Update when you make substantial revisions.
- `contributors`: GitHub handles, in order of contribution size.

## Naming

### File names

- Lowercase, kebab-case: `client-says-data-is-clean.md`, not `ClientSaysDataIsClean.md` or `client_says_data_is_clean.md`.
- Start with a verb or noun that describes the content, not a marketing label.
- No dates in filenames unless the article is inherently time-bound.

### Section and directory names

- Numbered prefix for top-level sections: `01-foundations/`, `02-client-engagement/`.
- Lowercase, kebab-case otherwise.

## Length

- **Short articles (300–800 words):** Preferred. One pattern, one concrete recommendation, examples.
- **Medium articles (800–1500 words):** Acceptable for complex topics.
- **Long articles (>1500 words):** Almost always means the topic should be split. Discuss with maintainers before submitting.

If you find yourself writing a long article, ask: "Could this be a hub page that links to several short articles?" Usually yes.

## Code, examples, and snippets

- All code in articles must be in English. No Chinese, Japanese, or other non-English variable names, comments, or strings in code blocks.
- Code blocks must specify a language: ` ```python `, ` ```bash `, ` ```yaml `.
- Prefer **runnable, minimal** examples over **comprehensive, framework-coupled** ones.
- For multi-file examples, link to a directory under `examples/` rather than inlining hundreds of lines.

### Real examples vs. invented examples

- **Real examples (preferred):** Anonymized but drawn from actual projects. Add a note: "Adapted from a real engagement."
- **Invented examples (acceptable):** Useful for illustrating patterns where real cases would be too revealing. Mark them: "Hypothetical example."
- **Avoid:** Examples that are obviously made up but presented as if real.

## Citations and external links

- When you draw on someone else's idea, cite them. Inline link or footnote, your choice.
- Link to the most authoritative source available (original paper > blog post > Twitter thread > Reddit).
- Avoid linking to content behind paywalls when an open alternative exists.
- Don't link to vendor marketing pages when documentation pages exist.

External link format:

> The "context window stuffing" pattern was first articulated in [Anthropic's prompt engineering docs](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering).

Don't write:

> According to industry leaders...

Name the source or remove the claim.

## Voice and pronouns

- Use **"we"** when describing handbook-wide positions ("We don't recommend X").
- Use **"you"** when addressing the reader directly ("When you scope a PoC, consider...").
- Use **"I"** sparingly, only in case studies or first-person anecdotes where the personal perspective matters.
- Avoid **"one"** ("one might consider...") — too formal.

## Formatting

- **Bold** for emphasis on key terms, sparingly. If everything is bold, nothing is.
- *Italics* for first introduction of a technical term, or for titles of papers/books.
- `Inline code` for: file paths, command names, variable names, tool names when referring to the code (`langchain` the package), library names.
- Plain text for: tool names when referring to the project (LangChain the project), company names, concepts.

### Headers

- One `#` per article, the title.
- `##` for major sections.
- `###` for subsections.
- Avoid going deeper than `###`. If you need `####`, restructure.

### Lists

- Use bullet lists for items without order.
- Use numbered lists only when order matters (steps, rankings).
- Each bullet should be a complete thought, but doesn't have to be a complete sentence.

### Tables

- Use tables when comparing 3+ items across 3+ attributes.
- Don't use tables as a substitute for prose where prose would be clearer.

## Anti-patterns in writing

Specific patterns that get articles rejected:

1. **The "comprehensive overview" trap.** Articles that try to cover everything end up saying nothing. Pick one specific question and answer it well.
2. **The "it depends" cop-out.** If your conclusion is "it depends," your article isn't done yet. Give the reader a decision framework, not a shrug.
3. **The expert-tone-without-expertise problem.** Don't write authoritatively about things you've only read about. Write about things you've done.
4. **The "let me first explain what AI is" preamble.** Assume the reader knows the basics. Link to references if needed; don't re-explain.
5. **The hidden vendor pitch.** Articles that conveniently conclude "and this is why you should use [tool the author makes money from]" get rejected even if the technical content is good. Disclose conflicts of interest in the frontmatter or don't write the article.

## A note on AI-assisted writing

If you used an LLM in drafting:

- That's fine, and increasingly normal.
- You're still responsible for every claim in the final article.
- Read it out loud before submitting. If it sounds like a chatbot wrote it, edit until it doesn't.
- Specifically scrub these tells: "delve," "tapestry," "in conclusion," "it's important to note," "Let's explore," excessive bullet-point structuring, three-clause parallel sentences in every paragraph, the negation-then-reveal triple ("It's not A. It's not B. It is C."), and filler closers like "The distinction matters" or "And that's the real point."

Humans write this handbook with AI as a tool. Submissions that read as AI output with minimal human editing get rejected.

## Updating this guide

This guide is itself living content. If you find a rule that's actively making the handbook worse, open an issue. If you find a recurring style question that's not covered here, propose an addition.

Style debates that come up repeatedly should be settled in this guide rather than re-litigated in every PR.

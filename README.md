# FDEHandbook

> An open knowledge base for Forward Deployed Engineers shipping enterprise AI.

## What this is

FDEHandbook is a practitioner-written knowledge base for engineers taking AI from a slide deck to a system that actually runs in someone else's environment. It covers the parts of the job that aren't in the LangChain docs:

- How to figure out what the client actually wants (vs. what they said in the first meeting).
- How to scope a PoC that won't collapse on contact with real data.
- How to pick between fine-tuning, RAG, prompting, or telling the client "this isn't an AI problem."
- How to ship into air-gapped, regulated, or politically complex environments.
- How to hand off something the client can actually maintain.

If you do this work, this handbook is for you — whether you wear an FDE badge at a big lab, an "AI Solutions Architect" title at a consultancy, or a hoodie in your own one-person shop.

## Who this is for

You spend your time:

- Sitting in rooms with non-technical stakeholders trying to translate vague ambition into a buildable spec.
- Looking at messy enterprise data and figuring out whether it's salvageable.
- Choosing between five plausible technical approaches with incomplete information.
- Explaining to a VP why their idea won't work without losing the relationship.
- Shipping prototypes fast, then figuring out which ones deserve to become real systems.

If any of that sounds like your week, you're in the right place.

Some of the hardest FDE work happens **inside large companies** — cross-team, cross-BU, and cross-subsidiary projects where each side reports to a different VP, owns a different roadmap, and is incentivized to dodge accountability. No one owns the outcome and the work falls into the cracks between orgs. Pushing it through takes the same skills an external FDE uses with clients: stakeholder discovery, scoping under political constraints, end-to-end technical ownership, and the judgment to know when to push, escalate, or route around. If your colleagues keep handing you the impossible cross-org project, this handbook is for you.

## Who this is *not* for

- **Pure research roles** — this handbook is about delivery, not novel ML work.
- **Product engineers at AI labs** — you have different problems (scale, abstraction); this won't help much.
- **First-time engineers** — the handbook assumes you can already build things. It teaches the layer of judgment on top.

## How to use this

The handbook is organized into sections you can navigate by need:

- **[`handbook/01-foundations/`](handbook/01-foundations/)** — Start here if you're new to the role.
- **[`handbook/02-client-engagement/`](handbook/02-client-engagement/)** — The parts of the job nobody teaches you: discovery, scoping, expectation management, handoff.
- **[`handbook/03-technical-playbooks/`](handbook/03-technical-playbooks/)** — Technical problems and patterns specific to enterprise AI delivery.
- **[`handbook/04-delivery-ops/`](handbook/04-delivery-ops/)** — PoC-to-prod, compliance, pricing, and the operational side of the job.
- **[`handbook/05-references/`](handbook/05-references/)** — Glossary, tool comparisons, reading list.
- **[`templates/`](templates/)** — Copy-paste templates for the documents you keep rewriting from scratch (discovery questionnaires, scope docs, acceptance criteria, etc.).
- **[`case-studies/`](case-studies/)** — Real (anonymized) project retrospectives. The good stuff.

There's no required reading order. Most people will land here via search, read one article, and leave. That's fine.

## Principles

A few things to know about how this handbook is written, so you know what to expect:

1. **Curation over creation.** Most answers to FDE problems already exist somewhere on the internet. The value of this handbook is filtering, organizing, and adding the judgment layer — not generating new content for its own sake.
2. **Practitioners over pundits.** Content is written by people who've actually done the work. If you haven't shipped what you're writing about, please don't write about it here.
3. **Honesty over hype.** This handbook will tell you when AI isn't the right answer, when a popular tool isn't worth using, and when a client request should be declined.
4. **Patterns over prescriptions.** Every client is different. The handbook teaches frameworks for thinking, not scripts to recite.

## Status

This project is in early stages. Expect:

- A skeleton that's clearly bigger than the filled-in content.
- Sections marked `[stub]` or `[draft]` everywhere.
- Strong opinions held loosely — content will be revised as the community pushes back.

If you've been doing this work and have something to contribute, see [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Contributing

Yes, please. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for how. The short version:

- Found a gap? Open an issue using the "new topic" template.
- Found a mistake? Open an issue using the "correction" template, or send a PR.
- Want to write something? Read [`meta/style-guide.md`](meta/style-guide.md) first, then send a PR.

Translations into other languages are welcome under `<lang>/` subdirectories (e.g., `zh/`, `ja/`). Maintainers don't actively maintain non-English versions, but we'll merge well-organized translation PRs.

## License

- Content (everything under `handbook/`, `case-studies/`, `meta/`) is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- Code and templates (everything under `templates/` and any code snippets) are licensed under the [MIT License](LICENSE).

You can use this material commercially, modify it, redistribute it. If you redistribute content, you must attribute and share-alike. If you use a template in your own work, no attribution required.

## A note on the name

"FDE" — Forward Deployed Engineer — is a term Palantir popularized and that AI labs like OpenAI and Anthropic now use for similar roles. We use it as a shorthand for "the engineer who ships AI into someone else's environment," regardless of whether your business card says FDE, Solutions Architect, Implementation Engineer, AI Consultant, internal program lead at a Fortune 500, the unlucky person staffed on a cross-subsidiary integration, or nothing at all. The "someone else's environment" can be a paying client — or it can be the team two floors down that reports to a different VP.

If the term bothers you, we hope the content makes up for it.

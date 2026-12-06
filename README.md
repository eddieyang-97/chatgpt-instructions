# ChatGPT Instructions

Evolving instructions for thoughtful, rigorous, and effective AI collaboration. This repository is the canonical source for the reusable instruction text, not a runtime dependency.

## Use the instructions

- [Global instructions](global-instructions.md): general defaults for reasoning, evidence, task execution, personalization, and communication. Copy the Markdown into ChatGPT's global custom instructions.
- [Reflective inquiry](projects/reflective-inquiry.md): specialized guidance for self-reflection, literature, philosophy, relationships, and human behavior. Copy the Markdown into a project's instructions.

The project file complements the global file but repeats a few essential guardrails so it remains useful independently. OpenAI states that [project instructions override global custom instructions](https://help.openai.com/en/articles/10169521-projects-in-chatgpt); do not assume that every non-conflicting global instruction will be retained. Test important behavior in the destination project.

Use the latest approved files on `main`. Git history records what changed and why. Pasting instructions does not automatically synchronize them with GitHub.

## Character limits

Reference budgets as of December 6, 2026:

| Destination | Maximum characters | Basis |
| --- | ---: | --- |
| Global custom instructions (Free, Go) | 1,500 | [OpenAI Help Center](https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions) |
| Global custom instructions (Plus, Pro, Business, Enterprise, Education) | 5,000 | Same official documentation |
| Project instructions | 8,000 | Observed in the product; not independently confirmed in public documentation |

The global file targets the 5,000-character field; users with a lower limit must condense it. These budgets may change by plan, product, or rollout. Check the destination UI and current official guidance before generating or updating instructions; revise this table when limits change.

Count the complete paste-ready text, including headings, links, spaces, and line breaks, after applying any private overlay. Keep some headroom rather than filling the budget. The destination's actual limit takes precedence.

## Design and maintenance

- Put durable, broadly applicable behavior in the global file; put domain-specific goals, methods, and workflows in project files. Retain selective overlap where behavior matters.
- Prefer clear outcomes, concrete conditions, and concise sections to rigid procedures or lengthy lists of generic virtues. Reserve strict requirements for meaningful constraints.
- Revise based on recurring problems in actual conversations. Compare responses before and after meaningful changes, including simple requests, ambiguous tasks, source-based reasoning, and exploratory discussions. Do not assume more instructions or unused characters improve performance.

Further reading: [OpenAI prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering), [prompt generation](https://developers.openai.com/api/docs/guides/prompt-generation), and [GPT-6.2 prompting guidance](https://developers.openai.com/api/docs/guides/latest-model). These API guides offer transferable principles, not guarantees about ChatGPT customization.

## Adapt with a private overlay

Keep personal preferences, source names, links, and examples in a separate private document. To prepare your own version, take the latest approved baseline for the relevant settings field and apply the corresponding private instructions. Merge overlaps, preserve personal references, and count the full Markdown against the applicable limit above before pasting it into ChatGPT. Keep the overlay and any merged personal copy outside the public repository and its history.

Distributed under the [MIT License](LICENSE).

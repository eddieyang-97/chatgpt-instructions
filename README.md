# ChatGPT Instructions

Evolving instructions for thoughtful, rigorous, and effective AI collaboration. This repository is the canonical source for the reusable instruction text, not a runtime dependency.

## Use the instructions

- [Global instructions](global-instructions.md): general defaults for reasoning, evidence, task execution, personalization, and communication. Copy the Markdown into ChatGPT's global custom instructions.
- [Reflective inquiry](projects/reflective-inquiry.md): specialized guidance for self-reflection, literature, philosophy, relationships, and human behavior. Copy the Markdown into a project's instructions.

The project file complements the global file but repeats a few essential guardrails so it remains useful independently. OpenAI states that [project instructions override global custom instructions](https://help.openai.com/en/articles/10169521-projects-in-chatgpt); do not assume that every non-conflicting global instruction will be retained. Test important behavior in the destination project.

Use the latest approved files on `main`. Git history records what changed and why. Pasting instructions does not automatically synchronize them with GitHub.

## Codex instructions

- [Local global AGENTS.md](codex/global-agents.md) supplies defaults across repositories for local Codex sessions. Put the text in `AGENTS.md` in your Codex home directory, which defaults to `~/.codex` and can be set with `CODEX_HOME`. Codex gives a non-empty `AGENTS.override.md` in that directory precedence. [Codex instruction discovery](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- The [Codex Cloud custom instructions file](codex/cloud-custom-instructions.md) applies to Codex Cloud chats on desktop and web. The observed destination is Settings → Personalization → Custom instructions → Codex → Edit; verify the current UI and field limit before pasting. Do not assume local Codex instructions automatically carry over to Cloud.

Repository-level `AGENTS.md` files carry project-specific guidance. Codex discovers instructions at startup, starting with the global file, then walking from the project root to the current working directory. In each project directory, Codex selects the first existing file, checking `AGENTS.override.md`, then `AGENTS.md`, then any configured fallback filenames. An empty or whitespace-only file contributes no instructions and still blocks fallback in that directory. More specific instructions take precedence. The canonical files in this repository are templates, not automatically discovered instructions.

The default budget for repository instructions is 32 KiB (`project_doc_max_bytes` in Codex configuration), measured in bytes. Codex loads the global file separately, outside this budget. Check the current [instruction discovery documentation](https://learn.chatgpt.com/docs/agent-configuration/agents-md) and configuration when changing this budget.

To verify installation, start a fresh Codex session in the intended repository and working directory and ask it to summarize the applicable global and repository instructions (for example, `codex --ask-for-approval never "Summarize the applicable AGENTS.md instructions."`). Compare the summary with the expected files, check overrides and `CODEX_HOME` if anything is missing, and repeat from relevant subdirectories. This is a discovery sanity check, not proof of behavioral compliance. For Cloud, verify the saved settings and run a fresh task to check the expected guidance.

## ChatGPT character limits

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

Keep personal preferences, source names, links, and examples in a separate private document. To prepare your own version, take the latest approved baseline for the relevant destination and apply the corresponding private instructions. Merge overlaps and preserve personal references. For settings fields, check the full Markdown against the destination's current character limit before pasting. For local Codex, check which global file Codex loads. Keep the overlay and any merged personal copy outside the public repository and its history.

Distributed under the [MIT License](LICENSE).

# <img src="amotes.png" alt="amotes" width="240">

**Agentic Study Notes** is a local notebook that grows as you study. [AGENTS.md](AGENTS.md) defines how agents guide problem solving, organize notes by topic, and connect related results. The notes are written in Typst and compile into a single navigable PDF.

## Setup

Download a copy of the project and extract it into a local directory. You can keep the notebook entirely on your machine. Git is optional. If you want version history, run `git init` in the project directory. If you also want a remote copy, push your commits to your own private repository.

Install the [Typst CLI](https://github.com/typst/typst#installation). Start your agents from the project root. Multiple agents can use the same notebook and pick up where another left off.

| Agent | Project configuration | Launch |
| --- | --- | --- |
| Codex CLI | Reads `AGENTS.md` automatically. [Setup](https://developers.openai.com/codex/cli/) · [Instruction discovery](https://developers.openai.com/codex/guides/agents-md/) | `codex` |
| Claude Code | Create a root `CLAUDE.md` containing the single line `@AGENTS.md`. [Setup](https://code.claude.com/docs/en/quickstart) · [File imports](https://code.claude.com/docs/en/memory#import-additional-files) | `claude` |
| Other agents | Use an agent with local file access. Configure it to load `AGENTS.md`, or ask it to read the file at the start of each session. | Open the project directory in the agent. |

## Using the notebook

Place PDFs, lecture notes and exercise sheets in `literature/`. Its contents stay local. Agents can inspect scanned pages and extract passages themselves. Start with a question or an exercise and tell the agent what you have tried.

Open `main.typ` for the reading routes and clickable outline. Each mathematical node under `knowledge/` develops an argument, cites the pages it uses and links to related results. Run `typst watch main.typ` and open `main.pdf` for live reading, or run `typst compile main.typ` for a single build. The notebook compiles independently of the local PDFs.

`CONTEXT.md` records where to resume. `history/` preserves earlier discussions, attempts and corrections separately from the rendered notes. The learner's own explanations and independent attempts determine progress.

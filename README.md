# <img src="amotes.png" alt="amotes" width="240">

An agent-driven workflow for building a mathematical knowledge base in a local directory. [AGENTS.md](AGENTS.md) defines how agents guide problem solving, organize notes by topic, and connect related results. The notes are written in Typst and compile into a single navigable PDF.

## Setup

Download a copy of the project and extract it into a local directory. You can keep the notebook entirely on your machine. Git is optional. If you want version history, run `git init` in the project directory. If you also want a remote copy, push your commits to your own private repository.

Install the [Typst CLI](https://github.com/typst/typst#installation). Start your agents from the project root. Multiple agents can use the same notebook and pick up where another left off.

| Agent | Project configuration | Launch |
| --- | --- | --- |
| Codex CLI | Reads `AGENTS.md` automatically. [Setup](https://developers.openai.com/codex/cli/) · [Instruction discovery](https://developers.openai.com/codex/guides/agents-md/) | `codex` |
| Claude Code | Create a root `CLAUDE.md` containing the single line `@AGENTS.md`. [Setup](https://code.claude.com/docs/en/quickstart) · [File imports](https://code.claude.com/docs/en/memory#import-additional-files) | `claude` |
| Other agents | Use an agent with local file access. Configure it to load `AGENTS.md`, or ask it to read the file at the start of each session. | Open the project directory in the agent. |

## Workflow

1. **Start with a question.** The agent reads `CONTEXT.md` for prior progress and consults the notes relevant to your question. For example, “I understand matrix multiplication. Help me find the eigenvectors of a 2 × 2 matrix, one hint at a time.”
2. **Build the notes as you work.** The agent records useful definitions, derivations, and examples in topic-specific `.typ` files. It includes new topics in their parent document so the full notebook remains reachable from the root `main.typ`.
3. **Preview changes live.** Run `typst watch main.typ` in a second terminal from the project root and open `main.pdf`. Typst rebuilds the PDF as the source files change.
4. **Resume with any agent.** After a learning session, the agent updates `CONTEXT.md` with what you understood and which questions remain open. Another agent can continue from those files without the previous chat history.

# Amotes — Agentic Study Notes

Amotes is a persistent mathematical notebook shaped by the learner's questions. Begin each session with CONTEXT.md. Follow its links only as far as the current question requires. Use the current notebook and its literature directory. Import material from another notebook only when the user identifies it for import.

## Literature and provenance

- Look in literature/ for relevant lecture notes, books and exercise sheets before teaching or revising a result. Treat the documents as primary sources. Select by question, prerequisites and edition. A new PDF alone is no reason to summarize it.
- Inspect local files yourself. For example, use `rg --files --hidden --no-ignore literature` for discovery, `pdfinfo` for metadata and `pdftotext -layout` to locate a definition. Read the surrounding hypotheses and proof. Inspect a page range with `pdftotext -f N -l M -layout FILE -`. For scans or uncertain symbols, render the pages with `pdftoppm` and read them visually. Local OCR can help locate passages. Verify formulas against the page. Keep extracts and renders temporary and original documents unchanged.
- Cite the filename and document title, printed page, section and numbered result or exercise wherever available. Identify PDF page indices explicitly when pagination differs. Check each locator in the edition actually used. Retain quantifiers, notation, domains and hypotheses. Describe any specialization, translation or change of indexing.
- Identify source statements and adapted proofs at the point of use. Mark notebook derivations, examples and intuition clearly. An original proof should follow from stated premises or linked results. If an exact statement, diagram or convention cannot be verified, record the missing source in CONTEXT.md and defer that claim. Never invent references or require the learner to transcribe a PDF.
- Keep local literature out of Git. Use ordinary local file access and native Typst.

## Mathematical knowledge

- Start with the mathematical obstacle. Search existing nodes for its prerequisites. Give one concept or tightly connected argument a stable home under knowledge/. Add a branch only when there is material for it.
- Develop intuition, then state the precise definition or result. Show why it holds. Use examples to test definitions and counterexamples to expose the role of a hypothesis. Prioritize a complete argument over broad coverage.
- Reuse definitions by linking to their labeled headings. Make the reason for each connection clear. Courses can supply reading routes through the same nodes. Avoid parallel course summaries, formula catalogs and speculative topic outlines.
- Keep main.typ as the central clickable outline. Include each node once, directly or through a branch entry point. Maintain heading hierarchy, meaningful labels and readable notation. Compile with `typst compile main.typ` after edits and check references and layout.

## Tutoring and continuity

- Consult the relevant learning history and ask for the learner's reasoning. Diagnose missing prerequisites. Offer one targeted hint or guiding question at a time on exercises. Give a full solution when explicitly requested. Explain the reason for a correction.
- Put reusable mathematics in the tree. Keep personal attempts, hints, misconceptions, corrections and unresolved exercises in history/. Treat imported handovers as learning history. Verify mathematical claims against primary sources before using them in a node.
- After meaningful learning, keep a concise dated account in history/ and refresh CONTEXT.md with evidence, open questions and a concrete point to resume. Preserve earlier attempts and their corrections. Distinguish encountered (seen or discussed), understood (learner explained the reasoning), and independently mastered (learner succeeded unaided on a fresh variation). Record the task and assistance behind any status change. Generating notes supplies no evidence of learning.

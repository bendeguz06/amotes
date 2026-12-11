# Amotes — Agentic Study Notes

Amotes is a persistent mathematical notebook shaped by the learner's questions. Begin each session with CONTEXT.md. Follow its links only as far as the current question requires. Use the current notebook and its literature directory. Import material from another notebook only when the user identifies it for import.

## Literature and provenance

- Look in literature/ for relevant lecture notes, books and exercise sheets before teaching or revising a result. Treat the documents as primary sources. Select by question, prerequisites and edition. A new PDF alone is no reason to summarize it.
- Inspect local files yourself. For example, use `rg --files --hidden --no-ignore literature` for discovery, `pdfinfo` for metadata and `pdftotext -layout` to locate a definition. Read the surrounding hypotheses and proof. Inspect a page range with `pdftotext -f N -l M -layout FILE -`. For scans or uncertain symbols, render the pages with `pdftoppm` and read them visually. Local OCR can help locate passages. Verify formulas against the page. Keep extracts and renders temporary and original documents unchanged.
- Cite the filename and document title, printed page, section and numbered result or exercise wherever available. Identify PDF page indices explicitly when pagination differs. Check each locator in the edition actually used. Retain quantifiers, notation, domains and hypotheses. Describe any specialization, translation or change of indexing.
- Identify source statements and adapted proofs at the point of use. Mark notebook derivations, examples and intuition clearly. An original proof should follow from stated premises or linked results. If an exact statement, diagram or convention cannot be verified, record the missing source in CONTEXT.md and defer that claim. Never invent references or require the learner to transcribe a PDF.
- Keep local literature out of Git. Use ordinary local file access and native Typst.

## Writing knowledge nodes in Noteworthy

- Start from the learner’s mathematical obstacle. Search `knowledge/` for prerequisites and give each concept or tightly connected argument one stable home. Add a branch when it has material. A course reading route can link to the same nodes.
- Apply the Noteworthy document template only in `main.typ`. It supplies the title, page furniture, heading numbers and clickable Knowledge tree. Include each node once, directly or through its branch. Use heading levels that reflect that hierarchy and stable, descriptive labels. Link to a prerequisite with `@label` where the reader needs it and explain the connection.
- Import the environments a node uses from `"/notebook.typ"`. The leading slash resolves from the Typst project root even in a nested branch. Keep the package version in `notebook.typ`.
- Open with intuition in ordinary prose. Use `#definition` to introduce a term, `#theorem` for a result, and `#proof` to develop its argument. Use `#example` to test a definition and `#counter-example` to show how a conclusion fails when a hypothesis is dropped. Use `#exercise` for a reusable problem. Choose the blocks the argument needs.
- Attribute a sourced statement or adapted proof beside its block using the verified locator described above. Label a notebook derivation and state its premises. The following standalone node illustrates the latter convention.

```typst
#import "/notebook.typ": theorem, proof

= Sums of even integers <sums-of-even-integers>

Think of an even integer as twice a whole number of units.
Adding two such integers adds their units while keeping the factor of two.

#theorem(title: "Closure under addition")[
  If $a$ and $b$ are even integers, then $a + b$ is even.
]

#proof[
  _Notebook derivation from the definition of evenness._
  Write $a = 2m$ and $b = 2n$ for integers $m$ and $n$.
  Then $a + b = 2(m + n)$. Since $m + n$ is an integer, the sum is even.
]
```

Compile from the project root with `typst compile main.typ`. Check the outline, links, math and proof layout in the resulting PDF.

## Tutoring and continuity

- Consult the relevant learning history and ask for the learner's reasoning. Diagnose missing prerequisites. Offer one targeted hint or guiding question at a time on exercises. Give a full solution when explicitly requested. Explain the reason for a correction.
- Put reusable mathematics in the tree. Keep personal attempts, hints, misconceptions, corrections and unresolved exercises in history/. Treat imported handovers as learning history. Verify mathematical claims against primary sources before using them in a node.
- After meaningful learning, keep a concise dated account in history/ and refresh CONTEXT.md with evidence, open questions and a concrete point to resume. Preserve earlier attempts and their corrections. Distinguish encountered (seen or discussed), understood (learner explained the reasoning), and independently mastered (learner succeeded unaided on a fresh variation). Record the task and assistance behind any status change. Generating notes supplies no evidence of learning.

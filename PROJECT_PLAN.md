# QED project plan

## Current milestone

Define the first version of the mathematical knowledge base and review a small sample before expanding it.

## Proposed architecture

| Part | Responsibility |
| --- | --- |
| Knowledge base | Store versioned mathematical entries with stable identifiers, statements, and source references. Candidate entry types include definitions, theorems, and examples. |
| Relationships and validation | Record prerequisites and references between entries. Once the entry format is agreed, check identifier uniqueness, reference integrity, and required fields. |
| Application | Use the knowledge base as a source of mathematical content in a later phase. |

The entry format, notation conventions, and storage technology are open decisions. A small pilot will inform them.

## Completed

- Initialized the local Git repository on `main`.
- Committed the README, repository guidance, secret file exclusions, and this plan.
- Created the public GitHub repository `marythekrass/qed` and linked it as `origin`.

## Next steps

1. Choose one mathematical topic and gather sources for a small set of sample entries.
2. Draft an entry schema covering identifiers, notation, statements, sources, and prerequisites. Capture proofs and examples where they belong in the sample.
3. Review the sample for mathematical accuracy and usable references. Use the findings to decide what to validate before adding more entries.

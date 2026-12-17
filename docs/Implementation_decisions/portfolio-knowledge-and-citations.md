# Portfolio knowledge and source citations

Improvement 4 in the [Donna V2 brief](../improvements/version-2.md). Give recruiters answers grounded in approved portfolio and document evidence, with sources they can check.

## Knowledge and updates

Use Donna's existing document import and Supabase vector store. Store the approved text alongside a display title, a section or page when available, and an optional approved URL. Repository knowledge comes from manually maintained documents. GitHub URLs point recruiters to the original evidence. Live GitHub retrieval is deferred.

When a project or document changes, update the relevant text and source metadata and re-import it. If only a title, section label, or URL changes, update the metadata. Add metadata to existing approved entries and check the existing index before making it available to recruiters.

| Material | What Donna can cite |
| --- | --- |
| Résumé | The résumé title and relevant section or page. Link an approved public version when available. |
| Project notes and repository material | The project and section, with an approved link to the README, PR, code, or other evidence when available. |
| Academic records | An approved education summary and its relevant term or section. |
| Other approved documents | The document title and relevant section or page, with an approved link when available. |

The original marksheets stay private. Use only an education summary containing facts Abhishek approves for recruiters. Before release, replace any original marksheet content already in the recruiter-searchable index with approved summaries, and remove any links there that could expose the originals.

## Citation behavior

- Attach short source IDs to the evidence Donna retrieves for each answer. The model cites the IDs for the evidence it uses. Donna resolves the IDs against that answer's retrieved sources and displays the approved references in a **Sources** section below the answer.
- Render a clickable link when an approved URL exists. Otherwise, display the document title and available section or page as a text reference. Every approved document type supports citations.
- Use the existing answer generation call for source selection. For questions that exceed the available evidence, tell the recruiter which details Donna could not verify.

## Acceptance criteria

- Direct questions and follow-ups about projects, the résumé, and academic summaries return supported answers with the corresponding sources.
- A source with an approved URL opens the intended public page. A source without a URL displays a readable reference. An unknown citation ID produces zero source entries.
- A question about an undocumented detail identifies the gap. Review example answers against the cited sections to verify that the evidence supports each claim.
- Recruiter-facing retrieval, answers, and citations contain only approved education facts. The original marksheets, their full text, and links that expose them remain outside the recruiter-facing knowledge base.

---
name: generate-update-desired-state
description: Create or update a feature's Confluence Desired State page using an audio-verified transcript and final Meeting Notes. Use after business calls when a feature needs further discovery before Jira stories are ready.
---

# Generate/Update Desired state

Identify the project's Confluence **Desired State** section from a supplied link or project context. If the destination cannot be resolved, draft the changes and ask for the section link before writing.

## Collect and reconcile both sources

1. Match the final reviewed Meeting Notes and the audio-verified, corrected transcript from [Improve Meeting Transcript](../improve-meeting-transcript/SKILL.md) to the same call occurrence. Use the artifacts supplied in chat or retrieve them from authorized project sources. A raw Zoom transcript does not fulfill the corrected transcript requirement.
2. Read both sources before extracting requirements. Use the transcript for detailed behavior, examples, exceptions, conditions and reasoning that the notes may omit. Use the final notes for recorded decisions and the analyst's additions, corrections and answers gathered during review, including information added after the call. Preserve relevant details unique to either source.
3. Merge overlapping evidence. Apply explicit, confirmed corrections and cite the final notes for post-call clarifications. When the sources disagree and neither establishes a confirmed correction, cite both and leave the point open. Use transcript timestamps for details discussed on the call and notes links or section names for review additions.
4. If either artifact is missing, inaccessible or incomplete, identify the gap and request the missing material or link. You can prepare a partial draft from the available evidence. Wait for both sources before applying a Confluence create or update.

## Identify features and route the work

1. Identify each distinct software feature discussed. Group evidence by feature and include shared dependencies where they affect each feature.
2. Use the analyst's classification when given. Otherwise, propose the ticket path for a well-understood change ready for implementation, and the Desired State path for a feature that needs more discussion or has material scope, rules, or dependencies to resolve before stories can be written. If the evidence is insufficient, flag the feature for the analyst to classify. Report ticket candidates for the separate Jira workflow.
3. Capture the source for each material decision, requirement, or open question using the meeting title and date, plus a link or timestamp when available. Distinguish agreed requirements, proposals, assumptions, and unresolved questions. Preserve conditional language.

## Locate the page and prepare the change

1. Search the project's Desired State section for each feature, using its name, aliases and purpose. Read any candidate page and verify its project, parent section and feature scope. If two pages could match or the search is incomplete, show the candidate links or coverage gap and resolve the ambiguity before writing.
2. For a new feature with no matching page, draft a dedicated child page under Desired State. Use the project's template if present. Otherwise, capture the feature goal, scope, requirements and business rules, decisions, dependencies, open questions and sources as supported by the evidence.
3. For an existing feature, reconcile the new evidence with the latest page. Preserve its structure and relevant prior requirements. Merge duplicates, resolve questions only when the source supports a resolution, and record explicit supersessions with their source. Surface unresolved contradictions and link both sources. A repeat of the same evidence should yield no duplicate content or needless edit.

## Apply and verify

Present a per-feature summary with the proposed action, the existing page or parent link, and the changes or unresolved questions. Apply only explicitly authorized Confluence changes. A request that explicitly authorizes the identified writes can serve as approval. Recheck the target before writing and reconcile any intervening edits. If a write returns an uncertain result, read back the page or check the parent before retrying.

Read back each successful write and verify the destination and changes. Return per-feature outcomes with page links, including any ticket candidates, classification questions, drafts awaiting approval or writes that could not be verified. Use the available Confluence integration for reads and writes. When access is missing, return the available draft and identify which operation needs access.

# Generate/Update Desired state

Use this skill after a business call to collect evolving requirements for complex software features. It reads both the audio-verified, corrected transcript and the final reviewed Meeting Notes for the same call. The transcript supplies details that may be absent from the notes. The notes capture confirmed decisions and clarifications added by the analyst during review. Straightforward changes ready for implementation are handed back to the analyst as ticket candidates.

For each feature that needs more discovery, the skill looks for its page in the project's Confluence **Desired State** section. It drafts a new child page for a new feature or reconciles the latest discussion with the existing page. The draft links requirements, decisions and open questions to their sources so the analyst can follow how the feature evolves across calls. With authorization and Confluence access, the skill applies and verifies the changes.

Example request

> Use this corrected transcript and the final Meeting Notes to update Desired State for our checkout project. Identify any features ready for the ticket workflow and show me the Confluence changes for review.

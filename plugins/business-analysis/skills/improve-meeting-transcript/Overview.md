# Improve Meeting Transcript

Use this skill to produce an audio-verified Zoom transcript. Give it the recording and original transcript or point it to the Outlook event that identifies the Zoom call. The skill preserves the spoken detail, marks unclear passages with timestamps and returns the corrected transcript for Meeting Notes and Desired State.

> Improve the transcript for this Outlook meeting and flag any passages you could not verify.

After a transcript is ready, the BA/PM can request a rerun if the Zoom recording or original transcript changes.

> The Zoom recording for the checkout workshop on November 30 was updated. Please verify and improve the transcript again.

## Open questions

1. Which private corporate workspace should store the corrected transcripts so the BA/PM and downstream skills can access them?
2. How long should the current corrected transcript be retained, and when does that retention period start?
3. After a rerun produces a verified replacement, should we retain the superseded transcript? If so, for how long after replacement?

## Hourly process

```mermaid
sequenceDiagram
    actor BA as BA/PM
    participant S as Improve Meeting Transcript
    participant O as Outlook Calendar
    participant Z as Zoom
    participant W as Private Workspace
    loop Every hour
        S->>O: Check the user's calendar
        O-->>S: Return meeting occurrences and Zoom links
        loop Each eligible meeting or pending retry
            S->>Z: Match the occurrence and request recording and transcript
            alt Meeting ended at least 15 minutes ago and both files are ready
                Z-->>S: Return recording and original transcript
                S->>S: Check the transcript against the recording and correct errors
                S->>W: Save the corrected transcript for downstream skills
                W-->>S: Confirm the artifact is accessible
                S-->>BA: Notify in private chat that the transcript is ready and share the link
            else Meeting or files are not yet ready
                S->>S: Keep the occurrence pending for the next hourly check
            end
        end
    end
```

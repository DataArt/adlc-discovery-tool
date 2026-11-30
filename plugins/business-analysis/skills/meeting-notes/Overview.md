# Meeting notes

Turn evidence from a meeting into a draft that records what people decided, who owns each action, and which questions remain open. The daily job discovers meetings and delivers drafts privately. A reviewer can then publish an approved draft to Confluence.

## Zoom recording and transcript review

Choose **Hourly Zoom meeting notes** for calls recorded in Zoom. Starting with the first hourly check at least 30 minutes after a call ends, match its Outlook invitation to the Zoom occurrence and look up the corrected transcript saved by Improve Meeting Transcript. Draft notes once the transcript is available. Recheck pending transcripts on the next hourly run. A single call covering multiple projects produces one topic-grouped draft. The BA or PM reviews it in chat. After approval, the plugin verifies the Confluence page, then saves an Outlook reply draft containing the approved notes for the original invitees. The reviewer sends it. Manual requests can also start from a meeting link or supplied corrected transcript. [Zoom meeting procedure](references/zoom-meeting-notes.md)

## What good notes look like

Someone who missed the meeting can tell what was settled, what they need to do, and what still needs a decision. A reviewer can trace each commitment to the discussion. The [result contract](references/result-contract.md) defines the fields and review criteria for every draft.

For example, suppose Maya says at 14:20, “I'll send the pilot estimate. Friday could work for launch if QA signs off.” The notes should capture one action for Maya to send the estimate, with its due date marked **TBD**. Friday belongs under open questions as a possible launch date pending QA sign-off. Both entries can point to 14:20 in the transcript.

## Connectors and integrations

| Path                         | What it uses                                                                                                                                                                                                             |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Supplied notes or transcript | No connector is needed to draft notes in chat.                                                                                                                                                                           |
| Daily discovery and review   | A host scheduler, read access to Outlook Calendar and selected Microsoft Teams chats or channels, and a private result view for the designated reviewer. Zoom Team Chat or meeting assets are optional evidence sources. |
| Approved publication         | An interactive session with Atlassian access to search, create and read back a page under the selected Confluence parent.                                                                                                |

## Sequence diagram

```mermaid
sequenceDiagram
    actor R as Reviewer
    participant N as Meeting notes
    participant S as Calendar and messengers
    participant C as Confluence
    alt Supplied evidence
        R->>N: Provide notes or a transcript
    else Scheduled discovery
        N->>S: Search scoped events and discussions
        S-->>N: Return occurrences and available evidence
        N->>N: Match occurrences and flag missing evidence
    end
    N-->>R: Deliver a private draft for review
    opt Reviewer requests edits
        R->>N: Request changes
        N-->>R: Show revised draft and destination
    end
    opt Reviewer approves exact draft and destination in chat
        R->>N: Approve publication
        N->>C: Check for an existing page, create if needed, verify
        N-->>R: Return verified link or outstanding issue
    end
```

## Hourly Zoom sequence

```mermaid
sequenceDiagram
    actor R as BA/PM
    participant N as Generate Meeting Notes
    participant O as Outlook Calendar and Mail
    participant W as Corrected Transcript Workspace
    participant C as Confluence

    loop Every hour
        N->>O: Check scoped Zoom meeting occurrences
        O-->>N: Return meeting details and scheduled end times
        opt At least 30 minutes after the meeting ended
            N->>W: Find the corrected transcript for the same occurrence
            alt Corrected transcript is available
                W-->>N: Return the saved transcript
                N-->>R: Deliver the draft and clarification questions in private chat
            else Corrected transcript is pending
                N->>N: Keep the occurrence pending for the next hourly check
            end
        end
    end
    opt BA/PM requests changes
        R->>N: Provide edits or clarifications
        N-->>R: Return revised notes for review
    end
    opt BA/PM approves the draft and destination
        R->>N: Approve publication
        N->>C: Publish and verify the approved notes
        C-->>N: Return the verified page link
        N->>O: Save an Outlook reply draft for the original invitees
        N-->>R: Share the Confluence link and Outlook draft status
    end
```

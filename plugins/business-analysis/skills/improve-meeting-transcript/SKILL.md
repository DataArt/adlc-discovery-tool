---
name: improve-meeting-transcript
description: Correct a Zoom meeting transcript against its recording. Use for hourly Outlook calendar checks, on-demand transcript correction, or when Meeting Notes needs audio-verified evidence.
---

# Improve Meeting Transcript

## Report weekly transcript status

Use the [weekly report template](../../jobs/weekly-transcript-status.json) to deliver a private chat report to the BA/PM every Monday at 10:00 in the configured timezone. Report Zoom occurrences whose calendar start falls in the previous local calendar week, Monday 00:00 inclusive through the following Monday 00:00 exclusive. Include canceled occurrences and declined invitations where available from the calendar or persisted occurrence records. Match transcript records by calendar and occurrence ID. Use the calendar and saved workspace records for this report. Flag any source access gaps and indicate when no calls were found.

Sort by call start and show **Call date and time**, **Call title**, **Meeting status**, and **Transcript status**. Display **Cancelled** when cancellation is confirmed. Otherwise use the user's Outlook response status, such as **Accepted**, **Tentative**, **Declined**, **Not responded**, or **Organizer**, when available. Use **Unknown** if the response is unavailable. Acceptance describes the invitation response.

Use the status supported by the saved record:

| Transcript status | Meaning |
| --- | --- |
| Processed | A verified current transcript is saved. Link to it in the private report. |
| Processed with gaps | The BA/PM approved proceeding with limited material. Show the verified coverage and link to the saved version. |
| Pending | The occurrence is queued or processing, including while Zoom is preparing files. |
| Awaiting BA/PM | Processing is paused for clarification or a requested rerun. |
| Blocked | A recorded issue prevents completion, such as denied access or exhausted retries. Include the reason. |
| Not processed | The occurrence was closed without a transcript, such as after the one-time check for a canceled call. Include the reason. |
| No record | No transcript processing record was found for this occurrence. |
| Unknown | The workspace could not be checked or the record could not be matched reliably. |

If a verified revision remains current while a rerun is pending, show its current status and add a brief rerun note. A pending chat notification does not change the transcript status.

## Run the hourly calendar check

Use the [hourly job template](../../jobs/hourly-improve-meeting-transcript.json). Read the user's configured Outlook calendar and consider each Zoom meeting occurrence from the interval since the last successful check, including pending occurrences from earlier runs. On the first run, use the preceding hour of eligibility. An occurrence becomes eligible when its scheduled end time plus 15 minutes is at or before the check. When Zoom reports a later actual end time, apply the 15-minute threshold from that actual end and follow edge case #3 for source availability.

Track pending and completed occurrences by calendar and occurrence ID in the configured workspace. Apply the [edge case rules](#edge-cases) to pending occurrences and report the specific blocker. Skip occurrences awaiting an explicit rerun request during scheduled checks. Reuse an existing completed transcript for the same occurrence and follow edge case #6 to coordinate concurrent runs and recover an uncertain save.

## Find the source material

Use supplied artifacts when available. Given an Outlook event, use its Zoom link, occurrence ID, start time and timezone to locate the recording and original transcript for the exact occurrence. For recurring calls or calls with identical titles, confirm the occurrence before processing. Ask for the recording and transcript or their links if they are missing or inaccessible. A directly supplied recording and transcript can be processed without an Outlook event.

## Rerun a completed transcript on request

Once an occurrence is complete, hourly runs reuse the saved transcript and skip checking Zoom for source changes. Rerun only when the BA/PM explicitly requests a new verification for a specific meeting after its recording or transcript changes.

Resolve the exact occurrence, retrieve the updated source and its counterpart, and verify the transcript against the recording again. Apply edge case #4 if the updated material is incomplete or contains extraneous content. Keep the previous artifact accessible until the new revision has been saved and verified. Promote the verified revision under edge case #6, then share its link with the BA/PM in private chat.

## Correct the transcript

1. Confirm that the recording and transcript cover the same call and check for gaps or offsets. If source material is missing or extraneous, follow edge case #4 before correcting the transcript.
2. Compare the original transcript with the recording. Correct words, names, figures and speaker attributions only where audible evidence supports the correction. Preserve the spoken language, sequence, timestamps and meaning. Keep details such as examples, conditions and exceptions. Use project terminology as context for checking the audio.
3. Mark unclear passages with timestamps and note any unverified intervals. A link or metadata alone is insufficient to verify audio. If the recording cannot be played or analyzed, report the blocker and identify the transcript as unverified.

## Return the transcript

Return the corrected transcript as a separate artifact in the current workspace or as an attachment in the current chat. Include the meeting title, occurrence date and start time with timezone where known, source references, verification coverage and any unresolved passages. Keep review comments outside the spoken text. The artifact can be used by [Meeting Notes](../meeting-notes/SKILL.md) and paired with final reviewed notes for [Generate/Update Desired state](../generate-update-desired-state/SKILL.md).

For scheduled runs, save the artifact in the configured private workspace. As soon as you verify it is accessible, notify the designated BA/PM in the configured private chat that the transcript is ready. Include the meeting title, date and start time, and the artifact link. Record the notification separately from transcript completion so a retry can reuse the saved transcript and avoid duplicate messages. If chat delivery fails or is uncertain, follow edge case #7. Report blocked or incomplete audio verification under edge case #4. The run ends at the transcript handoff.

## Edge cases

Identify the call by title, date, start time and timezone in private BA/PM notifications. Include verified event or artifact links where available.

| # | Edge case | Handling |
| --- | --- | --- |
| 1 | The Zoom meeting is still in progress, was canceled, or cannot be found. | For a confirmed cancellation, check Zoom once for a recording and original transcript for that exact occurrence. If both are accessible, process them. Otherwise, close the occurrence and notify the BA/PM which material was unavailable. Record the one-time check and skip this occurrence on subsequent scheduled runs. For an ongoing meeting or an unresolved match, retry up to three times at 15, 30 and 45 minutes after the initial Zoom check. Stop retrying once the meeting is matched and has ended, then apply the 15-minute eligibility threshold. If the third retry fails, notify the BA/PM and keep the occurrence pending for the next hourly check. If the host cannot schedule these retries, report that limitation and recheck on the next hourly run. |
| 2 | The Outlook event has no Zoom link, offers several candidate links, or uses a link shared by multiple occurrences. | For a missing link, notify the BA/PM immediately and request the correct link. For multiple or shared links, match the exact occurrence using its event ID, start time and timezone. If the match remains ambiguous, ask the BA/PM and pause retrieval until confirmed. Treat links discovered through Outlook Mail as unverified until matched to the occurrence. |
| 3 | The recording or original transcript is still processing, missing or inaccessible. | If the meeting ran past its scheduled end, check for both files 15 minutes after the actual end, or at the first available run after that threshold if the host cannot schedule the check. If either file is unavailable, retry up to three times at 15, 30 and 45 minutes after that first source check. Stop as soon as both files are accessible. If the third retry fails, notify the BA/PM which files are unavailable and stop automatic source checks for this occurrence. If the host cannot schedule timed retries, report the limitation and use the next three hourly runs for those retries. For other meetings, keep the occurrence pending and recheck on the next hourly run while files are processing or unavailable. There is no fixed retry limit for those other pending meetings. If access is denied or the files remain unavailable, report the specific blocker to the BA/PM using the configured private chat. Resume when both files are accessible. |
| 4 | The recording or transcript has missing or extraneous material, audio cannot be verified, or a passage is inaudible. | Describe the issue and affected timestamps in the BA/PM’s private chat. For missing or extraneous material, ask whether to proceed with what is available or wait for a new version or clarification. Pause while awaiting the answer. If the BA/PM says to proceed, use the available relevant material, document what was omitted or could not be verified, and share the artifact with its coverage clearly labeled. If the BA/PM says to wait, reply “Okay. Let me know when you’d like me to rerun it.” Resume only when the BA/PM requests a rerun. Mark inaudible passages with timestamps and label unchecked audio as unverified. |
| 5 | The hourly check did not run, or Outlook Calendar is unavailable. | Retry up to three times, at 15, 30 and 45 minutes after the scheduled check. Stop once the calendar is accessible and continue the workflow. If all three retries fail, notify the BA/PM in private chat. If the host cannot schedule retries, report that limitation. |
| 6 | A transcript was saved but completion was not recorded, or a manual rerun overlaps a scheduled run. | Coordinate writers in the shared workspace by calendar and occurrence ID. Claim the occurrence atomically before processing. If another run owns it, defer until that run finishes or its claim expires. After acquiring a claim, reconcile any saved revision and check that it belongs to the same occurrence and input version. If the saved artifact is complete and readable, finish recording completion without saving a duplicate. Otherwise write a separate revision and read it back before making it current. Update the current revision and completion status together using a conditional write that verifies ownership and the previous current revision. Keep the previous current artifact available until the update succeeds. If the workspace cannot coordinate writers or update the current revision safely, leave the current revision in place and report the blocker to the BA/PM. |
| 7 | The corrected transcript is saved, but the BA/PM chat notification failed or delivery is uncertain. | Keep the saved transcript available. Retry delivery on hourly runs within 12 hours of the first failed or uncertain attempt. Before retrying, check whether the message already exists in the configured private chat. If delivery cannot be verified, keep it pending without sending a duplicate. Stop as soon as the message is confirmed in chat, regardless of read status. At the 12-hour deadline, stop automatic retries and report the unresolved delivery status and transcript link in the job result. |

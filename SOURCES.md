# Sources, dates, and redactions

## What the application copy establishes

Jamie downloaded the 29-page *Stanford University Graduate Admissions Application* PDF on December 7, 2026, before selecting Submit. Later that day Jamie reported receiving confirmation of submission. The copy establishes the wording available for that final check. Changes made between download and submission would require a later receipt or application copy to verify. The [submission exchange](sessions/forms-and-final-review.md#submission) omits the application ID.

| Material | Source used | Comparison |
| --- | --- | --- |
| [Statement of Purpose](statements/statement-of-purpose.md) | December 5 Pages document, dated PDF, upload-named PDF, and application pp. 23–24 | The two standalone PDFs are byte-for-byte identical. The full Pages body matches the attachment and both application pages after normalizing PDF line wraps, hyphenation, spacing, and typographic forms. |
| [Enriching the Learning Community](statements/community-essay.md) | Application p. 25 and the undated community-essay Pages document | Transcribed from the form. The wording matches the Pages body under the same normalization. The public transcription marks a redaction in the group-meeting anecdote. |
| [Additional Information disclosure](statements/ai-disclosure.md) | Application p. 28, the Additional Information Pages document, and its standalone PDF | The “What AI?” paragraph is reproduced. The GitHub destination was read from the link annotation on p. 28. |
| [Earlier drafts](drafts/README.md) | Seven dated Statement of Purpose Pages files, November 29 through December 5 | The date labels come from the filenames. The December 2 and 3 documents have identical main text, including the cut notes, although their file bytes differ. |
| [Cut passages](drafts/working-notes.md) | December 4 cut file and collie metaphor file, plus the undated community-essay cut file | Selected passages show alternatives that were set aside. |
| [Initial project note](drafts/initial-repository-note.md) | The README already staged in the local checkout at the start of this compilation | Retained to document an interim decision about naming Michigan. |

The SHA-256 digest of the two identical standalone Statement of Purpose PDFs is `8ea5bcb85716bfc8ad5261eb325f6d209e6ee74293f459035919b950bde3a434`. The shared December 2–3 Pages body text has SHA-256 `c0ff716ab9c7797379022ab577e0fb6112d73070f134195249d19b718bce7915` when encoded as UTF-8 before spacing normalization or redaction.

## Work-session coverage

| Original conversation | First displayed time (UTC) | Representation here |
| --- | --- | --- |
| *Statement of Purpose* | 2026-11-24T19:44:38.070Z | Seven consecutive sections preserve places for 277 recovered exchanges and 279 applicant messages. They run from early paper reading through the last community-essay edit. |
| *Enriching Stanford* | 2026-12-07T23:43:02.535Z | Three exchanges on the supplemental essay. |
| *Explain AI Detection* | 2026-12-02T18:20:33.613Z | The archive and redaction decisions from the shared conversation. |
| *AI Transparency Repo* | 2026-12-04T21:46:19.618Z | Selections on the certification question, human feedback, attribution of the preparation paragraph, and repository naming. |
| *Fill Stanford Forms* | 2026-12-01T19:43:46.849Z | Selected exchanges on awards and whether to repeat a research position. |
| *Final check* | 2026-12-08T00:11:34.010Z | Review scope, selected findings, and Jamie’s report of submission. |

The source was the displayed conversation history. Speaker labels identify who sent a message. Pasted quotations, trial paragraphs, and text repeated from the other speaker can appear inside that message. For example, Jamie’s three-version comparison explicitly identifies the middle paragraph as ChatGPT’s. A speaker label on its own cannot establish who first devised an idea.

The main conversation was read in both directions. Duplicate displays of the same assistant reply were collapsed. On two occasions, two distinct applicant messages led into one displayed reply. One repeated applicant message has no visible reply in its first appearance and is marked as a source gap. Visible timestamps are recorded exactly in UTC. A message without a displayed time retains its position in the sequence. Draft dates and Git import dates describe different events.

The transcripts use the displayed text, with paragraph spacing normalized. User-interface controls, citation badges, and embedded file cards are omitted. Private links are masked. Some quoted source passages and the longer ancillary chats are excerpted. Coverage is limited to the recovered sessions. Earlier conversations referenced from within a source, unshown alternate branches, unrecorded Pages edits, and offline reader feedback have no complete transcript here. Jamie reported feedback from a family reader and a scientific colleague. The record does not identify their individual edits.

## Privacy and attribution

A marker beginning with **Redacted** replaces private information, including details about other people or personal circumstances. **Omitted** marks an excerpt, an external source passage, or interface material. A lower-case marker such as **[name redacted]** replaces a name within a surviving sentence. Bracketed placeholders such as **[fill URL]** belong to the dated drafts. A redaction applied to a paragraph can cover more than one sentence, and adjacent redactions of the same kind can share a marker.

Original application PDFs carry personal data in their page headers. The archive uses text transcriptions. Separate work sessions about confidential recommendation letters and the recommender packet are outside this release. It excludes recommendation letters, third-party correspondence, academic transcripts, and unpublished manuscripts. The dated drafts and the numbered session about Additional Information preserve the location of withheld passages. Proposed experiments and accounts of published work remain visible as application material.

ChatGPT assembled this local review copy on December 8, 2026 (Mountain Time), wrote its guide and case notes, and applied the first redactions for Jamie’s review. The application excerpts and the conversation records are labeled separately from that retrospective commentary.

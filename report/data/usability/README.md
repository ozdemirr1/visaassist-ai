# Usability check, December 2026

Three participants (P1–P3), five tasks (T1–T5) on the demo account with the labelled errors E06 and
S04, then the SUS questionnaire. Protocol: `docs/evaluation/usability-protocol.md` (version 2).
The sessions took place between 8 and 10 December 2026 on the author's laptop.

- `results.csv`: one row per participant and task. `completed` is `yes` (done without a hint),
  `help` (done after a hint from the facilitator) or `no`; `errors` counts wrong answers and
  wrong paths that the participant noticed; `remark` summarises what was said, in English.
- `sus.csv`: the ten SUS answers (1–5), the score (odd items answer − 1, even items 5 − answer,
  sum × 2.5) and remarks.

## How the sessions differed from the protocol

Scored from the audio transcripts; the scoring follows what was said, not the facilitator's
impression.

- **Hints.** The facilitator gave hints beyond the protocol's rule (after 2 minutes or two
  requests), mostly by naming the next step or confirming an answer. Every task with such a hint is
  counted as `help`; the remark says what the hint was. Help with typing on an unfamiliar keyboard
  (P1, P2) is not counted, because it concerns the laptop, not the system; it is named in the
  remark.
- **No times.** The screen recording failed on the laptop, so only audio was recorded; the
  `seconds` column is empty.
- **SUS answered aloud.** The participants read the items and said their answers into the
  recording instead of filling in a form alone, and all three know the author. Both push scores
  up; the scores are reported as given and are not compared with SUS norms.
- **Open questions.** The two closing questions were not asked as such; the `useful` and `hard`
  columns hold what the participants said while answering the SUS (P1 also after it).
- **T4 value check.** The task asked to check the read values against the image before saving.
  No participant did so visibly; `completed` for T4 counts reading and saving, and the missing
  check is reported as a finding.
- **T5.** Two participants answered from the Norway application file instead of the checklist
  page; both lists show the same nine documents for the student profile, so the answer counts.
- **Consent and recordings.** Consent was given orally and recorded. The consent text said the
  recordings would be deleted by 15 January 2027 (the protocol says 13 December 2026; the earlier
  date is kept). The participants said their names at the start of the recordings; the names are
  not in the transcript, which stays local (`.ai/usability/`) and is not part of the repository.
- **P2 and the recording.** During the session P2 asked for the recording to be stopped, and it
  went on. The author asked P2 afterwards, on 10 December 2026; P2 agreed that the anonymised
  results may be used.

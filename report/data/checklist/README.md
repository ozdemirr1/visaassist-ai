# Generated checklist against a hand-compiled checklist, December 2026

Protocol: `docs/evaluation/checklist-and-assistant-protocol.md`.

- `hand-nl-employed.csv`, `hand-no-student.csv`: the documents a Turkish employed applicant for
  the Netherlands and a Turkish university student for Norway must submit (tourism), compiled by
  hand by the author on 10 December 2026 from the official pages only (NL checklist for Türkiye,
  NO checklist January 2025, EU list for Türkiye), without opening the requirement files or the
  application. Four rows were added by the scorer from the same official pages because the
  compiler had not recorded them (application form, passport and photo for the Netherlands; proof
  of means for Norway); their `remark` says so.
- `comparison.csv`: every hand-compiled item against the generated checklist (VisaAssist AI,
  requirement set `bdcda43b551e`) and the answers of two general chat assistants
  (`../assistants/`). `matched`: the item is there and how it is submitted agrees; `wrong`: a
  detail differs from the official page; `missing`: not there; `extra`: an item the official
  pages do not ask for.

## Result

| Profile | Items | VisaAssist AI | ChatGPT (free, signed out) | Claude (free plan) |
| --- | --- | --- | --- | --- |
| NL, employed | 12 | 11 matched, 1 wrong | 12 matched, 2 extra | 12 matched, 1 extra |
| NO, student | 9 | 9 matched | 9 matched | 9 matched |

Citations: VisaAssist AI quotes the passage for every item; Claude marks every item with its
source; ChatGPT links the right pages per section. No answer took a rule from the other
destination (such as a translation requirement for the Netherlands).

## Limits

The compiler also wrote the requirement files in October, so the hand-compiled lists are not
fully independent of the generated ones; four rows were completed by the scorer. Each assistant
was asked once, on one day; another day or model may answer differently.

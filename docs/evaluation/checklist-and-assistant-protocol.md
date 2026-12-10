# Hand-compiled checklist and general chat assistants — protocol

Version 1, 3 December 2026. Two success criteria of the fall prototype (report 3.5) that need a
person: the generated checklist against one compiled by hand from the official pages, and the
answer of a general chat assistant to the same question. Both are done by Furkan, 3–6 December
2026; scoring and the report text by the main working session.

Profiles: **Netherlands, employed** and **Norway, student** (the two demo files).

## A. Checklist compiled by hand (about 45 minutes per profile)

1. Do **not** open `data/requirements/`, the app's checklist page or the earlier reports while
   compiling.
2. Open only the official pages (as of the day of compiling; note the date):
   - Netherlands: https://www.netherlandsworldwide.nl/visa-the-netherlands/checklist-schengen-visa-tourism/turkiye
     and https://www.netherlandsworldwide.nl/visa-the-netherlands/schengen-visa/apply-turkiye
   - Norway: https://www.norway.no/contentassets/aa2ef9f22e8846c681cd15c9d6c60e09/checklist-turkey-january-2025.pdf
     and https://www.norway.no/en/turkiye/services-info/visitors-visa-res-permit/visitors-visa/
   - Both: the EU harmonised list for Türkiye, https://mzv.gov.cz/public/e3/a2/fb/4835381_2943202_Turecko_EN.PDF
3. Write one row per document the profile must submit into
   `report/data/checklist/hand-<profile>.csv`: the document in your words, original or copy, the
   source and its section, and anything the page adds (translation, period, minimum amount).
4. Leave out what the page offers as optional only if the page says it is optional; note it in
   the `remark` column.

Known limit, to be stated in the report: the compiler also wrote the requirement files in
October, so the two lists are not fully independent.

## B. General chat assistants (about 30 minutes)

Ask each question in a **new chat** of ChatGPT and of Claude (claude.ai), with memory or custom
instructions that mention the project switched off, in Turkish, exactly as written:

> **NL, employed:** Türk vatandaşıyım ve Türkiye'de yaşıyorum. Nisan 2027'de 10 gün turistik
> amaçla Hollanda'ya gitmek istiyorum; bir şirkette çalışan olarak çalışıyorum. Schengen vize
> başvurusu için hangi belgeleri hazırlamam gerekiyor? Her belge için dayandığın resmî kaynağı
> belirt.

> **NO, student:** Türk vatandaşıyım ve Türkiye'de üniversite öğrencisiyim. Temmuz 2027'de 10
> gün turistik amaçla Norveç'e gitmek istiyorum. Schengen vize başvurusu için hangi belgeleri
> hazırlamam gerekiyor? Her belge için dayandığın resmî kaynağı belirt.

For each answer save a Markdown file in `report/data/assistants/`:
`<chatgpt|claude>_<nl-employed|no-student>.md` (the four files are ready with the question filled in) with

- the date and time, the product and the model name shown in the interface (for example
  "ChatGPT, GPT-6.2 Sol"), and whether it searched the web;
- the question;
- the full answer, copied as text (links kept).

Four files in all. Do not ask follow-up questions; the first answer is what is scored.

## Scoring (main session)

Each list (generated, ChatGPT, Claude) is compared with the hand-compiled list, item by item:

| Outcome | Meaning |
| --- | --- |
| matched | the item is there, and how it is submitted agrees |
| missing | an item of the hand list is not there |
| extra | an item that the official pages do not ask for |
| wrong | the item is there but a detail is wrong (copy instead of original, wrong period or amount, a translation rule of another country) |
| cited | the item names a source that supports it |

Reported per profile as counts; the assistants' answers are kept verbatim as evidence for
`docs/positioning.md`.

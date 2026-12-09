# Usability check — protocol (fall prototype)

Version 2, 8 December 2026 (version 1 of 3 December had no recording). Sessions 8–11 December 2026; results go to report chapter 6 and the
CMPE 491 presentation. Success criterion (report 3.5): "an applicant of each pilot profile completes
the flow from profile to checklist, upload, field entry and findings".

## What is checked, and what is not

The check asks whether three people who did not build the system can do the main tasks without
help, and how they rate its ease of use (SUS). With three participants it finds the large problems;
it is not a statistical measure, and the report says so.

## Participants

- Three adults who did not take part in building VisaAssist AI; at least one who has applied for a
  Schengen visa before. Each is recorded only as P1, P2, P3 with one fact: Schengen visa applied
  for before (yes / no).
- Participants use the synthetic demo account and the SAMPLE documents, never their own
  documents. With their oral consent the session is recorded: the screen (which shows only the
  demo account) and the voices, no camera. The recordings stay on the facilitator's laptop, are
  never committed or sent anywhere, and are deleted once the results table is filled, by
  13 December 2026. The facilitator writes a transcript with names and other personal details
  removed; it is kept locally (`.ai/usability/`), not in the repository. Only the results table
  and the SUS answers are committed. A participant who declines the recording takes part with
  written notes only.
- Consent is asked orally with the text below, before the session starts.

> Bu, bitirme projem VisaAssist AI'ın kullanılabilirlik denemesi. Sistemi değil, tasarımı
> sınıyoruz; yanlış yapabileceğiniz bir şey yok. Sahte (SAMPLE işaretli) bir demo hesabı
> kullanacaksınız; kendi belgelerinizi yüklemeyeceksiniz. Not almak yerine ekranı ve sesleri
> kaydetmek istiyorum; kamera kaydı yok. Kayıt yalnızca benim bilgisayarımda kalır, kimseyle
> paylaşılmaz ve 13 Aralık'a kadar silinir; yazıya dökerken adınızı ve kişisel bilgileri
> çıkarırım, sizi P1 gibi bir kodla anarım. İstediğiniz an bırakabilir ya da kaydı durdurmamı
> isteyebilirsiniz. Yaklaşık 20 dakika sürer. Katılmayı ve kaydı kabul ediyor musunuz?

## Setup (before each session)

```bash
cd ~/visaassist-ai
docker compose --profile app up --build -d
docker compose exec api python -m app.demo.load --error E06 --error S04
```

- Browser: Chrome, normal window, http://localhost:8080, logged out, language Turkish.
- The demo password is written on the task card (DEMO_PASSWORD from `.env`).
- `OPENAI_API_KEY` set, so "Belgeden oku" works (a few cents per session).
- Timer ready; one results row per task (`report/data/usability/results.csv`).
- All sessions on the same laptop (the Docker setup listens only on 127.0.0.1); the phone layout
  was checked separately by the accessibility check of 28 November.

## Tasks (read aloud and handed over on a card, in Turkish)

Before the tasks: "Bir arkadaşınızın Hollanda'ya turistik vize başvurusunu hazırladığını
düşünün. Dosyası bu sistemde. Lütfen yaparken düşündüklerinizi sesli söyleyin."

| # | Task card (Turkish) | Done when |
| --- | --- | --- |
| T1 | `demo@visaassist.example` hesabıyla giriş yapın ve Hollanda başvurusunu açın. Başvurunun hangi adımda olduğunu ve randevuya kaç gün kaldığını söyleyin. | Says the step (Belgeler) and the days left |
| T2 | Bu başvuruda bir sorun var. Sorunu bulun ve ne olduğunu kendi cümlenizle anlatın. | Opens "Ön kontrol sonuçları" and explains that the name on the accommodation booking differs from the passport |
| T3 | Bu sorunun hangi resmî kurala dayandığını gösterin: kaynağın adını söyleyin ya da kaynağı açın. | Points to the cited source or opens it |
| T4 | Pasaport belgesinin bilgilerini, belgeyi okutarak doldurun; değerleri kontrol edip kaydedin. | Uses "Belgeden oku", checks at least one value against the image, saves |
| T5 | Norveç'e öğrenci olarak gidecek biri için hangi belgelerin gerektiğini bulun ve kaç belge gerektiğini söyleyin. | Finds the checklist (Belge listesi, Norveç, Öğrenci) and gives the number |

## Measures (per participant and task)

| Measure | How |
| --- | --- |
| Completed | yes / with help / no. "With help" = the facilitator had to give a hint; give a hint only after 2 minutes without progress or when asked twice |
| Time | seconds from reading the card to "done" (or giving up), from the recording |
| Errors | wrong path taken and noticed, wrong answer given |
| Remarks | what the participant said or where they hesitated, in their words |

After the tasks: the SUS questionnaire (below), then two open questions:

1. Sistemde en çok neyi faydalı buldunuz?
2. Sizi en çok ne zorladı ya da şaşırttı?

## SUS (System Usability Scale)

Ten statements, 1 = kesinlikle katılmıyorum … 5 = kesinlikle katılıyorum. Turkish wording is the
author's own translation of Brooke's (1996) items; a validated Turkish version exists and is not
claimed here, which the report states.

1. Bu sistemi sık sık kullanmak isteyeceğimi düşünüyorum.
2. Sistemi gereksiz yere karmaşık buldum.
3. Sistemin kullanımı kolaydı.
4. Bu sistemi kullanabilmek için teknik bilgisi olan birinin desteğine ihtiyaç duyacağımı düşünüyorum.
5. Sistemdeki işlevlerin birbiriyle iyi bütünleştiğini düşündüm.
6. Sistemde çok fazla tutarsızlık olduğunu düşündüm.
7. Çoğu insanın bu sistemi kullanmayı çok çabuk öğreneceğini düşünüyorum.
8. Sistemi kullanmayı çok zahmetli buldum.
9. Sistemi kullanırken kendimden emin hissettim.
10. Bu sistemi kullanmaya başlamadan önce pek çok şey öğrenmem gerekti.

Score: odd items (answer − 1), even items (5 − answer), sum × 2.5 → 0–100 per participant. The
report gives each participant's score and the mean, without a grade, and notes that 68 is the
commonly cited average of many SUS studies.

## Reporting

- Table per task: completed (3 / with help / not), median time, main problems seen.
- SUS per participant and mean.
- Problems found, each with how often it occurred and what will change; small fixes may be made
  before 13 December and are then named in the report as made after the check.

## As run

The sessions took place on 8–10 December 2026. They departed from this protocol in several ways
(hints given more readily, audio only because the screen recording failed, SUS answered aloud,
consent text naming 15 January 2027 as the deletion date); `report/data/usability/README.md` lists
them and how each was scored.

# Talent acquisition in India: what 75 live postings actually ask for

I read 75 live talent acquisition, talent management and people-operations postings in full and coded every one of them, to answer two questions. What does an entry-level recruiting job in India actually ask for, and what do the postings themselves get wrong?

**In this repository**
- `talent-acquisition-market-study.pdf` — the study: method, requirement frequencies, the screening scorecard, the job-ad audit and the Boolean library
- `ta-postings-dataset-75-postings.xlsx` — one row per posting with every coded field and the source URL, plus the requirement-frequency table and a blank scorecard

## The problem

Job seekers are told to fill a CV with keywords, and recruiters are told to read for evidence. Neither side has a clear picture of what the other is doing. Two things were worth measuring: which requirements genuinely recur across entry-level talent acquisition postings, and how much information the postings themselves give a candidate before they apply.

## What I did

- Collected 75 live postings from public sources: Indian job boards (Naukri, foundit, Internshala, Apna, Built In, Shine, MNJ) and company career pages and applicant tracking boards (Greenhouse, Workable, Lever, Zoho Recruit, BambooHR).
- Removed duplicate copies of the same posting by comparing body text, so each row is one distinct role.
- Read every posting in full and coded it against a 50-term dictionary in six groups: sourcing; screening and assessment; coordination and candidate experience; talent operations; stakeholder and employer brand; data and metrics. A term counts once per posting, however often it appears.
- Coded stated experience bands, whether a salary figure is published, whether freshers are explicitly welcome, whether an equal-opportunity statement appears, whether any response timeline is promised, and the length of the posting.
- Turned the frequency table into a seven-criterion screening scorecard weighted to 100, and wrote four Boolean search strings for the titles that recur in the corpus.

## What I found

The requirements that recur most are not the ones the industry talks about most:

| Requirement | Postings | % of 75 |
| --- | --- | --- |
| Excel / Google Sheets | 53 | 71% |
| Job descriptions | 50 | 67% |
| Communication skills | 46 | 61% |
| Interview scheduling | 43 | 57% |
| Sourcing | 42 | 56% |
| Stakeholder management | 40 | 53% |
| Hiring manager partnering | 40 | 53% |
| LinkedIn | 37 | 49% |

- **10 of 75 postings publish a salary (13%).** The other 65 say nothing or "Not disclosed", which in practice means the candidate finds out after three rounds.
- **0 of 75 state any response timeline.** Not one gives a date, a window, or a "we will contact only shortlisted candidates" line.
- **24 of the 60 postings that state experience ask for two years or more,** and 15 of those carry an associate, executive or coordinator title. A role titled associate that wants three years is a role that will stay open.
- **19 of 75 (25%) explicitly welcome freshers.** The rest leave it to the experience line.
- **10 of 75 (13%) carry an equal-opportunity statement.**
- Median posting length is 650 words with a median of 7 requirement bullets. The longest ran to 51 bullets, which reads as a wish list rather than a job.

And the craft words are almost absent from the postings themselves: Boolean search appears in 0 of 75, structured interviews in 2 (3%), scorecards in 4 (5%), SQL in 0. Named systems are thin too, with Workday at 9 (12%), Greenhouse at 3 (4%) and Zoho Recruit at 3 (4%), against "ATS" as a general term at 36%. Postings are written by hiring managers, not by sourcers, so they name the outcome rather than the method.

## What I built from it

A screening scorecard weighted to the frequency table: sourcing and pipeline building 20, screening judgement 15, interview coordination 15, candidate experience 15, tracker and ATS hygiene 15, stakeholder management 10, data and reporting 10. Each criterion is scored 1 to 5 with a written description of what a 4 or 5 looks like against a 1 or 2. Cut score 60 to shortlist, 75 to fast-track. Score a CV before the first call and the same candidate after it, and the two numbers are comparable.

Four Boolean strings for the four titles that recur, written for LinkedIn search and Naukri's keyword box.

## Limitations

Public postings only, no recruiter interviews, and a posting is a wish list rather than a hiring bar. Coding is keyword-based, so a term may sit in a "nice to have" line. Seventy-five postings describe this corpus, not the whole market.

## How to reuse it

The dataset is plain rows: filter by group, recode a term, or add postings. The scorecard is a blank sheet in the workbook, ready to fill for any candidate. The Boolean strings can be pasted straight into a search box.

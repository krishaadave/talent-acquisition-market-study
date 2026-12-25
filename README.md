# Talent acquisition in India: what 75 live postings actually ask for

<p>![status](https://img.shields.io/badge/status-complete-0E2A38) ![corpus](https://img.shields.io/badge/corpus-75%20live%20postings-B4552F) ![artefact](https://img.shields.io/badge/artefact-PDF%20%2B%20dataset-0E2A38)</p>

> ## 10 of 75 postings publish a salary. 0 of 75 promise a reply.
>
> A hand-coded study of 75 live talent acquisition postings, a draft screening rubric weighted to what employers actually ask for, and an audit of what the postings themselves leave out.

> **Data: real and public.** 75 live job postings collected on 25 December 2026 from public job boards and company career pages. Every posting's URL is a column in the dataset, so any row can be checked. Nothing here is simulated.

![What 75 live postings ask for](market-requirements.png)

## The problem

Job seekers are told to fill a CV with keywords, and recruiters are told to read for evidence. Neither side has a clear picture of what the other is doing. Two things were worth measuring: which requirements genuinely recur across entry-level talent acquisition postings, and how much information the postings give a candidate before they apply.

## What I did

- Collected 75 live postings from Indian job boards (Naukri, foundit, Internshala, Apna, Built In, Shine, MNJ) and company career pages and applicant tracking boards (Greenhouse, Workable, Lever, Zoho Recruit, BambooHR).
- Removed duplicate copies of the same posting by comparing body text, so each row is one distinct role.
- Read every posting in full and coded it against a 50-term dictionary in six groups. A term counts once per posting, however often it appears.
- Coded stated experience, whether a salary is published, whether freshers are welcome, equal-opportunity statements, response promises, word counts and bullet counts.
- Turned the frequency table into a seven-criterion draft rubric weighted to 100, and wrote four Boolean strings for the titles that recur.
- Every row is in the dataset with its source URL, so any count in this README can be checked; inclusion and de-duplication rules are written into the study.

## Results

| Requirement | Postings | % of 75 |
| --- | --- | --- |
| Excel / Google Sheets | 53 | 71% |
| Job descriptions | 50 | 67% |
| Communication skills | 46 | 61% |
| Interview scheduling | 43 | 57% |
| Sourcing | 42 | 56% |
| Stakeholder management | 40 | 53% |

| What the postings leave out | Count |
| --- | --- |
| Publish a salary | 10 of 75 (13%) |
| State any response timeline | **0 of 75** |
| Explicitly welcome freshers | 19 of 75 (25%) |
| Carry an equal-opportunity statement | 10 of 75 (13%) |
| Ask for 2+ years where experience is stated | 24 of 60 |

The craft words are almost absent from the postings themselves: Boolean search 0 of 75, structured interviews 2 (3%), scorecards 4 (5%), SQL 0.

## How it works

```mermaid
flowchart LR
  A[75 live postings] --> B[De-duplicate]
  B --> C[Code 50 terms]
  C --> D[Frequency table]
  C --> E[Job-ad audit]
  D --> F[Scorecard /100]
  D --> G[4 Boolean strings]
  E --> H[Rewrite standard]
classDef data fill:#0B1F2A,color:#FFFFFF,stroke:none
classDef proc fill:#1B9AAA,color:#FFFFFF,stroke:none
classDef out fill:#FF4D2E,color:#FFFFFF,stroke:none
classDef alt fill:#7B2FF7,color:#FFFFFF,stroke:none
class A data
class B,C proc
class D,E,F,G,H out
```

## What's in the repo

| File | What it is |
| --- | --- |
| `talent-acquisition-market-study.pdf` | The study: method, frequencies, scorecard, job-ad audit, Boolean library |
| `ta-postings-dataset-75-postings.xlsx` | One row per posting with every coded field and the source URL, plus the frequency table and a blank scorecard |
| `market-requirements.png` | The requirement frequency chart |

## Limitations

Public postings only, no recruiter interviews, and a posting is a wish list rather than a hiring bar. Coding is keyword-based, so a term may sit in a "nice to have" line. Seventy-five postings describe this corpus, not the whole market.

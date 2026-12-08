# Kisima AI

**A school-owned, solar-powered well of knowledge: offline lesson plans, notes and exams for teachers, and summaries and self-tests for pupils, all drawn from approved textbooks.**

*Kisima* is Swahili for "well".

> **Status: design stage. There is no public release yet.**
>
> - **First milestone:** an offline demo in which a laptop acts as the school box and a phone with no internet requests a lesson plan from one textbook unit. Target date: 12 December 2026. This page will be updated with the result, including what failed.
> - **Pilot:** planned from June 2027 with Give Education a Priority Organization (GEPO) as implementing partner at Tonj, South Sudan, subject to funding and agreement with each school committee.

## The problem

- **Few learning materials.** In May 2024 the Minister of General Education reported three learners per textbook in core subjects. Even so, in some schools pupils still write on the ground and learn only what the teacher puts on the board.
- **Teachers without training.** 36% of teachers (17,720) have no teaching qualification, and 70% are not on the government payroll (2023 education census).
- **Crowded classes.** There are about 111 pupils per primary classroom against a standard of 51, and 11,842 primary classrooms meet "under tree" (2023 education census).
- **No internet.** 13.2% of people use the internet (DataReportal, Digital 2026), so cloud-based AI is out of reach for most schools.

## What Kisima AI does

| User | What they get | Safeguard |
|---|---|---|
| **Teachers** | They enter a class, subject and topic. They receive a briefing, a step-by-step lesson plan with timings, board notes sized for copying, practice questions with a marking guide, and exam papers with marking schemes. | A teacher approves everything before pupils see it. Every point cites a textbook page. If the book does not cover a question, the box says so instead of guessing. |
| **Pupils with a phone** | They join the school's Wi-Fi, revise a unit at a time, ask the book questions and self-test, with the answer and page shown. | Answers come only from the approved books. |
| **Pupils without a phone** | They copy board notes, answer questions dictated by the teacher and share printed one-page notes and worksheets. | Printing is optional. Dictation and board notes need no paper. |
| **Head teachers** | They enter teachers, rooms, subjects and constraints, and receive a timetable and exam schedule. | A standard constraint solver, not AI, builds the schedule. Clashes are ruled out by construction, and the result can be explained and edited. |

## What makes it different

Kisima is infrastructure that a school owns, not a chatbot that a school rents. It combines three capabilities:

- **Locally hosted AI.** The core processing runs on the school's own computer, so the system works with no internet connection.
- **Curriculum-grounded answers.** The system retrieves passages from approved textbooks before it writes anything, and links each answer to its source page so that it can be checked.
- **Community ownership.** The school committee owns and oversees the computer. Local technicians are trained to maintain it, and a small central team reviews content and distributes updates.

## How it works

```mermaid
flowchart LR
    Hub["Kisima Hub (one)<br/>master library, content review, updates"]
    Box["School box (one per school)<br/>approved textbooks + AI, solar powered"]
    Phones["Teacher and pupil phones<br/>web browser, no app"]
    Print["Print partners<br/>notes, worksheets, exam papers"]
    Hub <-->|"small updates and health reports<br/>(internet, updates only)"| Box
    Phones -->|"school Wi-Fi, no internet"| Box
    Box -->|"ready-made files"| Print
```

A request is answered in five steps:

1. The teacher joins the box's Wi-Fi and opens a web page.
2. The teacher enters a class, subject and topic, or asks a question.
3. The box finds the matching pages in the approved textbooks.
4. The AI writes the answer from those pages only and shows the page numbers.
5. The result is saved on the box and shown on the phone. It can be downloaded or printed, and the next teacher who asks the same thing gets the approved version at once.

Daily use needs no internet. Updates are small text and index files, a few megabytes a term. The first choice is a SIM in the box that updates it automatically and reports its health to the hub. The fallback is a technician's phone that joins the box's Wi-Fi and syncs in one tap. Both depend on tests at the pilot schools.

## Design principles

1. **Ground every answer.** The AI first retrieves approved textbook pages, writes only from them and cites the page.
2. **Keep the teacher in charge.** Nothing reaches pupils without teacher approval.
3. **Work offline first.** Pupils need no app, no data plan and no device of their own.
4. **Give schools ownership.** Each school committee owns its box, and local technicians maintain it.
5. **Open by default.** Code, method, datasets, templates and results are published, including failures.
6. **Keep pupil data in the school.** Only box health reports and teacher-approved lesson plans are meant to reach the hub. Pupil questions stay on the box.

## Responsible AI and safeguarding

- Teachers approve all lesson plans, notes and exams before pupils see them. The pupil view answers only from the approved books and declines unrelated requests.
- Pupils need no accounts and give no personal details. Usage is counted in aggregate, without names.
- A written child safeguarding and data protection policy will be agreed with GEPO and the school committees before any pupil uses the system.
- School committees can switch off features or remove content on their own box.
- Models, tests and errors are published so that others can inspect them.

## Evaluation plan

The demo and the pilot will be judged on measured results, not claims.

- **Test set:** about 30 questions from one textbook unit, written or checked by teachers. The set includes questions the book does not cover, to test whether the box correctly says "not in the book".
- **Measures:** whether the answer is correct (teacher-marked); whether the cited page supports the answer; whether out-of-book questions are refused; seconds per answer on the target hardware; and power draw in watts.
- **Pass thresholds:** to be agreed with teachers before the test is run, and published with the results.
- **Pilot measures (12 months), in six areas:** teacher planning effort; teacher trust (plans approved, edited or rejected); answer accuracy; pupil engagement (aggregate counts, no names); reliability (uptime, response time and power); and whether local technicians and committees can run the boxes without outside help. The pilot does not measure learning gains.

| Date | Model | Hardware | Questions | Correct | Cited page supports answer | Out-of-book refused | Seconds per answer | Watts |
|---|---|---|---|---|---|---|---|---|
| Not yet run | | | | | | | | |

## Known limits

- A grounded AI can still be wrong. Error rates are unknown until the test above is run, and teacher review is required.
- Hardware choices (memory, graphics card, solar and battery size) are open until power and speed are measured.
- Permission to use national textbook content from the Ministry of General Education and Instruction has not been obtained. This repository will not contain copyrighted textbook content.
- Mobile coverage for automatic updates has not been checked at the pilot schools.
- The first year measures use, accuracy and reliability. It does not measure learning gains.
- Local-language support is an open question and is not planned for the first release.

## Roadmap

| When | Phase | What |
|---|---|---|
| Dec 2026 | Before the pilot | Public repository, test questions and offline demo |
| Jun–Aug 2027 | Phase 1: research and prototype | Research in 3 schools (target, to be confirmed with teachers); seek permission to use textbook content; build the hub and the first school box; test offline AI, Wi-Fi and solar |
| | **Gate** | Accuracy and power tests passed before boxes go to schools |
| Sep–Nov 2027 | Phase 2: installation and classroom testing | Install boxes in 3 schools; train teachers; add the exam builder and timetable solver; partners begin printing |
| Dec 2027–Feb 2028 | Phase 3: evaluation and local capacity | Teacher review and accuracy audit; train two local technicians; measure power use; test updates between hub and boxes; add a teacher-training institute pack |
| Mar–May 2028 | Phase 4: open release and transition | Publish results and the open pack; hand daily operation to school committees; plan expansion |

## Sustainability

Each school committee oversees its own box, and two local technicians are trained during the pilot to maintain the boxes. The pilot will record the actual yearly running cost per school (batteries, repairs, hub operation, updates and printing) and publish it, so that partners can plan funding. Teachers and pupils are not charged to use the system.

## Repository layout (planned)

| Path | Contents | Status |
|---|---|---|
| `README.md` | This page | Draft |
| `docs/concept-note.md` | Full concept note: problem, design, pilot, results framework, risks and budget outline | Planned |
| `docs/design-brief.md` | Problem, evidence, system design, hardware list | Planned |
| `docs/evaluation-plan.md` | Test method and results log | Planned |
| `eval/questions.csv` | Test questions with expected answers and pages | Planned |
| `demo/` | Offline demo code and run instructions | In development |
| `hardware/` | Box and solar specification, maintenance guide | Planned |

## Licence

Proposed: code under Apache-2.0, and documentation, test questions and lesson templates under CC BY 4.0. A `LICENSE` file will be added with the first release.

## Get involved

Help is most useful from three groups:

- **Teachers and education officers:** review test questions and lesson-plan formats, and tell us what is missing.
- **Holders of openly licensed textbooks or teaching materials:** point us to content we can use and publish.
- **Engineers who work with low-power hardware or offline AI:** review the hardware and model choices and measure power draw.

Please open an issue or write to [contact email].

## About

Kisima AI is built by Jeremiah Madhol Ater, Co-Founder and Technical Director of Give Education a Priority Organization (GEPO), a South Sudanese NGO working in education, water, humanitarian relief, livelihoods and child protection since 2022 ([GEPO website](GEPO_WEBSITE_URL)). GEPO has distributed about 15,000 books across 35 schools, and its water work includes seven handpumps. GEPO is the planned implementing partner for the pilot. Jeremiah holds a Computer Science degree from African Leadership University and is completing a Master's in Technology and Global Affairs at Sciences Po, both as a Mastercard Foundation Scholar. [LinkedIn](https://www.linkedin.com/in/jeremiah-madhol-ater/).

The name comes from the idea of a well: a shared source that a community builds, owns and keeps in working order.

## Sources

- [2023 National Education Census, basic summary report](https://mogei.gov.ss/super/assets/documents/resources/2023%20Nat-Education%20Census%20Basic%20Summary%20Report_Final.pdf), Ministry of General Education and Instruction
- [Save the Children South Sudan](https://southsudan.savethechildren.net/node/160): textbook ratio reported by the Minister, May 2024
- [Radio Tamazuj, Uror schoolchildren grappling with basics](https://www.radiotamazuj.org/en/news/article/feature-uror-schoolchildren-grappling-with-basics)
- [UNMISS, 2020](https://unmiss.unmissions.org/node/22308)
- [DataReportal, Digital 2026: South Sudan](https://datareportal.com/reports/digital-2026-south-sudan)

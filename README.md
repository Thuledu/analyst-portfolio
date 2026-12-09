# Analyst Portfolio: Thuledu Tshabalala

A one-page portfolio website showing how I approach **business and systems analysis and design**. I built it for analysis and design roles in road traffic information systems.

**View it live:** https://thuledu.github.io/analyst-portfolio/

## What's inside

The site is built around a **practice case study**: how could renewing a South African driving licence card take one visit instead of two?

| Section | What it shows |
|---|---|
| Role fit | Each job responsibility, matched to my work experience and to evidence on the page |
| Process model | An interactive as-is and to-be swimlane diagram (BPMN style), with numbered pain points |
| Requirements | An excerpt from a business requirements specification (BRSD): functional and non-functional requirements, MoSCoW priorities and acceptance criteria |
| Data design | An entity relationship diagram (ERD), database rules and the application status flow |
| Form redesign | A clickable phone mock-up of a simpler, pre-filled online form |
| SOP | A draft standard operating procedure for counter officers, with an exception path |
| Testing | Test cases linked to the requirements, including cases that should fail |
| How I work | How I work in an Agile team, how I'd prepare for a design session, and my first 90 days |
| About me | Experience, education, skills and certifications |

Every requirement links back to a pain point (P1–P5) and forward to a test case (TC-01 to TC-06). This is called traceability.

## About the case study

This is a self-directed learning project. It's based only on public information about the NaTIS online booking route and the renewal process at Driving Licence Testing Centres (DLTCs). It isn't linked to or endorsed by any agency. The pain points are my assumptions, and on a real project I'd check them with applicants and officers first. The sample applicant and address in the form mock-up are made up.

## How it's built

- One file, `index.html`, with plain HTML, CSS and JavaScript. No frameworks and no build step.
- The diagrams are drawn as SVG by JavaScript.
- The table rows live in plain lists in the script (`fitRows`, `requirements`, `testCases`), so you can change the wording without touching the drawing code.
- The code has comments throughout to explain each section.
- It works on phones: wide diagrams scroll sideways, and tables turn into cards.

## Run it locally

Download or clone the repository, then open `index.html` in any web browser.

```bash
git clone https://github.com/Thuledu/analyst-portfolio.git
```

## Contact

- Email: thuli.tshabalala98@gmail.com
- GitHub: [github.com/Thuledu](https://github.com/Thuledu)

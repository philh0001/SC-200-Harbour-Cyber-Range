# Harbour Cyber Range (SC-200 study)

Harbour Cyber Range is a set of practice labs for security investigation with Microsoft tools. I started it for my own learning and use it as hands-on practice for my SC-200 study. It is still in progress. This page explains what the range is, how it was built and what my part in it was.

- **Author:** Philip Hope
- **Context:** Personal learning project. It is not workplace or production work.
- **Certification:** SC-200 (Microsoft Security Operations Analyst) study in progress. I do not hold the certification yet.
- **Status:** In progress. The repository was started in December 2026.
- **How it was made:** I set the priorities and play-tested the investigation days. AI coding agents wrote the code. There is more on this under "How it was built".
- **Data:** All data in the labs is synthetic. There is no real tenant data, no real accounts and no credentials.

The code is in a private repository, which also holds the answers to the labs. This page shows the range through screenshots instead.

## What it is

Each lab gives you a ticket or an incident and a set of logs. You have to find the evidence, say what it proves and say what is still unknown. The labs are about telling an IT fault from a security incident, and noticing when the logs cannot answer the question.

There are four parts so far.

| Part | What you do | Where it runs |
|---|---|---|
| Investigation days 1 and 2 | Investigate a break-in at a fictional university by writing KQL against sign-in and audit logs | Azure Data Explorer, with a companion page beside it |
| Evidence Explorer | Work a storage access ticket, pin the log rows that support each claim and write a handover | In the browser, simulated |
| Five Azure practice labs | Fix a storage, network, access, backup or monitoring ticket and prove the fix | In the browser, simulated |
| Results Day incident room | Run an incident where the portal looks healthy but applicants cannot accept their offers | In the browser, simulated |

## Investigation days

Day 1 is called "Who's knocking?". A member of staff at the fictional Wrenmoor University reports a sign-in they do not remember. You load a synthetic `SigninLogs` table of 1,045 rows into your own free Azure Data Explorer cluster and work through six tasks by writing KQL.

Day 2, "What did they break?", carries on with `AuditLogs` and its nested fields. It has four tasks and no starter queries, so you write each query yourself.

A companion page sits beside Azure Data Explorer. It gives the story, the task and some optional teaching with a Microsoft Learn reference. Hints come in three steps and there is no penalty for using them. The page checks the answer you type in. It does not see your queries and does not send data anywhere.

<p>
  <img src="Screenshots/01-day1-sign-in-investigation-task.png" alt="Day 1 companion page showing the first task, optional teaching and two answer boxes" width="49%">
  <img src="Screenshots/02-day2-audit-log-task.png" alt="Day 2 companion page showing the first audit log task and optional teaching" width="49%">
</p>

*Screenshots 01 and 02: the first task of Day 1 (left) and Day 2 (right) in the companion page, with the optional teaching open.*

## Evidence Explorer

This was the first lab. A ticket says a teaching page opens but one coursework file is denied. Log rows arrive over simulated time, and you can step forward or rewind. You query two tables, `StorageBlobLogs` and `W3CIISLog`, with a small subset of KQL (`where`, `project` and `take`). Then you pin the rows that support each claim and write a handover. The feedback compares what you claimed with the rows you cited.

The lab also has a small example of how a scheduled alert rule decides whether to fire.

![Evidence Explorer with a KQL query, one matching row and one pinned row](Screenshots/03-evidence-explorer-kql-and-pinned-evidence.png)

*Screenshot 03: Evidence Explorer after stepping the replay to minute 5 and running the built-in example query. One row is pinned as evidence.*

## Azure practice labs

These are five Azure administration tickets in a browser simulation. Nothing connects to Azure.

| Lab | Ticket |
|---|---|
| STOR-01 | A finance archive can be read from the internet without signing in. Remove the anonymous access, restrict network access and give an auditor a read-only link that expires. |
| NET-01 | A timetable feed is down. Let one worker through the subnet and network interface security groups on TCP 443, and keep a training VM blocked. |
| IAM-01 | A reporting job was left with broad access. Replace it so the job can only list and read one container, then run the access checks again. |
| BAK-01 | Copy the approved version of an export to a rehearsal location, compare the SHA-256 digest and check that nothing else changed. |
| MON-01 | Storage logs are missing. Compare what the client saw, what the setting says and what the workspace received. |

![Lab catalogue listing the five practice labs](Screenshots/04-azure-practice-lab-catalogue.png)

*Screenshot 04: the lab catalogue.*

![Simulated terminal showing an az storage account show command and its output](Screenshots/05-stor-01-simulated-azure-cli.png)

*Screenshot 05: STOR-01. The terminal accepts a small set of Azure CLI commands and returns simulated output.*

![Six access checks for a managed identity, each with a receipt](Screenshots/06-iam-01-worker-access-checks.png)

*Screenshot 06: IAM-01 at the start of the ticket. Each access check returns a receipt that says whether it was allowed and why.*

## Results Day incident room

This part is a longer incident. It is Results Day at the same fictional university. The portal is up but applicants cannot accept their offers. You read the reports, run simulated checks from different places and decide what to change. At the end you write a handover that says what is confirmed and what is not.

![Incident room with the current task, evidence records, incident feed and actions](Screenshots/07-blackout-results-day-incident-room.png)

*Screenshot 07: the incident room at the start of the first episode.*

## How it was built

The code, the lab text and the tests were written by AI coding agents, OpenAI Codex and Claude Code. My part was:

- setting the priorities. The first was to use real tools, so the labs use Microsoft's table names, columns and query language;
- choosing the sources, which are Microsoft Learn for the facts and John Savill's videos for how to explain them;
- deciding how the days should teach, with short optional teaching before each task and no trick questions;
- running Day 1 in my own free Azure Data Explorer cluster, including the checks that confirm the answer key matches the data, and reporting what was wrong or unclear;
- playing Day 2 and asking for it to be reworked, because the questions were too similar and the starter queries gave away too much.

The agents work to written rules. The data must be synthetic. They do not sign in to anything or handle credentials. They may not change an expected answer to make a test pass.

Separate AI sessions also check the days. One checks the facts against Microsoft Learn. Another tries a day without the answer key, to see whether a learner could finish it.

A few technical details:

- It is plain HTML, CSS and JavaScript, run with Node.js. It uses no third-party packages.
- It runs on my own PC at a local address. It is not hosted anywhere.
- The Day 1 data is generated by a script, so it is the same every time. Two separate scripts check the answers against the data.
- There are automated tests for the labs, and a GitHub Actions workflow to run them.

## What I have practised so far

- I have worked through the six Day 1 tasks in my own Azure Data Explorer cluster. The day covers exploring a table with `getschema` and `take`, then using `distinct`, `count`, `where` and `summarize` on sign-in data to find a password spray and the sign-in that succeeded.
- I have played earlier versions of Day 2, which uses audit logs. That day is still being revised.

## Status and limits

- Days 1 and 2 can be played. They are still being revised, and more days are planned but not written.
- The range supports my SC-200 study but it does not cover the exam. SC-200 is mostly about Microsoft Defender XDR and Microsoft Sentinel, and the range uses neither.
- The investigation days use Azure Data Explorer with synthetic tables, so they practise KQL and investigation and not Sentinel itself.
- The simulated labs are based on Microsoft's documentation, but they are simplified. Passing one is not the same as doing the task in a real tenant.
- The five simulated labs have automated tests, but a full manual test on Windows has not been run yet.

## Publication note

This page and its screenshots were prepared with Claude Code, from the range running on my own PC and from the project's records. The screenshots show synthetic data only. The answer keys, the hints and the details of my Azure Data Explorer cluster are left out.

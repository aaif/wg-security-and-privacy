# How each AAIF working group works

*Draft by Francesco Marinoni Moretto, read on 2026-11-30. It is my own reading, open for correction; it is not a position of AAIF or of any WG. Public sources only: the TC repository, the eight WG and workstream repositories on github.com/aaif and their public issues and pull requests. No LFX recordings or summaries were used.*

## 1. What every group shares

The TC sets one frame for all groups. The **Working Group Lifecycle Policy** (revision 2, effective 2026-10-02) and the **Monthly Reporting** process (effective 2026-06-01) are the governance; charters do not add their own.

- **Stages:** Sandbox (6 weeks to agree a charter), Active (12-month charter, renewed each year), Concluded. TC decisions pass by lazy consensus on GitHub after 7 days without objection.
- **An Active WG must** meet at least monthly in the open, publish notes, file a monthly report and keep its charter and README (chairs, times, links) current.
- **Chairs:** two, from different member organizations (Platinum, Gold or Silver). The WG READMEs give current terms as running to 2027-01-31.
- **Workstreams:** created and closed by the chairs without TC approval, each with a named lead, goal and target date. Work spanning several WGs has one home WG.
- **Outside bodies:** without TC approval a WG must not state an official AAIF position, enter a formal liaison or commit resources.
- **Monthly report:** a PR adding reporting/YYYY-MM-report.md, titled [Report] YYYY-MM, label monthly-report, due on the last business day of the month. The TC reviews on the PR for 7 days, then the chair merges.
- **Health:** monthly status green, amber or red. A lifecycle review starts after two red months, three amber months, three missed reports, 60 days without a meeting or 30 days without an active chair.

The tooling is also common: an LFX Zoom series, a Google Doc of running notes linked from the README, a public list on lists.aaif.io, a channel on the AAIF Discord and a GitHub repository. What differs is where each group lets the work actually live.

## 2. The groups side by side

| Group | Chairs | Meets (UTC) | Where the work lives | How a contribution enters | How it is decided | Repo activity |
|---|---|---|---|---|---|---|
| Accuracy & Reliability | Jordan Augé (Cisco), Casper Nielsen (Diagrid) | Tuesday 17:00, every two weeks | Running notes doc; deliverables as PRs (D1 terminology, D2 survey, D2 gap analysis folder) | PR on a deliverable, then a review cycle with a feedback deadline | Consensus, chair-led; formal vote as fallback | 1 issue, 15 PRs (6 open) |
| Agentic Commerce | Ilya Grigorik (Shopify), Rahul Bansal (OpenAI) | Wednesday 17:00, every two weeks | Running notes doc; meetings are deep dives with invited presenters (x402 and disputes; OnX planned) | "Input for Deliverable 1 (Capability Map)" PRs (#6, #10) and issues (#5, #8) | Rough consensus in issues and notes; deliverables need maintainer approval and chair sign-off | 2 issues, 6 PRs (3 open) |
| Governance, Risk & Regulatory | Deborah Eng (JPMorgan Chase), Sriram Natarajan (Google), as named in the September report | Thursday 18:00, every two weeks | Google Doc as primary space (agreed 2026-03-05); repo holds charter, reports and two early notes | Through the doc and the meeting; a few issues (#9 to #11) | General membership consensus on the final deliverable | 3 issues, 11 PRs; charter update in PR #14 |
| Identity & Trust | Grant Miller (IBM), Alper Dedeoğlu (SAP SE) | Every Thursday, alternating 14:30 and 17:00 | Three breakouts in Google Docs (Use Cases, Reference Architecture, Taxonomy coordination); ONBOARDING.md and AGENDA.md in the repo | A PR to AGENDA.md asking for a talk slot, answered by the chairs in the PR, or an issue; stable proposals move into the repo | Rough consensus in issues and notes | 16 issues (10 since 2026-10-15), 13 PRs |
| Observability & Traceability | Pavan Sudheendra (Cisco), Matthew Lee (Datadog) | Wednesday 18:00, every two weeks | GitHub issues as source of truth (WORKING-METHODS.md); minutes in the repo; Google Docs only for early drafting | Work-item issue template (outcome, owner, status, next step), then a focused PR | Rough consensus; decisions recorded in the issue (Decision, Context, Alternatives, Follow-up). Review windows: 2 business days for minutes, 1 week for living documents, 2 weeks for normative text | 28 issues, 47 PRs (12 open), 15 PR authors. Monthly metrics opened as an issue by a workflow. LIAISONS.md roster |
| Security & Privacy | Alex Frazer (Runlayer), Junjie Bu (Google) | Tuesday 18:00 every two weeks, plus an APAC session on the other week (Tuesday 02:00) | Workstream folders (threat modeling, best practices, design patterns, review checklist, taxonomy); drafts in deliverables/; notes in the repo with a summary index | PR to a workstream or deliverable; larger review points become issues | Rough consensus; fallback vote, quorum 51%, simple majority of active members | 18 issues, 33 PRs, 15 PR authors |
| Workflows & Process Integration | Yaron Schneider (Diagrid), Adam Seligman (Workato) | Thursday 16:00, every two weeks | Three workstreams (Reference Architectures, Critical Use Cases, Taxonomy) with templates and a CONTRIBUTING guide | PR using the pattern, architecture or decision template; use cases need public, verifiable production evidence | Artifacts voted at the plenary: supermajority with no unresolved objections | 9 issues, 52 PRs (35 merged), 15 PR authors |
| Taxonomy & Landscape (workstream) | Junjie Bu (Google), Gala Malbasic (Bloomberg) | Monday 16:30, weekly | Candidate spreadsheet as intake and decision log; definitions as PRs in a SKOS-lite schema | Mainly through each WG's Domain Editor (Commerce: Leonardo Galesky) | Weekly vote KEEP, CULL or DEBATE; a definition PR merges with two Domain Editor approvals from different WGs; any delegate can veto. Landscape PRs are closed for now | 36 issues, 74 PRs (15 open, 47 merged), 20 PR authors; the most active repository |

*Counts read through the GitHub API on 2026-11-30, all states. Times are converted to UTC from the times in each README, for the current season.*

## 3. Three ways of working

**Repository first.** Observability & Traceability, Workflows, Security & Privacy and the Taxonomy workstream run the work in GitHub. Status lives in issues, artifacts in PRs, rules are written down (review windows, templates, merge rules). A newcomer can find what is open and who owns it without attending a meeting.

**Document and meeting first.** Agentic Commerce, Governance, Risk & Regulatory and Accuracy & Reliability keep most of the substance in the running notes and the meetings. The repository holds the charter and the monthly reports, plus a few input PRs. Following them means following the calls.

**Hybrid.** Identity & Trust drafts in Google Docs by breakout, but takes requests for talks as pull requests to AGENDA.md and keeps an onboarding guide in the repo, and has started to receive topic issues.

Across all of them, terms go one way: raised in the WG, carried by its Domain Editor to the Taxonomy workstream, voted, then defined by the owning WG in a PR.

## 4. Practices one group could borrow from another

- **Liaison roster.** Observability & Traceability keeps a public roster of the groups it coordinates with, with an "inbound asks" section for requests from other groups (LIAISONS.md).
- **Status in the issue.** The same group's work-item template (outcome, owner, status, next step) lets someone who missed a meeting see where an item stands.
- **Presentation queue.** Identity & Trust takes requests for talks as pull requests to AGENDA.md, so an outside contributor can ask for a slot, and the chairs answer in the pull request.
- **Contribution templates and evidence rules.** Workflows gives templates for patterns and architectures, and an evidence standard for use cases.
- **Proposed groups.** Three proposals are open: Agent Context and Memory (#5), Attestation & Evidence (#6), Routers and Gateways (#7).

## 5. What this means for commerce work across groups

Where a commerce question can be raised, by group:

- Observability & Traceability, Workflows, Security & Privacy: an issue or a PR on the relevant workstream, following their template.
- Identity & Trust: an issue, or a PR to AGENDA.md asking for a talk slot.
- Agentic Commerce, Governance, Risk & Regulatory, Accuracy & Reliability: a slot in the meeting through the chairs, then an input PR or issue.
- Terms: through Leonardo Galesky to the Taxonomy workstream.

The companion note, "Where agentic commerce touches each AAIF group", takes this map group by group.

## Sources

- github.com/aaif/technical-committee: working-groups/lifecycle-policy.md, working-groups/reporting.md
- github.com/aaif/wg-accuracy-and-reliability, wg-agentic-commerce, wg-governance-risk-and-regulatory, wg-identity-and-trust, wg-observability-and-traceability, wg-security-and-privacy, wg-workflows-and-process-integration, ws-taxonomy-landscape: README, charter, process documents, latest merged reports, issues and pull requests
- github.com/aaif/working-group-proposals: open issues

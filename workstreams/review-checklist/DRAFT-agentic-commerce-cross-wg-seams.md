# Where agentic commerce touches each AAIF group

*Draft by Francesco Marinoni Moretto, read on 2026-11-30.*

This note is offered as possible input to the list of cross-WG seams that Alex Frazer is collecting for the chairs' meetings, starting with the kill switch and delegation (Security and Privacy minutes, 2026-11-10); the seams were raised at the chairs' meeting of 2026-11-23 and the discussion continues at the next one (Security and Privacy minutes, 2026-11-24).

For each group it gives three things:

- where a purchase made by an agent touches the group's work;
- what is already open in the group's public repository nearby;
- where Commerce input might be useful.

It lists offers of examples and scenarios, not requests to other groups.

**Status of this note.** It is my own reading, open for correction. It is not a position of AAIF, of the Agentic Commerce WG or of any other group. Repository items are cited by number and title as read through the GitHub API on 2026-11-30; their content was not reviewed, and any link drawn between an item and commerce is my reading. No LFX recordings or summaries were used. A companion note, "How each AAIF working group works", describes how each group takes in contributions.

## Four seams, plus one

The four seams come from the Agentic Standards Map:

- **S1 Discovery:** how an agent finds a merchant and the surfaces it offers (well-known files, agent and server cards, catalogs, DNS names).
- **S2 Product and seller identity:** which identifiers an agent can rely on, and how one checks that the business behind an endpoint is the one it claims to be.
- **S3 Agent identity and delegation:** which agent is buying, for whom, within which limits, and whether that authority still holds.
- **S4 Terms, authorisation and evidence:** what the buyer agreed to, and the record each party can show afterwards, refusals included.

The fifth is **stopping an agent**: who can stop an agent that is acting, and what happens to the authority it has already used. The 2026-11-10 minutes record the kill switch as an unowned cross-WG seam.

## Agentic Commerce

**Where commerce touches the work:** this is the home of the commerce questions, across all four seams.

**Open nearby:**

- Capability Map inputs: PR #6 (post-purchase, P1 to P7) and PR #10 (discovery and negotiation, product facts, price disclosure and quotes, DN1 to DN6).
- Issue #5: cross-boundary evidence and audit row.
- Issue #8: what a Capability Map score needs to know about the buyer's capacity and about who keeps which record for how long.

**Where input might help:** once the inputs are merged into a working draft, other groups could cite its rows. Issues #5 and #8 touch work in Observability and Traceability, Identity and Trust, and Governance; Commerce would welcome a contact in each.

## Identity and Trust

**Where commerce touches the work:** S3 touches this group directly. So does part of S2, since seller identity is also identity work, and the revocation side of stopping an agent.

**Open nearby:**

- #13: worked authority-at-dispatch and effect comparison.
- #18: disputed revocation across a delegation tree (test cases in PR #20).
- #21: proving when agent evidence existed (evidence bundles, agent cards, purchase mandates).
- #27: withdrawing trust when the top of an accountability chain or a root authority is found untrustworthy.
- #30: delegation evidence across hops.
- #5: evidence-strength labels, declared versus observed.
- #11: a link from a server card to a knowledge link set (S1).

**Where input might help:**

- An open question: does the identity of the business behind an endpoint (S2) fit the I&T use cases, or is it better kept in Commerce?
- Commerce can offer a use case on revocation as a merchant sees it: how a merchant learns, in time, that an agent's authority was withdrawn.

## Security and Privacy

**Where commerce touches the work:** the workload side of S3, the buyer data an agent passes on, and stopping an agent.

**Open nearby:**

- Seven scope-overlap reviews, open since 2026-08-03 (#12 to #18), with #15 for Agentic Commerce.
- Kill switch: issue #27 and PR #28; the kill switch pattern is already in the design patterns catalog.
- PR #45: control surfaces for agentic harnesses.
- #23: workload identity guidance.

**Where input might help:** as agreed on 2026-11-10, I submitted the Commerce requirements map as PR #50, which is open. If useful, it could be linked from #15.

## Observability and Traceability

**Where commerce touches the work:** the evidence side of S4. Given a disputed order, can buyer, merchant and payment network each produce a record of what happened, refusals included, and do the records match?

**Open nearby:**

- #37: Evidence Record Spec.
- #36: control-plane telemetry as an evidence source.
- #29: cross-boundary gap model.
- #44: connect calls, approvals and external effects.
- #54: retention, completeness and identifiers per jurisdiction and role.
- PR #67, merged on 2026-11-25: seams between OTel GenAI telemetry and signed action and evidence records.
- PR #75: the accountable principal.
- PR #76: identity attribution and async trace (#50).

**Where input might help:** Commerce issues #5 and #8 could be recorded as an inbound ask, as the liaison roster describes. Commerce can supply a disputed-purchase example for the trace model (#40).

## Governance, Risk and Regulatory

**Where commerce touches the work:** the legal side of S4. Legal duties at checkout map to protocol fields, and doing that once would spare each protocol from doing it alone. Retention of records and consent formats also touch this group.

**Open nearby:**

- #10: a definition for "AI agent bill of materials".
- PR #14: charter update with new tasks.
- The September report describes the Phase 2 gap analysis against 16 governance themes, and new workstreams including a legal context schema and agentic evidence collection.

**Where input might help:** if the themes or the planned legal context schema cover consumer-protection duties at checkout, Commerce can supply EU examples (order button, pre-contract information, withdrawal).

## Workflows and Process Integration

**Where commerce touches the work:** the approval moment of S4. An agent proposes a purchase, the buyer approves and a system executes it. That shape is close to the group's voted architecture, "Single-Agent Process with Human Approval".

**Open nearby:**

- #45: single agent human approval feedback.
- PR #54: workflow primitives for single-agent human approval.
- PR #42: hard-constraint human-in-the-loop pattern and autonomy graduation.
- #60: a "Boundary" dimension in the use-case schema.

**Where input might help:** Commerce can offer an agent purchase with buyer approval as a validation scenario, following the group's use-case validation guide and with public sources.

## Accuracy and Reliability

**Where commerce touches the work:** testing. The commerce view has one test question per step. For example: "Starting from the merchant's domain alone, can an agent find every surface the merchant declares, and do the declarations agree with each other?"

**Open nearby:**

- The gap analysis folder with a question-card template, merged in PR #16 on 2026-11-24; follow-up PRs #17 and #18 are open.
- #12: quality thresholds and conformance.
- PR #11: coverage claims.

**Where input might help:** Commerce can offer the five test questions as question cards, if the gap analysis folder is the right place. They are questions, not evaluation criteria.

## Taxonomy and Landscape (workstream)

**Where commerce touches the work:** shared words. S1 needs one set of names for card, catalog and registry. S3 and S4 rely on terms in open PRs: Capability (#93), Principal (#94), Agent self-disclosure (#95), Identity (#97). Issue #65 proposes splitting "Intended purpose" out of "Intent", which is close to how mandates are described.

**Status:** the Agentic Commerce terms were added in PR #60 (merged 2026-09-28), after the workstream kept 8 of 12 candidates on 2026-09-21.

**Where input might help:** a check that "Principal" and "Agent self-disclosure" read the same way from Identity and Trust and from Commerce.

## Across groups

- **Stopping an agent** touches Security and Privacy (kill switch), Identity and Trust (revocation), Workflows (bounded autonomy) and Commerce (what happens to a purchase already authorised). No group owns it as a cross-WG seam yet (S&P minutes, 2026-11-10). The same minutes record that I would add it to the Agentic Standards Map as a seam; the map carries it, unnumbered, from its version 1.6.
- **Proposed groups.** Attestation and Evidence (proposal #6) might relate to the evidence side of S4; Routers and Gateways (#7) to enforcement points; Agent Context and Memory (#5) to what an agent saw before buying.
- **AAIF projects.** MCP and A2A carry part of S1 (server cards, agent cards). The commerce view found no hosted project covering S2 or the evidence side of S4.

## Sources

- Commerce view: frmoretto.github.io/agentic-standards-views/commerce-needs-aaif.html (2026-11-16). It uses its own working frame of groups, not the AAIF structure; this note maps its questions onto the AAIF groups.
- Agentic Standards Map, seams note: frmoretto.github.io/agentic-standards-map/seams.html.
- Public repositories of github.com/aaif: the seven WG repositories, ws-taxonomy-landscape, working-group-proposals and technical-committee, read 2026-11-30.
- Security and Privacy WG minutes of 2026-11-10 and 2026-11-24, in the group's public repository.

*Disclosure: except PR #50, none of the AAIF issues or PRs cited here was opened by me. Outside AAIF I take part in some of the work the map cites (UCP, IETF AUDIT and vCon among others); see the map's disclosure page. In AAIF I am the Agentic Commerce WG's point of contact for the Security and Privacy review checklist.*

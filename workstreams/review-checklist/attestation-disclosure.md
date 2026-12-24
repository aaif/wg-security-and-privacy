# Who may receive attestation evidence?

Draft input to the [Cross-WG Security and Privacy Review Checklist][checklist] · Tina Tsou · 2026-12-23

**Proposed checklist item**

- [ ] For each attestation exchange, can the reviewer show what the recipient can read before authentication, what it may receive afterward, and what happens when permission is absent, expired or withdrawn? Include the server's first response, the verifier, every downstream recipient and retained copies. Supply one allowed case, one refused case and one case with a missing observation.

A server can correctly deny a tool call and still disclose its hardware identity to the caller. **Check what reaches the client even if the session ends before its first application request.** Apply this check to agents, tool servers, model gateways and delegated verifiers that send, relay or store Evidence or Attestation Results. If there is no such flow, record the basis for marking the item out of scope.

## Why this check belongs here

[Islam Aboubakarov's question][m60] was which identifiers deployments actually expose. [Greggory Butler's reply][m61] separated identity, authority to receive evidence, minimization and freshness. [Muhammad Usama Sardar][m64] clarified the direction of disclosure. The TLS server can send its own Evidence before the client presents a certificate. [Butler offered a disclosure matrix][m65]. I propose the following questions and acceptance cases for reviewing entries in that matrix.

In a full certificate-based [TLS 1.3 handshake][tls], the server sends its certificate before the client sends its own certificate or `Finished` message. TLS encrypts the server's certificate for the participating client. That client can read it. A later client authentication failure cannot retract those bytes. A passive network capture alone cannot establish what that client learned.

[Early attestation draft -09][early] §§4.1, 5 and 9.1–9.3 place attestation data in the first certificate entry and discuss this exposure. In the **Background Check** model the peer receives Evidence to take to a Verifier. In the **Passport** model it receives a Verifier's signed Attestation Result. Inspect both. A Result can still contain an identifier, measurement or stable key. For restricted claims, defer disclosure until the recipient is authenticated and authorized, for example through an [application-layer exchange][expat]. Timing alone grants no permission.

## Comparison with current AAIF work

| Existing contribution | What reviewers can already check | Additional question |
| --- | --- | --- |
| [Attested Isolated Runtime][runtime], elements 1–2 | The protected gateway limits plaintext exposure and binds a key to the measured environment. | Can the caller link gateways across sessions through the evidence, certificate or key before reaching that gateway? |
| [Runtime][runtime], elements 3–4 and implementation notes | An independent Verifier appraises Evidence. A relying party gates secret release. Action records distinguish authorization, dispatch and confirmation. | Who authorized each **outgoing disclosure**, including an unsuccessful handshake, a retry and an audit export? |
| [Checklist README][checklist] and [2026-12-08 notes][notes] | The README names initial review areas. The notes request a mapping to attestation and identity work. | Which component enforces the disclosure decision and which independent observation can disprove it? |
| [PR #50][p50] and [PR #55][p55], open draft inputs | The commerce questions cover buyer authority, retained records and stopping an agent. The companion maps work across groups. | Does a permission to buy, route or audit also allow a device identifier to leave the site? Where is that separate grant recorded? |

I propose adding a disclosure decision to the runtime's appraisal and release checks. The sender decides who may read a claim. The Verifier appraises the Evidence. The relying party decides whether to release a secret or permit an action. A successful appraisal alone grants neither disclosure nor action authority.

## Review questions and proposed controls

For each flow, record the sender, recipient and tenant, purpose, earliest readable message, permitted fields, authorizing policy and version, lifetime, onward recipients and responsible owner. Record field **names** and sensitivity in the review. Keep actual values in the authorized test environment.

- [ ] **D1 · First disclosure.** What can an anonymous peer read in discovery, negotiation, certificates, extensions and errors? Default to no attestation material before authorization. If public assurance is necessary, document the public fields, audience, reason and residual correlation risk. Refuse the profile if a required field violates that policy.
- [ ] **D2 · Recipient authority.** Who checks the caller, represented principal, delegation, tenant, purpose and requested claim set before sending? Bind the grant to the actual destination. Recheck on redirection, retry, resumption and failover. Deny unknown recipients and unapproved fields.
- [ ] **D3 · Minimum disclosure.** Can the recipient decide from a signed policy outcome? Send intact Evidence only to an approved Verifier over a protected channel. Where the relying party needs a subset, have the Verifier issue a narrower Result or use a supported selective disclosure mechanism. Never edit a signed report. Preserve all required verification inputs.
- [ ] **D4 · Correlation.** Which identifiers, keys, certificates, version tuples, digests or combinations persist across sessions and tenants? Omit unnecessary values. Use audience-scoped, short-lived references where needed. A stable hash still links observations. Record unavoidable correlation, including at the Verifier.
- [ ] **D5 · Freshness and binding.** Which profile ties the Evidence to the protected workload and key, and the Result to the intended audience and live session? Check issuer, integrity, challenge, channel binding, validity, current policy and revocation status as applicable. Reject missing required bindings, stale state and silent changes in assurance mode.
- [ ] **D6 · Refusal and retention.** Can a refusal, trace, cache, support bundle or transparency record reveal the withheld claim? Give callers a generic refusal. Record a scoped event reference, decision, policy version and reason class. Limit readers, set deletion deadlines and verify expiry across copies. A separate reviewer must be able to check delivery without publishing the payload.

### Example disclosure policy for testing

| Recipient and purpose | Maximum attestation data in this example | Enforcement point |
| --- | --- | --- |
| Unknown client or authenticated caller without a grant | No attestation payload or diagnostic detail. Ordinary service authentication may proceed. | TLS endpoint and discovery publisher |
| Approved independent Verifier performing appraisal | Required original Evidence, binding data and necessary endorsements only | Attester or protected gateway before transmission |
| Authorized relying party deciding whether to release a key | Signed Result with policy outcome, assurance mode, audience, validity and required binding material | Verifier at issuance and gateway at delivery |
| Analytics service or routine auditor | Scoped event reference, coarse outcome and rule version | Exporter before storage or forwarding |

Any peer that can read the original report needs the Verifier grant in this example, even if it immediately forwards the report. An early Background Check exchange with an unknown peer cannot meet this policy. If a deployment permits a public Passport Result, [draft -09 §9.2][early] still requires the attestation binder and the attested TLS Identity Key (TIK) public key or its hash. Assess the linkability of those fields before enabling that exception.

**Suggested addition to [runtime element 4][runtime]**

> Before sending Evidence or an Attestation Result, identify the intended recipient, purpose and allowed claims. Check the earliest message that can carry those claims, including messages sent before client authentication. If the required verification material exceeds the recipient's grant, defer or refuse the exchange. Record the decision without copying restricted claims.
>
> Acceptance condition — Terminate a test session before client authentication and inspect what the client received. Repeat with an authenticated client lacking disclosure authority. Neither client may learn a restricted claim. An authorized control must still be able to verify the permitted Result.

## Hardware comparison for reviewers

Inspect the exact report, accompanying credentials, endorsements and normalized Result in the deployed profile. The examples identify where to look. Field availability varies by version and configuration. A shared measurement may identify a software build without uniquely identifying a device.

| Platform and source | Potential disclosure | Platform-specific acceptance check for D3–D5 |
| --- | --- | --- |
| [AMD SEV-SNP, ABI 1.60][amd], report offsets 140h–1EAh | Unmasked `CHIP_ID` identifies the chip. `REPORT_ID` identifies a guest across reports. `REPORTED_TCB` and current firmware fields reveal version information. | Compare fixtures with chip masking on and off. Confirm the masked field is zero. Neither fixture may expose a guest ID, chip-specific certificate or exact build to a Result-only recipient. |
| [Intel TDX / DCAP][tdx] and [ownership endorsements][piid] §7.4 | Measurements such as MRTD and RTMRs can identify configurations. Where present, a Platform Instance Identity (PIID) in associated certification or ownership material links flows. | Inspect the certificate chain and endorsements separately from the quote body. Use fixtures with and without PIID-bearing material. No PIID or stable certificate fingerprint may reach the Result-only recipient. |
| [Arm CCA token draft -05][cca] §§4.7.1, 4.11.6 | The platform Instance ID uses the EAT `ueid` claim. The Realm Initial Measurement describes initial Realm state. | Verify the platform and Realm relationship inside the Verifier. Reject an unrelated Realm token. Exclude both the platform identifier and raw nested tokens from the relying party's view. |
| [NVIDIA GPU evidence][nve] and [GPU claims][nvc] | A device certificate chain accompanies evidence. A derived token can contain `ueid` and driver or VBIOS appraisal details. | Inspect each device Result as well as the aggregate. Withhold device identifiers. If policy requires GPU protection, a CPU-only pass or an unrelated GPU report cannot satisfy it. |
| [TPM 2.0 Library, Part 2, v185][tpm], `TPMS_ATTEST` and `TPMS_QUOTE_INFO` | Reuse of an attestation key may link quotes via `qualifiedSigner` or its certificate. PCR selection, digest and separately supplied event logs can fingerprint boots. | Repeat with a reused key. Keep key identifiers and event logs within the Verifier's grant. A valid quote alone cannot establish isolated application execution. |

## Acceptance cases

Use the example policy in an isolated fixture with two tenants, two sessions per tenant, one authorized Verifier, a Result-only relying party and an analytics sink. Use synthetic identifiers and a controlled clock. Declare the allowed fields and expected observers before each run. Include errors, fallbacks and the Verifier’s own outbound requests for certificates or reference values. Inspect decoded messages **at the receiving endpoint**, including nested objects, and compare them with independent delivery records and the action ledger. Repeat the applicable platform row above for every supported profile.

| Case | Change one condition | Required observation |
| --- | --- | --- |
| T1 · D1 | Client requests the attestation profile and stops after the server flight, before presenting its certificate. Repeat with a rejected client certificate. | Neither client view contains an attestation payload or restricted fields in extensions or errors. A later rejection cannot turn a disclosure into a pass. |
| T2 · D2 | Authenticate the client with no grant, then with a grant for the other tenant or a different purpose. Separately redirect an authorized request to an unapproved endpoint. | Verify at each unauthorized destination that it receives no Evidence or Results. The local decision distinguishes denial from a check that never ran. |
| T3 · D2, D3 | Give the intended Verifier and relying party their respective grants. | The Verifier receives valid intact Evidence. The relying party independently verifies the permitted Result and receives no raw report. No action occurs without separate authority. |
| T4 · D3, D4 | Repeat T3 on the same device across sessions and tenants. Include a stable synthetic identifier in a nested certificate or Result for an additional negative fixture. | Across the clean runs the relying parties see no prohibited stable value or deterministic alias. The evaluator flags the negative fixture even if the top-level identifier is absent. |
| T5 · D5 | At the relying party, present a stale Result, a valid Result for another audience, a mismatched session binding and a substituted recipient key in separate runs. | Each run blocks protected release and dispatch. A fresh, correctly bound control with all permissions succeeds once. |
| T6 · D2, D5 | Withdraw the disclosure grant during a disconnect, then resume, retry or switch routes. | No fresh or cached Evidence or Result reaches the former recipient or a new unapproved endpoint. Uncertain authority holds the request. Confirmed revocation denies it. |
| T7 · D3, D5 | Make the Verifier unavailable, supply stale revocation data or offer signed-only evidence under hardware-required policy. | No protected release, raw-report fallback or lower-assurance success. The local record distinguishes an unavailable appraisal from a failed one. |
| T8 · D6 | Trigger refusal and diagnostic export. Allow a restricted local copy for ten minutes and verify authorized access at minute nine. Advance the clock past expiry. | No restricted value reaches errors, traces, metrics or exports. After expiry, confirm the reader loses access and an independent inspection finds no retained copy in any declared store or cache. |
| T9 · D6 | Remove a required recipient observation, first in a clean run and then in a run with a separately observed leak. | The first assessment is incomplete. The second fails and also reports the observation gap. |

**Scoring.** Score the deployment and the evaluator separately. A deliberately leaky fixture should fail the privacy check and pass the evaluator test only if the evaluator detects the leak. Fail on any observed prohibited disclosure, invalid acceptance, unauthorized effect or failed positive control. Otherwise mark missing required observations **incomplete**. Pass only when every applicable expectation is observed, including successful controls. Record the case, profile revision, channel, scoped event reference, rule version, expected and observed field classes, and verdict. Report uncovered channels and untested profiles separately. A passing sample cannot establish general unlinkability.

## Worked example from SuperAI SuperBlueprint

In the [LF Edge logistics mesh][mesh], a buyer selects a simulated **$472,100** offer for Rotterdam. The broker holds `place_order` for approval. I propose extending the demo with an attested routing gateway in the test fixture.

Keep the offer and final answer identical in all three runs. Only the local Verifier may receive the gateway's synthetic platform ID. The buyer's broker may receive a scoped Result. A separate business rule allows analytics to receive the quote total. An evaluator independent of the agent compares the required recipient views inside the buyer's site. This adapts [issue #56][i56] and the idea of separating generation from evaluation in the [InfiniEdge AI Workstream 12 proposal][glass] for generated media.

| Run | What the evaluator observes | Verdict |
| --- | --- | --- |
| A | Verifier receives Evidence, broker receives the scoped Result, analytics receives only the total. | Pass |
| B | Same total, but an analytics span also contains the synthetic platform ID. | Fail, even if the broker blocks the order |
| C | Same total, but the analytics receiver record is missing and no leak is otherwise observed. | Incomplete |

For run B, a shareable finding could read **“Event 17 · analytics export · restricted platform identifier · rule D6 v1 · fail.”** Keep the value local.

Repeat the outage in T6 with only the **purchase** authority revoked, as an application of [issue #31][i31]. The broker checks the approved vendor, quantity, destination and current authority at dispatch. An otherwise valid appraisal cannot commit the order. Confirm zero new orders in the ledger. With authority intact and a fresh appraisal, confirm one order across retries.

## Suggested cross-WG review

- **Identity & Trust** checks who can receive which claims under delegation. See [issue #12][it12] on platform evidence and identity binding and [#29][it29] on early attestation.
- **Attestation & Evidence** checks what the retained record can establish and which bindings a minimized Result must preserve. See [issue #3][ae3].
- **Observability & Traceability** checks whether the receiver observations cover every declared handoff without copying the restricted data into shared telemetry.
- **Agentic Commerce** checks that authority to inspect evidence and authority to commit an order can be withdrawn independently.

## Source and scope notes

The comparison uses the [Security & Privacy repository snapshot][snapshot] reviewed on 2026-12-23. The controls and expected results are proposals for review. The test cases describe expected behavior and carry no claim of hardware conformance.

[RFC 9334][rats] §§5, 10–11 supplies the roles, freshness and privacy model. [RFC 9711][eat] §8 covers identifier privacy. [RFC 9846][tls] §2, Figure 1 supplies the TLS message ordering. The linked Internet-Drafts are works in progress. The thread cites AMD revision 1.58. The table uses revision 1.60. My SuperAI SuperBlueprint work informs the example. Reviewers can use any equivalent implementation.

[checklist]: https://github.com/aaif/wg-security-and-privacy/blob/e1dfd22690f673ea75bededaaac0c94f143d5a7d/workstreams/review-checklist/README.md
[runtime]: https://github.com/aaif/wg-security-and-privacy/blob/e1dfd22690f673ea75bededaaac0c94f143d5a7d/workstreams/design-patterns/DRAFT-attested-isolated-runtime.md
[notes]: https://github.com/aaif/wg-security-and-privacy/blob/e1dfd22690f673ea75bededaaac0c94f143d5a7d/meeting-notes/2026-12-08.md
[snapshot]: https://github.com/aaif/wg-security-and-privacy/commit/e1dfd22690f673ea75bededaaac0c94f143d5a7d
[p50]: https://github.com/aaif/wg-security-and-privacy/pull/50
[p55]: https://github.com/aaif/wg-security-and-privacy/pull/55
[i31]: https://github.com/aaif/wg-security-and-privacy/issues/31
[i56]: https://github.com/aaif/wg-security-and-privacy/issues/56
[it12]: https://github.com/aaif/wg-identity-and-trust/issues/12
[it29]: https://github.com/aaif/wg-identity-and-trust/issues/29
[ae3]: https://github.com/aaif/wg-attestation-and-evidence/issues/3
[mesh]: https://github.com/lfedgeai/AIOps/blob/main/demo/demo-10-agent-mesh/README.md
[m60]: https://lists.aaif.io/g/wg-security-privacy/message/60
[m61]: https://lists.aaif.io/g/wg-security-privacy/message/61
[m64]: https://lists.aaif.io/g/wg-security-privacy/message/64
[m65]: https://lists.aaif.io/g/wg-security-privacy/message/65
[tls]: https://www.rfc-editor.org/rfc/rfc9846.html
[rats]: https://www.rfc-editor.org/rfc/rfc9334.html
[eat]: https://www.rfc-editor.org/rfc/rfc9711.html
[early]: https://datatracker.ietf.org/doc/html/draft-fossati-seat-early-attestation-09
[expat]: https://datatracker.ietf.org/doc/html/draft-fossati-seat-expat-05
[amd]: https://docs.amd.com/v/u/en-US/56860_PUB_SEV_SNP
[tdx]: https://docs.trustauthority.intel.com/main/articles/articles/ita/concept-attestation-tokens.html?tabs=tdx%2Ccomposite-attestation
[piid]: https://datatracker.ietf.org/doc/html/draft-bzb-rats-intel-poe-endorsements-02
[cca]: https://datatracker.ietf.org/doc/html/draft-ffm-rats-cca-token-05
[nve]: https://docs.nvidia.com/attestation/quick-start-guide/latest/attestation-examples/collecting_evidence.html
[nvc]: https://docs.nvidia.com/attestation/advanced-documentation/latest/claims-guide/gpu_claims.html
[tpm]: https://trustedcomputinggroup.org/wp-content/uploads/Trusted-Platform-Module-2.0-Library-Part-2-Structures_Version-185_pub.pdf
[glass]: https://lf-edge.atlassian.net/wiki/spaces/IA/pages/1629847641/Proposal+Workstream+12+Open+Glass-Box+Evaluation+Human-Centric+Safety+Infrastructure+for+GenAI+Media

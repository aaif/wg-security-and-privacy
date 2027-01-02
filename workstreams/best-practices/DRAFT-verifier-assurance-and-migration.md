# Verifying the Verifier: Implementation Assurance and Migration Requirements for Remote Attestation

Proposed text for the [AAIF Remote Attestation Best Practices Guide][guide]

Tina Tsou · 2026-12-26

If a policy upload fails, can the Verifier show that the rejected policy never reached its operational store? A client error alone cannot answer that question. The same distinction matters when a Verifier selects a trust anchor, rejects oversized Evidence or records a diagnostic.

This proposal draws on the [disclosures by Chengxin Huang, Songbo Bu and Muhammad Usama Sardar][message]. It addresses the guide’s question “How to verify the Verifier?” and applies to Verifiers used both during and after the handshake. Migrating to a post-handshake exchange still requires independent checks on the Verifier.

## Background and scope

Update the guide’s `[I-D-Intra-handshake-fail]` reference to [revision 73][draft], an individual Internet-Draft dated 2026-12-25. Use the [2026-12-26 correction][dates] for publication dates and the [upstream advisories][advisories] for component scope and remediation. The correction postdates revision 73.

Keep Requirements 1–5 and the five invariants in Requirement 3. Add the clarification below to Requirement 3 and insert Requirements 6–9 before “Formal Analysis Tests”. Use the [RATS architecture][rats] for the roles of the Verifier, Verifier Owner and Relying Party.

The [Attestation Disclosure Checklist in PR #64][checklist] covers recipient authorization, disclosure minimization, endpoint identity, session binding and release decisions. Its T7 and T8 check the effects of unavailable appraisal and diagnostic disclosure. T10–T12 cover the execution endpoint, session inputs and workload changes. The tests below observe the Verifier’s own trust configuration, processing limits, policy store and operational secrets.

## Proposed requirements

### Requirement 3 amendment — Verification completeness

**Requirement.** The Verifier MUST evaluate all five invariants under the authorized Appraisal Policy for Evidence. It MUST distinguish a failed check from an incomplete check. A positive appraisal requires every mandatory check to pass.

**Test.** Start with a passing control. In separate runs, make one required check fail and make one mandatory input unavailable. Confirm that the Verifier records different outcomes and issues no positive Attestation Result in either run.

**Implication.** A Relying Party could otherwise accept a positive Result even though the Verifier skipped a mandatory check.

### Requirement 6 — Trust anchors and signing authority

**Requirement.** The Verifier MUST use trust anchors authorized independently of the submitted Evidence or Endorsements. It MUST enforce the signer’s permitted purpose. Trust for TLS alone MUST NOT confer authority to sign Endorsements.

**Test.** Use an approved signer as the positive control. Separately test an anchor trusted only because it arrived in Evidence, a signer trusted only for TLS and a certificate missing the required signing purpose. Each negative case must leave the trust store and accepted Endorsements unchanged and produce no positive appraisal based on the rejected material.

**Implication.** A valid signature from an unauthorized issuer could admit untrusted Evidence or change the Endorsements used for later appraisals. See [CVE-2026-152000][a1] and [CVE-2026-152004][a4].

### Requirement 7 — Bounded input processing

**Requirement.** The Verifier and its provisioning services MUST enforce documented size and format limits before expensive processing. They MUST reject invalid input without disrupting subsequent valid requests.

**Test.** Use an isolated fixture with a small configured limit. Check a valid request at the limit, an over-limit request and a malformed input separately. Confirm that the valid control succeeds. For each rejection, check the resource budget, absence of a positive Result or change to trusted state, and success of the next valid request without a restart.

**Implication.** One rejected input could interrupt appraisal for other workloads or exhaust service resources. See [CVE-2026-151949][a0] and [GHSA-9rfg-55gm-hwvw][a5].

### Requirement 8 — Appraisal policy integrity

**Requirement.** The policy service MUST authenticate and authorize changes, validate policies before admission to the operational store and verify their validity before activation. A rejected submission MUST preserve the stored and active policy state.

**Test.** Choose two valid Evidence inputs. Under the approved policy, one must pass appraisal (`allow`) and the other must fail a specific policy rule (`deny`). An error, timeout or incomplete appraisal cannot satisfy the deny control.

Use an authorized test account to submit an invalid revision. Include a case where a well-formed revision violates an admission rule but would allow both inputs if activated. Require rejection in each case. Independently read back stored and active policy state and run both controls at the M5 checkpoints. Separately confirm that a valid authorized update takes effect and leaves an audit record.

**Implication.** A rejected policy could persist and change a later appraisal after activation or restart. See [GHSA-ffg7-hfjp-rj7v][a6].

### Requirement 9 — Operational confidentiality

**Requirement.** The Verifier and its supporting services MUST keep credentials and sensitive configuration out of routine logs and caller-visible errors. They MUST restrict diagnostic access and prevent privileged diagnostics from exposing credentials.

**Test.** Use a synthetic credential marker during startup and controlled policy-management failures. Check local and exported logs, supported diagnostic modes and client responses. Require no credential marker in any output and no private backend details in the caller’s response. Confirm that an authorized operator can correlate the failure with a safe event reference.

**Implication.** Service credentials or internal state could reach an API caller or a log reader without authority to access them. See [CVE-2026-152002][a2] and [CVE-2026-152003][a3].

## Developer Migration Checklist

1. **Identify the early-attestation dependency.** Record deployed image digests, versions, enabled schemes, Verifier and policy services, provisioning routes and relevant advisories. Identify archived components and confirm that retired plugins are absent at runtime. The [archived CCC proof of concept][ccc] is one example of a dependency to retire.
2. **Document the relevant trust and attacker assumptions.** Name the Verifier Owner, the approved sources and purposes of trust anchors, the roles allowed to provision Endorsements and change policies, the resource limits and the operational secrets that require protection.
3. **Describe the replacement post-handshake exchange.** Trace peer authentication, the session-bound Evidence exchange, appraisal and authorization. Record the policy and trust configuration. Choose a rollback target that preserves the security requirements and keeps retired paths disabled.
4. **Specify negative tests.** Run the M1–M7 cases below for each applicable profile. Start with a passing control and record the expected outcome, the observed outcome, the build and configuration, and the independent observation used to verify each decision. Explain any exclusion.
5. **Preserve explicit residual limitations.** Distinguish available fixes from deployed changes. Revalidate previously accepted Endorsements and policies where applicable. Review historical logs for exposure and rotate affected credentials when warranted. Record remaining risks, owners, decisions and review dates. Distinguish formal analysis, software regression, hardware-backed validation and end-to-end observations.

   **Regression testing.** Before deploying each subsequent Verifier update, rerun M1–M7 for every applicable profile on the candidate build and effective configuration. Include cutover and rollback. Apply the same rule to changes in supporting services or configuration that can affect these cases. Do not wait for the next review date. Record the evidence and justify any exclusions as in step 4. Compare results with the last accepted baseline and explain any differences. Deploy only after all applicable cases pass.

### Acceptance cases

**Test status.** M1–M7 are proposed migration and regression tests. This draft reports no deployment or hardware runs of M1–M7. The cited upstream CI results provide evidence for specific implementation checks.

Use synthetic inputs and isolated test stores. Record the Verifier’s decision and the observable state change separately. If a required observation is missing, mark the case incomplete. A confirmed failure remains a failure even if other observations are missing.

- **M1 (R6).** An unapproved trust anchor supplied with Evidence cannot establish trust.
- **M2 (R6).** A transport-only issuer and a signer missing the required purpose are rejected independently. Neither changes the Endorsement store.
- **M3 (R7).** Malformed Evidence produces no positive Result. A subsequent valid request succeeds without a restart.
- **M4 (R7).** Each applicable service accepts a valid request at the documented limit and rejects an over-limit request within its resource budget.
- **M5 (R8).** Before submission, independently read back the stored revisions from each persistent policy store and the active policy digest from the running Verifier. Run both R8 controls and record the decisions. Immediately after rejection and again after reload from each store, repeat both readbacks and rerun both controls with fresh Evidence. At each checkpoint, the revisions and digest must match the baseline. The allow control must pass and the deny control must fail on the same policy rule. The submission response cannot substitute for either readback.
- **M6 (R9).** Synthetic credentials stay out of logs, diagnostics and client responses. Backend details stay out of caller-visible errors.
- **M7 (R5–R9).** Cutover and rollback preserve the approved profile, policy, trust anchors, processing limits and diagnostic controls. Retired schemes remain unavailable.

**Completion.** Complete migration when the replacement satisfies the required security properties, the deployed build and configuration have evidence for each applicable fix, the acceptance checks pass, retired paths remain disabled and the responsible authority records its decision on residual limitations.

## Implementation evidence for reviewers

The [Veraison Services v0.0.261000 source][tag] contains the changes below. Check the affected version range and enabled components for each deployment. The first five entries are the CVEs named in the announcement. Matching those five CVEs to their advisory IDs leaves two additional reports in the 2026-10-01 set. Their scores match the announcement. These findings concern implementation behavior. Assess G3 channel binding separately under Requirement 1.

### TPM EnactTrust

[CVE-2026-151949][a0] (GHSA-q46g-34w4-vhmp, [EUVD-2026-167289][eu0]) · CVSS 7.5

Malformed Evidence could interrupt the TPM EnactTrust scheme. Requirement 3 checks signatures. R7 and M3 add processing resilience. The decoder checks signature format and input length. Both checks have passing tests. [Review the decoder tests][f0].

### RIOT trust anchors

[CVE-2026-152000][a1] (GHSA-jj9v-7353-35cv, [EUVD-2026-167336][eu1]) · CVSS 7.5

RIOT could accept a device certificate supplied in Evidence as its trust anchor. R2 and R3 cover identity and signatures. R6, M1 and M7 check who authorized the root and whether the retired scheme remains available. The release removes RIOT. Check for stale installed plugins. The advisory’s workaround names a different plugin. [Review the upstream change][f1].

### Policy store credentials

[CVE-2026-152002][a2] (GHSA-ccfw-q8vr-cww3, [EUVD-2026-167388][eu2]) · CVSS 5.5

The policy store could log database credentials during initialization. R9 and M6 extend coverage beyond R1–R5. The logger now emits the unredacted connection string at DEBUG. Verify production log settings and access. [Review the upstream change][f2].

### Policy API errors

[CVE-2026-152003][a3] (GHSA-cxxj-pvvx-6xcv, [EUVD-2026-167390][eu3]) · CVSS 4.3

Policy API errors could reveal internal state to callers. R9 and M6 add management interface checks absent from R1–R5. Affected handlers now return generic errors for backend failures. Verify validation responses separately. [Review the upstream change][f3].

### CoRIM signing authority

[CVE-2026-152004][a4] (GHSA-pv6g-4385-q8c8, [EUVD-2026-167392][eu4]) · CVSS 6.5

The provisioning path could accept a signed Concise Reference Integrity Manifest (CoRIM) from an unauthorized issuer. R6 and M2 extend R3 signature checks to cover signer authority. The patch separates TLS and CoRIM roots and checks the signer’s code-signing extended key usage. [Review the upstream change][f4].

### Evidence size

[GHSA-9rfg-55gm-hwvw][a5] · CVSS 7.5

Unbounded Evidence could exhaust memory. R7 and M4 add resource limits absent from R1–R5. The patch sets configurable limits for verification, provisioning and management. Check the effective limit at each frontend. [Review the upstream change][f5].

### Invalid policy storage

[GHSA-ffg7-hfjp-rj7v][a6] · CVSS 6.5

The service could store an invalid policy even after reporting an error. R8 and M5 extend R3 policy enforcement to the policy lifecycle. The handler returns on validation failure before calling the policy update. Check both stored and active state after reload. [Review the validation path][f6].

### How to interpret the evidence

- **Publication status.** GitHub associates [GHSA-9rfg-55gm-hwvw][a5] with CVE-2026-152001. The [authors’ correction][dates] records that publication was unconfirmed on 2026-12-26. [GHSA-ffg7-hfjp-rj7v][a6] had no listed CVE. Count each finding once.
- **Source reconciliation.** The [CVE-2026-152004 record][cve004] links to the [management error change][f3]. The [CoRIM change][f4] separates `tls-ca-certs` from `corim-ca-certs` and checks signing purpose. The specific certificate setting belongs to this implementation.
- **Test scope.** The [unit-test workflow][ci] and [integration workflow][integration] passed at commit `8e348c7e` on Ubuntu x86-64 and ARM. The logs confirm targeted [TPM decoding][f0], [Evidence size][size] and [provisioning size][prov] checks. The other five findings have source-level evidence here. Their acceptance cases still need independent verification.
- **Deployment scope.** Record the actual binary, effective configuration and observed outcomes for each migration. The upstream results do not establish hardware-backed assurance or demonstrate a particular deployment’s readiness.

[guide]: https://docs.google.com/document/d/159mlhHoGAomrE-y1_jKv2jloCmkj5ngPcO9H5A7gwXs/edit
[message]: https://lists.aaif.io/g/wg-security-privacy/message/67
[draft]: https://www.ietf.org/archive/id/draft-intra-handshake-fail-73.html
[dates]: https://github.com/muhammad-usama-sardar/intra-handshake-fail/pull/81
[advisories]: https://github.com/veraison/services/security
[rats]: https://www.rfc-editor.org/rfc/rfc9334.html
[checklist]: https://github.com/aaif/wg-security-and-privacy/pull/64
[ccc]: https://github.com/ccc-attestation/attested-tls-poc
[tag]: https://github.com/veraison/services/tree/v0.0.261000
[cve004]: https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/152xxx/CVE-2026-152004.json
[ci]: https://github.com/veraison/services/actions/runs/36418758966
[integration]: https://github.com/veraison/services/actions/runs/36418758964
[size]: https://github.com/veraison/services/blob/v0.0.261000/verification/api/handler_test.go#L1220-L1259
[prov]: https://github.com/veraison/services/blob/v0.0.261000/provisioning/api/handler_test.go#L388-L430
[a0]: https://github.com/veraison/services/security/advisories/GHSA-q46g-34w4-vhmp
[f0]: https://github.com/veraison/services/blob/v0.0.261000/scheme/tpm-enacttrust/token_test.go#L15-L192
[eu0]: https://euvd.enisa.europa.eu/enisa/EUVD-2026-167289
[a1]: https://github.com/veraison/services/security/advisories/GHSA-jj9v-7353-35cv
[f1]: https://github.com/veraison/services/commit/0790cc164b89c325b1eb54402813d64f30099fb4
[eu1]: https://euvd.enisa.europa.eu/enisa/EUVD-2026-167336
[a2]: https://github.com/veraison/services/security/advisories/GHSA-ccfw-q8vr-cww3
[f2]: https://github.com/veraison/services/blob/v0.0.261000/kvstore/sql.go#L102-L104
[eu2]: https://euvd.enisa.europa.eu/enisa/EUVD-2026-167388
[a3]: https://github.com/veraison/services/security/advisories/GHSA-cxxj-pvvx-6xcv
[f3]: https://github.com/veraison/services/commit/18429e972a60ed331d0012833348e734a81b02c3
[eu3]: https://euvd.enisa.europa.eu/enisa/EUVD-2026-167390
[a4]: https://github.com/veraison/services/security/advisories/GHSA-pv6g-4385-q8c8
[f4]: https://github.com/veraison/services/commit/5a6a7f0666dc525682c33efa6323e90122daf6db
[eu4]: https://euvd.enisa.europa.eu/enisa/EUVD-2026-167392
[a5]: https://github.com/veraison/services/security/advisories/GHSA-9rfg-55gm-hwvw
[f5]: https://github.com/veraison/services/commit/574702dc6361a067dd519f8e44ccccb96dc4718c
[a6]: https://github.com/veraison/services/security/advisories/GHSA-ffg7-hfjp-rj7v
[f6]: https://github.com/veraison/services/blob/v0.0.261000/management/api/handler.go#L97-L116

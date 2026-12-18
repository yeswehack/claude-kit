---
name: write
description: Structure and per-section format for an evidence-backed bug bounty report. Use when the hunter asks to write or structure a confirmed finding, revise a draft, or produce a report from saved evidence.
---

# Write a replayable bug bounty report

Write from the hunter's verified facts and saved evidence. The report should let a triager understand the issue, replay the minimum necessary steps, and see exactly what happened. Ask for missing evidence rather than filling gaps with plausible details.

The host application or submission form owns the title, affected asset, severity, CWE, and CVSS fields. **Do not add a Submission fields block or repeat those fields in the report body.**

## Report body, in order

1. **Description**
2. **Proof of Concept (PoC)**
3. **Curl command** for a simple HTTP request, or **PoC Script** when a request chain or timing requirement makes a command insufficient
4. **Impact**
5. **Remediation**

Do not add separate Vulnerability discovery, Exploitation, References, Introduction, Executive summary, or Conclusion sections. Put necessary discovery context in Description or the PoC explanation. Put exact replay steps and preconditions in the PoC, not in a second Exploitation section.

## Description

Use one short paragraph, usually one to three sentences. Name the affected operation and the specific boundary that failed. State the observed result without teaching the reader the vulnerability class or claiming a broader impact.

For example, an account A request for an account B invoice returned account B's invoice despite A lacking access to B's billing workspace. That sentence belongs here only if the saved evidence actually establishes both identities and the response.

## Proof of Concept (PoC)

Start with the exact preconditions: authentication state, account roles, required test data, and how the triager obtains any identifier. Use controlled accounts and redact secrets and personal data. Include only the request and response exchanges needed to reproduce the finding. Prefer raw HTTP that can be copied into a repeater; include the method, path, host, relevant headers, body, status, and response excerpt. Preserve the meaningful bytes of payloads and responses. Mark redactions as `[REDACTED]`; never invent a value to make an incomplete capture look complete.

**Explain what happened directly after each request and response.** Identify which account sent the request, which resource or role the response belongs to, the expected behavior, and the actual behavior. For a chain, explain each link and keep the exchanges in execution order. A bare HTTP block without this explanation is incomplete.

If the finding is visual, attach or reference the relevant screenshot alongside the request that produced it. If the behavior depends on timing or multiple interactions, include the required setup and observable checkpoints. Do not replace missing responses with a prediction of what the target will return.

## Curl command or PoC Script

For a simple HTTP request, provide a complete, copyable `curl` command after the raw exchange. Include only headers, cookies, and body values needed to reproduce it. Use clearly marked replacements for secrets and controlled IDs. The command should replay the same request shown above; do not silently change its method, payload, or identity.

Use a **PoC Script** instead when curl cannot express the necessary request chain, state transition, or timing. Give the shortest runnable script that follows the raw exchanges, state its prerequisites and inputs, and explain what output confirms success. Do not add a script to a one-request report just to make it look technical.

For a browser-only issue where neither curl nor a script faithfully reproduces the behavior, give exact browser steps in the PoC and say why a command is not applicable. Do not fabricate a command.

## Impact

Describe only the result demonstrated by the PoC. Say what the tester accessed or changed and in whose context. Keep limits explicit when they affect the claim: a single known identifier does not prove enumeration; reading one record does not prove bulk access or modification. Do not write theoretical escalation or long lists of possible consequences.

## Remediation

Give a short fix tied to the observed failure. For the invoice example, the concrete fix would be to check that the requested invoice belongs to the authenticated account before returning it, if the evidence supports that ownership boundary. Avoid generic advice such as "validate input" or "follow OWASP guidance."

If the evidence does not support a specific fix, ask the hunter for the missing implementation context. Do not fill the section with boilerplate or an unsupported guess.

## Before returning the draft

- Check that the request, response, explanation, curl command or script, and impact describe the same tested behavior.
- Check that a triager with no prior context can replay the PoC, including authentication and required test data.
- Remove claims that are not backed by a saved response, screenshot, or other supplied observation.
- Check that redactions preserve enough structure for reproduction without exposing secrets or real user data.
- Keep platform fields outside the report body.

When drafting from a real finding, propose wording from the supplied facts and offer alternatives where phrasing is subjective. If a required section cannot be supported, ask for the missing evidence rather than generating placeholder prose.

# Attendees
- Alex B
- Omri
- Karl
- Dave H
- Dave B
- Roland
- Michiel
- Ofer

# Agenda
- Discuss .well-known conference participation (Feb 2027 in London, UK)
  - [CFP](https://openid.net/oidf2027conference_call-for-proposals/)
  - Interop exercise (MCP?)
- ARAP/AROP
- Obligations. See [draft](https://openid.github.io/authzen/authzen-obligations-profile-1_0.html)
- Review [open PR](https://github.com/openid/authzen/pulls)

# Notes

## OpenID Conference (Feb 2027)
- Alex from Indykite, Dave H., Dave B. interested in attending/taking part
- COAZ Interop is a potential 'demo' candidate
- Extend the Gartner Interop scenario (define a flagship OpenID scenario - build on top of the Gartner 2026 Interop)
- 2 places in the current scenario:
   - MCP Gateway (COAZ)
   - ID-JAG. Call a PDP based on a subset of the OAuth scenario for token issuance/enrichment

## ARAP/AROP
- Big restructure of the document. Dave B provided minimal review of the restructure.
- See https://github.com/openid/authzen/pull/658# for details
- No semantics changes. We can proceed to approve the PR. Karl will merge
- We will work on each specific sub-profile in subsequent call
- Omri and Karl have a separate thread on the actor profile.
- In the next month or so, focus on the core profile, not the profiles: focus on ARAP+COAZ+AuthZEN+OAuth

## Obligations
- [draft](https://openid.github.io/authzen/authzen-obligations-profile-1_0.html)
- Karl has a gist that could go as input into the obligations profile
  - [AuthZEN Extensibility Model (Draft 2, proposal)](https://gist.github.com/mcguinness/caab9ff46a8b0123cfa84645e9a60a7f)
- Alex to move the gist to a dedicated draft profile and then review the Obligations profile accordingly.

## Spring cleaning
- David to pick up the dependabot cleanup on the chair call. See [list](https://github.com/openid/authzen/pulls?q=is%3Apr+state%3Aopen+label%3Adependencies)

## AOB
- Okta just announced the Blueprint Alliance for Agentic AI Authorization. See [whitepaper](https://blueprintalliance.ai/blueprint-alliance-whitepaper.pdf)
- See also AuthZEN mention in [NIST blog post](https://www.nist.gov/blogs/cybersecurity-insights/back-future-why-agentic-ai-needs-strong-identity-foundation)
- See also OAuth Interim material: https://datatracker.ietf.org/meeting/interim-2026-oauth-08/materials/slides-interim-2026-oauth-08-sessa-anthropic-openai-oauth-interop-deck-00.pdf
- See also Karl's write-up: https://notes.karlmcguinness.com/series/authzen-and-the-blueprint/

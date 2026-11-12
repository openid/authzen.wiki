# Attendees
* Alex Olivier (Cerbos)
* Alex Babeanu (Indykite)
* Dave Hyland
* Atul Tulshibagwale
* Nate Yocom
* Michiel Trimpe
* Rahul Raj (T-Mobile)
* Roland Bonsai
* Edmund Jay
* Vatsal Gupta
* John Jiang


# Agenda

1. OpenID Workshop Recap (Atul)
2. IIW Recap (Alex, Omri, Atul, Karl)
3. IANA next steps (Atul)
    - https://openid.github.io/authzen/draft-tulshibagwale-authzen-registries.html
4. COAZ spec (esp wrt CEL) scalability (AlexO)
5. Outstanding certification issues (AlexO, Edmund)
    - https://github.com/openid/authzen/issues/771
    - https://github.com/openid/authzen/issues/770
    - https://github.com/openid/authzen/issues/769
6. In-person meeting at .well-known OIDF conference (London, Feb 2-4)
7. Obligations update (AlexB)

## OpenID Workshop Recap (Atul)
- Atul presented the AuthZEN update at the pre-IIW OpenID workshop (thanks to AlexO for the slides)
- ~40 people in the room + ~20 online - lower than usual in person, but that was true across the whole workshop, not just AuthZEN
- Congrats on the KuppingerCole award and the growth of the membership (six new contribution agreements in October)
- Covered IANA registries, new proposals (Policy Store Format and Endpoint, Mission Composition Profile, new-draft process), COAZ, ARAP, OAuth profiles and Obligations
    - Little engagement or Q&A on ARAP, OAuth profiles or Obligations
- Certification - tests are live on staging with Cerbos, OPA, Axiomatics and Indykite running against them, but not clear how much push there is behind it from OIDF
- What's next proposal (1.0 errata, COAZ Implementer's Draft then Access Requests, Obligations and OAuth profiles, certification to GA, 2027 interop options) - no real questions, follow up
- Edmund - fixes will go into the tests once the outstanding issues are wrapped up, then good to go. No blockers on the certification side

## IIW Recap (Alex, Omri, Atul, Karl)
- 3 sessions explicitly about Auth(Zen), plus lots of other sessions calling out the need for it
    - Authorization 101 (Omri) - history of authorization, well attended
    - AuthZEN update (Omri + AlexO) - status of the spec and all the active drafts, ~25 in the room
    - Authorization for OAuth proposals (Omri) - the most attended of the three, filled the biggest room
- Takeaway: AuthZEN in the context of OAuth gets the most interest
- Several people asked to join the WG afterwards, including one of the authors of Uber's recent AI/MCP architecture article - paperwork in progress
- Wider themes: agent identity (Karl ran a missions session, a redo of his IETF one), decentralized/self-sovereign identity, personal agents, how you keep person-ness in a world of AI
    - Every architecture diagram in these areas has a PDP in a box somewhere - agents are accelerating the need for a standard way to talk to PDPs
- Meta topic: WGs across OpenID and IETF feel "DDoSed" by the number of specs, proposals and drafts, and by how verbose each one is
    - AuthZEN's process (you have to come and present, can't just drop it on the mailing list) is on the right track
    - Could go further by setting out core invariants that any proposal must prove it adheres to
- Rahul's team at T-Mobile is running a POC on the POPpy personal agent protocol - raised how AuthZEN fits with agent sessions/tokens combined with user authorization
    - Rahul will do a session (10-15 mins with slides) on POPpy and what that means for AuthZEN in an upcoming call
- AlexO's and Omri's presentations are in Slack. AlexO will share links to the AuthZEN-relevant session notes once the book of proceedings is published

## IANA next steps (Atul)
- Draft https://openid.github.io/authzen/draft-tulshibagwale-authzen-registries.html
- When brought up in the board meeting, Mike Jones and John Bradley flagged that other standards bodies have tried an externally controlled IANA registry and it never worked out
- Alternative approach is to follow what W3C did: a simple RFC that just creates the registries
    - IETF draft creates an AuthZEN registry group: PDP Metadata, PDP Capabilities, the `authzen-configuration` well-known URI and the `authzen` URN sub-namespace
    - Initial registrations point back to the AuthZEN spec rather than being reproduced in the draft (per Mike Jones)
- Atul drafted the proposal and will try to bring in the IETF Security area director at the upcoming IETF meeting
- Challenge is creating whole new registries - adding entries to existing registries (e.g. a new value from ARAP) is standard practice and unaffected
- Once Mike Jones approves, Atul will open the PR and we can move forward
- Answers one of Edmund's open certification questions - registry terms are whatever is in the 1.0 spec

## COAZ spec (esp wrt CEL) scalability (AlexO)
https://drive.google.com/file/d/14Oxnjxw72xYtv4PMVp2KD0Puidc3Q_QZ/view?usp=drive_link

- Recap: the framework defines mappings (default + overridable via metadata) and recommends CEL; each binding defines its own field mappings, e.g. the MCP binding inlines CEL expressions that build the AuthZEN request
    - Fine for the happy path - MCP is a 1:1 mapping from an RPC message to an evaluation(s) call
- Problem surfaced in the COAZ-RAR draft (Omri/Karl): an `authorization_details` entry needs one evaluation per permission x path x access combination, then a fan-in back to allow/deny at the AS
    - Nested-array fan-out can't be expressed in standard CEL without custom extensions, which would bind the spec to specific CEL releases
    - MCP works, but the mappings get very repetitive (no way to template shared logic) - in an implementation the mapping metadata can be larger than the original message
- Proposal: profiles describe the input structure, the expected AuthZEN request and test vectors, and leave the conversion to the implementer - CEL becomes a non-normative example rather than a must
- AlexB: who does the split? The core spec assumes the PEP splits into `evaluations`, so the framework could require the AS (as PEP) to send unique line items. The same RAR grant can be written that way, just more verbose
- Michiel: we don't want to invent another language - slippery slope. Similar pushback on fitting GraphQL into COAZ: if it doesn't fit, don't shoehorn it
- Atul: the spec as it stands offers value. Don't frontload this before we see how people use it; efficiency improvements can come later
- AlexB + Atul: interoperability - if descriptors can be written in any language, a consumer can't read the mapping and can't call your MCP server. CEL's value is the standardization
- Outcome: no change for now, stick with CEL. Keep iterating and stress test it once the RAR profile is more stable
- AlexO to open a GitHub tracking issue to gather feedback from people not on the call

(Omri - Captured from Slack thread)
> I personally like a precise mapping and I'm not sure it makes sense to throw the baby out with the bathwater even given some hard / degenerate cases… I could imagine that bindings (eg RAR) could define binding-specific processing rules for their hard/degenerate cases?

### COAZ MCP Implementer's Draft
- Outstanding issue: the MCP binding is pinned to a specific MCP spec version, so every MCP release needs a new binding version
- Agreed this is fine - like an HTTP binding pinned to an HTTP version. Put the MCP version in the binding name/title
- Once the naming is fixed, start the 15-day WG review, then submit to the OpenID Foundation as an Implementer's Draft - AlexO to sort for next week

## Outstanding certification issues
- ~16 issues raised by Edmund - most were minor spec/process clarifications, now covered by 2 open PRs (errata + scenario updates). Only these needed WG agreement:
- https://github.com/openid/authzen/issues/771 - Blocked on IANA process
    - Use what is in the 1.0 spec today (see IANA above)
- https://github.com/openid/authzen/issues/770 - authN requirements
    - 1.0 says the PDP SHOULD authenticate the PEP - not a MUST
    - Test suite doesn't require authentication, but offers options so it can talk to PDPs that do
    - Rahul: in practice auth is often done at the API gateway in front of the PDP, the harness just needs to be able to pass the headers
    - Agreed: certified PDPs must support one of no authentication, OAuth client secret basic, an API key header, or mTLS
    - API key header name to be configurable in the test harness (AlexB's PDP uses a different header - we had this in previous interops)
    - AlexO to add the resolution as a comment on #770
- https://github.com/openid/authzen/issues/769 - evaluation semantics requirements
    - Evaluation semantics (deny on first deny, permit on first permit) are in the optional `options` block
    - Tests exist for them but are outside the official test plan and don't affect certification
    - Agreed: if an unsupported evaluation semantic value is sent, the PDP rejects the request
    - Short-circuiting: nice to have, not a certification requirement (spec is unclear on short-circuit vs full response)
    - AlexO to add a proposal to the scenario document covering this

## Deferred to next week
- Obligations update (AlexB)
- In-person meeting at .well-known OIDF conference. Who's attending? What sessions would you like?

## Action items
- AlexO: add the MCP version to the COAZ MCP binding name and start the 15-day WG review
- AlexO: open a GitHub tracking issue for the COAZ/CEL mapping question
- AlexO: comment the agreed auth methods on #770 and add the evaluation semantics proposal to the scenario document
- AlexO: share IIW session note links once the proceedings are published
- Atul: open the IANA registries PR once Mike Jones signs off
- Rahul: POPpy overview in an upcoming call
- AlexB: Obligations update next week
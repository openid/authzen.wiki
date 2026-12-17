# Meeting Notes - 2026-12-17

# Attendees
* Alex Olivier (Cerbos)
* Omri Gazitt
* Vladi Berger (PlainID)
* Alex Babeanu (IndyKite)
* Sagar Kangutkar
* Anishma Mavuram (Omada, formerly EmpowerID)
* Edmund Jay
* Dave Hyland
* Patrick Farry (RXM) - new
* Atul Tulshibagwale
* Roland Bonsi [confirm surname - 2026-12-03 notes had "Roland Baum"]
* Patrick Parker (EmpowerID) [confirm affiliation]
* Rahul Raj (T-Mobile)


# Agenda
1. VOTE: Adopt COAZ-RAR as a WG draft (Omri) https://ogazitt.github.io/oauth-authzen/draft-gazitt-authzen-coaz-rar.html
2. Gartner IAM recap (AlexO, Atul and anyone else who attended)
3. Certification (AlexO, Edmund) - need commitment to participate
4. COAZ-MCP - Optional filtering of list method results, deferred from Dec 3 (AlexB) https://github.com/openid/authzen/pull/813
5. IANA / registries update (Atul)
6. AOB & holiday schedule

## New folks
- Patrick Farry - RXM, a cloud-native and AI consultancy. Previously co-founded a Rego-based AI authorization startup. RXM is giving him time to participate in standards groups
- Sagar Kangutkar - listening in; has met AlexO, Omri and Atul at Authenticate and other events
- Anishma Mavuram - now at Omada (formerly EmpowerID), working on interoperability standards; works with Patrick Parker


# Pre-call: COAZ-OpenAPI
- Omri has reviewed AlexO's October COAZ-OpenAPI draft on AlexO's fork - feels close, needs updating with recent framework decisions. Omri has proposed a set of PRs on the fork and offered to co-author
- AlexO: the open question was where to hang the metadata off an OpenAPI document. **AlexO to review Omri's PRs**
- Community interest is growing (Omri getting pings; Roland expressed interest earlier)


# VOTE: Adopt COAZ-RAR as a WG draft (Omri)
- https://ogazitt.github.io/oauth-authzen/draft-gazitt-authzen-coaz-rar.html
- Recap: the OAuth issuance drafts (OAuth issuance, token exchange, claims enrichment via search - adopted as WG drafts in September) answer how an AS consults a PDP at token issuance and map the OAuth information model to SARC
- RAR (RFC 9396) has standard fields (type, locations, actions, datatypes) and the issuance spec has the canonical mapping for them. In the wild those fields are rarely used - domains define their own `authorization_details` schemas. That is a COAZ-shaped problem
- COAZ-RAR is a COAZ framework binding for RAR: default mapping from the standard RAR fields, plus CEL to map custom RAR schemas to SARC. Same pattern as COAZ-MCP. A companion to the OAuth issuance specs
- Both dependencies raised on Dec 3 are now resolved:
    - for_each merged into the framework (https://github.com/openid/authzen/pull/810) [transcript says "PR 735" - 810 per the Dec 3 notes]
    - A place to hang the mapping metadata: Yaron Zehavi agreed to extend the OAuth WG RAR metadata and remediation draft with an AuthZEN mapping. Omri brought it to the OAuth WG; PR open, not yet merged: https://github.com/yaron-zehavi/oauth-rich-authorization-requests-metadata/pull/20/commits/6717357b01702d56c7241f8665789b5c1d3dfe67
- Atul asked what was "approved" in September - Omri: the WG voted to adopt the three OAuth issuance drafts (not approve them)
- AlexB: tried something similar at the IETF before (AlexB, Omri, David Brossard individual draft ~3 years ago, presented to the OAuth WG) without success - well done getting it this far. The COAZ mappings + CEL, and timing with MCP, probably helped
- Omri - lessons learned from previous attempts:
    - The original submission was a blunt instrument - effectively proposed replacing RAR semantics with an AuthZEN call. Not a good proposal; RAR is an RFC with its own information model, so meet it where it is
    - AuthZEN 1.0 being final helps - there is something real to point at
    - Being active on the OAuth WG mailing list and attending the meetings (Atul attends; Omri gave an AuthZEN talk at the last IETF) is key - no substitute for face time
    - The ecosystem has matured - the RAR community now wants to schematize custom types, have the AS carry those schemas and let clients discover them
    - Agents change everything - existing problems become more acute

### Vote
- Quorum - 13
- Favor - 9 [transcript count was 8]
- Abstain - 4
- Object - 0
- **Outcome: COAZ-RAR adopted as a WG draft.** Omri to open a PR moving it into the profiles subdirectory and updating the Makefile etc.


# Gartner IAM recap (AlexO, Atul and anyone else who attended)
- AlexO - AuthZEN covered in many sessions and in the opening keynote (within the first 10 minutes, as an example of moving up the hype cycle - photo in Slack)
- AlexO - agents were the main theme. Reference architectures (Gartner's own and several vendors') pointed to policy engines with AuthZEN as the standard; Gartner's authorization management platform category is built around standards. OPA was mentioned in the same breath
- AlexO - analysts we had never briefed in an AuthZEN capacity referenced it unprompted. Atul also covered it in his interop piece
- Atul - introduced Omri/COAZ to Nat Krishnan on the sidelines; Nat was interested in COAZ [confirm - transcript has "Gozi"] [confirm spelling of Nat's surname]
- AlexO - propose a briefing for Gartner in the new year to bring them up to date on the WG's work; Eric, Nat and Zachary were keen. AlexO to lead
- Patrick Farry was also there; will look up the OIDF participation agreement for people who have asked him about joining
- Venue chat: Vegas felt sparse vs Grapevine, and was a week after re:Invent; booth traffic reportedly low (Vladi)


# Certification (AlexO, Edmund) - need commitment to participate
- Harness updated with the clarifications from recent issues. 3-4 PRs merged in the last couple of weeks clarifying the certification scenarios (reflected in the harness), plus related clarifications on the errata branch. Everything on the list is ticked off
- Need 3-4 PDPs to run through the harness before launch - so people confirm the tests match their reading of the spec and we avoid a day-one bug fix. OIDF board is pushing; press release etc. is ready
- We need links to the tests run, each against multiple PDPs, sent to Edmund / the mailing list as a record
- Commitments:
    - Cerbos - AlexO to run the latest release through the harness next week (w/c 22 Dec)
    - IndyKite - AlexB working on it, some internal roadblocks
    - CrowdStrike - Atul: interested, can't commit to a timeline
    - PlainID - Vladi agreed
    - EmpowerID / Omada - Patrick Parker keen; Omri suggested Anishma too
    - Axiomatics - David Brossard (not on the call) to be approached
- Bloomberg (Giulio's team) helped fund certification, but their PDP is an internal homegrown system, not a product - unlikely to certify. Edmund to let Gail know. AlexO to invite Giulio to the session anyway
- Atul: has the program been presented on this call? Edmund presented the suite once or twice back in the summer
- Omri: ~18-19 PDPs took part in past interops. Pick a date in early January, announce in advance, and have the chairs make sure someone from each attends
- **Let's schedule a session for Edmund to present the harness again** - AlexO to coordinate a date with Edmund


# COAZ-MCP - Optional filtering of list method results (AlexB)
https://github.com/openid/authzen/pull/813
- AlexB: Proposing an addition to the COAZ-MCP binding (not the framework) for filtering `tools/list`, `prompts/list`, `resources/list` etc. so a gateway can filter results to what the subject is entitled to. A pre-canned set of bindings for the listing use case, not a mapping:
    - action - the list method (e.g. `tools/list`)
    - resource type - tool / prompt / resource etc.
    - resource id - the item's name or URI
    - subject - the subject; context - as the default mapping
- AlexB: This is an active use case (also Vladi - already implemented in PlainID)
- Omri: filtering the tool list was one of the original COAZ-MCP scenarios - glad to see it back. Asked for a deck to walk through it
- Vladi: Why not use search to get the list of allowed tools?
- AlexB: The proposal doesn't define whether search or batch evaluations is used to refine the list - PEP gets the list from the MCP server, then either does a resource search and compares, or loops with evaluations. Up to the implementation
- AlexO: for a stateless PDP the binding still needs a way to pass the list of candidate tools in - not in the PR yet
- Atul: Are you proposing a standardized way to pass through the list operations? A PEP will always do the same thing - what variability needs specifying? Feels like best practice / PEP behavior rather than spec
- AlexB: The spec doesn't define today what to do with listing; PEPs are on their own
- Vladi / AlexO: the value is standardizing action names, resource types and IDs. Current binding is per-operation (one RPC, allow/deny); this is the next level of granularity for list responses
- Omri: reasonable and significant addition - needs a lot of eyes before merging. This feels like a search - we should use it as intended. Could be layered on top of COAZ-MCP core, but then we need a way to advertise capabilities (evaluation is required, evaluations and search optional; PEP could fall back to evaluation). This needs to be specified
- Patrick Parker: Agree with standardizing for interop, but forcing search is too far - dictating PDP internals (cf. XACML) [confirm - transcript garbled]
- Atul: Feels like a MAY or SHOULD. AlexB agreed - will update
- Patrick Parker to move his long chat comment onto the PR

AlexB: Present something in the new year (slide deck) with more detail based on this. May not make 7 Jan - will confirm, otherwise the week after.


# IANA / registries update (Atul)
- The IANA work is going to move out of AuthZEN to OpenID-wide work. Dick will propose a whole OIDF registry to IANA rather than an AuthZEN-specific draft; AuthZEN tags onto that
- We don't have an `urn:openid:` registry - OpenID specs already use the namespace but nobody tracks it. This will be set up, giving us a central place managed by OIDF
- Atul: Will be in the next OIDF board meeting (likely January) - process change, since the board previously agreed the draft would be created in the AuthZEN WG. Couldn't be covered at the last board meeting (ran over)
- AlexO: the 1.0 errata will need to use the final naming, so the errata release waits for this. Errata branch already has a decent set of changes. Last call for any nitpicks on the current spec. Capability advertisement will also need registered names


# AOB & holiday schedule
- No calls for the next 2 weeks. Next meeting Jan 7th 2027
- Omri: Propose a prioritization session to start the year - review the 2026 goals:
    - Shared Signals - PDP events in SSF and data flow into stateful PDPs/PIPs - never started
    - Partial evaluation - starts and stops; community still asking. Needs an owner
    - OAuth issuance profiles - active; Omri incorporating feedback (Karl's review, AlexB's on obligations) over the holidays
    - ARAP - Karl is the main proponent; path forward unclear
    - COAZ-OpenAPI - gaining momentum
    - Limited bandwidth - need to pick focus areas
- Rahul - AAuth WG started (weekly, Mondays 1pm) - does it have an impact on AuthZEN? Also POPPY - gaps vs COAZ-MCP (e.g. POPPY has a unique session ID for third-party agentic sessions, COAZ has no equivalent). Wants eyes on it next year; AlexO happy to give it agenda time when ready
- Omri: What is the next interop? None since Dec 2025; AuthZEN missed out on the Gartner IAM one. If the AIM WG is doing one in London, can we get involved - COAZ-MCP and OAuth issuance (e.g. ID-JAG minting decisions) are obvious scenarios
    - Anishma - EmpowerID/Omada + PlainID (Vladi) already do a PDP call via AuthZEN on ID-JAG issuance
    - Omri: please review the WG issuance drafts and give feedback - if everyone is already doing it, do it interoperably
- AlexO: 2027 goals include getting drafts to Implementer's Draft, launching certification and cutting the errata


## Action items
- AlexO - review Omri's PRs on the COAZ-OpenAPI fork
- AlexO - run the latest Cerbos release through the certification harness (w/c 22 Dec) and send Edmund the record
- AlexO + Edmund - schedule an early-January certification session; announce in advance and invite the ~18-19 interop PDP implementers (incl. Giulio)
- AlexO - organize a Gartner AuthZEN briefing in the new year (Eric, Nat, Zachary)
- AlexO - put 2027 priorities on the 7 Jan agenda
- Omri - PR adding COAZ-RAR to the profiles subdirectory (Makefile etc.)
- AlexB - update #813 (SHOULD/MAY on search vs evaluations) and prepare a deck for January; confirm 7 Jan availability
- Patrick Parker - post his comment on #813
- AlexB, Vladi, Patrick Parker, Anishma, Atul - run implementations through the certification harness and send links
- Edmund - let Gail know Bloomberg is unlikely to certify
- Patrick Farry - share the OIDF participation agreement link
- Atul - bring the OIDF-wide IANA registry to the January board meeting
- Rahul - bring POPPY / AAuth gap analysis when ready
- Everyone - send errata nitpicks now; review COAZ-RAR and the issuance drafts

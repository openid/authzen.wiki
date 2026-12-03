# Meeting Notes - 2026-12-03

# Attendees
* Alex Olivier (Cerbos)
* Nate Yocom
* Sagar Kangutkar
* David McNeely (Delinea)
* Karl McGuinness
* Omri Gazitt
* Roland Baum [confirm surname - transcript has "Roland Bonsai"]
* Edmund Jay
* John Jiang
* Rahul Raj (T-Mobile)

Apologies: Atul Tulshibagwale, Alex Babeanu (Indykite), David Brossard (Axiomatics) [confirm]


# Agenda
1. ARAP: Privileged Access use cases (David)
2. COAZ framework: for_each fan-out for evaluations entries (Omri)
3. COAZ-RAR (Omri)
4. DEFERRED - COAZ-MCP: filtering list results with Search (AlexB)

## New folks
- Sagar Kangutkar - met AlexO at the IIW workshop in Mountain View. Sent a request to join the WG a few weeks ago, not yet approved. **AlexO to ping Mike Leszcz (OIDF) on Slack**


# Actions from last week
- AlexO - Certification profile updates merged. Certification portal is published and ready for the first batch; everyone who has already run the tests will need to re-run. Spec now points to it (staging environment)
- AlexO - MCP spec rename landed and updated bindings
- AlexO - Next batch of errata updates landed on working branch. A couple more issues were raised yesterday that still need addressing - aim to cut a clean errata version in the new year
- Omri - PR to the framework for forEach (https://github.com/openid/authzen/pull/810, discussed below)

# ARAP: Privileged Access use cases (David)
Walkthrough of the PAM flow, following the mailing list thread "Recommended updates for ARAP based on Privileged Access use cases". Deck: "Privileged Access on ARAP - an implementation report and a proposed AuthZEN Privileged Access Profile" (8 slides)

- Privilege world is set up more for zero standing privilege (ZSP) - every privileged session starts with a denial, so the ARAP requestable-deny flow gets used a lot
- When you get a trouble ticket for a server - you need to get approval to access it. Could be SSH, RDP, a web admin UI, a client (e.g. SQL Studio) etc.
- With infra there might not be a single URL - you may need a private IP, a public address, or a VPN
- Identity: often can't log on with your own identity - may require checking out a credential from a vault, a JIT local account, or getting extra rights for your local/federated account (common on workstations, e.g. to install software)
- Limited window and intent need to be applied (e.g. "for the next hour" or "for this one operation", plus business justification)
- Five questions a privileged request answers that an app request doesn't: interface, path, identity, privilege, window/intent
- Question: does this fit as part of AuthZEN core or the ARAP profile? Some of it depends on how much ends up in the ARAP catalog - may need to propose extra catalog attributes
- Need to understand human vs agent request - for agents, identity and privilege matter even more, as do the controls on release
- What happens when the result is allow but require session recording
- Karl: Goal of ARAP was to support agent first but then broaden to PAM/IGA etc. This proposal aligns with the agent use cases - agent hits a resource, is denied, requests the permission and it is bound to the task/time window rather than standing permissions
- Karl: Separating out an ARAP problem, vs catalog, vs core problem or a profile of context/actions etc. Core is meant to be a general substrate; catalog was pulled out of core deliberately
- Karl: We need to likely define schemas for the different domains over time (as with COAZ mappings for MCP) to get PEP/PDP interop
- Gaps (G1-G6 mapped onto the 5 ARAP steps: evaluate & deny, submit request, approve, release, re-evaluate/enforce)
    - Gap 4 - Approval requirements: roles, approver count, humans required, drivers
    - Gap 1 - Run-as identity and preference https://github.com/openid/authzen/issues/809
    - Gap 5 - Privilege level and command set
    - Gap 4 - Approval records with roles
    - Gap 6 - Conditions: recording, shorter window, fewer commands
    - Gap 3 - Brokered session, SSH cert, creds, checkout, JIT account, native grant
    - Gap 5 - Ordered scope: step down without a new request
    - Gap 2 - Revocation event and re-check interval https://github.com/openid/authzen/issues/811
    - Explicitly out of scope: risk scoring, approver selection, workflow, autonomy levels, policy languages. Handshake, binding model and protocol invariants unchanged
    - David will file the remaining gaps (G3-G6) as GitHub issues
- David: in PAM, approval usually goes to the asset owner (business/tech/data owner from inventory or IGA), not the requester's manager. For an agent, possibly both the asset owner and the human sponsor
- Karl: The approval workflow isn't part of the protocol. ARAP models an Access Request Service plus PEP and PDP roles; approval routing (who approves, multi-party) is intentionally out of band. The protocol only covers deny-but-requestable, submit, and poll for completion. Not clear why G4 needs to be in the protocol
    - David: agreed it's part of the solution, not necessarily the protocol - need to get terminology crisp
- Omri: Ask seems to be about guidance on the mapping information models, not a protocol change (bar for that is very high). Good first step would be writing down the PAM domain model and proposing a mapping to the AuthZEN model (SARC) for each step that involves an AuthZEN exchange - an AuthZEN profile, similar to the OAuth profiles. Could then work with other PAM vendors on a standard
    - David has already started drafting a Privileged Access profile, not yet submitted [confirm speaker]
    - Omri: standardizing that profile in this WG would be a scope question - would want to see a set of vendors come in wanting interop
    - David: Delinea does both privilege decision and enforcement, and calls out to other vendors (IGA, ITSM) for approval
- Karl: Good to have a reference deployment model of where is PDP/PEP/ARS/PAM etc
    - In PAM a broker component (e.g. SSH proxy) acts as the PEP - very different from an HTTP gateway PEP; many PEPs can share one PDP and ARS
    - Ecosystem value is shared PEPs (e.g. a VM that discovers a common PDP). If it's all your own code and you only want to externalize requests to an ARS, that's not how ARAP is modeled today - it's a requestable deny on top of an AuthZEN request. Could be explored
- Next: David to share slides (AlexO to add to AuthZEN Google Drive and these notes), and bring the PAM information model / SARC mapping back to a future call


# COAZ framework: for_each fan-out for evaluations entries (Omri)
- https://github.com/openid/authzen/pull/810
- Follows the IIW / CEL discussion - not relitigating the decision to keep CEL mappings
- For when operations have arrays - the static mapping starts breaking down. Need a mechanism to be able to explode those out to get a decision for each.
    - Today (framework §2.6) the envelope fixes the number of decisions and lists go into `context` for the policy to iterate - poor fit for relationship-based PDPs; decision-critical data should be in subject/action/resource
    - Case 1: COAZ-MCP `subscriptions/listen` with N resource URIs (#735 put them in `context`; this makes each a `resources/subscribe` evaluation)
    - Case 2: tool with an array argument, e.g. `move_files` with files [q3, q4] + destination = 3 evaluations (read each file, write destination)
    - Case 3: COAZ-RAR array-valued `authorization_details` entries (e.g. HelseID care units)
- Bindings can opt-in to support for_each - template stays a literal. no nesting. must be bounded (binding sets a max, protects the PDP). decisions come back ordered and all must permit (unless the binding overrides). Exceeding the max or producing zero evaluations is a mapping error and fails closed. Adds new §2.7.1, no CEL extension needed
- Filter/map: no extra keywords - the for_each value is an expression, so CEL `filter`/`map` macros choose the list; the entry body is the map step
- Karl: feels like defining a templating language. Had to build this at Okta. for_each is the first keyword of a templating layer separate from CEL - and implementers can't just use a standard templating library + CEL SDK
    - Omri: only the one keyword is needed for the current cases (subscriptions, MCP array args, RAR); templating libraries would be overkill
- Karl: scope concern - splitting tool calls up and preprocessing starts to process semantics; same "when do I need to run code" question as HTTP gateways
    - Omri: already in scope (the `move_file` source/destination example is in COAZ-MCP today). The resource owner (MCP server) writes the mapping; the PEP needs no inside knowledge of the payload. COAZ-REST/OpenAPI is coming next - why it's a framework, not MCP-specific
- AlexO: no-nesting still gives pause - there was a double-nested array in a RAR example
    - Omri: separate proposal for that - it's a narrowing/reassembly case (return the permitted subset), not all-must-permit
- AlexO: a PEP (e.g. Agent Gateway plugin) now needs a CEL library plus foreach handling. Omri: yes - one more preprocessing step on top of finding `$` expressions
- Naming: `$forEach` vs `forEach`
    - AlexO suggested a `$` prefix so it stands out; Karl: a processor that doesn't understand for_each would see the `$` and evaluate it as CEL
    - Decision: plain string literal `foreach`, no `$` prefix
- Implementations: AlexB has a COAZ-MCP implementation at Indykite; David B about to start one for Axiomatics; AlexO to update the Agent Gateway one
- Outcome: **AlexO to approve/merge #810**


# COAZ-RAR (Omri)
- https://github.com/openid/authzen/pull/815 (token issuance binding hook that COAZ-RAR depends on)
- Presented at IETF OAuth session - questions about how the resource domain and the authorization server talk to each other. RAR is starting to wade into this.
- COAZ-RAR is to RAR (RFC 9396) what COAZ-MCP is to MCP
- Today AS and RS are disconnected: AS issues tokens with no externalized policy; RS uses a coarse scope or asks a PDP on its own. Proposal: both are PEPs against a shared PDP - AS asks whether/how to issue (AuthZEN batch -> decisions + `context.issuance` -> narrowed token), RS decides each call
- Mapping from RAR `authorization_details` to SARC
- Most AS have support for an external hook during token issuance. Work of the OAuth issuance profile is for this. This spec is for the RAR calls
- Other specs are now building on RAR so we need to support it (Omri and David B pushed back on RAR in 2023-24; now accepting it is how clients ask for fine-grained grants)
- Be able to scope down the token via an evaluations call - standard RAR shape (type, locations, actions, datatypes) maps cleanly to cells; e.g. 2 true / 2 false narrows the grant to only the permitted entries, never widens
- Issue is that there is no standard structure for the items in the authorization_details array - most real types use custom members (e.g. `permissions`, `patient_identifier`) the issuance profile can't see
- RAR metadata spec is in draft at IETF (draft-ietf-oauth-rar-metadata-remediation) - a type definer can also define a JSONSchema so an AS can return it with the 401
- The RAR metadata can hold the COAZ mapping - proposed `authzen_mapping` extension on the type metadata entry (analog of `_meta` in COAZ-MCP); working with Yaron Zehavi [confirm] in the OAuth WG on opening up the schema
    - Inputs: `detail`, `cell`, `token`, `params`; `subject.id` is anchored to the token subject so a type can't name someone else
    - Examples: payment_initiation (amount/currency on the action, creditor IBAN as resource), HelseID patients (uses for_each), RFC 9396 files (`authzen_cells` overriding the iteration with `permissions`, narrowed in place)
    - 16 test vectors generated from a prototype
- Karl: high-level approach tracks. Narrowing deserves a deep dive - may be generic OAuth metadata rather than AuthZEN-specific
    - Omri: agreed - OAuth already has narrowing as part of delegation semantics. COAZ's all-or-nothing permit may not fit every domain; narrowing wants the permitted subset back
    - AlexO: links to a common theme across profiles AlexB wanted to raise
- Depends on #810 (for_each) and #815 (issuance binding hook - small PR, needs one approving review). **AlexO to review #815**
- Rahul: also working in this area, the deck will help
- Outcome: Omri to send the deck + editor's copy to the mailing list; adoption vote proposed for the 10 Dec call


# [DEFERRED] COAZ-MCP: filtering list results with Search (AlexB)
  - https://github.com/openid/authzen/pull/813


## Action items
- AlexO - ping Mike Leszcz on Slack re Sagar's WG membership request
- AlexO - approve/merge #810 (`foreach`, no `$` prefix)
- AlexO - review #815 (issuance binding hook) to unblock COAZ-RAR
- AlexO - add David's PAM/ARAP slides to the AuthZEN Google Drive and these notes
- AlexO - announce COAZ-RAR adoption vote for 10 Dec
- AlexO - update the Agent Gateway COAZ-MCP implementation
- David McNeely - send slides to AlexO; file the remaining gaps (G3-G6) as GitHub issues
- David McNeely - write up the PAM information model and SARC mapping per ARAP step; bring back to a future call
- Omri - send COAZ-RAR deck and editor's copy to the mailing list
- Everyone - review #810 and #815; review COAZ-RAR ahead of the vote

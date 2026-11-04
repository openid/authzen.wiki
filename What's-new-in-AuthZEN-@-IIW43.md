## Recap: AuthZEN 1.0
- Core model: **subject, action, resource, context (SARC) → decision**
- Endpoints:
    - `evaluation`: single decision
    - `evaluations`: batch of decisions
    - `search`: 3 endpoints. Which resources can a subject act on, which subjects can act on a resource, which actions a subject can take on a resource
- Metadata document follows the OAuth `.well-known` pattern (like protected resource and AS metadata). The PDP also has an OpenAPI spec
- Architectural principle: OAuth/OIDC took authentication out of app code; AuthZEN takes authorization out of app code

## Q&A on the basics
- Q: Can Claude create an AuthZEN PDP?
    - Yes, probably. Point it at the spec. Your mileage may vary: it may not know enough on its own, but combining the two session slide decks probably gives it enough
- Q: When you are talking about context, what does it mean? Agentic?
    - Here it means information that is not subject, action or resource
    - Things like IP, time of day, authentication state (ACR)
    - The PDP is a black box: 4 inputs (SARC) plus external data (LDAP groups, relationship graph, attribute store) → policy → decision
- Q: Are they policy?
    - No, this is just the API message format
    - The authorization system is a black box to the protocol. No policy language is specified. A compatible PDP could be hand-coded C or assembler
    - Linux could take its authz for inodes and externalise it: ask a PDP "can this user open this file for reading?"
    - Any system that needs to ask "can S do A on R given C?" can use AuthZEN
- Q: In financial transactions, where would temporal context like credit card usage go?
    - Either context you inject (e.g. how many times this was tried) or data from a PIP
    - A PIP is anything that supplies data needed for the decision: risk systems, group membership, relationships (e.g. Google Drive's user/group/folder/doc graph)
    - A policy could deny if the card was tried 10 times in the last few minutes
    - Today you'd hand-write that logic. AuthZEN lets you externalise it, in a declarative or imperative system. AuthZEN is how the PEP calls the PDP

## Adoption
- 7 interops run over the past few years, across 3 scenarios:
    - **Resource server** calling a PDP: 17 PDPs took part
    - **API gateway** as PEP ("can this user invoke this endpoint?"): 7 gateways
    - **IdP**: used AuthZEN search during token issuance to decide what goes in the token
- Search was also demonstrated
- 1.0 is now final

## What's next: Profile family
Four areas extending 1.0:
1. How to extend the core (extensions + obligations)
2. Metadata so intermediaries can build AuthZEN calls (COAZ, first binding MCP)
3. OAuth AS using a PDP when issuing tokens (OAuth profiles)
4. Access Request and Approval Protocol (ARAP): requestable denials

### Extending the core
- **Obligations**
    - How do the PEP and PDP know what's supported?
    - AuthZEN 1.0 has no obligations. They come from XACML (about 25 years old, ABAC, SOAP/XML era, a less-implemented cousin of SAML)
    - Decisions aren't always binary: a **"YES BUT"** answer. Good when there is tight coupling and trust between PEP and PDP
    - e.g. YES BUT do a step-up, or YES BUT notify an approver/manager first
    - Left out of 1.0 on purpose and built as an extension
- **Extensions**
    - A common way for profiles to add request and response members, and for both sides to negotiate what they support
    - The problem: 1.0 says you can ignore anything you don't understand. A PEP that doesn't know obligations would silently drop a "yes but"
    - So a negotiation is needed: PDPs must know the PEP can enforce the obligations they return
    - PEP declares the extensions it supports, PDP replies with its own, and the intersection is the agreed capability set
    - Lets old clients fail gracefully: if the PEP doesn't list obligations, the PDP won't send a "yes but" and responds accordingly
    - Q: Where does AMR fit in this?
        - Something that goes in context, which policy can use for the decision
        - e.g. the PDP sees the AMR/ACR isn't strong enough → decision true + an obligation to step up. Only safe if negotiation confirms the PEP understands it

### Mapping protocol (COAZ, "Compatible with AuthZEN", aka Cozy)
- Framework: defines how to map one information model (MCP, OpenAPI, RAR...) onto AuthZEN SARC, so any PEP/intermediary can build the call
- Bindings come with a **default mapping** plus a **custom mapping** override (initially CEL). With nothing configured, the default applies
- Output is an AuthZEN `evaluation` or `evaluations` call
- **Trust anchor**: at least one attribute in each binding must come from a trusted source, in practice the token (e.g. subject from the `sub` claim)
- **Fail safe**: if the mapping can't be done → deny
- **MCP binding**
    - Maps MCP JSON-RPC messages to AuthZEN calls, using metadata on the tool definition (`_meta` → zen mapping; the shape mirrors an evaluation request)
    - Example `get_customer` tool: subject type literal + id from the token `sub`; action as a literal; resource pulled from the tool call params
    - Because it is metadata, an MCP/agent gateway or proxy in the middle can read it, do the conversion, call the PDP and allow/deny without reaching the downstream MCP server
    - The binding covers every message in the MCP stack. Expect changes as the MCP spec evolves
- **OpenAPI binding** (planned): like OpenAPI describing how to authenticate, the metadata would describe how to authorize
- **RAR binding**
    - RAR = Rich Authorization Requests (RFC 9396). Scopes are opaque, coarse strings (`files.read`). RAR adds structured `authorization_details`
    - New IETF draft defines a metadata format for RAR structures; this is where a COAZ binding fits
    - The AS can consume the RAR request and map it into an AuthZEN call
    - A RAR request could say the token is only for debit from account 1, credit to account 2, up to $500
    - The AS talks to the PDP to check whether the token can be issued
    - The RS talks to the PDP to check the actual transaction (e.g. wire $250 now: the token allows it, but the RS still asks "is this OK now?")
    - The same metadata drives both the AS and the RS as PEPs

### OAuth
- Three places to plug in a PDP: coarse-grained at the AS/IdP (issue a token?), the API gateway, and the RS
- Maps the token request to AuthZEN SARC:
    - Subject: from the AS's authorization record (the user the code was issued to)
    - Resource: from the `resource` parameter, type `audience`
    - Context: client ID (e.g. an agent), ACR
- Example use: org policy "no agents may access this kind of resource" applied at token redemption
- Q: Wouldn't it be easier to ask the PDP during the authorize request?
    - Yes, both work. The example just uses the token endpoint
- The mapping fans out into separate evaluations for issuance and for which claims to include
    - **Gate tuples** (type `audience`), fatal: issue an access token? issue a refresh token (offline_access)? A no here = no token
    - **Scope tuples** (type `protected resource`), non-fatal: include `files.read`? `files.write`? `files.delete`? Results shape the token
- Doesn't replace the AS's own authorization records/consent. It adds a final organisational policy check right before issuance
- This allows an AS today to call out to any AuthZEN PDP rather than handcrafted logic
- Q: In the example the first two actions are mandatory? How is it evaluated?
    - AuthZEN has a way of setting the evaluation semantics; all evaluations run independently
    - The profile defines gate vs scope tuples (by type), and the AS must handle the response correctly
- Q: How the client is authenticated is important context (public client, native client, secret vs other method). How does that get passed?
    - Not in the spec today. File an issue in the AuthZEN repo
- Q: Does the spec limit how many resources? Is length/bloat a concern?
    - OAuth lets you request a token for more than one resource
    - The profile builds the cartesian product of scopes × resources, and the AS consolidates results (similar to the existing RFC for per-resource scopes in tokens)
    - The spec's security considerations say the AS should cap the number of evaluations. This matters with RAR (locations × types × data types gets big)
- Profiles:
    - **Token Issuance**: use a PDP to decide whether a token should be issued
    - **Token Exchange**: use a PDP to decide whether a token exchange is allowed
    - **Authorization Claims**: use a PDP to decide which claims go into a token
- Deep dive the next day: "Authorization and Agents" (OAuth + AuthZEN for agents)

### Access Requests
- **ARAP** (Access Request and Approval Protocol). Suite of specs led by Paul McGuinness
    - **Requestable deny**: the PDP returns deny, plus a structured "requires approval" response saying how to remediate. **"NO BUT"** (vs obligations' "YES BUT")
    - Pre-AI use: get your manager's approval. AI use: human in the loop for agent actions
    - Response includes an identifier for the access request tied to that SARC evaluation
    - **ARS** (Access Request Service) can be a component separate from the PDP (alongside PEP / PDP / PAP / PIP), with its own protocol for handling the approval
    - Approval could be manual (manager clicks), a workflow engine (auto-approve), or LLM-as-judge. Doesn't have to be a human
    - On approval you get a token or proof. The PEP re-sends the **same evaluate call** with that evidence in context, and the PDP allows
    - Spec family also covers:
        - **Actor**: modelling delegation chains (agent denied → getting approval)
        - **Bulk**: approvals across many actions, where some or all need approval
        - **Callback**: poll vs notification for approval status (still evolving)
        - **Catalog**: library of approval types; the PDP can return the workflow/UX to show the user
    - Q: When obligations vs ARAP?
        - A: obligations for things that are synchronous like step-up. The PEP can redirect immediately and retry
        - ARAP for asynchronous, open-ended processes (could take a day or a week, or never be approved; the PEP may log a ticket and wait)
        - An audience member framed it as obligations for less-sensitive ops, ARAP for sensitive ones. Presenters said that's one way to see it
- **AROP** (Access Request OAuth Profile)
    - Binds ARAP to existing OAuth async mechanisms. Three options:
        1. **Deferred Token Response**: new OAuth draft. The AS says "defer, come back later" and the client keeps polling
        2. **CIBA**: client-initiated backchannel auth (e.g. push to your phone)
        3. **Transaction authorization challenge**

### Putting it together: agent scenario
1. Agent wants to call an MCP tool
2. Gateway reads the COAZ metadata from the MCP server and builds the AuthZEN call (user + agent/client + tool)
3. PDP denies, but the deny is requestable (ARAP)
4. Gateway (PEP) raises an access request with the ARS
5. User approves through CIBA, and the approval completes as a token
6. ARS re-queries the PDP with the approval → allow
7. Gateway retries with the new token → allowed
- Q (observability/debugging across many APIs): each system keeps logs. A big point is to stop agents banging their head against every door: metadata tells them how to ask correctly, and there's a defined path for user-in-the-loop approval

## Resources
- Slides for both sessions (this one and the 2pm AuthZEN 101) are in the IIW session notes/proceedings
- AuthZEN Working Group page has interop results and OAuth+AuthZEN deep-dive notes
- Posting to the mailing list needs the OpenID Foundation IPR agreement (you can sign as an individual)
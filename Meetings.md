# Meeting Notes - 2026-11-19

# Attendees
* Alex Olivier (Cerbos)
* Alex Babeanu (Indykite)
* Dave Hyland
* Alec Henninger (Red Hat)
* Nate Yocom
* Rahul Raj (T-Mobile)
* Robin Monks
* Andrii Deinega
* Vladi Berger
* Omri Gazitt
* Edmund Jay
* David Brossard (Axiomatics)
* David McNeely (Delinea)
* Roland Bonsai

Apologies: Karl McGuinness (IETF 127)


# Agenda

1. Updates from last week's actions
2. Extension Framework (AlexB)
3. Obligations update (AlexB)
4. In-person meeting at .well-known OIDF conference (London, Feb 2-4)
5. Draft spec updates

## New folks
- Robin Monks - joined after meeting OIDF folks at IIW. Was in an early OIDC WG back in the Mozilla days; recent work is consulting in healthcare. Interested in portable patient/user preferences done properly with standards. Member, paperwork signed. Listening in for now (robinmonks.com)
- Andrii Deinega - works in the identity space, occasional contributor. Agreement signed a long time ago
- David McNeely - CTO Delinea. Member since the early days. Has PAM use cases for ARAP, will bring them to the group in a couple of weeks


## Updates from last week's actions

- COAZ-MCP - updated to point to latest spec version and default mappings, closed off last issues with metadata
    - https://github.com/openid/authzen/pull/735
    - https://github.com/openid/authzen/pull/734
- Certification scenario - outstanding issues covered https://github.com/openid/authzen/pull/793 + 2 new ones from Edmund (also covered)
- Errata to 1.0 https://github.com/openid/authzen/pull/792

## Certification
- Edmund's issues taken care of by AlexO - mostly clarifications of the certification scenario (e.g. the authentication handling discussed last week). Once the changes are merged we need to run the errata process to publish the updated 1.0
- Edmund: most changes are implemented and merged to master. Anything that differs from the original draft (errata changes) only triggers a warning rather than a failure for now. Waiting on the final push to the prod servers - release most likely next week
- Everyone: please test and send Edmund your results link so we get an accurate count. Need 3-4 implementations passing, plus WG consent, to declare it good to go
- Edmund will send the link to the STG server so it can be tested ahead of time too - David B's team is ready to run the new suite
- https://staging.certification.openid.net
- Need Edmund or chairs to approve the certification PR (#793) to close it out; the errata PR (#792) goes into the working errata branch once merged

## COAZ MCP

- Change since last week: versioning added so the binding points at the correct spec version
- Dangling issues (mailing list + inline PR comments):

1. Pass-through requests (e.g. server initialize, now discover; notifications): nothing to authorize?
    - [David B] Spec says some pass-through endpoints skip the PDP. His original argument was to let the PDP decide; counter is the overhead for things not worth securing. Should a config format be defined for PEPs to list what is skipped/passed through? Difficulty: config formats are different for an MCP gateway vs an API gateway vs a SharePoint PEP etc. Writing the policy for it would also be clunky (paths aren't guaranteed stable, policy would have to detect the ID). Suggests softening to "may be passed through" rather than must/should - purists can still call the PDP for everything
    - [Omri] Many distributed systems have an unauthenticated bootstrap/discovery step; protected resource metadata / .well-known is another pattern. Honour it protocol by protocol - for MCP, initialize (now discover) should be pass-through
    - [Rahul] Similar in their implementation - discovery is pass-through. They split public vs confidential resources: public is allowed, confidential goes through the rest of the checks, but all is decided in the PDP, not the PEP
    - [AlexO] Would rather change the wording than define metadata/config - the Agent Gateway and LiteLLM plugins he's written would never share a config format. Spec has no default binding for pass-through messages; implementers choose to pass through or send to the PDP. **AlexO will propose the change**
    - [Rahul] Has found places where the COAZ-MCP mapping breaks with POPpy (POPpy sessions/IDs from agent authentication). Still testing, will share findings in a couple of weeks

2. [Omri] forEach / fan-out. Deck from last week proposed removing the CEL mappings - not re-opening that closed topic (decision was to keep CEL). See comment: https://github.com/openid/authzen/pull/735#discussion_r4622993303
    - Proposal: an `evaluations` array with one explicit evaluation (e.g. subscribe) plus a `forEach` over the subscriptions/notifications, each using a resource-level action. Enables fine-grained authz per subscription rather than stuffing everything into `context`
    - Each distinct AuthZEN SARC object should be listed explicitly using the 5 required fields (subject type/id, action name, resource type/id); batched `evaluations` already supports this
    - [AlexO] Same problem exists in the RAR binding (fan-out over the `authorization_details` array), so `forEach` needs to be a framework concept, not per binding
    - Framework today assumes the shape of an evaluations call is literal/bounded - need to lift the restriction on knowing the cardinality of the request objects ahead of time. **Omri will submit a PR to the framework for the `forEach` change** - get it through ASAP to unblock COAZ-MCP and RAR towards Implementer's Draft
    - A CEL processor is required anyway (bindings contain CEL expressions), so `forEach` is not an additional burden
    - Implementers of COAZ-MCP: please review the `forEach` concept - it's neither plain CEL nor a straight evaluations call

[Omri] Waiting for the latest COAZ PRs to land before submitting the COAZ-RAR PR, so it can use `_meta` and the other changes consistently (bit of a circular dependency since RAR also cares how `forEach` lands)

3. [David B] 404 vs 403 on unauthorized MCP access: in principle a deny should not reveal whether the resource exists. In practice for APIs it has been customer preference. GitHub returns 404 in that case on private repos ([Andrii]) - confusing when you just forgot to log in. MCP uses JSON-RPC codes (-32001 access denied ≈ 403, -32002 resource not found ≈ 404) [confirm codes]. Maybe we just add some wording to the COAZ spec that some implementations are stricter
    - [Rahul] In testing, has mostly seen 404s
    - [David B] Also a word of caution: dumb API clients / thick UIs can break on unexpected denies (e.g. the Mattermost Electron app with a PEP in the middle)
    - [AlexO] The error string is more important than the code, as it feeds the next turn of the agent loop. MCP's signal is often just `isError`. Need to prevent agent loops - a 404 may encourage the agent to find another route, a 403 may make it stop, and it'll vary by model
    - [Nate] Maybe leave it open and just say must not return success. Check what the HTTP spec says
    - [Dave H] Was looking at 401 vs 403: 401 = token no good (re-authenticate), 403 = token fine but no entitlement/access. 403 has meaning for access and leaves room to return a hint for consent/entitlement uplift (multi-party consent, delegation). Look at how a client may resolve the issue
    - [AlexB] 401 is resolvable by re-authenticating; 403 needs a change in policy, state or data
    - [David B] Maybe wording should say that a 403 doesn't imply the resource exists
    - [AlexO] Need to map whatever we land on to what MCP clients actually support - much more naive than HTTP clients
    - [Alec] On 404 vs 403, I often defer to this guidance: https://google.aip.dev/211#rationale which I find reasonable
    - [David McNeely] For sensitive targets and privacy you may not want to reveal the resource exists at all (same debate in Delinea's password vaulting team). Should be enforced at the PEP level, per asset sensitivity. Need guidance on how ARAP would deal with a 403 response - take up with the ARAP folks
    - [Dave H] If information about remediation goes back on a 403, does that overlap with advice/obligations? [AlexB] Should stay decoupled - you can attach an obligation (e.g. notify on access attempt) but it doesn't change the obligations work
    - [AlexO] We'll need to align all these specs, ARAP is still changing a lot. Revisit with David McNeely in a couple of weeks
    - Outcome: PEP decides per message, based on the sensitivity of the asset, whether to return the 403 or 404 equivalent; must not return success. AlexO's snippet in chat captures it
    - **David B will add the wording as a review comment on #735**, AlexO to fold it in


## Obligations
https://github.com/openid/authzen/pull/697
- [AlexB] Is now standalone - doesn't have the extensions protocol embedded; the two PRs no longer refer to each other. Includes the negotiation protocol. Approved by David B (and AlexO). Ready to merge
- [AlexB] There is a custom obligation type supported - down to the implementers to do as they need (incl. any negotiation). Custom obligations aren't meant to be interoperable; PEP and PDP must agree. Gives flexibility without waiting on a new profile. Answered Michiel's comment on this

Decision: Merge in the obligations (no objections) - next step towards a draft / Implementer's Draft

## Extension Framework
- [AlexB] Don't think we need the extension profile anymore - it is too limiting and was very specific to obligation negotiation. Currently just Karl's text copied in. We should be looking at extensions on a case by case basis. Options: change and merge, or close the PR
- [AlexO] (on behalf of Omri, from IIW discussions) Some tenets/invariants are worth stating somewhere, not necessarily a spec: stick to the 5-tuple, don't shove everything into `context`, make sure things have proper homes so profiles don't clash
- [AlexB] Disagrees with restricting to SARC - a profile adding a 6th element is fine as long as it's backwards compatible
- [AlexO] Need to make sure we cover backwards compat - e.g. a 1.0-certified PDP getting a request with an extra field, and blessed Protobuf/JSON Schema encodings. Current spec likely says that's a 400 (invalid request)
- Agreed: a PDP that doesn't support an extension should return 400, not silently ignore it (a profile may depend on that data)
- Outcome: not needed now. If many more profiles come in, document these rules (likely a short backwards-compat rule rather than a framework doc). Revisit when Karl and Omri are present


## In-person meeting at .well-known
- OpenID Foundation conference, Feb 2-4, London (County Hall Hotel). Every WG gets at least a 1 hr working session https://openid.net/events/openid-well-known-2027/
- Need to raise additional sessions/topics - there's a CFP-style form (not a formal CFP) so the organisers can allocate space. Send ideas via any channel and AlexO will put them forward
- Who's planning to be there? Any additional sessions?
    - Dave Hyland, David B (Axiomatics is sponsoring)
- Certification bash - get PDPs certified on the spot
- MCP Interop (assuming the profile is close enough) - similar to the Gartner interop
- Panel/talk on authorization for AI (David B)

## AOB
- Alec - getting contributor agreement for Red Hat/IBM. Went through IBM already, but Red Hat's process requires the IPR agreement via DocuSign. Will email Mike Leszcz (OIDF), who also needs to approve IPR before Slack/mailing list access (Alec's October request went unanswered). AlexO can chase Mike on Slack if it stalls
- No call next week (US Thanksgiving)

## Action items
- AlexO - propose pass-through wording change in COAZ-MCP ("may be passed through", no default binding)
- David B - add 403 vs 404 wording as a review comment on #735
- Omri - PR to the framework for `forEach` (lift the cardinality restriction)
- Edmund - send staging certification link; announce the prod release (expected next week)
- Implementers - run the certification suite and send Edmund your results link
- Chairs/Edmund - approve the certification PR (#793)
- AlexB - merge obligations PR #697; close or park the extension framework PR
- Everyone - send session ideas for .well-known; let AlexO know if you're attending
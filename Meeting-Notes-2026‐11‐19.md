# Meeting Notes - 2026-11-19
# Attendees
* Alex Olivier (Cerbos)
* Alex Babeanu (Indykite)
* Dave Hyland
* Alec Henninger
* Nate Yocom
* Rahul Raj
* Robin Monks
* Andrii Deinega
* Vladi Berger
* Omri Gazitt
* David Brossard (Axiomatics)
* David McNeely (Delinea)


# Agenda

1. Updates from last week's actions
2. Extension Framework (AlexB)
3. Obligations update (AlexB)
4. In-person meeting at .well-known OIDF conference (London, Feb 2-4)
5. Draft spec updates

## New folks
- Robin Monks - joined after IIW. Healthcare space. Portal preferences
- Andrii Dei 
- David McNeely - CTO Delinea


## Updates from last week's actions

- COAZ-MCP - updated to point to latest spec and default mappings, closed off last issues with metadata and 
    - https://github.com/openid/authzen/pull/735
    - https://github.com/openid/authzen/pull/734
- Certfication scenario - outstanding issues covered https://github.com/openid/authzen/pull/793 + 2 new ones from Edmund
- Errata to 1.0 https://github.com/openid/authzen/pull/792

## Certification
- Edmund's issues taken care of by AlexO. Once the changes merged we need to tackle the errata.
- Edmund: most changes are updated. Errata changes will just trigger a warning for now. Waiting for final push to Prod servers. Everyone: please test ! Release most likely next week. 
- Edmund will send the link to the STG server so it can be tested ahead of time too.
- https://staging.certification.openid.net

## COAZ MCP

- Dangling issues:
1. pass-through requests: nothing to authorize? No changes yet. [David] Spec says that some pass-through endpoints should skip the PDP. Should a config format be defined for PEPs to enable some "things" be configured as pass-through. Difficulty: config formats are different for MCP vs HTTP vs... [Omri] Distributed systems have a bootstrap that is unauthenticated. Protected metadata is another pattern. We need to choose the right pattern for MCP. Unauthorized makes more sense for passthrough. [Rahul] Public vs Private policies, but all is decided in PDP, not PEP. [AlexO] Would rather change wording, leave choice to implement check in PEP or PDP. WIll propose the change.

2. [Omri] Deck from last week, remove CEL mapping. Not going to re-open this closed topic. See comment: https://github.com/openid/authzen/pull/735#discussion_r4622993303 -> have an evaluations array with "ForEach", enables fine grained auth. Each distinct AuthZEN SARC object should be listed expicitly. `evaluations` is also available. Need to list the restriction for knowing the cardinality of the request objects every time. Will submit PRD for the `forEach` change. CEL processor is required anyway so `forEach` is not an additional burden.

[Omri] waiting for the latest COAZ PRs for the COAZ-RAR PR. 

[DavidB] 404 vs 403 on unathorized MCP access: we should not reveal whether the resource exists or not. Github returns 404 inb that case, on private repos ([Andrii]). MCP uses different numbers (3003 ?) - Maybe we just add some wording to the COAZ spec that some implementations are stricter.

[AlexO] The error string is more important as it feeds the next message. But need to prevent Agent loop, encourage the Agent to find another route.

[Nate] Maybe leave it open and just not return success. Check the HTTP spec.
[DaveH] Was looking at 401. 403 has meaning for access. 
[DaveB] Maybe wording should say that a 403 doesjn't imply the resource exists.
[DaveH] 401 vs 403, look at how a client may resolve the issue.
[AlexO] Need to map it to what MCP specified
[Alec] On 404 vs 403, I often defer to this guidance: https://google.aip.dev/211#rationale which I find reasonable
[DavidN] For sensitive targets, and privacy, you may not want to reveal the resource exists at all. Should be enforced at teh PEP lvl. Need guidance on how ARAP would deal with a 403 response.
[AlexO] We'll need to align all these spec, ARAP is still changing.


## Obligations
https://github.com/openid/authzen/pull/697
[AlexB] Is now standalone - doesn't have the extensions protocol embedded. Ready to merge
[AlexB] There is a custom obligation supported - down to the implementers to do as they need. 
[AlexB] Don't think we need the extension profile anymore - it is too limiting. We should be looking at the extensions on a case by case basis.
[AlexO] Need to make sure we cover backwards compat

Decision: Merge in the obligations

## In-person meeting at .well-known
- Conference, 1st week of February. At least 1 hr AuthZEN working session https://openid.net/events/openid-well-known-2027/
- Need to raise additional session/topics.
- WHo's planning to be there? Any additional sessions ?
    - Dave Hyland, David B
- Certification bash
- MCP Interop

## AOB
- Alec - getting contributor agreement for RedHat/IBM
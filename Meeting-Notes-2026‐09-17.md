# Attendees
* Alex Olivier
* Alex Babeanu
* Jeff Lombardo
* Atul Tulishibagwale
* Edmund Jay
* Vatsal Gupta
* Dave Hyland
* Michiel Trimpe


# Agenda
- Obligations
    - Rolling in the negogiation

[Link](https://github.com/openid/authzen/pull/596/changes)

- COAZ-MCP
    - [Should context.agent be trust-anchored when derived from the validated token?](https://github.com/openid/authzen/issues/612)
    - [How to represent both agent OBO human and agent OBO itself in COAZ mapping](https://github.com/openid/authzen/issues/492) + [How is the identity of the user represented?](https://github.com/openid/authzen/issues/482)
    - [What about autonomous use cases, where the agent is running without a user principal?](https://github.com/openid/authzen/issues/483)
    - [How do OAuth scopes work with the coaz model?](https://github.com/openid/authzen/issues/487)
    - [New fields should be added to the _meta field](https://github.com/openid/authzen/issues/486)
- Certification - last version: @today (Sept. 17th, 2026) - Need stable PDP
- Reminder - Errata release of Authorization 1.0 - get your nitpicks added as issues on GH


# Notes
## Obligations 
- AlexB: New PR is up https://github.com/openid/authzen/pull/596/changes
    - If the PDP decides to respond with AuthZEN response along with the obligation in the context.
- Atul: Is it only in ALLOW or DENY response?
    - Michiel: Needs to be in the ALLOW use case - eg return a data base filter
    - Yes both possible
- AlexB: Profile describes some normative obligations - stepup, notification, session termination, and custom
- Atul: Is alerting the same as notification?
    - Could be - porposal leaves it open how its handled.
- Atul: Thinking more like a SIEM alert - is that a same a notification?
- Michiel: Custom should not be a type, rather a vendor namespaced
- Atul: Should we include advice also?
    - No - should be added to context
- Atul: Would like to see goto a URL as an obligation as ARAP/AROP is too complicated
    - You could have a webhook obligation etc
- Decsion: Merge PR as is and then continue iterating 

## COAZ-MCP
- AlexB: Agent identity should be out of scope. That is an OAuth problem. As long as we can reference token claims and map it then its not needed.
- Michiel: We have OAuth profiles in the works - does that cover?
- Atul: Increasingly decisions need to include the agent identity as well as the human identity. We can say its in the context somewhere but not standardize it. Would be useful to have a single place to put - where it comes from eg `client_id` of `act`. Some recognition in the OAuth WG to put the agent idenitfier. We either ignore it and let people define where it goes or we define the location in the context.
- AlexB: It would be redundant
- Atul: The token goes to the PEP not the PDP.
- AlexB: The MCP server needs a token with the delegation etc in it 
- Jeff: That was a big early dicussions - how do we wrap more than the subject. You can put all the claims in the context. Data points maybe coming from places other than token eg CIMD which would be needed for policy. For identity of the agents - heavily debated in OAuth and WIMSE - should it be a client type or an instance. OAuth will remain at the functional level - not down to the instance level.
- Atul: We may have to make decisions based on an agent instance. eg create a support agent instance for a specific ticket.
- Atul: Workload AuthZ grant spec goes towards this
- Jeff: There is enough existing spec
- Jeff: If you have an agent which upgrades from library for 0.5 to 0.6 - knowing that is important to the decision
- AlexO: Need to bind the instance to the task
- Dave: Doing this with the bearer token
- Jeff: Need for the OAuth mapping profile
- Dave: Looking at putting the operator in the actor - for the service which runs, pull out the operator identity - then the PIPs got and resolve from that
- AlexB: It is safe to rely on tokens as the underlying protocol requires
- Decision: Point the threads at the OAuth profiles and try and align around those rather than requiring a `context.agent` field 
- https://github.com/openid/authzen/issues/486 - AlexO to dig into 
    - https://modelcontextprotocol.io/specification/draft/basic/index#meta
- AlexO: To share OpenAPI profile also
- MCP Ext - `_meta["io.modelcontextprotocol/trust-annotations"]`  - https://modelcontextprotocol.io/extensions/overview


## Certification
- Working on the issues on the tracker, PRs being reviewed.
- There was an update to the harness released today - please try
- Looking for more PDPs to run as part of CI.


## AOB
- AlexB: Working on errata release of 1.0 spec
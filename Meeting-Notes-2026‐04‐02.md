# Meeting Notes 2026-04-02



## Attendees
- Alex Olivier
- Alex Babeanu
- Julio Auto De Mederios
- John Jiang
- Vatsal Gupta
- Atul Tulshibagwale (CrowdStrike)



## Agenda
* Actions from last week
* Obligations Proposal
* MCP Profile
    * JSONPath to CEL - https://github.com/openid/authzen/pull/466
* Upcoming talks - who else will be there?
    * EIC (David, AlexO)
    * Possible Forrester engagement 
    * Possible Identiverse session
    * Authenticate CFP (David, AlexO)
* Certification progress (ready to start testing next week)

## Notes

### Obligations
* (AlexB) Obligations PR on hold, AlexB busy

### MCP Profile

* Review AlexO's PR for CEL + MCP Profile
* The contents of each field in the mapping don't have to be CEL, they could be any expression that resolves to a value, that the implentation understands. Could be CEDAR, OPA or anything else.
* Would be good to see some examples of a couple of possible expressions.
* But in that case the PEP (or GTWY) would potentially need to understand all possible expression languages. Better interoperability if we set a language. So back to CEL.
* Error codes:* HTTP error + MCP Error are both required so the client knows if a tool failed


### Certification


## AOB
- Michel: Which PDPs have native AuthZEN support? Interop is mostly proxies
  - Cerbos
  - IndyKite



## Actions

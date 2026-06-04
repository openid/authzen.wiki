# Meeting Notes - 2026-06-04


## Attendees
- Alex Olivier
- Alex Babeanu
- Gert Drapers
- Patrick Parker
- Mike Kiser
- David Brossard
- Edmund Jay
- Michiel Trimpe
- Julio Auto De Medeiros
- anishma mavuram
- Karlk McGuiness
- Roland Baum
- John Jiang

## Agenda
- Advice/Obligations
    - Review updated proposal from AlexB
- Access Review Profile Draft
    - Karl's proposal has been adopted as working group draft
- Define a roadmap, in particular for:
    - COAZ Profile
        - Outstanding issues
        - Relation to Patrick Parker's Contract-Driven Autonomy Prospoal
    - Policy Store Proposal from Mike Schwartz
    - Partial Evaluation
- Certification Update
- Upcoming events 
    - Identiverse AuthZ Masterclass Monday 

## Programming note
- Karl 
    - getting some PR in place for Access Request
    - `access-request` GitHub issue label
    - Okta, Sailpoint, Axiomatics and Cerbos intrested in getting involved
    - Reached-out to arms.dev (?), also proposes to reach out to MCP. End-to-end, wants to move fast.


## Patrick Parker's Contract-Driven Autonomy
Shared presented material: https://drive.google.com/drive/folders/1fQmEkrLhxI0Uexvvqp8gMnNquqzr528a

- Contract Defined Automation. Use AuthZEN for agents mainly using MCP tools
- Goal is to use the tool metadata to provide context for authz
- Uses the context in the AuthZEN call for useful infomration for the agent orchestrator
- Annotate tool with `x-` metadata
- Giving an agent a true/false decision is not enough to stop the agent halluncating. Need to give it more context what to do eg obligations or constraints
- Questions
    - AlexB/O - OperationRef vs ToolID - why do we need both?
    - Karl - Lot of overlap with the Access Request spec for solving the remediation paths. Not clear how much is behind the MCP layer and what needs to be in the MCP client. Need to be clear between the OAuth Layer, the MCP layer and whats behind that
        - Some of the metadata is consumed by the PEP. The tool schema can pass richer information to the PDP.
        - The policy engine says yes/no but also give back guidence
    - AlexB - overlaps with obligations but thats a wider scope things like step up
    - Gert - how much does this rely on obligations? Constraints and obligations are not the same thing. 
    - AlexB - the PEP needs to know what to do with the obligations.
        - The PEP needs to opt-in to understand it. The policies need to know.
    - Karl - Recommend sharing the metadata with the MCP working group as there is a lot of work going around tool metadata layer
        - Need to tie the MCP layer to understand what comes from the policy layer
        - MCP needs the extensiblilty point - OIDF should have the enteprise profiling and get it pushed more into the MCP spec
    - DavidB - we should follow the laying of profile


## Advice/Obligations
- AlexB
    - still not clear if we want to do this.
    - having precanned obligations is a nice pattern
- DavidB
    - we need to take lessons learned from XACML. If the PEP cant be trusted then shouldnt trust the decision either
    - less than half of Axiomatics deployments use obligations
    - Spec can only really cover core obligations like MFA and identity related
- Karl
    - Didn't got down the route of modeling access request as advice/obligation - hard to model an obligation as denial.
    - Could be implemented as just advice as metadata
    - MFA use case is tricky as it should be a denial with a requirement to step up
- DavidB - in XACML land it didn't talk about the modeling. We need to agree on one path
- Gert - this is the constraints over obligations. Where is the responsbilty and who respects what. Returning as a constraint is a reliable and consistent way.
- Julio - there was an earlier propsoal to have a negogiation protocol - still doing? Only if we are doing obligations
- Patrick - a constraint reduces the authz, an obligation is something else. Need cases like human-in-the-loop for agent also.
- Karl - need to clearly define the roles (PEP, Access Request service etc). The role decouples the components. A single approval layer could handle many PDPs.
- Next steps
    -  AlexB - document the use cases discussed
    -  AlexB - Need clarity between constraints, advice and obligations

Zoom Comments
- John - Obligation may be the job of a PIP or something but not PDP. Obligation may be a policy but not an authorization policy
- John - Another view is that an obligation is a policy that a PDP cannot determine whether it is satisfied. In such case, the PDP should return it to the requester in a partial evaluation response, which include all the remaining policies that the PDP have no decision.


## AOB
- DavidB - proposing moving call back - will do mailing list and slack
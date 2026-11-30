# Failure modes, fixes, and results

Honest engineering notes for this project. Nothing here is invented for polish.

## What can go wrong

- **Keycloak exposed beyond localhost.** It runs in `start-dev` mode with demo passwords. Impact: anyone who can reach it can sign in as a demo admin. Mitigation: keep it on localhost.
- **Trusting the unit tests for the identity provider.** The tests use an in-memory database and never talk to Keycloak. Impact: a broken SSO or SCIM integration can still pass CI. Mitigation: run the Compose walkthrough before relying on it.
- **Reading control results as an audit.** Impact: a demo check being quoted as NIST, ISO or FedRAMP evidence. Mitigation: the README states the results only show that a check ran in this demo.
- **Segregation of duties rules that are too narrow.** Impact: a toxic combination of access that no rule describes goes unflagged. Mitigation: none in code; the rules need review against a real role model.

## What went wrong

Nothing recorded yet. The full Compose walkthrough (Keycloak SSO, SCIM and the demo apps) has not been run and recorded.

## Results

- 1 November 2026: ruff clean, 29 pytest passed, the frontend built and the environment init script ran. CI is green.

---
id: 5vtqxy3a
next_action: Define a sample task and expected result with the creator, then test a synthetic skill in Claude before committing to paid usage limits.
blocked_by: []
depends_on: []
related: []
reviewed_commit: 727fa4f434788f253b99b0124f6cba5be1d231ec
worktree:
---

# Sell private skill access through MCP

## Summary

A creator sells a monthly subscription to one task customers can perform in their own AI assistant. Customers connect once, describe their problem and receive a result. The creator can update the method or stop future access without distributing the source files.

## Current state

The repository contains only a project heading in README.md. The creator is still developing the skill. Start with a synthetic SKILL.md and text references. Keep the real package, evaluation examples, credentials and customer data outside this public repository, including its plan branch.

## Goals

- Prove the hosted result meets the creator's quality standard at a sustainable cost.
- Let the creator manage subscriptions, usage, complimentary access and releases without developer help.
- Deploy a second unrelated skill from the same application build using configuration alone.

## Proposed design

Use one application, one database and one private package store per deployment. Start with one creator, one product and one paid plan. A versioned product configuration supplies the product ID, display name, branding, tool description, input fields, active skill version, allowance and Stripe price reference. Validate it before activation. Keep secrets in deployment settings.

### How a subscriber uses the skill

The customer signs in on the creator's site, subscribes through hosted checkout and connects the same account to the assistant using OAuth. The Model Context Protocol (MCP) connector exposes one task-specific tool.

```mermaid
sequenceDiagram
    participant A as Assistant
    participant S as Service
    participant D as Access and usage records
    participant R as Private runtime
    A->>S: Send task inputs and access token
    S->>S: Verify token and validate inputs
    S->>D: Check current grant and reserve one use atomically
    alt Access denied or allowance exhausted
        D-->>S: Deny request
        S-->>A: Explain how to regain access
    else Reservation granted
        D-->>S: Return reservation ID
        S->>R: Run the selected version with task inputs
        R-->>S: Return result or failure and measured usage
        S->>D: Settle success or release failed reservation
        S-->>A: Return approved output or safe error
    end
```

### What stays reusable

| Responsibility | First implementation | Boundary for later use |
|---|---|---|
| Assistant connection | Remote MCP in Claude | Convert authenticated requests to a product, action, inputs and request ID. A future web client can submit the same request. |
| Access | Current paid or complimentary grant, subject to suspension | Check permissions on every call independently of the billing provider. |
| Payment | Creator's own Stripe account and customer portal | Translate verified billing events into dated grants. The runtime never handles payment details. |
| Execution | One model provider runs reviewed instructions with text references | Accept a pinned package version and validated inputs. Return output, cost data and outcome. A future API can implement the same operation. |
| Administration | Small creator-only dashboard | Change product settings and grants through the same rules used by the service. |

Use a single deployment model. Defer shared hosting across creators, arbitrary scripts, additional runtimes, custom checkout, marketplace discovery, revenue splitting and persistent conversation history.

### Commercial and privacy rules

- Count one completed task as one use. Show the unit and remaining allowance before use. Track provider costs separately, including failed attempts.
- Bind checkout to a signed-in account. Verify webhook signatures, deduplicate events and reconcile the current subscription before granting access. A browser redirect alone grants nothing.
- Renew the allowance once per paid period. Cancellation preserves the paid term. Without a confirmed renewal the paid grant expires. Suspension overrides all grants on the next call.
- Scope request IDs to the account and product. Deduplicate retries of the same operation, reject changed inputs under the same ID and expire abandoned reservations. Bound input size, runtime, concurrency and provider spend.
- Expose only task results. Do not offer file-reading tools or accept arbitrary paths. Disable scripts and external actions. Store operational metadata without raw prompts or results in logs.
- Explain which inputs go to the service and model provider before connection. Server-side execution reduces exposure, but model output can disclose instructions. Review leakage tests before release.

## Implementation plan

- [ ] **Prove usefulness.** Agree on representative cases, expected results, maximum latency and affordable cost per task. Build an authenticated Claude demo with a synthetic package. Compare hosted results with the creator's private examples before setting the plan allowance.
- [ ] **Run an invited pilot.** Add account linking, expiring grants, immediate suspension, usage reservations and cost limits. Confirm an invited customer can connect without developer intervention.
- [ ] **Take a subscription.** Add a branded offer page, hosted checkout, verified payment updates and self-service cancellation. Exercise a complete billing period in Stripe test mode before accepting payments.
- [ ] **Hand over operations.** Let the creator select a price and allowance for new subscribers, inspect usage and cost, grant or suspend access, preview a package, publish and roll back. Preserve existing paid terms. Test ChatGPT separately and document supported accounts.
- [ ] **Prove repeatability.** Package the service, automate deployment and migrations, test backup restoration and configure cost and failure alerts. Deploy another synthetic product with different branding and inputs using the same build.

## Validation

| Check | Observable success criterion |
|---|---|
| Creator evaluation | Agreed examples meet the recorded quality, time and cost thresholds. Stop before paid launch if they fail. |
| Assistant onboarding | A pilot customer connects Claude and receives the expected result. Record the equivalent ChatGPT test and advertise only verified clients. |
| Access | Invalid tokens, another account's grant, expiry and suspension all prevent paid execution. An active complimentary grant works without checkout. |
| Billing | Test checkout, renewal, cancellation and failed renewal. Replayed or reordered events cannot add allowance twice or revive expired access. |
| Usage | With one use left, two concurrent requests yield at most one success. A retry consumes no extra use. A timeout releases the reservation. |
| Privacy | A synthetic private marker stays out of tool listings, results, errors and logs during direct file requests and instruction disclosure tests. |
| Creator controls | A customer cannot administer the product. Publishing changes the next result, rollback restores the prior behavior and in-flight work keeps its original version. |
| Reuse | Both deployments run unchanged code. Credentials, customer grants, billing events and files from one cannot be used in the other. |

Automate access, billing and concurrency checks against the database. Exercise sign-in, checkout and administration in a browser. Record real assistant results separately from simulated tests.

## Documentation impact

Expand README.md with local setup, synthetic examples and deployment instructions. Link a creator guide covering release, rollback and access controls, and a subscriber guide covering connection, data sharing, usage and cancellation.

## Open questions

- Before testing the real package, which task, inputs and deliverables define a successful result? If files or scripts are essential, revisit the text-only pilot before implementation proceeds beyond the demo.
- Before selling, which price and allowance cover observed costs, and which data may the provider process? Confirm these with the creator before enabling live checkout.

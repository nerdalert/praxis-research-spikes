# ADR #191 proof of concept integration

This walkthrough accompanies the [research findings and parity assessment](adr-191-native-externalmodel.md). The six branches are snapshots of the reviewed November 29 source candidate. Each commit adds the candidate patch on top of its original upstream base. The source trees matched the qualification closeout fingerprints before snapshotting. Published commits have new Git IDs and were not used to rebuild or redeploy the recorded images.

## Source branches

| Component | Fork branch | POC commit |
| --- | --- | --- |
| Policy | [nerdalert/policy](https://github.com/nerdalert/policy/tree/codex/adr191-native-externalmodel-poc) | `1c15527d85e00ae26d24c8f79d22574259c5ede0` |
| Praxis | [nerdalert/praxis](https://github.com/nerdalert/praxis/tree/codex/adr191-native-externalmodel-poc) | `4d71b4c02be7e2f16fa15b6ef5a7b7e680a96bb5` |
| Praxis AI | [nerdalert/ai](https://github.com/nerdalert/ai/tree/codex/adr191-native-externalmodel-poc) | `0ed29847d9ef1d194644a608b75a54a56ca4e1f5` |
| Gateway controller | [nerdalert/gateway-controller](https://github.com/nerdalert/gateway-controller/tree/codex/adr191-native-externalmodel-poc) | `8057271048327985ccdc5bb01030f7bbfce7a621` |
| MaaS | [nerdalert/models-as-a-service](https://github.com/nerdalert/models-as-a-service/tree/codex/adr191-native-externalmodel-poc) | `05f78a83ead97a0d488f35dff2dd6baff4078d37` |
| AIGC | [nerdalert/ai-gateway-controller](https://github.com/nerdalert/ai-gateway-controller/tree/codex/adr191-native-externalmodel-poc) | `8f6442c2efa695bd635ec3a3f12fb7ac5de2c96c` |

## From Praxis ExtProc to standalone Praxis

Both paths use Praxis AI for inference processing. The change is where those filters run, where authorization is enforced, and which component opens the provider connection.

### ExtProc path

```mermaid
sequenceDiagram
    participant C as Client
    participant E as Tenant Envoy ingress
    participant X as Praxis ExtProc
    participant A as Tenant authorization
    participant U as Inference provider
    C->>E: 1. Send MaaS key and public model
    E->>X: 2. Send request data for model extraction
    X-->>E: 2. Return public model routing metadata
    E->>A: 3. Authorize client and model
    A-->>E: 3. Return decision
    alt Authorized
        E->>X: 4. Run post-auth provider selection and transformation
        X-->>E: 4. Return mutations and clear route cache
        E->>E: 5. Reselect provider route
        E->>U: 5. Connect using mesh provider transport configuration
        U-->>E: Return inference response
        E-->>C: Deliver response
    else Denied
        E-->>C: Reject request
    end
```

1. The client sends an inference request to the existing tenant ingress.
2. Envoy invokes Praxis ExtProc for body-model extraction before model authorization.
3. The tenant authorization chain checks client access to the public model.
4. Post-auth Praxis ExtProc selects the provider and returns request mutations, including provider credentials as configured. Clearing the route cache causes Envoy to reevaluate routing.
5. Envoy uses the generated provider route and Istio transport configuration to connect to the provider. Optional response processing is omitted from the diagram. [Pinned ExtProc configuration generator](https://github.com/nerdalert/ai-gateway-controller/blob/451495c2716d441dae18b6519d2e5840d2271359/pkg/tenant/extproc.go)

### Standalone Praxis path

```mermaid
sequenceDiagram
    participant C as Client
    participant E as Tenant ingress
    participant P as Standalone Praxis AI
    participant M as MaaS API
    participant U as Inference provider
    C->>E: 1. Send MaaS key and public model
    E->>P: 2. Forward through shared tenant ingress route
    opt Authorization cache miss
        P->>M: 3. Authorize key and public model
        M-->>P: 3. Return decision
    end
    alt Authorized
        P->>P: 4. Select provider, apply profile and replace credentials
        P->>U: 5. Open verified provider connection
        U-->>P: Return inference response
        P-->>E: Return or stream response
        E-->>C: Deliver response
    else Denied
        P-->>E: Reject request
        E-->>C: Deliver rejection
    end
```

1. The client keeps the tenant ingress and public model contract.
2. The shared ingress route forwards to the tenant's standalone Praxis Service. Provider selection happens downstream of ingress.
3. Praxis reads the public model and enforces the Policy decision. On a cache miss, MaaS checks the key and model via the authenticated HTTPS callback.
4. Praxis selects the provider, applies its model and path, strips caller credentials and injects the provider credential.
5. Praxis opens the provider connection using the configured TLS identity and trust. Production egress enforcement still needs qualification before retiring the corresponding mesh controls.

| Responsibility | Praxis ExtProc lane | Standalone Praxis POC |
| --- | --- | --- |
| Model routing | ExtProc returns provider-selection mutations. Envoy reselects a generated provider route. | Praxis selects and dials the provider behind one shared tenant ingress route. |
| Model access | Tenant authorization chain uses the extracted public model. | Praxis Policy enforces the model-specific MaaS callback decision before provider rewriting. |
| Provider transport | Envoy and Istio configuration govern the provider connection. | Praxis applies configured provider trust and TLS identity. |
| Readiness | ExternalModel exposure depends on generated route and tenant configuration. | AIGC readiness depends on MaaS acknowledgement of the exact serving revision. |
| Migration | Current comparison baseline. | Keep existing routes and egress controls until cutover, rollback and enforcement parity are qualified. |

## How the components fit together

```mermaid
flowchart LR
    Model["ExternalModel and ExternalProvider"] --> AIGC
    AIGC -->|Revisioned provider facts| MaaS
    MaaS -->|Tenant Proxy, Policy and overlay| Controller["Gateway controller"]
    Controller -->|Ready serving revision| MaaS
    MaaS -->|Exact routing acknowledgement| AIGC
    Controller -->|Deploys| Praxis["Standalone Praxis AI"]
    Client --> Ingress["Tenant ingress"] --> Praxis
    Praxis -->|HTTPS key and public model check| Auth["MaaS API"]
    Praxis -->|Selected provider connection| Provider["Inference provider"]
```

Policy and Praxis are compiled into the Praxis AI image for the POC. MaaS contributes separate controller and API images. AIGC and gateway-controller each supply a controller image. The provider recorder is the sixth image and serves as the controlled upstream fixture. The controllers reconcile the route asynchronously while the request path uses the active Praxis configuration.

### 1. Publish a model and make it ready

```mermaid
sequenceDiagram
    participant A as AIGC
    participant M as MaaS controller
    participant G as Gateway controller
    participant S as Stable Praxis Service
    A->>M: 1. Publish resolved provider facts and source revision
    M->>G: 2. Publish tenant Proxy, Policy and overlay
    G->>G: 3. Render candidate revision and check endpoint readiness
    G->>S: 3. Switch to ready revision and verify selected endpoints
    G-->>M: 4. Report exact serving revision
    M-->>A: 4. Acknowledge source and serving revisions
```

1. AIGC resolves provider endpoints, model/path settings, transport requirements, weights and credential references into revisioned routing facts. Secret bytes stay in Secrets.
2. MaaS resolves those facts into one tenant configuration. It owns Proxy and Policy publication and associates eligible model references with the tenant. The shared ingress forwards to the Praxis Service.
3. Gateway-controller renders a revision-specific configuration snapshot. It waits for a ready candidate endpoint before switching the stable Service and checks that the selected revision has ready endpoints. The controller reports desired, published and serving revisions so MaaS can distinguish completed writes from serving traffic.
4. MaaS acknowledges the corresponding source and serving revisions. AIGC uses the acknowledgement to determine readiness and coordinate withdrawal. A tenant-level Policy alone is insufficient for model admission. The requested public model also needs effective entitlement.

### 2. Authorize and forward a request

```mermaid
sequenceDiagram
    participant C as Client
    participant I as Tenant ingress
    participant P as Standalone Praxis AI
    participant A as MaaS API
    participant U as Inference provider
    C->>I: 1. Send request with MaaS key and public model
    I->>P: 1. Forward to tenant Praxis Service
    opt Authorization cache miss
        P->>A: 2. Check key and public model over HTTPS with workload token
        A-->>P: 2. Return authorization result
    end
    alt Allowed
        P->>P: 3. Select provider, apply model and path, replace credentials
        P->>U: 3. Forward over verified provider transport
        U-->>P: Return inference response
        P-->>I: Return or stream response
        I-->>C: Deliver response
    else Denied or uncached lookup fails
        P-->>I: Return rejection
        I-->>C: Deliver rejection
    end
```

1. Praxis extracts the public model from the request body. Policy looks up authorization using the actual client key and the public model. The model is part of the cache scope.
2. On an uncached lookup, the HTTPS callback sends the key and model to MaaS. The projected workload token authenticates the calling Praxis Pod. MaaS checks the key, tenant and subscription using its existing authorization logic. The client key and workload token have different purposes.
3. Praxis selects a provider only after admission. The selected profile supplies the provider model and path. The credential stage removes caller authorization material and applies the selected provider's configured credential. Provider TLS is verified against the configured trust. Callback and provider trust can use distinct roots.
4. The POC's positive and negative authorization TTLs were 60 seconds. An uncached callback failure denies the request. A previously cached allowance may survive revocation until expiry. The recorded test does not establish a production revocation deadline.

### 3. Withdraw a model and verify sibling continuity

```mermaid
sequenceDiagram
    participant T as Test operator
    participant M as MaaS controller
    participant G as Gateway controller
    participant A as AIGC
    participant P as Tenant Praxis
    T->>M: 1. Delete final MaaSModelRef for the model
    M->>G: 2. Publish reduced tenant configuration
    G-->>M: 2. Confirm exact reduced revision is serving
    T->>A: 3. Delete ExternalModel
    A->>M: 3. Publish withdrawal state and await acknowledgement
    M-->>A: 3. Acknowledge the matching source and serving revisions
    A->>A: 3. Complete withdrawal cleanup
    T->>P: 4. Probe withdrawn model and surviving sibling
    P-->>T: 4. Withdrawn model denied and sibling succeeds
```

1. Delete the final MaaSModelRef for the target model. Leave the sibling reference in place.
2. MaaS recomputes the tenant configuration. Gateway-controller reports when the reduced revision is serving. The test checks denial for the removed reference with independent before-and-after provider receipt reads.
3. Delete the ExternalModel. AIGC waits for an acknowledgement that matches the withdrawal source identity and the serving revision before releasing the associated provider state and credentials.
4. Repeat the denial and sibling probes. The withdrawn model has zero matching provider receipts. The sibling remains authorized and reaches its own provider. The test then restores the model and reference through their APIs and verifies successful inference after convergence.

An earlier run observed a request using the old route during pending withdrawal. The administrative cutoff remains a contract decision.

An earlier controller run lost the Service-selected endpoint during a valid update interleaved with oversized input. The candidate retained a ready endpoint in the tested interleaving. This evidence covers a specific schedule and leaves concurrent updates, mid-transition restart and old-revision cleanup for additional qualification.

## What each POC established

| Scenario | Observation |
| --- | --- |
| First publication | During the observed pending window, a valid key received 404 with zero matching provider receipts. After convergence, the entitled model returned 200 with one receipt. A key for a different model received 403 with zero matching receipts. |
| Separate callback and provider CAs | With provider trust intact and callback trust deliberately removed, an uncached request returned 401 with `auth.directory_unavailable`. Both recorder APIs remained readable and showed zero matching receipts. Restoring the combined trust recovered the request path. |
| Withdrawal and sibling continuity | Valid-key requests for the removed model were denied after convergence with no matching receipt. The sibling continued to reach its own provider. |
| Oversized snapshots | Stable rejection and the valid-rollout interleaving passed their runtime assertions. The interleaving returned 69/69 attributed HTTP 200s. The raw harness result failed because cleanup could not pull its helper image. Supplemental owner cleanup succeeded. |
| Earlier native prototypes | Separate source and image sets covered weighted provider selection, credential rotation, API transformation, progressive SSE and cancellation. One long SSE across a revision change ended before the terminal events. |

## Review order for the integration

- Review the runtime contract across Policy, Praxis and Praxis AI together. Check model provenance, callback trust, deny semantics, provider profile application and caller-credential stripping.
- Review gateway-controller's serving proof independently. Check that an invalid desired revision cannot displace the ready Service-selected revision and that snapshots still in use are retained.
- Review the MaaS and AIGC contract together. Check stale acknowledgements, deletion and recreation, sibling continuity, identity and Secret ownership. Decide whether an existing durable status surface can carry the acknowledgement through last-reference deletion.
- For replacement parity, compare both stacks using one request corpus and a pinned ExtProc reference tenant. Include enabled quotas and usage reporting, streaming through updates, egress, and cutover and rollback under traffic. Keep the legacy-route guard while these remain unqualified.

# ADR #191 research spike: Native ExternalModel routing

**Status:** Focused new-tenant prototype qualified in Kind. Evidence cutoff November 29, 2026, 04:26 UTC.

[ADR #191](https://github.com/opendatahub-io/architecture-decision-records/pull/191) proposes routing ExternalModel traffic through the tenant's standalone Praxis gateway while retaining the existing tenant ingress, public model identity and MaaS subscription contract. This report compares the candidate with ADR head `dfad00fe57db1c549f8a77c2670d79183521ccef`, which was still open when rechecked.

## Findings

**The core new-tenant request path works. Replacement of the ExtProc path remains unqualified.** The final image set exercised real MaaS key and per-model subscription authorization, controlled provider forwarding, separate trust roots, last-reference withdrawal and sibling continuity. Earlier native image sets covered a broader range of provider and streaming behavior. Existing-tenant migration, rollback, sustained streaming through a revision change, and per-model limits and metering remain open.

On the ExtProc path, Praxis filters execute in an external processor. Envoy reselects the upstream route after provider selection, and Istio supplies provider transport configuration. In the candidate, tenant ingress forwards to standalone Praxis, which authorizes the public model, selects the provider, applies the provider model and path, and opens the upstream connection. MaaS remains the authority for keys and subscriptions. The provider receives its own credential at the outbound boundary. AIGC publishes validated provider facts and waits for MaaS to acknowledge the exact serving revision before withdrawal cleanup.

The [earlier V3 dataplane spike](praxis-maas-v3-data-path-spike.md) proposed retaining Authorino and Limitador via adapters during the first migration. ADR #191's candidate instead exercised a direct MaaS authorization callback. These are different policy integration choices. The callback result establishes entitlement behavior in the tested cases and leaves quota and metering equivalence to be demonstrated.

The [POC integration walkthrough](adr-191-native-externalmodel-integration.md) links all six source branches and traces publication, request handling and withdrawal.

## Changes by repository and minimum scope

Each link opens the proof-of-concept branch for that component. The qualification used the corresponding source trees before those changes were committed.

| Repository branch | What the candidate changes | What should be carried forward |
| --- | --- | --- |
| [Policy](https://github.com/nerdalert/policy/tree/codex/adr191-native-externalmodel-poc) | Extends the existing HTTP API-key directory with trusted public-model input, a projected workload token, model-scoped caching, expiry and model-denial handling. | Keep model scoping in the lookup and cache key, authenticated HTTPS and fail-closed behavior. Reuse the existing directory and cache. Treat 60-second positive and negative TTLs as a tested configuration and make the revocation guarantee explicit. |
| [Praxis](https://github.com/nerdalert/praxis/tree/codex/adr191-native-externalmodel-poc) | Supplies runtime CA anchors to the existing Policy connector and maps model-access denial to 403 separately from authentication failures. | Keep the CA propagation and response mapping for this callback contract. The base already wires the connector. |
| [Praxis AI](https://github.com/nerdalert/ai/tree/codex/adr191-native-externalmodel-poc) | Applies the selected overlay provider's model/path profile, strips caller credentials and uses the selected provider's credential. Wires private CA support into the runtime. | The base router already emits selected profile metadata and has credential injection and static model-to-provider rewriting. Keep the selected-profile consumer or extend an existing filter to consume the same trusted metadata. Static public-model mapping alone cannot express two targets for one public model. Preserve authorization before rewrite and cover enabled translation paths to prevent double rewriting. |
| [Gateway controller](https://github.com/nerdalert/gateway-controller/tree/codex/adr191-native-externalmodel-poc) | Extends the existing Proxy reconciler with revision snapshots, endpoint-gated promotion, exact serving status and snapshot retention. | The base records completed publication writes. MaaS needs proof of the selected serving revision. Keep endpoint continuity and protection of snapshots still used by workloads. Review preview Services and retention mechanics as generic controller changes against that contract, with a regression for the observed endpoint-loss schedule. |
| [MaaS](https://github.com/nerdalert/models-as-a-service/tree/codex/adr191-native-externalmodel-poc) | Aggregates routing facts, owns tenant Proxy/Policy publication, calls existing key/subscription logic through an authenticated inference endpoint, and emits a durable exact routing acknowledgement. | Keep one tenant config writer and reuse key/subscription logic. Keep the acknowledgement identity and its lifetime through last-reference deletion. A dedicated acknowledgement CRD is a design choice. Evaluate a surviving MaaS-owned status object against deletion, recreation and stale-ACK races before committing to a new API. |
| [AIGC](https://github.com/nerdalert/ai-gateway-controller/tree/codex/adr191-native-externalmodel-poc) | Publishes validated revisioned provider facts and retains references until exact withdrawal acknowledgement. Adds provider recorder coverage. | Keep revision identity and reference-only credential handling. Preserve provider facts and credentials until the serving state confirms withdrawal. Review the recorder as harness scope. |

The table identifies behavior required by the candidate architecture. The qualification exercised the integrated patch set. It did not test reduced variants of the six patches. Review runtime primitives first, then serving status, then the shared MaaS/AIGC publication and withdrawal contract. This is a proposed upstream dependency order.

## Qualification and parity gaps

| ADR promise | Evidence at closeout | Remaining work |
| --- | --- | --- |
| Per-model policy effective before forwarding | Real MaaS subscription and key. Pending publication returned 404 with no matching provider receipt. Entitled request returned 200 with one receipt after convergence. Cross-model request returned 403 without provider contact. | Compare client-visible errors and key/subscription revocation timing with the reference ExtProc tenant. |
| Provider routing, transformation and credential isolation | Earlier native images covered weighted routing, zero-weight exclusion, provider model/path rewriting, credential isolation and rotation. | Replay representative JSON, translation and SSE requests on both pinned stacks, including provider-visible headers and credentials. |
| Verified transport and controlled egress | Separate callback and provider roots. Wrong callback CA produced 401 on a cache miss with independently readable provider receipts and no matching request. Restoring trust recovered inference. Earlier images covered provider TLS/SNI, custom CA and static egress denial. | Qualify production egress enforcement and ownership for host additions, changes and removals before retiring the existing transport policy. |
| Readiness and withdrawal tied to serving state | Exact acknowledgement after last-reference removal and ExternalModel deletion. The withdrawn model was denied and the sibling continued to receive authorized requests. An earlier run admitted a request while withdrawal was pending. | Agree on the new-admission cutoff and test it under traffic. |
| Availability through configuration updates | Earlier R6F lost the Service-selected endpoint and returned 201 failures out of 242 authorized requests. The final candidate passed stable and interleaved snapshot-size rejection assertions. The interleaving produced 69/69 attributed 200s. The raw harness failed cleanup after an image pull returned 401. Supplemental owner cleanup succeeded. | Cover overlapping updates, controller restart during promotion and old-revision cleanup under traffic. One earlier long SSE ended before its terminal events during a rollout. Define and test the drain contract. |
| Tenant migration, rollback, limits and metering | The focused native tenant did not exercise these contracts. Same-Pod process restart recovery was shown in earlier evidence. | Pin the actual ExtProc tenant policies and deployed images. Prove equivalent limits and usage attribution and rehearse cutover and rollback under traffic before removing the legacy-route guard. |

## Evidence scope

The selected runtime set comprised MaaS controller, MaaS API, AIGC, gateway-controller and Praxis AI, plus the provider recorder fixture. Praxis and Policy were compiled into Praxis AI. The first-publication preflight and final batch recorded the same six image identities. The Praxis AI workspace run recorded 10,484 passed, zero failed and 110 ignored tests. Tests used local Praxis and Policy sources. The MaaS code-generation check had a clean-HEAD diff caveat, with generated file hashes unchanged across regeneration.

The ExtProc comparison used AIGC source revision `451495c2716d441dae18b6519d2e5840d2271359` as a reference for the generated ExtProc configuration. No side-by-side runtime comparison was performed. Legacy IPP is a separate dataplane. This report summarizes preserved research evidence and makes no claim about the current state of the test cluster.

## Exit criteria before tenant replacement

1. Agree on policy ownership, revocation and administrative withdrawal timing, stream draining, and enforcement of egress and token limits.
2. Pin an ExtProc reference tenant's effective configuration, policies and image IDs. Replay the same requests against both paths and compare HTTP outcomes, terminal SSE events, provider receipts and usage accounting.
3. Qualify cutover and rollback for an existing tenant under traffic, including stale revision and partial-failure cases. Keep the legacy-route guard until those gates pass.

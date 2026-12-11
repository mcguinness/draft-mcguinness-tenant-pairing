# One service approval per request

Proposal for discussion against [Tenant Pairing at 866ded6](../../draft-mcguinness-tenant-pairing.md). Section numbers refer to that draft. The text below proposes changes to the core. It leaves the draft itself unchanged.

**Keep the pairing as the relationship between two tenants. Give each independently removable service its own approval.** A request proposes one complete service. Each party can end that approval without withdrawing the others.

## The January–April test

Acme already uses SAML to sign in to Payroll. The two administrators work in different consoles.

| When | Decision | Expected result |
| --- | --- | --- |
| January | Enable ID-JAG for the payroll API using the existing SAML connection. | Approval J binds the payroll authorization server and recipient tenant to the SAML subject mapping. |
| March | Add OpenID Connect sign-in. | Approval O establishes the OIDC connection. J still uses SAML. |
| April | Withdraw J. | The provider stops issuing and Payroll stops accepting ID-JAGs under J as each processes removal. OIDC sign-in continues. |

If the administrators approve both services on one screen in January, the same withdrawal in April has the same effect. If Acme wants to keep ID-JAG when it retires SAML, it first obtains a replacement approval for ID-JAG on the OIDC connection. A successful OIDC login alone does not establish that the API will resolve the same employee.

## 1. Pairings and service approvals (§§1, 4 and 4.1)

A **pairing** records the two tenants and the service approvals between them. A **service approval** records one service's agreed terms, how each party verified its peer, the connection the service depends on, and what each party enabled. A **request** proposes a new approval or a replacement.

Each party can group approvals under its own record of the tenant relationship. The grouping conveys no permission to add a service. Every request still verifies the parties and binds the tenants. The protocol needs no new pairing identifier. The existing combination of peer Party Identifier and original `create` identifier names a service approval for collection and removal.

For §4.1, take each party's tenant from the local tenant that holds the verified connection. Record the resource authorization server with the ID-JAG approval. The application can then propose a different server for the same local tenant, and a sign-in-only application need not operate an authorization server. Both parties verify the intended tenant relationship for each request.

Keep the original connection reference, the current dependency and the key source for management messages distinct in the local record. The reference is evidence of how the request was verified. The dependency determines what ends when a connection is removed. The management key source lets a party verify a later `delete` under §5.5.

A validated assertion must select at most one effective approval for the service that consumes it. Define the matching inputs in each service definition. For example, ID-JAG can distinguish two recipient tenants through `aud_tenant`. An ID Token for a shared issuer, issuing tenant and client may lack equivalent information. Reject ambiguous matches. Separate ID-JAG and sign-in approvals for the same tenants are compatible when they consume different kinds of assertion.

## 2. One service, one complete decision (§§5.1, 5.2, 5.4 and 7)

Retain the directional capability vocabulary. The array describes the actions required for one service. It has a useful purpose even when only one action is required.

| Service | Provider enables | Application enables |
| --- | --- | --- |
| ID-JAG | `id_jag_audience` | `id_jag_issuer` |
| OpenID Connect sign-in | `oidc_client` | `oidc_issuer` |
| SAML sign-in | `saml_sp` | `saml_idp` |
| Workload issuer trust | No provider capability | `wag_issuer` |

Each service definition specifies its complete capability set. Reject a request that mixes services, repeats a capability, omits a required direction or fails to identify exactly one service. Reject it during §5.1.1 processing with `invalid_request`, before approval or provisioning. The core imposes no requirement that a service have two directions.

For example, the ID-JAG request includes this member.

```json
{
  "capabilities": [
    {"type": "id_jag_audience"},
    {"type": "id_jag_issuer"}
  ]
}
```

### Proposed approval rule (§5.2)

> An authorized administrator approves the request in full or declines it. The identity provider MUST NOT approve a subset of the proposed capabilities. An approval by policy MUST cover the entire request. When a party presents several requests together, it records a separate decision for each request.

### Proposed Pairing Token check (§5.4)

> The application MUST verify that the set of capability types in the Pairing Token equals the set in the corresponding request. Each type MUST occur exactly once. For each type, the application MUST verify that the object preserves every requested member and value and adds only members that the service definition permits the identity provider to supply.

Order is immaterial. A failed check follows the existing removal path for that request. An outstanding replacement is handled as described below. A complete decision does not make provisioning simultaneous across two systems. Keep the interrupted-activation and cleanup rules in §5.6.

This is a change to the core approval rule. It needs neither a new bilateral type nor a flag asking a provider to apply stricter semantics. The service names above are descriptive labels. Whether to use a single `service` object in a later revision is a separate readability decision.

## 3. Dependencies and withdrawal (§§4.2, 5.5 and 7.1.1)

A service stays bound to the connection on which it was approved. Creating, selecting or switching to another connection does not transfer existing approvals. A replacement has its own connection reference and requires both parties' approval.

For sign-in, distinguish the connection used to authenticate setup from the connection the service creates. In §7.1.1, scope the existing change of dependency to the new OIDC sign-in approval alone. Once active, O depends on the OIDC connection it established. Its original SAML reference remains unchanged in later messages. All other SAML-based approvals keep their own dependencies.

* Removing a service approval disables the effects authorized by that approval. Sending `delete` names only that request. Receiving it does not cause a reciprocal delete.
* Removing a connection removes its unactivated, nonfinal requests and the active service approvals that still depend on it. It leaves unrelated approvals intact.
* For the first implementation, reject setup that would require taking ownership of independently managed configuration. Do not assume that a pre-existing client can be removed with an approval. A service profile can define safe adoption separately.

Cutover and rollback remain application decisions. Administrators coordinate planned SAML retirement as in SAML-MIGRATION §9. Defer a separate migration amendment and a `release` operation.

## 4. Replacing an approval without waiting through an outage (§§4.2 and 5.1–5.6)

Allow an administrator to propose new terms while the old service continues to operate. Give the successor its own `create` identifier. Add one optional signed member, `replaces`, containing the predecessor's original `create` identifier. The example shows only the changed and identifying members of a request for a new payroll authorization server.

```json
{
  "replaces": "heTn3rGVFWuEmnc5ohCSeg",
  "app": {
    "client_id": "https://payroll.example/client.json",
    "authorization_server": "https://new-as.payroll.example",
    "tenant": "P42"
  },
  "capabilities": [
    {"type": "id_jag_audience"},
    {"type": "id_jag_issuer"}
  ]
}
```

Add `replaces` to the Pairing Request and Pairing Token definitions and the proposed JWT claims in IANA Considerations. The existing `request_jti` in collection and the Pairing Token identifies the **successor**. The Pairing Token repeats `replaces` exactly when present in the proposal, and the application checks it. A later `delete` for the predecessor still identifies only the predecessor.

### Processing rules to review

1. **Validate the predecessor.** Both parties independently resolve it under the authenticated peer. It must be Active, cover the same service and belong to the same tenant relationship. Validate the new connection and proposed terms in their own right. Never infer tenant continuity from equal tenant strings at different authorization servers. If the application cannot establish from its records that both recipients belong to the same tenant, handle the proposal as a separate relationship.
2. **Reserve one successor.** Permit one pending or approved replacement per predecessor. Reject a competing replacement. Keep the reservation through cutover until the predecessor is retired or the replacement is abandoned. Show the old and new terms together. Keep the predecessor live throughout approval. On decline, expiry or failure before activation, remove any partial successor effects and release the reservation.
3. **Prepare before collection.** Check that the receiver can handle the transition. Distinct validated audiences can select separate rules. If the same assertion could match both versions, require a service-defined continuity check and a single effective rule at each party. For a change of SSO mapping, verify subject continuity before the first activating collection. If the service cannot safely switch, reject the replacement and leave the old service in place.
4. **Activate the successor first.** Recheck the predecessor and reservation at activation. Apply the successor once. A lost response is recovered by collecting the successor again. Keep the predecessor available for traffic that can still be distinguished until the application verifies the successor and completes its local switch. For identical matching inputs, switch the single local rule atomically and keep the predecessor record for recovery. Never allow an assertion to select two approvals.
5. **Retire the predecessor.** After the successor is active at the application, use the existing removal procedure to withdraw the predecessor. Retry delivery with fresh message identifiers. A delayed delete for the predecessor cannot disable its successor. A cleanup retry must preserve configuration the successor still needs.

The activation check and a local withdrawal must be ordered. If withdrawal wins before activation, cancel the pending successor. If activation wins, a later delete names only its target. To stop the entire service during an uncertain switch, withdraw both known identifiers. Never restore a withdrawn approval from a delayed token.

**Limit of the proposal.** A rejected successor token after the provider has switched triggers removal of the successor. Distinct audiences can leave the old service available. When both versions share a match, automatic rollback may be unsafe. A service definition needs to specify recovery from this split state before permitting such replacements. Until then, support only transitions whose old and new traffic can coexist safely. There is no general guarantee of uninterrupted service across a network partition.

## 5. Enrollment (§6.5)

A request without a connection establishes sign-in only. Tenant choice, browser return and final confirmation occur once for that setup. A later service uses the resulting active connection and its own approval. This narrows the draft's current no-connection use cases, including standalone workload issuer trust. Consider those separately if a deployment needs them.

## 6. Review and interoperability

The first interoperability target is two independent implementations using one existing connection type and ID-JAG. Include these cases in their shared transcript.

| Case | Expected observation |
| --- | --- |
| Propose only `id_jag_issuer`, or mix sign-in and ID-JAG | Reject before enabling either side. |
| Return a subset, a duplicate or an altered requested value | The application rejects the token and removes that request. |
| Approve ID-JAG and sign-in together, then repeat as separate decisions | Withdrawing ID-JAG preserves sign-in in both runs. |
| Decline or expire a replacement | The original terms remain usable. |
| Change the authorization server, lose the success response, then retry | One successor takes effect. The old approval survives the approval wait. |
| Race two replacements or withdraw during activation | At most one successor commits. A late response cannot revive a withdrawn approval. |
| Retire SAML with an ID-JAG approval still on SAML | That approval ends. An independent OIDC sign-in approval survives. |

The sign-in and retirement cases extend the first exchange once both implementations support a second service. The scenarios are acceptance criteria. Independent interoperability and replacement behavior have yet to be demonstrated.

The principal review question is whether to limit the first replacement mechanism to distinguishable traffic, such as a change of audience. That would let the draft specify a useful make-before-break case now and defer transitions that need a service-specific continuity guarantee.

---
title: "Tenant Pairing for Identity Services"
abbrev: "Tenant Pairing"
category: info
docname: draft-mcguinness-tenant-pairing-latest
submissiontype: independent
number:
date:
v: 3
workgroup: "TBD Working Group"
keyword:
 - federation
 - SAML
 - OpenID Connect
 - bootstrap

author:
 -
    fullname: Karl McGuinness
    organization: Independent
    email: public@karlmcguinness.com

normative:
  RFC3986:
  RFC6749:
  RFC8414:
  RFC8615:
  RFC8628:
  RFC9110:
  RFC9421:
  RFC9530:
  RFC9126:
  RFC9207:
  I-D.ietf-oauth-client-id-metadata-document:
  I-D.ietf-oauth-identity-assertion-authz-grant:
  OIDC-CORE:
    title: "OpenID Connect Core 1.0 incorporating errata set 2"
    target: "https://openid.net/specs/openid-connect-core-1_0.html"
    author:
      - ins: N. Sakimura
      - ins: J. Bradley
      - ins: M.B. Jones
      - ins: B. de Medeiros
      - ins: C. Mortimore
    date: false
  OIDC-DISCOVERY:
    title: "OpenID Connect Discovery 1.0 incorporating errata set 2"
    target: "https://openid.net/specs/openid-connect-discovery-1_0.html"
    author:
      - ins: N. Sakimura
      - ins: J. Bradley
      - ins: M.B. Jones
      - ins: E. Jay
    date: false
  SAML2-CORE:
    title: "Assertions and Protocols for the OASIS Security Assertion Markup Language (SAML) V2.0"
    target: "https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf"
    author:
      - org: OASIS
    date: 2005
  SAML2-METADATA:
    title: "Metadata for the OASIS Security Assertion Markup Language (SAML) V2.0"
    target: "https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf"
    author:
      - org: OASIS
    date: 2005
  OIDC-ENTERPRISE:
    title: "OpenID Connect Enterprise Extensions 1.0 - draft 01"
    target: "https://openid.net/specs/openid-connect-enterprise-extensions-1_0.html"
    author:
      - ins: D. Hardt
      - ins: K. McGuinness
    date: false

informative:
  RFC3688:
  RFC7636:
  RFC9396:

  RFC9493:
  I-D.carleton-workload-authz-grant:
  SAML-MIGRATION:
    title: "SAML Connection Migration to OpenID Connect"
    target: "https://drafts.aaronpk.com/draft-openid-ipsie-saml-connection-migration/draft-openid-ipsie-saml-connection-migration.html"
    author:
      - ins: A. Parecki
    date: false
  DAI:
    title: "OAuth Domain-Authorized Issuer Trust Method"
    author:
      - ins: K. McGuinness
    date: false

--- abstract

Tenant Pairing lets an identity provider and an application use an
existing single sign-on connection to verify each other and approve
additional identity services for a specific pair of tenants. Examples
include replacing a SAML connection with an OpenID Connect one and
accepting Identity Assertion JWT Authorization Grants or Workload
Authorization Grants. Each party proves itself using only
what the other party's stored record of the existing connection
already holds about it, and each side enables only what its own
administrator approved. Parties with no existing connection can
also pair, with a narrower trust claim that this document states.

--- middle

# Introduction

An enterprise identity provider and an application that share a single
sign-on connection already trust each other for one purpose. Adding a
second purpose today, such as moving the connection to OpenID Connect or
accepting identity assertion grants for API access, means administrators
on both sides copy issuers, keys, and endpoints between consoles. Each
copy is a chance for error, and none of them reuses the trust the
connection already carries.

This document defines a pairing. A pairing records which identity
provider tenant and which application tenant work together, how each
party verified the other, and which identity services were approved
for that relationship. A service is enabled only when administrators
on both sides approved it: the application's administrator by
proposing it, and the identity provider's administrator, or a policy
that administrator recorded, by approving it. Each party then enables
the approved services on its own side.

For example, Acme already signs in to a payroll application through
its identity provider. Acme's payroll administrator proposes that the
payroll application accept identity assertion grants from that
identity provider, so that other applications Acme uses can call the
payroll API for a signed-in user. Acme's identity administrator
approves the proposal in the identity provider's console. The identity
provider then issues those grants for the payroll application's
authorization server, naming Acme's payroll tenant in each, and the
payroll application accepts them from Acme's identity provider for
that tenant only. Removing the pairing ends both. The single sign-on
connection supplied the evidence of the relationship, the
administrators supplied the authority, each party stated its own
tenant, and each made a change for that pair of tenants only.

Each party verifies the other from what it already holds. Through the
single sign-on connection, the application holds the identity
provider's entity identifier or issuer and the key it verifies
assertions with, and the identity provider holds the application's
entity identifier or client identifier and the endpoints it delivers
assertions or authorization codes to. This document authenticates the
messages that establish a pairing with those records and nothing else.
Parties with no connection can also pair. The identity provider's
tenant is then the one its approving administrator chooses, and the
pairing shows less: that each party controls the identifier it signs
with, not that the two tenants belong to the same enterprise.

A pairing records values that the peer designated for it, such as an
OAuth issuer or a client identifier. Unless the peer's signing keys
verify a value ({{pairing-keys}}), the pairing shows that the peer
named the value for this pairing, not that the peer controls it. What
each service then does with the values is defined by the
specification for that service.

The rest of this document answers four questions about a pairing:
which tenants are paired ({{paired-tenants}}), how each side knows its
peer ({{verifying}}), who approved what ({{approval-scope}} and
{{approval}}), and what changes when the pairing ends ({{unpair}}).
{{pairing}} describes a pairing, {{establishing}} how the parties
establish and remove one, {{verifying}} how each verifies the other, and
{{capabilities}} what a pairing enables for each service.

## Relationship to Other Work

The approval link and the start at the identity provider are adapted
from {{SAML-MIGRATION}}, which defines the SAML-to-OpenID-Connect case.
As there, the application sends the request and the identity provider
approves it, whichever side an administrator starts from. Unlike that
document, the browser does not carry the decision back for a pairing
with a connection: the application collects it with signed requests, so
an identity provider administrator can approve in the identity
provider's own console at any time. This document also generalizes the
connection (SAML or OpenID Connect) and the outcome (any registered
capability). Collection follows the polling of the OAuth device
authorization grant {{RFC8628}}, and each capability is a JSON object in
the shape of an OAuth authorization details object {{RFC9396}}.

The application identifies itself with a Client ID Metadata Document
{{I-D.ietf-oauth-client-id-metadata-document}}. The Identity Assertion
JWT Authorization Grant (ID-JAG)
{{I-D.ietf-oauth-identity-assertion-authz-grant}} leaves the mapping
between a Resource Authorization Server and its single sign-on
relationship to be "established out of band" (Section 5.2 of that
document); the `id_jag_audience` capability ({{assertion-grants}})
establishes it. That document also leaves the pairing of tenants to
configuration: the IdP takes `aud_tenant` from "the issuer tenant's
configuration for that Resource Authorization Server" (Section 6.4), and
the Resource Authorization Server must trust "iss and tenant together
for the recipient tenant" (Section 4.4.1). A pairing records those
tenants ({{paired-tenants}}). The Workload Authorization Grant
{{I-D.carleton-workload-authz-grant}} leaves Workload Identity Provider
registration out of scope (Section 6 of that document); the `wag_issuer`
capability ({{workload-grants}}) supplies the issuer identifier and
tenant that registration needs. Section numbers cited for
{{SAML-MIGRATION}} refer to its editor's copy dated 11 December 2026.

# Conventions and Terminology

{::boilerplate bcp14-tagged}

connection:
: A SAML or OpenID Connect single sign-on connection between the two
  parties, as each party has recorded it. Its type is one of the
  Connection Types in {{connection-reference}}.

identity provider:
: The party that asserts identities in the connection: the SAML identity
  provider or the OpenID Provider. For a pairing without a connection,
  the party that will assert identities.

application:
: The other party: the SAML service provider or the OpenID Connect
  Relying Party, including the APIs and authorization server it
  operates.

Party Identifier:
: The identifier of a party in this protocol. For the identity provider
  it is the party's OAuth issuer identifier {{RFC8414}}. For the
  application it is the URL of the Client ID Metadata Document that
  supplies its Pairing Key, or the client identifier of the connection
  when that client has a registered public key ({{pairing-keys}}).

Delivery Origin:
: For a SAML connection, the origin (scheme, host, and port) of an
  `AssertionConsumerService` location {{SAML2-METADATA}} in the identity
  provider's record of the connection. For an OpenID Connect connection,
  the origin of a redirect URI registered for the connection's client.

Pairing Key:
: The key a party signs Pairing Messages with, chosen by
  {{pairing-keys}} so that the other party can verify it from its own
  record of the connection. A DELETE is signed with a key that the
  other party obtains from the sender's Party Identifier ({{unpair}}).

Pairing Message:
: An HTTP pairing request or a successful signed collection response.

Pairing:
: The record, at each party, that one identity provider tenant and one
  application tenant have verified each other through this protocol, of
  how each verified the other, and of the capabilities approved for them
  ({{paired-tenants}}).

Capability:
: A named identity service that one party can enable for the other, such
  as accepting identity assertion grants ({{capabilities}}). A party
  advertises the capabilities it supports.

Approval:
: An administrator's decision that a capability be enabled for one
  pairing. Each party enables only capabilities that its own
  administrator approved.

Proposal:
: The capability objects that a PUT request asks to enable, on
  either side ({{pairing-request}}).

# Overview

~~~
 Application                         Identity provider   IdP admin
     |                                       |               |
     | (1) App admin approves the proposal   |               |
     | (2) PUT proposal (signed)             |               |
     |-------------------------------------->|               |
     |        (3) resolve connection, verify |               |
     | (4) approval_uri, interval            |               |
     |<--------------------------------------|               |
     |                                       |  (5) approve  |
     |                                       |<--------------|
     | (6) POST to collect (signed)          |               |
     |-------------------------------------->|               |
     | (7) Pairing Decision (signed)         |               |
     |<--------------------------------------|               |
     | (8) both enable the approved capabilities             |
~~~

The steps below follow the Acme example of the Introduction, in which
the proposal is accepting ID-JAGs:

1. The application's administrator selects the connection and approves a
   proposal: the capabilities to enable on each side. Acme's payroll
   administrator proposes `id_jag_audience`, which the identity provider
   enables, and `id_jag_issuer`, which the application enables.
2. The application sends a signed PUT request naming the
   connection, its Party Identifier and party data, and the proposal
   ({{pairing-request}}).
3. The identity provider resolves the connection to one record of its
   own, which also fixes its tenant, and verifies the request with a key
   that record names or designates ({{pairing-keys}}).
4. The identity provider holds the request for the administrators of the
   tenant that holds that record, and returns an `approval_uri` and a
   collection interval.
5. One of those administrators approves all or some of the proposed
   capabilities, or declines, in the identity provider's console or at
   the `approval_uri`, to which the application can link ({{approval}}).
6. The application collects the decision with signed requests
   ({{collection}}).
7. On the first collection after approval, the identity provider
   re-checks the connection, enables the approved capabilities that it
   enables, and returns a signed Pairing Decision
   ({{pairing-decision}}). For Acme, the identity provider starts issuing ID-JAGs for the payroll
   application's authorization server and Acme's payroll tenant, and the
   decision carries its issuer and tenant in `idp`.
8. The application re-checks the connection and enables the approved
   capabilities that it enables. The payroll application accepts
   ID-JAGs from that issuer and tenant for Acme's payroll tenant.
9. Either party can later remove the pairing, and each disables what it
   enabled for it ({{unpair}}). The identity provider stops issuing
   ID-JAGs for the pairing, and the payroll application stops accepting
   them.

Other services change only the proposal. Moving sign-in to OpenID
Connect proposes `oidc_client`, which the identity provider enables by
registering the application's client, and `oidc_issuer`, which the
application enables by accepting the identity provider's ID Tokens
({{replace}}). {{capabilities}} gives the enabling party of each
capability.

The application sends every request that creates a pairing, as in
{{SAML-MIGRATION}}. When the application publishes an initiation
endpoint, an administrator can also start in the identity provider's
console; the identity provider sends the administrator to the
application, which then sends the request ({{initiation}}). A pairing
without a connection adds a browser return to the application, because
no record selects the identity provider's tenant ({{no-connection}}).

# The Pairing {#pairing}

A pairing joins one identity provider tenant with one application tenant
({{paired-tenants}}), records what each party's administrator approved
for them ({{approval-scope}}), and holds the data each party gave about
itself ({{party-data}}). Each party also records the connection type,
which says how it verified the other ({{pairing-decision}}).

## Paired Tenants {#paired-tenants}

A pairing joins one identity provider tenant with one application
tenant: the pair (`idp.issuer`, `idp.tenant`) with the pair
(`app.authorization_server`, `app.tenant`). A party that serves a single
tenant omits its `tenant` member.

Each party states only its own tenant, and takes it from its own
records: the tenant that holds its record of the connection, or, for a
pairing without one, the tenant of the administrator who approved the
pairing at that party ({{no-connection}}). A party MUST NOT take its own
tenant from the other party's message or from the parameters of an
initiation ({{initiation}}). The other party's tenant is that party's
statement, bound to it by the Pairing Message signature, so a
multi-tenant party MUST NOT let one tenant's administrator state another
tenant's identifier.

Both parties record the two tenants with the pairing and apply them to
every capability that involves a tenant, as each service in
{{capabilities}} describes. When the application enables `oidc_issuer`
or `id_jag_issuer`, it trusts `idp.issuer` and `idp.tenant` together for
`app.tenant` as the recipient tenant (Section 4.4.1 of
{{I-D.ietf-oauth-identity-assertion-authz-grant}}). When `idp.tenant` is
present, it rejects an assertion from `idp.issuer` whose tenant claim is
absent or different.

An application MUST NOT enable a capability that would let one assertion
match more than one of its pairings: `iss`, `tenant`, and `aud_tenant`
together identify at most one pairing, as an assertion matches at most
one registration in Section 6.1 of
{{I-D.carleton-workload-authz-grant}}. Each pairing has its own tenants
and approvals, so an assertion that matched two pairings would leave the
application unable to tell which tenant it is for and which approvals
apply. When its record of the connection gives the identity provider's
tenant, the application checks this before sending the request. If
enabling the approved capabilities would break this, the application
enables nothing and removes the pairing ({{unpair}}).

## What an Approval Covers {#approval-scope}

The two administrators approve at different times, so their approvals
cover the values a capability uses differently:

* An identity provider administrator approves after seeing the request.
  The values that a capability uses from `app` and from its object in
  the request are named in that approval: the approval screen shows each
  of them ({{approval}}).
* An application administrator approves the proposal before the identity
  provider's values exist. Proposing a capability that the application
  enables authorizes the identity provider to designate, for this
  pairing only, the values that the capability takes from `idp` and the
  members that the identity provider adds to its object. The application
  records the values it receives in the Pairing Decision, and a different
  value requires a new pairing.

An approval ends when its pairing is removed, including by removal of
the connection it is based on ({{unpair}}, {{replace}}).

Approval fixes values, not documents. The values recorded with a pairing
(the Party Identifiers, `idp`, `app`, the members of each capability
object, and, when the pairing has a connection, the Delivery Origins
that the identity provider checked at activation) stay fixed for the
life of the pairing, and a different value requires a new pairing. A
document that one of these values locates, such as a Client ID Metadata
Document, SAML metadata, or the key set at an issuer's `jwks_uri`, is
refreshed as its own specification describes, so its keys, endpoints,
and redirect URIs can change without a new approval. A party MUST apply
to each refreshed document the checks it applied when it enabled the
capability, against the Delivery Origins recorded with the pairing when
it has a connection, and MUST NOT use a refreshed document that fails
them or that describes a different entity, such as SAML metadata with
another `entityID`.

A specification that defines a capability MUST state the role that
enables it, what that role records and for which tenant, the values it
uses and which party chooses each, and what its approval covers and
when it ends where these differ from the rules above.

For example, after a pairing with `id_jag_issuer`, the application
records `app.tenant`, from its own record of the connection, as the
recipient tenant; `idp.issuer` and `idp.tenant`, which the identity
provider stated in the Pairing Decision, as the issuer and tenant it
accepts ID-JAGs from; its administrator's approval of a proposal
containing `id_jag_issuer` as the approval that covered those values;
and the removal of the pairing or of its connection as the end of that
trust.

## Party Data {#party-data}

Each party identifies itself and its tenant in one JSON object: the
application in the `app` member of its PUT request
({{pairing-request}}), and the identity provider in the `idp` member of
its Pairing Decision ({{pairing-decision}}). Any other value that a capability
uses is a member of that capability's object ({{capabilities}}).

| Member | Carried in | Defined in |
| --- | --- | --- |
| `issuer`, `tenant` | `idp` | This section |
| `client_id`, `authorization_server`, `tenant` | `app` | This section |
| `saml_metadata_uri` | `saml_sp` and `saml_idp` objects | {{saml-sign-in}} |
| `tenant_claim` | `wag_issuer` object | {{workload-grants}} |

`idp`:
: JSON object with the identity provider's data, containing:

  * `issuer`: REQUIRED. Its Party Identifier.
  * `tenant`: its tenant identifier, the value it places in the `tenant`
    claim (Section 3.1 of
    {{I-D.ietf-oauth-identity-assertion-authz-grant}}). REQUIRED when
    its issuer is shared by several tenants.

`app`:
: JSON object with the application's data, containing:

  * `client_id`: REQUIRED. Its Party Identifier.
  * `authorization_server`: the issuer identifier of its authorization
    server.
  * `tenant`: its tenant identifier, the value the identity provider
    places in the `aud_tenant` claim (Section 3.1 of
    {{I-D.ietf-oauth-identity-assertion-authz-grant}}). REQUIRED when
    its authorization server serves several tenants.

# Establishing and Removing a Pairing {#establishing}

The application creates a pairing with a PUT request
({{pairing-request}}). An identity provider administrator decides it
({{approval}}), and the application learns the decision by collecting it
({{collection}}), receiving a Pairing Decision once it is approved
({{pairing-decision}}). Either party can remove the pairing ({{unpair}}).
{{states}} gives the state of a request at each party. An administrator
can also start at the identity provider ({{initiation}}).

## Pairing Request {#pairing-request}

The pairing API uses HTTP semantics {{RFC9110}}. The discovered
`tenant_pairing_endpoint` is the HTTPS collection URI at
each party. It MUST have no query or fragment. To form the resource
URI, append a slash if the path does not already end in one, then append
the pairing identifier as one path segment. For collection, append
`/collect` to that resource URI. Send requests to the intended peer's
endpoint and do not follow redirects. These examples use a collection
URI with the path `/pairings`:

| Sender | Request target | Effect |
| --- | --- | --- |
| Application | `PUT /pairings/{id}` | Submit the proposal |
| Application | `POST /pairings/{id}/collect` | Collect the decision and activate on first successful collection |
| Either party | `DELETE /pairings/{id}` | Withdraw the request or remove the pairing at the recipient |

The application generates the identifier before submitting the proposal.
It MUST use 16 cryptographically random octets encoded as 32 lowercase
hexadecimal digits and MUST NOT reuse an identifier. Both parties use
the same identifier at their respective endpoints. The identifier
selects a record. The signature authenticates the peer ({{messages}}).

The PUT body is an `application/json` object with the following members:

`issuer`:
: REQUIRED. The intended identity provider's Party Identifier.

`connection`:
: The Connection Reference ({{connection-reference}}). Omit this member
  for enrollment without a connection.

`app`:
: REQUIRED. The application's party data ({{party-data}}).

`capabilities`:
: REQUIRED. JSON array of the proposal: one capability object for each
  capability that the identity provider or the application would enable,
  carrying the members that the capability's definition says the
  application supplies ({{capabilities}}). MUST NOT be empty, and
  MUST NOT contain two objects of the same `type`.


`redirect_uri`, `state`:
: REQUIRED when the request names no connection, and ignored otherwise.
  Where the administrator's user agent returns, and an opaque value
  bound to the administrator's session at the application
  ({{no-connection}}).

`idp_tenant`:
: OPTIONAL, and ignored when the request names a connection. The
  identity provider tenant that the application's administrator expects
  to pair with ({{no-connection}}).

The application's administrator MUST have approved the proposal before
the request is sent.

### Request Processing {#request-processing}

The identity provider MUST:

1. Verify that `issuer` equals the recipient's Party Identifier.
2. Use the proposed connection to resolve exactly one active local
   record ({{connection-reference}}), unless the proposal names no
   connection. For an existing connection, verify that `app.client_id`
   is the Party Identifier for that record. For enrollment, use the
   Client ID Metadata Document at `app.client_id`. In both cases
   verify the HTTP signature with the application key that
   {{pairing-keys}} specifies, as described in {{messages}}.
3. When the request names a connection and `oidc_client` is proposed,
   verify that each redirect URI in the application's Client ID Metadata
   Document has a Delivery Origin.
4. Verify that each proposed capability is defined, that it supports
   each one that it would enable, and that each capability object and
   `app` carry the members that the capability needs from the
   application.
5. Determine its own tenant as {{paired-tenants}} requires.

The identity provider MUST reserve the resource identifier atomically.
A retry uses a fresh signature and the same proposal. For a retained
resource, authenticate the submitting application before disclosing
any resource data. If the peer and proposal match the stored values
(compare JSON values as in {{pairing-decision}}), return HTTP 200 with
the original approval URI, current remaining lifetime (zero after
decision or expiry), and polling interval. Do not create another
approval or change state. Return 409 for an identifier already reserved
by another proposal or peer. After discarding the proposal, retain a
reservation for its identifier and return 410 to subsequent PUTs for
that identifier. Requests cannot reopen a final state.

If verification of the signature fails, the identity provider responds
with HTTP status 401 and the error code `invalid_client`. If another check fails without a more specific response above, it responds with HTTP status 400 and `invalid_request`.
Errors use the JSON format of Section 5.2 of {{RFC6749}}.

Otherwise the identity provider holds the request for approval
({{approval}}) and responds with HTTP status 201 and a JSON object
containing:

`approval_uri`:
: A URL at the identity provider that opens the request for an
  authorized administrator ({{approval}}), like
  `verification_uri_complete` in Section 3.2 of {{RFC8628}}. It MUST NOT
  be guessable, as for `request_uri` in Section 2.2 of {{RFC9126}}.

`expires_in`:
: The number of seconds until the request expires if no one decides
  it.

`interval`:
: The minimum number of seconds between collections ({{collection}}).

The identity provider SHOULD limit the number of pending requests for
each connection.

## Approval {#approval}

The identity provider holds each request that passes
{{request-processing}} until an administrator decides it or it expires.

For a request with a connection, the identity provider makes the request
available only to administrators of the identity provider tenant that
holds the resolved record, for example under that connection in its
administrative console. The application can also send its
administrator's user agent to the request's `approval_uri`, which opens
the same request. The identity provider MUST ignore any parameter added
to that URL and MUST display an error if the `approval_uri` is unknown
or its request is no longer Pending ({{states}}). A decision submitted
after the request has left Pending has no effect. The browser carries no
result back: the application learns the decision only by collection
({{collection}}). A request without a connection is never listed, is
reached only through its `approval_uri`, and returns its decision
through the browser ({{no-connection}}).

The identity provider authenticates the user and determines whether the
user is authorized to administer the identity provider's side of the
connection. It MUST NOT ask any other user to approve.

An authorized user is shown the connection, the application's Party
Identifier, both paired tenants ({{paired-tenants}}), each proposed
capability with the party that would enable it and each value that it
uses from `app` and from its object ({{approval-scope}}). The user
approves a subset of the proposed capabilities, or declines.

The identity provider MAY approve without asking when a policy that an
identity provider administrator recorded before the request covers the
connection, the application, and every capability approved.

Approval in the identity provider's console shows that an authorized
administrator at each party acted on the same verified request. It does
not show that one browser visited both parties
({{approval-without-browser}}).

## Collection {#collection}

The application sends a signed POST to the resource's `/collect`
URI. The JSON body is an empty object, or an object with the `code`
required for first collection without a connection ({{no-connection}}).
It can collect even if the PUT response was lost. If it needs the
approval URI or interval again, it can retry the PUT. Each attempt
uses a fresh signature and obeys the polling interval, with a default
of five seconds when the interval is unknown (Section 3.5 of {{RFC8628}}).

The identity provider looks up the resource by its identifier. It
authenticates the request using the key for the application and
connection bound to that resource ({{messages}}). It returns
`invalid_grant` for an unknown resource or a missing bound connection
record, and HTTP 401 for a failed signature on a known live resource.

For an authenticated collection it responds according to the request's state as {{states}} describes, with HTTP
status 400 and the error codes of Section 3.5 of {{RFC8628}}, using
`slow_down` when the application collects more often than `interval`.

The first `collect` after approval activates the request: the identity
provider re-checks the connection ({{recheck}}), enables the approved
capabilities that it enables, and returns the first Pairing Decision
({{pairing-decision}}). Every later `collect` returns a newly signed
Pairing Decision and enables nothing. Every Pairing Decision for a request
MUST carry the same `capabilities` and `idp`.

The identity provider MUST keep the state of a request for as long as
its pairing exists, so that the application can recover the Pairing
Decision. For a request without a connection, it returns the first
Pairing Decision only to a `collect` that also carries the `code` it issued
for that request, and answers an earlier `collect` with
`authorization_pending` ({{no-connection}}). An approved request whose
Pairing Decision is not collected before an expiry that the identity
provider sets becomes expired, and nothing is enabled.

### Re-checking the Connection {#recheck}

Before activating a request, the identity provider verifies against its
current records that:

1. when the request names a connection, the record bound to the request
   still exists in the same tenant and still gives the application's
   Party Identifier as the proposal's `app.client_id` ({{pairing-keys}});
2. when the request names a connection, each document that an approved
   capability checks against Delivery Origins passes that check: the
   redirect URIs of the Client ID Metadata Document for `oidc_client`
   ({{oidc-sign-in}}), and the `AssertionConsumerService` locations for
   `saml_sp` ({{saml-sign-in}}); and
3. it still supports each approved capability that it enables.

The `collect` that activates the request is verified with the Pairing
Key that the current record gives ({{messages}}), so a change of that
key since submission is also checked. The original proposal
was authenticated on receipt
({{request-processing}}). If a check fails, the request becomes Failed
and the identity provider responds with `invalid_grant`. If a document
that a check needs cannot be retrieved, the request stays Approved and
the identity provider responds with HTTP status 503. When the request
names a connection, the identity provider records with the pairing the
Delivery Origins it checked ({{approval-scope}}).

Before activating a pairing based on a connection, the application
verifies that its own record of the
connection still exists in the same tenant and still names the key, or
the origin of the key, it used to verify the Pairing Decision.

## Pairing Decision {#pairing-decision}

A successful collection returns HTTP 200 and a signed
`application/json` response ({{messages}}). The decision is bound to
the specific collection request by the response signature. Its JSON
object contains:

`capabilities`:
: REQUIRED. JSON array of the approved capability objects, no two with
  the same `type`. Each is the object from the request, unchanged, with
  the members added that the capability's definition says the identity
  provider supplies, as authorization details are enriched in Section
  7.1 of {{RFC9396}}.

`idp`:
: REQUIRED. The identity provider's party data ({{party-data}}).

The application MUST verify the response as in {{messages}} against the
particular collection request it sent. It MUST verify that the local
request for that resource is still Requested ({{states}}), that
`idp.issuer` equals the intended identity provider's Party Identifier,
that no two objects in `capabilities` have the same `type`, and
that each object has the `type` of an object in that request, repeats each member of that object with an equal value, and
adds only members that the capability's definition says the identity
provider supplies. Values are compared as JSON values, with strings
compared code point by code point. If a Pairing Decision for a Requested
request fails these checks or the re-check of {{recheck}}, the
application removes the request ({{unpair}}), which also disables what
the identity provider enabled when it activated the request. When the
application's record of the connection holds the identity provider's
tenant, the application MUST also verify that `idp.tenant` equals it.

The identity provider activates a request when it first returns a
Pairing Decision for it, rather than when its administrator approves, so
that an approval nobody collects changes nothing (Section 5.1.1 of
{{SAML-MIGRATION}}). The application activates the request on the first
Pairing Decision that passes these checks and the re-check of {{recheck}},
after its administrator confirms when the pairing has no connection
({{no-connection}}). Each party records with the pairing the other
party's Party Identifier and the resource identifier, which together name the
pairing, and the values that the Pairing Decision carries.
Each party MUST record the connection type with the pairing, or that it
has none.

## Removing a Pairing {#unpair}

A party that removes a request or its pairing MUST disable the
capabilities it enabled for it and MUST send a signed DELETE without a body to the resource
URI at the other party. It SHOULD retry with a fresh signature until
it receives a successful response. The application can withdraw a
pending proposal in the same way.

The sender signs a DELETE with a key that the recipient obtains from
the sender's Party Identifier recorded with the request, rather than
from the connection's record: a key from the `jwks_uri` of the identity
provider's issuer, or from the application's Client ID Metadata Document
at its Party Identifier, or, when the application's Party Identifier is
the client identifier of an `oidc` connection, the public key registered
for that client ({{pairing-keys}}). A DELETE can only disable, never
enable, so it does not need the evidence of the connection, and it still
works after a party has removed its record of a SAML connection
({{replace}}).

The recipient looks up the request by the resource identifier. If it
holds that request and the request has not ended, it verifies the
DELETE as in {{messages}} with that key, responding with HTTP status
401 and `invalid_client` if that fails; otherwise it moves the request
to Removed, disables the capabilities it enabled for it, and responds
with HTTP status 204. To any other DELETE it responds with HTTP status
204 and changes nothing, so that a retry succeeds after the recipient
has removed or forgotten the request. Only a caller that knows the
resource identifier can tell these cases apart ({{collection}}).

The application acts only on a Pairing Decision for a request that is still
Requested ({{pairing-decision}}), so a removal takes effect whether the
DELETE or a Pairing Decision that answers an earlier `collect` arrives
first.

Removing a pairing does not remove the connection it was established on.
A party that removes a connection removes every pairing based on it
({{replace}}).

## Request States {#states}

A request has a state at each party from submission until it ends. The
tables below give, for each event, the states in which it is allowed,
the checks the party performs, the durable change to its state, and its
response. A party MUST NOT change the state of a request except as these
tables describe; an event in a state that its table does not list
changes nothing.

At the identity provider, a request is Pending until it is decided or
expires. Activation is one change of state: it enables the approved
capabilities that the identity provider enables and fixes every member
of the decision body, so that a `collect`
processed at the same time as another sees the request either Approved
or Active, never between the two. Declined, Expired, Failed, and Removed
are final.

| Event | In state | Checks | Change | Response |
| --- | --- | --- | --- | --- |
| PUT | None | {{request-processing}} | Pending | 201 |
| Repeat PUT | Any retained state | Same peer and proposal | None | 200 |
| Decision | Pending | {{approval}} | Approved or Declined | None |
| Timeout | Pending, Approved | None | Expired | None |
| `collect` | Pending | {{collection}} | None | `authorization_pending` |
| `collect` | Approved | {{collection}}, {{recheck}} | Active | First Pairing Decision |
| `collect`, re-check fails | Approved | {{recheck}} | Failed | `invalid_grant` |
| `collect`, document unavailable | Approved | {{recheck}} | None | 503 |
| `collect` | Active | {{collection}} | None | Same Pairing Decision, newly signed |
| `collect` | Declined | {{collection}} | None | `access_denied` |
| `collect` | Expired | {{collection}} | None | `expired_token` |
| `collect` | Failed, Removed, or none | None | None | `invalid_grant` |
| Removal or DELETE | Pending, Approved, Active | {{unpair}} | Removed, disabling if Active | 204 to a DELETE |
{: title="Request States at the Identity Provider"}

At the application, a request is Requested from submission until it is
activated or ends. A Pairing Decision for a request without a connection
waits in Confirming for the administrator ({{no-connection}}). Ended and
Removed are final; Ended is a request that the identity provider
declined or let expire.

| Event | In state | Checks | Change | Response |
| --- | --- | --- | --- | --- |
| Pairing Decision | Requested | {{pairing-decision}}, {{recheck}} | Active, or Confirming without a connection | None |
| Pairing Decision, checks fail | Requested | {{pairing-decision}}, {{recheck}} | Removed; sends DELETE | None |
| Confirmation | Confirming | {{no-connection}} | Active | None |
| Decline, timeout, or `idp_tenant` mismatch | Confirming | {{no-connection}} | Removed; sends DELETE | None |
| `access_denied` or `expired_token` | Requested | None | Ended | None |
| `invalid_grant` | Requested | None | Removed; sends DELETE | None |
| Removal or DELETE | Requested, Confirming, Active | {{unpair}} | Removed, disabling if Active | 204 to a DELETE |
{: title="Request States at the Application"}

The application sends DELETE after `invalid_grant` because the
identity provider can hold a request Active after removing the record
it was bound to ({{replace}}).

## Starting a Pairing at the Identity Provider {#initiation}

An administrator can start a pairing at the identity provider. The
identity provider sends the administrator's user agent to the
application, which authenticates the administrator and sends the Pairing
Request of {{pairing-request}}. This follows the login initiation of
Section 4 of {{OIDC-CORE}} and Section 10 of {{SAML-MIGRATION}}, which
sends the administrator to the service provider with an untrusted `iss`:
the identity provider passes hints, and the application acts only on
what it verifies. An initiation is never an approval: the identity
provider's administrator approves the resulting request as {{approval}}
describes, even when that administrator started it.

The identity provider sends the user agent to the application's
initiation endpoint ({{discovery}}) with the following parameters, as
query parameters or in an auto-submitted form POST as in Section 4 of
{{OIDC-CORE}}. `target_link_uri` is not used.

`iss`:
: REQUIRED. The identity provider's Party Identifier.

`login_hint`:
: OPTIONAL. As defined in Section 4 of {{OIDC-CORE}}.

`client_id`:
: OPTIONAL. For an `oidc` connection, the client identifier of the
  connection.

`idp_entity_id`, `sp_entity_id`:
: OPTIONAL. For a `saml2` connection, the entity identifiers of the
  connection.

`tenant`, `domain_hint`:
: OPTIONAL. As defined for login initiation in {{OIDC-ENTERPRISE}}.

`client_tenant`:
: OPTIONAL. The application's tenant, as the identity provider's record
  of the connection names it.

`capabilities`:
: OPTIONAL. Space-separated names of the capabilities that the identity
  provider's administrator proposes.

Every parameter is a hint. The application:

1. Applies the protections against framing that Section 4 of
   {{OIDC-CORE}} recommends.
2. Selects the connection from its own records, using the connection
   hints, and authenticates the user. When it holds such a connection,
   it SHOULD authenticate the user through it, with an authentication
   request or SAML `AuthnRequest` that it sends. An unsolicited SAML
   response or ID Token is not an initiation. If the connection hints
   name no connection in its records, the application stops. If there
   are no connection hints and it holds no connection with the identity
   provider, the pairing has no connection ({{no-connection}}).
3. Determines its own tenant as {{paired-tenants}} describes.
   `client_tenant` only selects where the user signs in.
4. Checks `iss`. For an `oidc` connection, `iss` MUST equal the issuer
   of the connection. For a `saml2` connection, `iss` MUST be the issuer
   that the application already associates with that identity provider
   ({{discovery}}); an initiation cannot introduce one. When there is no
   connection, the application displays `iss` as unverified. If a check
   fails, the application stops.
5. Shows an authorized administrator `iss`, the connection or that there
   is none, its own tenant, and the proposed capabilities. It MUST NOT
   send a Pairing Request as a result of an initiation until that
   administrator confirms. If the user is not authorized, the
   application displays an error, or it MAY hold the initiation for an
   authorized administrator and show who started it.
6. Sends a PUT request ({{pairing-request}}).

For a `saml2` connection, the application has verified `iss` only once
the identity provider's Pairing Decision verifies with the key from the
application's record ({{pairing-keys}}).

# Verifying the Parties {#verifying}

Each party verifies the other's Pairing Messages from its own record of
the connection: the record selected by the Connection Reference
({{connection-reference}}), the key that record names or designates
({{pairing-keys}}), and the checks of {{messages}}. Without a
connection, the evidence is narrower and the identity provider's tenant
is chosen by its approving administrator ({{no-connection}}).

## Connection Reference {#connection-reference}

A proposal based on a connection carries the `connection` member,
a JSON object whose `type` member is one of:

`saml2`:
: A SAML 2.0 Web Browser SSO connection {{SAML2-CORE}}. The object also
  contains `idp_entity_id`, `sp_entity_id`, and `acs_url`, an
  `AssertionConsumerService` location {{SAML2-METADATA}} that the
  application uses for the connection.

`oidc`:
: An OpenID Connect connection {{OIDC-CORE}}. The object also contains
  `issuer` and `client_id`. When the ID Tokens that the application
  receives through the connection carry a `tenant` claim
  {{OIDC-ENTERPRISE}}, it also contains `tenant`, with that claim's
  value.



On receiving a PUT request with a `connection` member, the identity
provider MUST resolve it to exactly one active record of its own whose
identifiers equal those in `connection`, using simple string comparison
(Section 6.2.1 of {{RFC3986}}); for `acs_url`, the record lists that
location. It MUST reject a request whose `connection` resolves to no
record or to more than one. A pairing without a connection omits the
member ({{no-connection}}). Store the resolved connection with the
resource. Later requests identify it by the resource URI. Collection
requests and decisions use the record bound to that resource. Removal
uses the key specified in {{unpair}}.

The members of `connection` only select a record: a
party's tenant is the one that holds the record selected
({{paired-tenants}}), and an approver at the identity provider
administers that tenant ({{approval}}).

## Pairing Keys {#pairing-keys}

Each party signs Pairing Messages with a Pairing Key that the other
party obtains from its own record of the connection:

| Connection | Identity provider signs with | Application signs with |
| --- | --- | --- |
| `saml2` | A signing key from the IdP's `KeyDescriptor` in the application's record | A key from the designated Client ID Metadata Document |
| `oidc` | A key from the `jwks_uri` of the connection's issuer | A public key registered for the connection's client; otherwise as for `saml2` |
| No connection | A key from the `jwks_uri` of the identity provider's issuer | A key from the Client ID Metadata Document at `app.client_id` |

The designated Client ID Metadata Document of a connection is
the first of the following that exists:

1. The document that the identity provider's record of the connection
   names: the connection's client identifier, when it is a Client ID
   Metadata Document URL, or the `ClientId` of a `PairingClient` element
   in the service provider metadata held in that record ({{discovery}}).
2. The document that the `client_id` member of the application's
   well-known document ({{discovery}}) names on the Delivery Origins of
   the connection, when they all name the same one. A well-known
   location represents the entire origin (Section 4.1 of {{RFC8615}}),
   so this designation is made by the origin's operator, not by a
   tenant that can publish content under a path on that origin.

The designated document's URL and its `jwks_uri` MUST have a Delivery
Origin. A document that merely has a Delivery Origin is not
designated.

A party MUST verify a Pairing Message only with a key it obtained as
this section describes, or, for a DELETE, as {{unpair}} describes. It
MUST NOT use any other key, key location, or certificate, whether
carried in the message, in a signature parameter, or in discovery output other
than the designation above.

The identity provider's Party Identifier is an OAuth issuer even when
the connection is `saml2`. The application verifies the issuer in the
Pairing Decision using the key it holds for the SAML entity named in
the proposal. A DELETE from the identity provider is verified with its
issuer's keys ({{unpair}}).

## Signed Pairing Messages {#messages}

Pairing requests and successful collection responses use HTTP Message
Signatures {{RFC9421}} over HTTPS. The sender MUST include the
`Signature-Input` and `Signature` fields with the label `pairing`.
The signature parameters MUST include `tag="tenant-pairing"`,
`created`, `expires`, and a fresh `nonce` with at least 128 bits of randomness. The recipient MUST verify
that tag, that creation is not in the future, and that expiry is after
creation, no more than five minutes later, and has not passed. It MUST
reject a nonce already accepted for that signer within the validity
window. Retries use a new nonce. An implementation can allow a bounded
clock skew when checking time and retain accepted nonces accordingly.

* Every request signature MUST cover `"@method"` and `"@target-uri"`.
  PUT and POST have JSON bodies and MUST also cover `"content-type"`
  and `"content-digest"`. Reject a DELETE containing a body.
* The signature on a successful collection response MUST cover
  `"@status"`, `"content-type"`, `"content-digest"`, `"@method";req`,
  `"@target-uri";req`, and `"signature";key="pairing";req`. The last
  component selects the pairing signature from the originating request
  (Sections 2.1.2 and 2.4 of {{RFC9421}}). The application MUST use its
  own outstanding request to reconstruct these components. This binds
  the decision to one collection attempt, including its nonce. All
  other responses rely on the authenticated HTTPS exchange.
* Each signed JSON body MUST have media type `application/json` and a
  `Content-Digest` field containing a SHA-256 digest ({{RFC9530}}). The
  recipient MUST recompute and verify that digest over the received
  content before using the JSON. Reject duplicate JSON member names.

The verifier MUST require the components above and verify the signature
with an asymmetric key authorized by {{pairing-keys}}, or by {{unpair}}
for DELETE. Select an allowed algorithm consistent with the key and
its parameters. Verifiers MUST support `rsa-pss-sha512` for RSA keys
and `ecdsa-p256-sha256` for P-256 keys as defined in {{RFC9421}}.
An optional `keyid` only selects among the authorized keys. It never
authorizes a key or its retrieval location. Reject a missing or invalid
required signature before taking the requested action or using a
decision. Servers MUST send `Cache-Control: no-store` on pairing responses.

## Connection Key Use {#connection-key-use}

A verifier MUST restrict use of a connection's signing keys under this
specification to the methods, targets, signature tag, and message
components specified in {{messages}}. Each enabled capability uses the
keys required by its own specification.

## Pairings Without a Connection {#no-connection}

When the parties share no connection, proposals omit
`connection`, and neither party has a record to verify the other
against. Such a pairing establishes that the application controls the
key in the Client ID Metadata Document at its Party Identifier, that the
identity provider controls its issuer, and that an administrator at each
party chose that party's side of the pairing. It does not establish that
the identity provider tenant represents the enterprise behind the
application tenant; that rests on what the administrators knew when they
chose.

For a pairing without a connection, each party MUST also record
that its approving administrator chose its own tenant. Each party's
policy decides which capabilities such a pairing may enable.

The administrator effort is at least one identifier entered at the
application, naming the identity provider, and one sign-in and approval
at the identity provider. A pairing started at the identity provider
({{initiation}}) moves the identifier to the identity provider and adds
a confirmation at the application.

In this mode no record selects the identity provider's tenant, so the
decision returns through the administrator's user agent:

* The identity provider never lists the request. The application sends
  its administrator's user agent to the request's `approval_uri`
  ({{approval}}). The identity provider MUST bind the request to a
  tenant that the user who presents it there administers. That tenant is
  the identity provider's side of the pairing ({{paired-tenants}}); an
  approver who administers several tenants chooses one. When the request
  carries `idp_tenant`, the identity provider MUST bind it only to that
  tenant, and its Pairing Decision carries `idp.tenant`.
* The identity provider binds and decides such a request once. If its
  `approval_uri` is opened after the request has been bound to a tenant
  or decided, the identity provider MUST display an error and MUST NOT
  redirect or issue a code.
* The identity provider MUST display the application's Party
  Identifier and state that no existing connection backs the request.
* After the decision, the identity provider redirects the user agent to
  the request's `redirect_uri` with `state`, `iss` (modelled on the
  `iss` parameter of Section 2 of {{RFC9207}}), and either `code`, a
  single-use value valid for no more than five minutes, or
  `error=access_denied`.
* The application MUST verify that `state` belongs to its
  administrator's session and that `iss` is the Party Identifier it sent
  the request to, and then sends `collect` with the member `code`. The
  identity provider returns the first Pairing Decision only to a `collect`
  that carries the code it issued for that request, and invalidates the
  code on first use. Later `collect` requests need no code. PKCE
  {{RFC7636}} is not used: a party that intercepts the code cannot
  redeem it, because only a `collect` signed with the application's
  Pairing Key for that resource can.
* The application MUST NOT activate the pairing until its administrator,
  in the session that `state` belongs to, has been shown `idp.issuer`
  and `idp.tenant` from the Pairing Decision and has confirmed them. When
  the request carried `idp_tenant`, the application first verifies that
  `idp.tenant` equals it. If it does not, or if the administrator
  declines or does not confirm within a time that the application sets,
  the application removes the request ({{unpair}}), which also disables
  what the identity provider enabled at activation.
* Because any party with a Client ID Metadata Document can send a
  request, the identity provider SHOULD limit the rate of requests and
  the number of pending requests for each application and each tenant.
* The application publishes the discovery document of {{discovery}} at
  the origin of its Party Identifier, and its `redirect_uri` MUST have
  that origin.
* An identity provider that starts a pairing by initiation learns the
  application's Party Identifier from its administrator.

# Using a Pairing {#capabilities}

A capability is enabled by one role for the other. Each capability in a
Pairing Message is a JSON object whose `type` member names it, in the
shape of an authorization details object (Section 2 of {{RFC9396}}). The
object's other members are the values that the capability's definition
gives it, each supplied by the application in the request or added by
the identity provider in the Pairing Decision. A capability also uses the
identity and tenant members of `idp` and `app` ({{party-data}}). An
approval applies only to the paired tenants ({{paired-tenants}}), and
each capability is approved on its own ({{approval}}). The subsections
below group the capabilities by the service they provide and, for each,
name the role that enables it and what that role records.

The following table is non-normative. It lists common uses of a
pairing.

| Use case | Connection | Usually started at | Identity provider enables | Application enables |
| --- | --- | --- | --- | --- |
| SAML to OpenID Connect | `saml2` | Application | `oidc_client` | `oidc_issuer` |
| ID-JAG for an application | `saml2`, `oidc` | Identity provider | `id_jag_audience` | `id_jag_issuer` |
| WAG, WIP as identity provider | `saml2`, `oidc`, or none | Identity provider | none | `wag_issuer` |
| First single sign-on | None | Application | `oidc_client` | `oidc_issuer` |
| OpenID Connect to SAML | `oidc` | Application | `saml_sp` | `saml_idp` |

A proposal carries both columns in one `capabilities` array; each
capability's definition says which party enables it. Provisioning,
Shared Signals, and logout are expected to be added as capabilities.

## OpenID Connect Sign-In {#oidc-sign-in}

`oidc_client`:
: Enabled by the identity provider, which records `app.client_id` as an
  OpenID Connect client, with the redirect URIs of its Client ID
  Metadata Document. When the pairing has a connection, the identity
  provider enables it only if each redirect URI has a Delivery Origin
  ({{recheck}}), and checks each refresh of the document the same way
  ({{approval-scope}}).

`oidc_issuer`:
: Enabled by the application, which records trust in ID Tokens from
  `idp.issuer` for sign-in. It applies the paired tenants as
  {{paired-tenants}} describes.

A pairing based on a SAML connection can also move it to OpenID
Connect ({{replace}}).

### Moving a SAML Connection to OpenID Connect {#replace}

A pairing based on a `saml2` connection that enables both `oidc_client`
and `oidc_issuer` creates an OpenID Connect connection between the same
parties: the client `app.client_id` at the identity provider and the
issuer `idp.issuer` at the application. The identity provider MUST NOT
disable the SAML connection as a consequence of the pairing. Identity
continuity and downgrade follow Sections 8 and 12.10 of
{{SAML-MIGRATION}}; the `sub_id` format they rely on is defined in
Section 3.2 of {{I-D.ietf-oauth-identity-assertion-authz-grant}} and
{{RFC9493}}.

Switching sign-in to OpenID Connect, and rolling back, is the
application's own decision (Section 9 of {{SAML-MIGRATION}}). An
identity provider administrator removes the SAML connection once the
application no longer needs it.

When both `oidc_client` and `oidc_issuer` are approved, each party's
pairing is based on the OpenID Connect connection from the time that
party activates it, and no longer on the SAML connection. Removing the
SAML connection then leaves the pairing and its approvals in place, and
removing the OpenID Connect connection removes the pairing ({{unpair}}).
The resource retains the original SAML connection as its verification
record ({{connection-reference}}). Once the identity provider has
removed its record of the SAML connection, the request can no longer be
collected ({{collection}}); a DELETE uses neither that record nor the
SAML key, so either party can still remove the pairing ({{unpair}}).
When only one of the two capabilities is approved, no OpenID Connect
connection is created and the pairing stays based on the SAML
connection.

TODO: carry the rules of Sections 8 and 12.10 of {{SAML-MIGRATION}}
into this document.

## SAML Sign-In {#saml-sign-in}

`saml_sp`:
: Enabled by the identity provider, which records the service provider
  described at its object's `saml_metadata_uri`. When the pairing has a
  connection, the identity provider enables it only if each
  `AssertionConsumerService` location in that metadata has a Delivery
  Origin ({{recheck}}), and checks each refresh of the metadata the same
  way ({{approval-scope}}).

`saml_idp`:
: Enabled by the application, which records trust in SAML assertions
  from the identity provider described at its object's
  `saml_metadata_uri`.

The objects of these capabilities have one member:

`saml_metadata_uri`:
: In a `saml_sp` object, the URL of the application's SAML metadata,
  supplied by the application. In a `saml_idp` object, the URL of the
  identity provider's SAML metadata, added by the identity provider.

## Identity Assertion JWT Authorization Grants {#assertion-grants}

`id_jag_issuer`:
: Enabled by the application, which records trust in ID-JAGs from
  `idp.issuer` and `idp.tenant` at `app.authorization_server`. It
  applies the paired tenants as {{paired-tenants}} describes.

`id_jag_audience`:
: Enabled by the identity provider, which records issuance of ID-JAGs
  for `app.authorization_server` and `app.tenant`, mapped to the
  connection. The identity provider issues ID-JAGs for this pairing with
  `aud` set to `app.authorization_server`, `tenant` set to `idp.tenant`,
  and `aud_tenant` set to `app.tenant`, each tenant claim only when its
  member is present (Section 6.4 of
  {{I-D.ietf-oauth-identity-assertion-authz-grant}}).

## Workload Authorization Grants {#workload-grants}

`wag_issuer`:
: Enabled by the application, which records `idp.issuer` and its tenant
  claim as a Workload Identity Provider at `app.authorization_server`.
  The application registers `idp.issuer` with its object's
  `tenant_claim` and `idp.tenant` as the registration's distinguishing
  claim and value (Section 6.3 of
  {{I-D.carleton-workload-authz-grant}}), for `app.tenant`. Because the
  identity provider now knows the application's tenant identifier, it
  MAY carry it as `aud_tenant`, as that section permits.

Enabling `wag_issuer` is not a client registration (Section 6 of
{{I-D.carleton-workload-authz-grant}}). It records issuer trust only;
the keys and permissions (Sections 6.1 and 6.2 of that document) remain
the authorization server's decision.

The object of this capability has one member:

`tenant_claim`:
: Added by the identity provider. The name of the claim that carries
  `idp.tenant`, when it is not `tenant` (Section 6.3 of
  {{I-D.carleton-workload-authz-grant}}). Default `tenant`.

# Discovery {#discovery}

The identity provider publishes the following members in its
authorization server metadata {{RFC8414}}:

`tenant_pairing_endpoint`:
: REQUIRED. HTTPS collection URI for pairing resources ({{pairing-request}}).



`tenant_pairing_capabilities_supported`:
: OPTIONAL. JSON array of the capabilities the identity provider
  supports.

The application publishes a JSON document at the well-known URI
`/.well-known/tenant-pairing` {{RFC8615}} on each of its Delivery
Origins, with the following members:

`tenant_pairing_endpoint`:
: REQUIRED. HTTPS collection URI for removal at the application ({{unpair}}).

`client_id`:
: OPTIONAL. The URL of the Client ID Metadata Document whose keys the
  application uses for pairings based on connections with this Delivery
  Origin ({{pairing-keys}}).

`tenant_pairing_initiation_endpoint`:
: OPTIONAL. URL at which the application accepts initiations
  ({{initiation}}).

`tenant_pairing_capabilities_supported`:
: OPTIONAL. JSON array of the capabilities the application supports.

A SAML service provider MAY also publish its initiation endpoint and
its Client ID Metadata Document in `<md:Extensions>` elements of its
SAML metadata {{SAML2-METADATA}}, as Section 10 of {{SAML-MIGRATION}}
does for the start of a migration. Because SAML metadata describes one
entity, a service provider serving several tenants on one origin can
then give each tenant its own values:

~~~ xml
<tp:PairingInitiation
    xmlns:tp="urn:ietf:params:xml:ns:tenant-pairing"
    Location="https://app.example/t/acme/pair"/>
<tp:PairingClient
    xmlns:tp="urn:ietf:params:xml:ns:tenant-pairing"
    ClientId="https://app.example/t/acme/client.json"/>
~~~

The application locates the identity provider of an `oidc` connection
from the connection's issuer metadata {{OIDC-DISCOVERY}}. For a `saml2`
connection, it uses an issuer supplied by its administrator or a hint in
the identity provider's SAML metadata.

The identity provider locates the application's endpoints at the
well-known URI on a Delivery Origin from its own record of the
connection. For a `saml2` connection whose record holds service provider
metadata with a `PairingInitiation` element, it uses that element's
`Location` as the initiation endpoint instead. When there is a
connection, the identity provider MUST NOT send a user agent to an
initiation endpoint that does not have a Delivery Origin.

Discovery locates endpoints and does not establish trust, with one
exception: when the identity provider's record designates no Client ID
Metadata Document, the `client_id` member of the application's
well-known document does ({{pairing-keys}}).

# Security Considerations

TODO. This section records the rules the protocol depends on.

## Evidence Comes from the Verifier's Record

Every key a party relies on is named by its own record of the
connection, or published in a document that this record or the operator
of a Delivery Origin designates, and is never taken from the message,
other discovery output, or a signature parameter ({{pairing-keys}}). Pairings
without a connection are the exception ({{no-connection}}), and so is a
DELETE, which can only disable ({{unpair}}).

## Verification Is Not Approval

Verifying the counterparty enables nothing. A capability is enabled
only by an approval from an administrator on the enabling side
({{approval-scope}}), given when the request is decided or through a
policy recorded beforehand ({{approval}}).

## Approval Without a Browser Return {#approval-without-browser}

For a pairing with a connection, the identity provider's tenant comes
from its own record ({{connection-reference}}), so an `approval_uri`
that leaks lets only administrators of that tenant act on the request,
and the application learns their decision by signed collection. The
protocol gives up evidence that the administrator who started the
request at the application and the one who approved it at the identity
provider used the same browser. Without a connection, the user who opens
the `approval_uri` selects the identity provider's tenant. The browser
return of {{no-connection}} stops an administrator of another tenant who
approves a leaked `approval_uri` first from completing the pairing on
their own, because the code reaches only their browser and the
application accepts it only with its own administrator's `state`.
Against one who can also make the application administrator's browser
load that callback, what remains is the application's administrator, who
confirms the identity provider tenant before the application activates
the pairing ({{no-connection}}). The same confirmation, or the identity
provider's binding to `idp_tenant`, keeps a request from being bound to
another tenant because the administrator's browser was signed in to it
at the identity provider, for example through login cross-site request
forgery.

## Connection Key Confinement

A verifier using a connection's key checks the pairing signature tag
and all required HTTP components ({{messages}}). The SAML key verifies
the collection response for this application and resource. It gives
no authority to sign assertions or tokens for the newly enabled service.

## Tenant Confusion

A party states only its own tenant and takes it from its own records
({{paired-tenants}}). A multi-tenant party that let one tenant's
administrator state another tenant's identifier would let that
administrator receive approvals meant for the other tenant.

## Forged Initiations

Anyone can construct an initiation ({{initiation}}), so a forged one can
at most bring an administrator to the application's confirmation screen.
The application's checks of `iss` keep a forged initiation from sending
its Pairing Request, and its administrator's user agent, to an issuer it
does not associate with the connection, and an initiation cannot
introduce an issuer for a `saml2` connection. When there is no
connection, only the administrator's confirmation stands between the
administrator and an attacker's approval page, which can imitate the
identity provider's sign-in page. An issuer that the application's own
administrator associated with a SAML identity provider is verified only
when the Pairing Decision arrives, after the administrator's user agent has
visited it.

## Delivery Origin Granularity

An origin is a coarse boundary. Path-based multi-tenant service
providers share one origin across tenants (Section 12.1 of
{{SAML-MIGRATION}}). The application's Pairing Key therefore comes only
from a Client ID Metadata Document that the identity provider's record
or the origin's operator designates ({{pairing-keys}}), never from any
document that merely has the origin. A service provider that lets
tenants write to its well-known locations defeats this (Section 4.1 of
{{RFC8615}}).

A Connection Reference resolves to exactly one record
({{connection-reference}}), so when the members of `connection` cannot
tell two connections apart, the request fails rather than binding to
either.

## Freshness

Approval can take days. Both parties re-check the connection
before a pairing takes effect ({{recheck}}).

## Pairings Without a Connection


See {{no-connection}}.

## Client ID Metadata Document Retrieval

Retrieval is subject to Section 10.7 of
{{I-D.ietf-oauth-client-id-metadata-document}}.

# Privacy Considerations

The same resource identifier appears in requests to both parties and
can correlate their records. Resource identifiers and approval URIs
should be redacted from access logs available outside the tenant's
administrative boundary.

# IANA Considerations

TODO. Registrations expected:

* OAuth Authorization Server Metadata: `tenant_pairing_endpoint` and
  `tenant_pairing_capabilities_supported`.
* Well-Known URIs: `tenant-pairing`, whose document has the members
  `tenant_pairing_endpoint`, `client_id`,
  `tenant_pairing_initiation_endpoint`, and
  `tenant_pairing_capabilities_supported`.
* XML namespace {{RFC3688}}: `urn:ietf:params:xml:ns:tenant-pairing`,
  for the `PairingInitiation` and `PairingClient` elements.
* New registries: Tenant Pairing Connection Types and Tenant Pairing
  Capabilities.

--- back

# Open Issues

1. The `workgroup` and `category` are placeholders.
2. Discovering the identity provider from a domain for
   {{no-connection}}, for example through the DNS policy of {{DAI}},
   which defers client-side discovery.
3. Provisioning, Shared Signals, and logout capabilities.
4. Interoperability of the HTTP signature algorithms with keys already
   deployed for SAML and OpenID Connect ({{messages}}).

5. Whether every identity provider must have an OAuth issuer.
6. The hint in the identity provider's SAML metadata that names its
   OAuth issuer ({{discovery}}) is not yet defined.
7. The `PairingInitiation` element and the `MigrationInitiation` element
   of Section 10 of {{SAML-MIGRATION}} do the same thing for two flows;
   one element could serve both. The namespace is a placeholder.
8. WAG where the Workload Identity Provider's operator is the client,
   not the identity provider, in the connection: pairing roles
   would then differ from connection roles.
9. Whether `tenant_claim` is needed, or every issuer shared by several
   tenants should use the `tenant` claim, as Section 6.3 of
   {{I-D.carleton-workload-authz-grant}} recommends.
10. Coordination with the author of {{SAML-MIGRATION}}, including this
    document's collection of decisions by signed request instead of
    through the browser for pairings with a connection.
11. Whether a pairing without a connection may start from an
    initiation.
12. {{OIDC-ENTERPRISE}} defines `tenant`, `domain_hint`, and
    `client_id` for login initiation, but not `client_tenant`. Align
    when a revision adds it.
13. Verifying an issuer that the application's administrator associates
    with a SAML identity provider before sending the administrator's
    user agent to it, for example with a signed response to PUT.
    Such a response would need a binding to the proposal and the
    verification rules in {{connection-key-use}}.
14. Service providers that share one entity identifier and one
    `AssertionConsumerService` location across tenants cannot be told
    apart by `connection`, so their connections cannot back a pairing at
    an identity provider that holds several of them
    ({{connection-reference}}).
15. How an identity provider tells its administrators that a request is
    waiting in its console ({{approval}}).

# Acknowledgments
{:numbered="false"}

This document builds on {{SAML-MIGRATION}} by Aaron Parecki.

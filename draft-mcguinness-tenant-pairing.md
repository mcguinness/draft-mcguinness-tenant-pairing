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
  RFC7515:
  RFC7519:
  RFC8414:
  RFC8615:
  RFC8628:
  RFC8725:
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
  RFC6838:
  RFC7523:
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
additional identity services for a specific pair of tenants. Each
request covers one service, which either party can withdraw separately.
Examples include moving sign-in from SAML to OpenID Connect and
accepting Identity Assertion JWT Authorization Grants or Workload
Authorization Grants. Each party proves itself using only
what the other party's stored record of the existing connection
already holds about it, and each side enables only what its own
administrator approved. Parties with no existing connection can
first establish sign-in, with a narrower trust claim.

--- middle

# Introduction

An enterprise identity provider and an application that share a single
sign-on connection already trust each other for one purpose. Adding a
second purpose today, such as moving the connection to OpenID Connect or
accepting identity assertion grants for API access, means administrators
on both sides copy issuers, keys, and endpoints between consoles. Each
copy is a chance for error, and none of them reuses the trust the
connection already carries.

A pairing records which identity provider tenant and which application
tenant work together. Each service has its own approval within that
pairing. The application's administrator proposes one complete service
and the identity provider's administrator, or a policy that administrator
recorded, approves the request in full or declines it. Each party records
how it verified the other for that service and enables its part.

For example, Acme already signs in to a payroll application through
its identity provider. Acme's payroll administrator proposes that the
payroll application accept identity assertion grants from that
identity provider, so that other applications Acme uses can call the
payroll API for a signed-in user. Acme's identity administrator
approves the proposal in the identity provider's console. The identity
provider then issues those grants for the payroll application's
authorization server, naming Acme's payroll tenant in each, and the
payroll application accepts them from Acme's identity provider for
that tenant only. Either administrator can end that approval without
affecting sign-in. The single sign-on connection supplied the evidence
of the relationship, the administrators supplied the authority, and
each party stated its own tenant.

Each party verifies the other from what it already holds. Through the
single sign-on connection, the application holds the identity
provider's entity identifier or issuer and the key it verifies
assertions with, and the identity provider holds the application's
entity identifier or client identifier and the endpoints it delivers
assertions or authorization codes to. This document authenticates the
messages for each service using that evidence. Without an existing
connection the parties can first set up sign-in ({{no-connection}}).
The resulting approval shows that each party controls the identifier
it signs with. It does not establish that the two tenants belong to the
same enterprise.

A service approval records values the peer designated for the service,
such as an OAuth issuer or client identifier. Unless the peer's signing
keys verify a value ({{pairing-keys}}), the signature establishes who
designated it. The specification for the service defines how each party
uses the value.

{{pairing}} describes the tenants and their service approvals.
{{establishing}} defines how to obtain, replace and withdraw an approval.
{{verifying}} defines how the parties verify each other, and
{{capabilities}} defines the services.

## Relationship to Other Work

The approval link and the start at the identity provider are adapted
from {{SAML-MIGRATION}}, which defines the SAML-to-OpenID-Connect case.
As there, the application sends the request and the identity provider
approves it, whichever side an administrator starts from. Unlike that
document, the browser does not carry the decision back for a pairing
with a connection: the application collects it with signed requests, so
an identity provider administrator can approve in the identity
provider's own console at any time. This document also generalizes the
connection (SAML or OpenID Connect) and the outcome (the services
in {{capabilities}}). Collection follows the polling of the OAuth device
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
  record of the connection. A `delete` is signed with a key that the
  other party obtains from the sender's Party Identifier ({{unpair}}).

Pairing Message:
: A Pairing Request or a Pairing Token.

Pairing:
: The relationship between one identity provider tenant and one
  application tenant, including the service approvals between them
  ({{paired-tenants}}).

Capability:
: A named action that one party enables for the other, such as issuing
  identity assertion grants for an audience ({{capabilities}}).

Service:
: A complete set of capabilities approved and removed together.
  A service can require actions by one party or both.

Service approval:
: The record at each party of the terms both parties approved for one
  service, the evidence used to verify the peer and the configuration
  enabled under that approval ({{approval-scope}}).

Proposal:
: The complete set of capability objects for one service in a
  `create` request ({{pairing-request}}).

# Overview

~~~
 Application                         Identity provider   IdP admin
     |                                       |               |
     | (1) App admin approves the proposal   |               |
     | (2) create (signed)                   |               |
     |-------------------------------------->|               |
     |        (3) resolve connection, verify |               |
     | (4) approval_uri, interval            |               |
     |<--------------------------------------|               |
     |                                       |  (5) approve  |
     |                                       |<--------------|
     | (6) collect (signed)                  |               |
     |-------------------------------------->|               |
     | (7) Pairing Token (signed)            |               |
     |<--------------------------------------|               |
     | (8) App verifies token and enables its part           |
~~~

The steps below follow the Acme example of the Introduction, in which
the proposal is accepting ID-JAGs:

1. The application's administrator selects the connection and approves a
   proposal: the capabilities to enable on each side. Acme's payroll
   administrator proposes `id_jag_audience`, which the identity provider
   enables, and `id_jag_issuer`, which the application enables.
2. The application sends a signed `create` request naming the
   connection, its Party Identifier and party data, and the proposal
   ({{pairing-request}}).
3. The identity provider resolves the connection to one record of its
   own, which also fixes its tenant, and verifies the request with a key
   that record names or designates ({{pairing-keys}}).
4. The identity provider holds the request for the administrators of the
   tenant that holds that record, and returns an `approval_uri` and a
   collection interval.
5. One of those administrators approves the request in full or
   declines it in the identity provider's console or at the
   `approval_uri` ({{approval}}).
6. The application collects the decision with signed requests
   ({{collection}}).
7. On the first successful collection after approval, the provider
   re-checks the connection, enables its part of the service, and
   returns a signed Pairing Token ({{pairing-token}}). For
   Acme, the identity provider starts issuing ID-JAGs for the payroll
   application's authorization server and Acme's payroll tenant, and the
   token carries its issuer and tenant in `idp`.
8. The application re-checks the connection and enables its part
   of the service. The payroll application accepts
   ID-JAGs from that issuer and tenant for Acme's payroll tenant.
9. Either party can later withdraw this service approval ({{unpair}}).
   The identity provider stops issuing ID-JAGs under it and the
   application stops accepting them.

If Acme also wants OpenID Connect sign-in, the application sends a
second request proposing `oidc_client` and `oidc_issuer` ({{replace}}).
The two decisions can appear on one screen. Sign-in can continue
after Acme withdraws the ID-JAG approval, just as if the administrators
had approved the requests months apart.

The application sends every `create` request, as in
{{SAML-MIGRATION}}. When the application publishes an initiation
endpoint, an administrator can also start in the identity provider's
console; the identity provider sends the administrator to the
application, which then sends the request ({{initiation}}). A pairing
without a connection adds a browser return to the application, because
no record selects the identity provider's tenant ({{no-connection}}).

# The Pairing {#pairing}

A pairing records the two tenants ({{paired-tenants}}) and their
service approvals ({{approval-scope}}). An existing approval confers
no authority to add another service. Each request binds the parties
and tenants independently.

## Paired Tenants {#paired-tenants}

The identity provider identifies its tenant by `idp.issuer` and, for
a shared issuer, `idp.tenant`. The application identifies its tenant
within its own records and states it in `app.tenant` when either
the application or its authorization server serves several tenants.
The resource authorization server belongs to the terms of a service
that uses it ({{party-data}}). An application establishing sign-in
need not operate an authorization server.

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

A validated assertion MUST select at most one effective service
approval at the application. The application MUST check for ambiguity
using the inputs of that service ({{capabilities}}) before sending the
request when it has those inputs, and again before activation. If an
assertion could match two approvals, the application MUST NOT activate
the new request and MUST remove it if already sent ({{unpair}}).
Distinct services can share the same tenants. For example, an ID Token
and an ID-JAG are processed under different approvals.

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
  service only, the values that the capability takes from `idp` and the
  members that the identity provider adds to its object. The application
  records the values it receives in the Pairing Token.

Each service approval depends on the connection on which the parties
approved it. An approval that establishes sign-in depends on the
connection it creates from the time each party activates it
({{capabilities}}). Adding or switching a sign-in connection MUST NOT
transfer any other approval. An approval ends on withdrawal or removal
of its dependency ({{unpair}}).

The Party Identifiers, `idp`, `app`, the capability objects and any
Delivery Origins checked at activation stay fixed for the life of the
approval. Changing one of them requires a new request
({{replacement}}). A document that one of these values locates, such
as a Client ID Metadata Document, SAML metadata, or the key set at an
issuer's `jwks_uri`, is refreshed as its own specification describes,
so its keys, endpoints, and redirect URIs can change without a new
approval. A party MUST apply to each refreshed document the checks
it applied when it enabled the capability, using the Delivery Origins
recorded with the approval when applicable. It MUST NOT use a refreshed
document that fails those checks or describes a different entity,
such as SAML metadata with another `entityID`.

A specification that defines a capability MUST state the role that
enables it, what that role records and for which tenant, the values it
uses and which party chooses each, and what its approval covers and
when it ends where these differ from the rules above.

For example, Payroll records the Workforce issuer and tenant, its own
recipient tenant and authorization server, and the SSO connection it
uses to resolve employees. These values apply to the ID-JAG approval.
A later sign-in approval cannot change them.

## Party Data {#party-data}

Each party identifies itself and its tenant in one JSON object: the
application in the `app` member of its `create` request
({{pairing-request}}), and the identity provider in the `idp` member of
its Pairing Token ({{pairing-token}}). Any other value that a capability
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
  * `authorization_server`: the issuer identifier of its resource
    authorization server. REQUIRED for ID-JAG and workload issuer
    trust. OPTIONAL for sign-in.
  * `tenant`: its tenant identifier. REQUIRED when the application or
    the named authorization server serves several tenants. For ID-JAG
    it is the value used in `aud_tenant` (Section 3.1 of
    {{I-D.ietf-oauth-identity-assertion-authz-grant}}).

# Managing Service Approvals {#establishing}

The application proposes one service per `create` request
({{pairing-request}}). The identity provider decides the request
({{approval}}) and the application collects the result
({{collection}}). A successful collection returns a signed Pairing Token
({{pairing-token}}). Either party can remove that request or withdraw
the resulting approval ({{unpair}}). {{states}} gives the state of
each request at each party.

## Pairing Request {#pairing-request}

A party sends a Pairing Request as the body of an HTTP POST to the other
party's `tenant_pairing_endpoint` ({{discovery}}), with media type
`application/pairing-request+jwt`. The `op` member says which operation
it is. Only the application sends `create`, defined here, and `collect`
({{collection}}); either party sends `delete` ({{unpair}}).

A `create` request contains, in addition to the members of
{{messages}}:

`op`:
: REQUIRED. `create`.

`app`:
: REQUIRED. The application's party data ({{party-data}}).

`capabilities`:
: REQUIRED. JSON array containing exactly one object for each
  capability of one service ({{capabilities}}). Each object carries
  the members the application supplies. Order is immaterial.

`replaces`:
: OPTIONAL. The `jti` of the `create` request for the active service
  approval to replace ({{replacement}}). The application MUST omit
  this member from requests without a connection and from `collect`
  and `delete` requests.

`redirect_uri`, `state`:
: REQUIRED when the request names no connection, and ignored otherwise.
  Where the administrator's user agent returns, and an opaque value
  bound to the administrator's session at the application
  ({{no-connection}}).

`idp_tenant`:
: OPTIONAL, and ignored when the request names a connection. The
  identity provider tenant that the application's administrator expects
  to pair with ({{no-connection}}).

The application's administrator MUST approve the entire request,
including any replacement, before the application sends it. The
application MUST send a separate request with a distinct `jti` for
each service. Both parties MUST check that the proposal contains
the complete capability set of exactly one service. If setup would
require taking control of independently managed configuration, the
application MUST NOT send the request and the identity provider
MUST reject it.

### Request Processing {#request-processing}

The identity provider MUST:

1. Verify the request as in {{messages}}.
2. Resolve the connection to one record ({{connection-reference}}).
   Verify that `iss` and `app.client_id` equal the application's Party
   Identifier for that record, or, when the request names no connection,
   that `app.client_id` equals `iss`, and that the signature verifies
   with the Pairing Key, as {{pairing-keys}} determines them. When `iss`
   is not an identifier in that record, such as a designated Client ID
   Metadata Document URL, this signature is what binds `iss` to the
   counterparty.
3. When the request names a connection and `oidc_client` is proposed,
   verify that each redirect URI in the application's Client ID Metadata
   Document has a Delivery Origin.
4. Verify that the capability types form exactly one complete service
   ({{capabilities}}), with no duplicate, missing or extra type.
   If the request names no connection, verify that it proposes
   sign-in and omits `replaces` ({{no-connection}}). Check support for
   the service, the required members of `app` and each capability
   object, and that enabling it would not take over independently
   managed configuration.
5. Determine its own tenant as {{paired-tenants}} requires.
6. Verify that no request it retains from this application has the same
   `jti`. For a replacement, perform the checks and reserve the
   predecessor as in {{replacement}} when accepting the request.

If verification of the signature fails, the identity provider responds
with HTTP status 401 and the error code `invalid_client`. If any other
check fails, it responds with HTTP status 400 and `invalid_request`.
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
Identifier, both tenants, the service, the party that enables each
capability and the values each capability uses ({{approval-scope}}).
For a replacement, both parties MUST show their administrators the
old and new terms together when asking for approval.

The administrator approves the entire request or declines it. The
identity provider MUST NOT approve a subset of the capabilities.
It MAY approve without asking only when a policy recorded beforehand
by an identity provider administrator covers the connection, the
application and the entire request, including any replacement.
A party that presents several requests together MUST record a separate
decision for each.

Approval in the identity provider's console shows that an authorized
administrator at each party acted on the same verified request. It does
not show that one browser visited both parties
({{approval-without-browser}}).

## Collection {#collection}

The application learns the decision by sending a Pairing Request with
`op` set to `collect` and the member `request_jti`, the `jti` of its
`create` request. Collection follows the polling of the device
authorization grant (Sections 3.4 and 3.5 of {{RFC8628}}), with
`request_jti` in place of `device_code`. Because the application chooses
that value, it can collect even when it did not receive the response to
`create`. It can collect at any time after `create`, no more often than
`interval`, and again to recover a response it did not receive. Each
`collect` has its own `jti`. Because `request_jti` names the request in
`collect` and `delete`, the application MUST choose the `jti` of a
`create` request so that it cannot be guessed.

The identity provider looks up the request by `iss` and `request_jti`,
and returns `invalid_grant` if it knows no such request. A request in a
final state receives the response that {{states}} gives it, without
verification. If an Active request named a connection and the
provider no longer holds that record as active, the request receives
`invalid_grant` and stays Active ({{replace}}).

Otherwise the provider verifies the `collect` as in {{messages}}.
For a request with a connection it uses the Pairing Key from the
bound record even when that record is no longer active. For enrollment
it uses the key from the Client ID Metadata Document ({{pairing-keys}}).
It returns `invalid_grant` if `connection` does not equal that of the
`create` request. If the `collect` does not verify, it responds with
HTTP status 401 and `invalid_client`. If it cannot obtain the key, for
example because a Client ID Metadata Document cannot be retrieved and it
holds no usable copy, it responds with `slow_down` and names the
document in `error_description`: the `collect` is neither accepted nor
rejected. In both cases it changes nothing and records no `code`. For an
Approved request, a record that is no longer active fails the re-check
({{recheck}}), which disables whatever an interrupted activation
enabled. It then responds
according to the request's state as {{states}} describes, with HTTP
status 400 and the error codes of Section 3.5 of {{RFC8628}}, using
`slow_down` when the application collects more often than `interval`.

Each `collect` for an Approved request attempts activation
({{states}}). The first that passes the re-check ({{recheck}}), once the
`code` has been presented when the request names no connection
({{no-connection}}), and whose enabling completes, activates the request
and receives the first Pairing Token ({{pairing-token}}). Every later
`collect` receives a newly signed Pairing Token and enables nothing.
Every Pairing Token for a request MUST carry the same `capabilities` and
`idp`.

The identity provider MUST retain the request state while its service
approval is active. The application can recover the Pairing Token while
the original record remains active, or for a request that named no
connection ({{replace}}). If activation has not completed by the
expiry time the identity provider sets, the Approved request expires
and nothing stays enabled for it.

### Re-checking the Connection {#recheck}

Before activation the identity provider MUST perform these checks
against its current records.

1. If the request names a connection, its record is still active in
   the same tenant and still gives the application's Party Identifier
   as the request's `iss` ({{pairing-keys}}).
2. If the request names a connection, each redirect URI for
   `oidc_client` ({{oidc-sign-in}}) or `AssertionConsumerService`
   location for `saml_sp` ({{saml-sign-in}}) has a Delivery Origin
   when the request proposes that capability.
3. The provider still supports the complete service and can enable
   its part without taking over independently managed configuration.
4. For a replacement, the predecessor is still Active, the successor
   holds the reservation and the checks in {{replacement-checks}}
   still pass.

The `collect` that activates the request is verified with a Pairing Key
that the current record gives ({{messages}}): a key that the application
has rotated since `create` is accepted, and one that the record no
longer gives is rejected with HTTP status 401, which changes nothing
({{collection}}). The `create` request is not verified again: its `exp`
and `jti` were checked when it arrived ({{request-processing}}). If a
check in this list fails, the request becomes Failed, the identity
provider disables whatever it had enabled for it, and it responds with
`invalid_grant`. If a document that a check needs cannot be retrieved,
the request stays Approved and the identity provider responds with
`slow_down`, so that the application keeps polling at a longer interval
(Section 3.5 of {{RFC8628}}), and names the document in
`error_description` (Section 5.2 of {{RFC6749}}) so that the application
can tell its administrator. When the request names a connection, the
identity provider records with the approval the Delivery Origins it
checked ({{approval-scope}}).

Before activating, the application MUST verify that its own connection
record, when applicable, is still active in the same tenant and still
names the key, or the origin of the key, it used to verify the Pairing
Token. It MUST repeat the checks for ambiguity, configuration ownership
and, where applicable, replacement ({{paired-tenants}},
{{pairing-request}}, {{replacement}}).

## Pairing Token {#pairing-token}

A successful `collect` response has media type
`application/pairing+jwt`. The Pairing Token is signed with the identity
provider's Pairing Key and contains, in addition to the members of
{{messages}}:

`request_jti`:
: REQUIRED. The `jti` of the `create` request that the token answers.

`replaces`:
: REQUIRED if present in the `create` request and otherwise omitted.
  Its value MUST equal the value in that request.

`capabilities`:
: REQUIRED. JSON array containing the complete set of proposed
  capability objects. Each object is unchanged except for members
  the identity provider supplies as its definition permits
  ({{capabilities}}).

`idp`:
: REQUIRED. The identity provider's party data ({{party-data}}).

The application MUST verify the token as in {{messages}} and perform
all of these checks before enabling the service:

1. `request_jti` names a `create` request to that identity provider
   that is still Requested ({{states}}).
2. `connection` and `replaces` each have the same presence and value
   as in that request.
3. The set of capability types equals the requested set. Each type
   occurs exactly once. Order is immaterial.
4. Each object preserves every requested member and value, includes
   all required members and adds only members the capability definition
   permits the identity provider to supply. Compare strings code point
   by code point.
5. `idp.issuer` equals `iss`. When the application's connection record
   holds the identity provider's tenant, `idp.tenant` equals it.

If a Pairing Token for a Requested request fails any check above or the
re-check in {{recheck}}, the application MUST remove that request
({{unpair}}).

The identity provider activates on successful collection
({{states}}). The application activates on the first valid Pairing
Token after the re-check and, for enrollment, administrator confirmation
({{no-connection}}). Each party MUST record with the service approval
the peer's Party Identifier and `request_jti`, which together name the
approval, the approved terms, the original connection reference or its
absence, the local connection on which the service depends, and the
source of the peer's keys for `delete` ({{unpair}}).

## Withdrawing a Service Approval {#unpair}

A party can withdraw an approval or cancel a request before activation.
It MUST disable what it enabled for that request and MUST send the
other party a Pairing Request with `op` set to `delete` and
`request_jti` set to the `jti` of that `create` request. It SHOULD
retry until it receives a successful response. Each retry MUST have
a fresh `jti` and the same `request_jti`. A party MUST preserve
configuration still required by another approval or maintained
independently.

The sender signs a `delete` with a key that the recipient obtains from
the sender's Party Identifier recorded with the request, rather than
from the connection's record: a key from the `jwks_uri` of the identity
provider's issuer, or from the application's Client ID Metadata Document
at its Party Identifier, or, when the application's Party Identifier is
the client identifier of an `oidc` connection, the public key registered
for that client ({{pairing-keys}}). A `delete` can only disable, never
enable, so it does not need the evidence of the connection, and it still
works after a party has removed its record of a SAML connection
({{replace}}).

The recipient looks up the request by `iss` and `request_jti`. If it
holds that request and the request is not in a final state, it verifies
the `delete` as in {{messages}} with that key, responding with HTTP
status 401 and `invalid_client` if that fails; otherwise it moves the
request to Removed, disables the capabilities it enabled for it, and
responds with HTTP status 204. It does not send a `delete` in return. To
any other `delete` it responds with HTTP status 204 and changes nothing,
so that a retry succeeds after the recipient has removed or forgotten
the request. Only a caller that knows the request's `jti` can tell these
cases apart ({{collection}}).

The application acts only on a Pairing Token for a request that is still
Requested ({{pairing-token}}), so a removal takes effect whether the
`delete` or a Pairing Token that answers an earlier `collect` arrives
first.

Withdrawing an approval leaves the connection used to establish it
in place. If withdrawing sign-in removes the connection that sign-in
created, the following rule applies to that connection too.

A party that removes a connection MUST remove every nonfinal request
bound to it that it has not activated and every active approval that
still depends on it. It MUST leave all other approvals in place,
subject to {{replacement}}. To end all services in a pairing, a party
withdraws each approval separately.

## Request States {#states}

A request has a state at each party from `create` until it reaches a
final state. The tables below give the allowed states for each event,
the checks the party performs, the durable change to its state and its
response. A party MUST NOT change the state of a request except as
this section describes. An event in a state that its table does not
list changes nothing. Where several rows match, the first applies.

At the identity provider, a request is Pending until it is decided or
expires. Activation enables the approved capabilities that the identity
provider enables and fixes every member of the Pairing Token except
`iat`, `exp`, and `jti`. Each `collect` for an Approved request attempts
it, resuming an activation that was interrupted. The identity provider
MUST enable the capabilities of a request at most once, also when an
activation is interrupted and repeated, and MUST NOT return a Pairing
Token for a request until enabling has completed. It MUST NOT enable a
capability for a request that has left Approved, so that an interrupted
activation cannot enable anything after the request has expired, failed,
or been removed. When a request leaves Approved for any state other than
Active, the identity provider disables whatever it had enabled for it.
Declined, Expired, Failed, and Removed are final.

At both parties, the reservation and removal rules in {{replacement}}
apply to the changes in these tables. Each resulting removal follows
the Removal row for the affected request. A received `delete` follows
the `delete` row only for the request it names.

For an Approved request without a connection, presenting the correct
`code` is a durable change of its own. Once a `collect` has been
verified, the identity provider records a correct `code` in it as
presented before it matches the `collect` against the table, and keeps
that record whatever response the `collect` receives, including
`slow_down` for collecting more often than `interval`. The `collect`
that presents the code can therefore also activate the request.

| Event | In state | Checks | Change | Response |
| --- | --- | --- | --- | --- |
| `create` | None | {{request-processing}} | Pending, reserving predecessor if present | 201 |
| Binding, no connection | Pending, not bound | {{no-connection}} | Pending, bound to a tenant | None |
| Decision | Pending | {{approval}} | Approved or Declined | None |
| Timeout | Pending, Approved | None | Expired, disabling what it enabled | None |
| `collect`, named record no longer active | Active | {{collection}} | None | `invalid_grant` |
| `collect`, key unavailable | Pending, Approved, Active | {{collection}} | None | `slow_down` |
| `collect` that fails verification | Pending, Approved, Active | {{collection}} | None | 401 `invalid_client` |
| `collect` | Pending | {{collection}} | None | `authorization_pending` |
| `collect` with a wrong or expired `code`, no connection | Approved, `code` not presented | {{no-connection}} | Failed | `invalid_grant` |
| `collect` without the `code`, no connection | Approved, `code` not presented | {{no-connection}} | None | `authorization_pending` |
| `collect`, re-check fails | Approved | {{recheck}} | Failed, disabling what it enabled | `invalid_grant` |
| `collect`, document unavailable or enabling cannot complete | Approved | {{recheck}} | None | `slow_down` |
| `collect` | Approved | {{collection}}, {{recheck}} | Active | First Pairing Token |
| `collect` | Active | {{collection}} | None | Same Pairing Token, newly signed |
| `collect` | Declined | {{collection}} | None | `access_denied` |
| `collect` | Expired | {{collection}} | None | `expired_token` |
| `collect` | Failed, Removed, or none | None | None | `invalid_grant` |
| Removal | Pending, Approved, Active | {{unpair}} | Removed, disabling what it enabled; sends `delete` | None |
| `delete` | Pending, Approved, Active | {{unpair}} | Removed, disabling what it enabled | 204 |
{: title="Request States at the Identity Provider"}

At the application, a request is Requested from `create` until it is
activated or reaches a final state. A Pairing Token for a request
without a connection waits in Confirming for the administrator
({{no-connection}}). Ended and Removed are final. The application
records Ended when the identity provider rejects the request at
creation, declines it or lets it expire.

| Event | In state | Checks | Change | Response |
| --- | --- | --- | --- | --- |
| `create` rejected | Requested | {{request-processing}} | Ended | None |
| Pairing Token, checks fail | Requested | {{pairing-token}}, {{recheck}} | Removed; sends `delete` | None |
| Pairing Token, replacement | Requested | {{pairing-token}}, {{recheck}} | Active, then remove predecessor ({{replacement}}) | None |
| Pairing Token | Requested | {{pairing-token}}, {{recheck}} | Active, or Confirming without a connection | None |
| Confirmation | Confirming | {{no-connection}} | Active | None |
| Decline, timeout, or `idp_tenant` mismatch | Confirming | {{no-connection}} | Removed; sends `delete` | None |
| `access_denied` or `expired_token` | Requested | None | Ended | None |
| `invalid_grant` | Requested | None | Removed; sends `delete` | None |
| Removal | Requested, Confirming, Active | {{unpair}} | Removed, disabling if Active; sends `delete` | None |
| `delete` | Requested, Confirming, Active | {{unpair}} | Removed, disabling if Active | 204 |
{: title="Request States at the Application"}

The application sends `delete` after `invalid_grant` because the
identity provider can hold a request Active after removing the record
it was bound to ({{replace}}).

## Replacing a Service Approval {#replacement}

To change approved terms while a service is in use, the application
sends a new `create` request for the complete service. It assigns a
fresh `jti` and sets `replaces` to the `jti` of the original `create`
request. The new request is the successor and the approval it names
is the predecessor. The successor MUST name a connection even if the
predecessor was established by enrollment. A `collect` for the successor
and the resulting Pairing Token name the successor in `request_jti`.

For example, Payroll moves its API to a new authorization server.
It proposes both `id_jag_audience` and `id_jag_issuer` again, names
the new server in `app.authorization_server` and the old approval in
`replaces`. The old audience remains usable while the administrators
consider the new one. The two audiences distinguish the grants during
the transition. These are the relevant members of Payroll's new
`create` request.

~~~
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
~~~

### Accepting a Replacement {#replacement-checks}

Before sending the request and before accepting it, respectively, the
application and the identity provider MUST each verify that:

1. The peer's Party Identifier and `replaces` identify an Active
   approval for the same service and the same two tenants. Each party
   verifies continuity against its own records. Equal tenant strings at
   different authorization servers alone are insufficient.
2. The new request independently meets the requirements for that
   service and its connection. If its subject mapping changes, each
   party MUST verify that the new mapping identifies the same users
   in the same tenants before proceeding.
3. Both configurations can operate concurrently and each party can
   distinguish the traffic for each approval. The application checks
   {{paired-tenants}} across both configurations. A party MUST reject
   the replacement if both approvals could match the same assertion or
   if enabling one would overwrite configuration needed by the other.
4. Retiring the predecessor will leave the successor's dependency
   intact. A party MUST reject a replacement that would remove a
   connection still needed by another service. While that connection
   is reserved for retirement, the party MUST NOT accept new requests
   that depend on it.

Each party MUST record the request and reserve the predecessor for
this successor in one atomic step, before sending or accepting the
request. It MUST reject a competing replacement. If a check fails,
the application MUST NOT send the request and the identity provider
MUST reject it as in {{request-processing}}.
Both parties MUST retain the predecessor's configuration during
approval. The application MUST prepare to handle the transition before
it first collects the successor.

### Completing a Replacement {#replacement-completion}

Each party MUST repeat the checks in {{replacement-checks}} and verify
that the reservation still belongs to the successor before activating
it ({{recheck}}). It MUST order activation and withdrawal of the
predecessor so that one takes effect first at that party.

* If the predecessor is withdrawn first, the party MUST also remove
  the successor if it is Requested, Pending or Approved ({{unpair}}).
  A late response cannot activate it. A party receiving a `delete`
  sends no reply `delete` for the named request. Cancellation of a
  distinct successor is a local removal of that successor.
* If the successor becomes Active first, withdrawal of the predecessor
  affects only the predecessor. The identity provider keeps both
  approvals effective until removal. The application MUST verify the
  successor's Pairing Token and activate the new service configuration
  before switching traffic and removing the predecessor. It then MUST
  withdraw the predecessor using the predecessor's `request_jti`
  and its original connection reference, if any ({{unpair}}).
* If the successor is declined, expires, fails or is removed before
  cutover, the party MUST undo any changes made for the successor
  alone. It MUST leave the predecessor in place if still active. It
  MUST NOT restore a withdrawn approval.

Each party MUST release the reservation when either request reaches
a final state. Losing a response to `create` does not release it.
The application can collect using the successor's `request_jti`.
While the original record for the successor remains active, repeated
collection recovers the same terms ({{collection}}) even after the
predecessor has been removed. To stop the entire service while the
outcome is uncertain, a party MUST withdraw both outstanding requests
by their respective identifiers.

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
6. Sends a separate `create` request for each service the administrator
   approved ({{pairing-request}}). Without a connection it sends only
   one sign-in request ({{no-connection}}).

For a `saml2` connection, the application has verified `iss` only once
the identity provider's Pairing Token verifies with the key from the
application's record ({{pairing-keys}}).

# Verifying the Parties {#verifying}

Each party verifies the other's Pairing Messages from its own record of
the connection: the record selected by the Connection Reference
({{connection-reference}}), the key that record names or designates
({{pairing-keys}}), and the checks of {{messages}}. Without a
connection, the evidence is narrower and the identity provider's tenant
is chosen by its approving administrator ({{no-connection}}).

## Connection Reference {#connection-reference}

A request based on a connection carries a `connection` member. This
Connection Reference is a JSON object whose `type` member is one of:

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



On receiving a `create` request with a `connection` member, the identity
provider MUST resolve it to exactly one active record of its own whose
identifiers equal those in `connection`, using simple string comparison
(Section 6.2.1 of {{RFC3986}}); for `acs_url`, the record lists that
location. It MUST reject a request whose `connection` resolves to no
record or to more than one. An enrollment request omits the member
({{no-connection}}). Every later message about that request or its
service approval MUST carry the request's `connection` unchanged, or
omit it when the request did, even after sign-in migration ({{replace}}).
A replacement is a new request with its own reference ({{replacement}}).
The recipient MUST reject a message that violates this rule. A `collect`
and a Pairing Token are verified with the record bound to the request
when present, and a `delete` as {{unpair}} describes. The members of
`connection` only select a record. A party's tenant is the one
that holds the selected record ({{paired-tenants}}). An approver at
the identity provider administers that tenant ({{approval}}).

## Pairing Keys {#pairing-keys}

Each party signs Pairing Messages with a Pairing Key that the other
party obtains from its own record of the connection:

| Connection | Identity provider signs with | Application signs with |
| --- | --- | --- |
| `saml2` | A signing key from the IdP's `KeyDescriptor` in the application's record | A key from the designated Client ID Metadata Document |
| `oidc` | A key from the `jwks_uri` of the connection's issuer | A public key registered for the connection's client; otherwise as for `saml2` |
| No connection | A key from the `jwks_uri` of the identity provider's issuer | A key from the Client ID Metadata Document at `iss` |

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
this section describes, or, for a `delete`, as {{unpair}} describes. It
MUST NOT use any other key, key location, or certificate, whether
carried in the message, in a JWS header, or in discovery output other
than the designation above.

The identity provider's Party Identifier is an OAuth issuer even when
the connection is `saml2`. Its Pairing Messages carry that issuer as
`iss` and the SAML entity identifier in `connection`, and the
application verifies its Pairing Tokens with the key it holds for that
entity identifier. That key verifies nothing else for the pairing: a
`delete` from the identity provider is verified with its issuer's keys
({{unpair}}).

## Signed Pairing Messages {#messages}

Pairing Messages are JWTs {{RFC7519}} signed as a JWS {{RFC7515}}. A
Pairing Request has `typ` `pairing-request+jwt` and a Pairing Token has
`typ` `pairing+jwt`, following Section 3.11 of {{RFC8725}}. Every
Pairing Message contains:

`iss`:
: The sender's Party Identifier.

`aud`:
: The recipient's Party Identifier.

`iat`, `exp`, `jti`:
: `exp` MUST be no more than five minutes after `iat`. The recipient
  MUST reject a `jti` it has already accepted from the same sender.

`connection`:
: The Connection Reference ({{connection-reference}}), omitted when the
  original request named no connection ({{no-connection}}).

The recipient MUST verify `typ`, MUST reject `alg` values it does not
expect {{RFC8725}}, and MUST verify the signature with the Pairing Key
of {{pairing-keys}}, or, for a `delete`, with the key of {{unpair}}. It
MUST also verify that `iss` is the sender it expects (Section 3.8 of
{{RFC8725}}), that `aud` is its own Party Identifier (Section 3.9 of
{{RFC8725}}), and that `exp` has not passed. The expected sender of a
`create` request is determined as {{request-processing}} describes; for
any other Pairing Message, it is the peer recorded for the request
that the message concerns.

The application does not use OAuth client authentication, such as a JWT
(Section 2.2 of {{RFC7523}}), for its requests. Pairing Messages flow in
both directions, including `delete` from the identity provider to an
application that is not an authorization server, and a Pairing Token
from a SAML identity provider is signed with its SAML key
({{connection-key-use}}). One signed message format serves both
directions.

## Connection Key Use {#connection-key-use}

A SAML signing key, or any other key that a party holds for a
connection's protocol, verifies only the two JWT types defined in
{{messages}} under this document. A party MUST NOT accept such a key for
any other JOSE object, and after activation each service uses
the keys its own specification names.

## Establishing Sign-In Without a Connection {#no-connection}

Without a connection the application MUST request only OpenID Connect
or SAML sign-in ({{capabilities}}). The identity provider MUST reject
any other service and any replacement in this mode. After enrollment,
the application MUST use the resulting active connection for subsequent
services. Each later service requires a separate request and approval.
It does not repeat the tenant choice, browser return or confirmation.

When the parties share no connection, Pairing Messages omit
`connection`, and neither party has a record to verify the other
against. Such a pairing establishes that the application controls the
key in the Client ID Metadata Document at its Party Identifier, that the
identity provider controls its issuer, and that an administrator at each
party chose that party's side of the pairing. It does not establish that
the identity provider tenant represents the enterprise behind the
application tenant; that rests on what the administrators knew when they
chose.

For a pairing without a connection, each party MUST also record
that its approving administrator chose its own tenant.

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
  tenant, and its Pairing Token carries `idp.tenant`.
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
  identity provider activates the request only once the code it issued
  for that request has been presented in a `collect`. It records that
  the code was presented as {{states}} describes, so that a `collect`
  answered with `slow_down` still counts as presenting it, and accepts
  it only once. Later `collect` requests need no code. A wrong code, or
  one presented after it expired, fails the request ({{states}}). PKCE
  {{RFC7636}} is not used: a party that intercepts the code cannot
  redeem it, because only a `collect` signed with the application's
  Pairing Key and naming `request_jti` can.
* The application MUST NOT activate sign-in until its administrator,
  in the session that `state` belongs to, has been shown `idp.issuer`
  and `idp.tenant` from the Pairing Token and has confirmed them. When
  the request carried `idp_tenant`, the application first verifies that
  `idp.tenant` equals it. If it does not, or if the administrator
  declines or does not confirm within a time that the application sets,
  the application removes the request ({{unpair}}).
* Because any party with a Client ID Metadata Document can send a
  request, the identity provider SHOULD limit the rate of requests and
  the number of pending requests for each application and each tenant.
* The application publishes the discovery document of {{discovery}} at
  the origin of its Party Identifier, and its `redirect_uri` MUST have
  that origin.
* An identity provider that starts a pairing by initiation learns the
  application's Party Identifier from its administrator.

# Services and Capabilities {#capabilities}

Each service defines the complete set of capability types that a single
request MUST propose. The table lists the required capabilities by
enabling party. A dash means that the service requires no capability
from that party. A request MUST match exactly one row or the complete
set defined by a service extension.

| Service | Identity provider | Application |
| --- | --- | --- |
| OpenID Connect sign-in | `oidc_client` | `oidc_issuer` |
| SAML sign-in | `saml_sp` | `saml_idp` |
| ID-JAG | `id_jag_audience` | `id_jag_issuer` |
| Workload issuer trust | - | `wag_issuer` |
{: title="Complete Capability Sets"}

A proposal carries the types from both columns in one `capabilities`
array. Each object has a `type` member and the shape of an authorization
details object (Section 2 of {{RFC9396}}). The service definition
specifies the other members and which party supplies each. A service
also uses the relevant values of `app` and `idp` ({{party-data}}).

A service definition MUST specify a distinct capability set, the party
that enables each capability, how a validated assertion selects the
approval, and which connection the service depends on. Only sign-in
can be established without a connection ({{no-connection}}).
At activation each sign-in approval depends on the connection it
establishes. Other services depend on the connection in their request.
Removing one approval MUST NOT transfer another service to a different
connection ({{unpair}}).

## OpenID Connect Sign-In {#oidc-sign-in}

`oidc_client`:
: Enabled by the identity provider, which records `app.client_id` as an
  OpenID Connect client, with the redirect URIs of its Client ID
  Metadata Document. When the request names a connection, the identity
  provider enables it only if each redirect URI has a Delivery Origin
  ({{recheck}}), and checks each refresh of the document the same way
  ({{approval-scope}}).

`oidc_issuer`:
: Enabled by the application, which records trust in ID Tokens from
  `idp.issuer` for sign-in. It applies the paired tenants as
  {{paired-tenants}} describes.

The application matches an ID Token by issuer, issuing tenant when
present and client audience. If these values cannot distinguish the
recipient tenant, it MUST reject the ambiguous configuration
({{paired-tenants}}).

### Moving a SAML Connection to OpenID Connect {#replace}

An OpenID Connect sign-in approval obtained using a `saml2` connection
establishes an OpenID Connect connection between the same parties,
with client `app.client_id` and issuer `idp.issuer`. The identity
provider MUST NOT disable the SAML connection as a consequence. Identity
continuity and downgrade follow Sections 8 and 12.10 of
{{SAML-MIGRATION}}; the `sub_id` format they rely on is defined in
Section 3.2 of {{I-D.ietf-oauth-identity-assertion-authz-grant}} and
{{RFC9493}}.

Switching sign-in to OpenID Connect, and rolling back, is the
application's own decision (Section 9 of {{SAML-MIGRATION}}). An
identity provider administrator removes the SAML connection once the
application no longer needs it.

Only the new sign-in approval depends on the OIDC connection as a
result of this migration. Removing SAML leaves that approval in place
but ends services that still depend on SAML ({{unpair}}). For example,
an ID-JAG approval obtained on SAML still uses its SAML subject
mapping. To continue ID-JAG on OIDC, establish an approval using the
OIDC connection. Verify subject continuity before changing the mapping.
If grants for both mappings would have identical matching inputs,
{{replacement}} rules out overlapping approvals. The administrators
must then retire the old approval before activating the new one.

Messages about the sign-in approval continue to carry its original
SAML reference ({{connection-reference}}). After the provider removes
the SAML record, the approval remains active but its Pairing Token can
no longer be collected ({{collection}}). Either party can still
withdraw that approval using `delete` ({{unpair}}).

TODO: carry the rules of Sections 8 and 12.10 of {{SAML-MIGRATION}}
into this document.

## SAML Sign-In {#saml-sign-in}

`saml_sp`:
: Enabled by the identity provider, which records the service provider
  described at its object's `saml_metadata_uri`. When the request names a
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

The application matches the SAML issuer and the service provider
audience under its approved SAML configuration. It MUST reject a
configuration in which the validated assertion and its trusted
delivery context cannot identify one recipient tenant.

## Identity Assertion JWT Authorization Grants {#assertion-grants}

The application matches a validated ID-JAG by issuer, issuing tenant
when present, authorization server audience and recipient tenant when
present. It MUST resolve the subject within that recipient tenant using
the approved SSO mapping. A different authorization server audience can
distinguish a replacement from the old approval ({{replacement}}).

`id_jag_issuer`:
: Enabled by the application, which records trust in ID-JAGs from
  `idp.issuer` and `idp.tenant` at `app.authorization_server`. It
  applies the paired tenants as {{paired-tenants}} describes.

`id_jag_audience`:
: Enabled by the identity provider, which records issuance of ID-JAGs
  for `app.authorization_server` and `app.tenant`, mapped to the
  connection. The identity provider issues ID-JAGs with `aud` set to
  `app.authorization_server`, `tenant` set to `idp.tenant`,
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

The application matches the issuer, the configured distinguishing
claim and value when present, and the recipient context, including
`aud_tenant` when present. It MUST reject ambiguous registrations
({{paired-tenants}}).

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
: REQUIRED. URL at which the identity provider accepts Pairing Requests.



`tenant_pairing_capabilities_supported`:
: OPTIONAL. JSON array of the capabilities the identity provider
  supports.

The application publishes a JSON document at the well-known URI
`/.well-known/tenant-pairing` {{RFC8615}} on each of its Delivery
Origins, with the following members:

`tenant_pairing_endpoint`:
: REQUIRED. URL at which the application accepts `delete` requests
  ({{unpair}}).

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
connection, or, for a pairing without a connection, on the origin of the
application's Party Identifier ({{no-connection}}). It records that
origin with the request when it receives `create`, and locates the
application's `tenant_pairing_endpoint` there for every `delete` it
sends, also after it has removed its record of the connection. For a
`saml2` connection whose record holds service provider metadata with a
`PairingInitiation` element, it uses that element's `Location` as the
initiation endpoint instead. When there is a connection, the identity
provider MUST NOT send a user agent to an initiation endpoint that does
not have a Delivery Origin.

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
other discovery output, or a JWS header ({{pairing-keys}}). Pairings
without a connection are the exception ({{no-connection}}), and so is a
`delete`, which can only disable ({{unpair}}).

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

Keys of the connection's protocol verify only Pairing Messages
({{connection-key-use}}). The OpenID Connect Migration Profile for SAML
2.0 Service Providers currently requires every JOSE object to be
verified with OAuth or OpenID Connect keys and will need an exception
for these two types.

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
when the Pairing Token arrives, after the administrator's user agent has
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
before a service approval takes effect ({{recheck}}).

## Pairings Without a Connection


See {{no-connection}}.

## Client ID Metadata Document Retrieval

Retrieval is subject to Section 10.7 of
{{I-D.ietf-oauth-client-id-metadata-document}}.

# Privacy Considerations

TODO.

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
* Media Types {{RFC6838}}: `application/pairing-request+jwt` and
  `application/pairing+jwt`.
* JSON Web Token Claims: `connection`, `op`, `capabilities`,
  `request_jti`, `replaces`, `idp_tenant`, `idp`, `app`.
* New registries: Tenant Pairing Connection Types and Tenant Pairing
  Capabilities.

--- back

# Open Issues

1. The `workgroup` and `category` are placeholders.
2. Discovering the identity provider from a domain for
   {{no-connection}}, for example through the DNS policy of {{DAI}},
   which defers client-side discovery.
3. Provisioning, Shared Signals, and logout capabilities.
4. The OpenID Connect Migration Profile for SAML 2.0 Service Providers
   (its Protocol Confusion section) conflicts with
   {{connection-key-use}}.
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
    user agent to it, for example with a signed response to `create`.
    That response would be a third JWT type verified with the
    connection's key ({{connection-key-use}}).
14. Service providers that share one entity identifier and one
    `AssertionConsumerService` location across tenants cannot be told
    apart by `connection`, so their connections cannot back a pairing at
    an identity provider that holds several of them
    ({{connection-reference}}).
15. How an identity provider tells its administrators that a request is
    waiting in its console ({{approval}}).
16. Reconciling a lost `delete`: neither party can learn whether the
    other still holds an approval. A `collect` answers `invalid_grant`
    both for a removed request and for an active approval whose original
    connection record is gone ({{replace}}), so it cannot serve as that
    indication.

# Acknowledgments
{:numbered="false"}

This document builds on {{SAML-MIGRATION}} by Aaron Parecki.

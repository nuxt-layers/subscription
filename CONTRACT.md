# Subscription public contract — Booking-facing target facet

| Status | Value |
|---|---|
| Version | 1.0.0-target (proposed) |
| Scope | Only the approved Subscription interfaces consumed by Booking |
| Implementation / release / verification | Not established; this is a target proposal, not an accepted operational dependency |

The approved [conceptual record](https://github.com/nuxt-layers/architecture/blob/de36c73ea30f89d5e925d991cdfc10e8079408be/docs/capabilities/subscription/capability-record.md) governs all other owner functionality. This is a bounded owner-side reconciliation, not the complete contract of unrelated owner operations. Proposed TypeScript signatures specify the directly composed server facet; no new browser routes or private imports. The owner provides the compatible service from its composition; the host selects the provider and verified scoped authority. No caller may substitute a body assertion for trusted request context. Target package: `@nuxt-layers/subscription`.

## Common boundary

```ts
type ID = string
type Instant = string // canonical UTC
type Scope = { installationId: ID; tenantId: ID; ownerGroupId: ID }
type Ref = { owner: string; type: string; id: ID; scope: Scope; revision?: string }
type Context = { scope: Scope; actor: Ref; purpose: string; correlationId?: ID; deadline: Instant }
type Interval = { start: Instant; end: Instant }
type QueryResult<T> = { status: 'verified'; value: T; observedAt: Instant; validUntil: Instant; revision: string }
  | { status: 'refused'|'unknown'|'unavailable'; code: string }
type CommandResult<T> = { status: 'committed'; value: T; receipt: Ref; revision: string }
  | { status: 'rejected'; code: string }
  | { status: 'pending'|'unknown'; operation: Ref; code?: string }
type Command = { operationKey: string; expectedRevision?: string; evidence: readonly Ref[] }
```

These are local public projection shapes, not new shared runtime dependencies. Adapters map the provider's source-owned result and vocabulary losslessly; no positive projection from a partial, unauthorised, stale, contradictory or pending result. Request context is established from server authority, verified for exact installation, tenant, group, target, purpose and operation; no cross-scope disclosure by identifier. Caller deadline is a bounded upper limit, never evidence of cancellation. Source revisions are opaque. Reads are side-effect-free except required accountable observation; verify currentness on each consequential invocation. Commands bind operation key (1–128 ASCII characters), scope, actor, immutable content and target revision; where existing target is mutated, expectedRevision mandatory. Same key/content reconciles under current authority, changed content conflicts; unknown effect is reconciled by exact stable operation identity, never blind new mutation. Existing commitments survive provider failure and remain recoverable. No owner-specific rules are implemented in the host or Booking. Independent substitutes must enforce these conditions and refusal/unknown/expiry paths in test-only composition; production activation requires accepted compatibility and real-provider evidence.

## Entitlement and allocation facet

```ts
type EntitlementDecision = { agreement: Ref; beneficiary: Ref; key: string; decision: 'eligible'|'ineligible'|'unknown';
  quantity?: string; unit?: string; period: Interval; evidence: readonly Ref[] }
type Allocation = { ref: Ref; pool: Ref; beneficiary: Ref; quantity: string; unit: string; interval: Interval; state: string; expiresAt?: Instant }
interface BookingSubscriptionFacet {
  evaluateEntitlement(c: Context, input: { agreement: Ref; beneficiary: Ref; key: string; principal?: Ref; quantity?: string; pool?: Ref; freshness?: number }): Promise<QueryResult<EntitlementDecision>>
  changeAllocation(c: Context, input: { agreement: Ref; pool: Ref; expectedPoolRevision: string; action: 'reserve'|'assign'|'convert'|'release';
    beneficiary: Ref; quantity: string; interval: Interval; allocation?: Ref; command: Command }): Promise<CommandResult<Allocation>>
  listAllocations(c: Context, input: { agreement: Ref; pool: Ref; cursor?: string }): Promise<QueryResult<{ items: readonly Allocation[]; cursor?: string }>>
}
```

entitlement.evaluate / allocation.manage / allocation.read; source owns agreement, periods, licensed quantity and allocations. Exact scoped beneficiary, key, unit, period and revision required; current entitlement is not IAM permission or a reserved unit. Reserve/convert only through owner under pool revision; release only exact commitment. No Booking-derived subscription entitlement, double count or quota counter. Unknown, insufficient or expired coverage refuses dependent confirmation; reconcile using same operation and allocation read-back. Verify entitlement withdrawal, concurrent allocation, duplicate and compensation.

## Storage commercial allowance facet (compatibility 1)

The existing entitlement evaluation is the authority; the following bounded read projection does not reserve actual bytes, modify agreement terms, invent unlimited entitlement or introduce generic quota storage. Storage admission consumes this independently obtained fact. Types below are namespaced to avoid altering the Booking facet.

```ts
namespace StorageAllowanceFacetV1 {
 export type Scope = {kind:'tenant';installationId:ID;tenantId:ID} |
  {kind:'group';installationId:ID;tenantId:ID;groupId:ID} |
  {kind:'consumer';installationId:ID;tenantId:ID;groupId:ID;consumer:string;dataRegion:ID}
 export type Limit = string // canonical non-negative decimal integer or literal unlimited
 export type Allowance = {scope:Scope;bytesLimit:Limit;objectsLimit:Limit;revision:string;
  validFrom:Instant;validUntil:Instant;authorityRef:ID;exceptionRef?:ID;revoked:boolean}
 export interface Service {
  resolveStorageAllowance(c:Context,input:{agreement:Ref;beneficiary:Ref;scope:Scope;byteBenefitKey:string;
   objectBenefitKey:string;at:Instant}):Promise<QueryResult<Allowance>>
 }
}
```

Tenant/group/consumer scope must match the authenticated Context, exact eligible beneficiary and accepted agreement; use both approved benefit keys with units bytes and objects respectively, current compatible primary/supplement terms, restrictions and exceptions. Only explicit unlimited terms map to unlimited; absent, contradictory, stale, unqualified or unit mismatch returns unknown/refused, not zero or unlimited. Revoked facts never authorise admission. Revision names the immutable commercial qualification including constituent terms, expiry is earliest material boundary. On verified result return opaque authorityRef resolving to scoped immutable qualification; currentness checks use exact reference and revision against current source state. Do not treat Subscription as owner of the installation's physical cap or a non-commercial source policy: installation operator/source independently supplies those facts, and all applicable scopes are intersected by Storage. Consumer scoped limits only where the agreement actually defines them. No reverse Storage call or commercial mutation by Storage. Existing Booking signatures retained.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned record identities; Owned identifier validation. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(4)`. Accept only `result.ok === true` with the requested supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. 
Use the published `validate-uuid` operation, `validateUuid(input, 4)`, and accept only `ok: true, value: true`; use `formatUuid` for canonical conversion where needed. Reject malformed or inappropriate versions using the existing owner error contract. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

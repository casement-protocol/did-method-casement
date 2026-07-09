# The did:casement DID Method — Draft Specification v0.1

**Status:** Draft
**Date:** 2026-07-08
**Author:** Kevin Nielsen, Casement Protocol (contact: contact@casementprotocol.com)
**Latest version:** https://casement-protocol.github.io/did-method-casement/

## 1. Introduction

Casement is a privacy-preserving digital identity protocol in which
individuals ("Holders," per W3C Verifiable Credentials terminology) retain
their identity data in personally held encrypted vaults, institutions receive
only scoped and revocable session access, and identity assertions travel as
zero-knowledge proofs rather than raw credential data.

The `did:casement` method identifies the protocol's **institutional**
participants — credential issuers and protocol nodes — whose public keys must
be resolvable by verifiers. It is a governance-anchored registry method: DID
documents are derived from entries in a registry data structure signed by the
Casement Governance Body's Registry Signing Key (RSK), which is the
ecosystem's sole root of trust.

**Holders intentionally have no DIDs under this method.** Holder interactions
use per-institution pseudonymous identifiers derived inside the Holder's
vault, unlinkable across institutions, and never enumerated in any registry.
See Privacy Considerations (§8).

## 2. Conformance

The key words MUST, MUST NOT, REQUIRED, SHALL, SHOULD, and MAY in this
document are to be interpreted as described in BCP 14 [RFC2119] [RFC8174]
when, and only when, they appear in all capitals.

This specification conforms to the requirements of Decentralized Identifiers
(DIDs) v1.0 [DID-CORE], including §8 (Methods).

## 3. Method Name

The method name is `casement`. A DID that uses this method MUST begin with
the prefix `did:casement:`. The prefix MUST be in lowercase. The remainder of
the DID after the prefix is the method-specific identifier defined in §4.

## 4. Method-Specific Identifier

The method-specific identifier is a namespace segment followed by a name:

```abnf
casement-did  = "did:casement:" namespace ":" name
namespace     = "issuer" / "node"
name          = 1*128(ALPHA / DIGIT / "." / "_" / "-")
```

The `name` character set is deliberately restricted to characters that
canonicalize identically across JSON serializers (no characters subject to
HTML escaping, no percent-encoding, no control characters), because
identifiers participate in byte-exact canonical encodings that are signed
and verified across implementations.

Additional namespaces MAY be defined in future versions of this
specification by the Governance Body; resolvers MUST reject namespaces they
do not recognize.

Examples:

```
did:casement:issuer:idaho-dmv
did:casement:node:casement-mvp-node-1
```
A name MUST be unique within its namespace; the Governance Body, as the sole writer of the registry, enforces uniqueness at Create time and MUST NOT reassign a deactivated name to a different subject.

## 5. DID Documents

A `did:casement` DID document is derived deterministically from the subject's
registry entry. Documents are produced in the JSON representation of
[DID-CORE]. Example:

```json
{
  "@context": ["https://www.w3.org/ns/did/v1"],
  "id": "did:casement:issuer:idaho-dmv",
  "verificationMethod": [{
    "id": "did:casement:issuer:idaho-dmv#key-1",
    "type": "Ed25519VerificationKey2020",
    "controller": "did:casement:issuer:idaho-dmv",
    "publicKeyMultibase": "z6Mk..."
  }],
  "assertionMethod": ["did:casement:issuer:idaho-dmv#key-1"]
}
```

Issuer entries express keys used to sign credential commitments
(`assertionMethod`). Node entries express attestation keys used to sign
proof-verification results (`assertionMethod`). All keys are Ed25519.

## 6. Operations

The verifiable data registry for `did:casement` is a Governance-signed
registry data structure. In the protocol's MVP profile this takes the form of
static signed documents (per-node "trust bundles" and a signed issuer
registry); the production profile is a fetched Jurisdiction Registry
(GL-01). Both share identical trust math: every registry artifact is signed
by the RSK, carries a monotonically increasing `epoch` and an inclusive
validity window (`not_before`, `not_after`), and is verified against the RSK
public key before any content is trusted.

### 6.1 Create

Creation is a governance act. An institution submits its Ed25519 public
key(s) and requested `name` to the Governance Body through its onboarding
process. The Governance Body assigns the DID under the appropriate
namespace, adds the entry to the registry, increments the registry epoch,
and signs the resulting registry artifact with the RSK. A DID exists once an
RSK-signed registry artifact containing its entry is published.

### 6.2 Read (Resolve)

To resolve a `did:casement` DID, a resolver:

1. Obtains the current registry artifact(s) for the DID's namespace.
2. Verifies the RSK signature over the artifact's canonical bytes
   (JCS: compact JSON, lexicographically sorted keys, byte fields
   hex-encoded) against the RSK public key configured as the resolver's
   trust anchor. Verification failure MUST abort resolution.
3. Rejects artifacts outside their validity window or with an epoch lower
   than the highest already observed for the same subject (rollback
   protection).
4. Locates the entry whose identifier matches the DID and constructs the
   DID document per §5. Absence of an entry resolves to a "not found"
   result; a deactivated entry resolves with DID document metadata
   `deactivated: true`.

Resolution is fail-closed: no valid RSK-signed artifact means no DID
document. There is no fallback to unsigned or out-of-band key material in
any conforming configuration.

### 6.3 Update

Update (including key rotation) is performed by the Governance Body issuing
a new registry artifact containing the modified entry, with a strictly
higher epoch and fresh validity window, signed by the RSK. Resolvers MUST
prefer the highest-epoch valid artifact and MUST NOT accept an artifact
whose epoch regresses.

### 6.4 Deactivate

Deactivation is performed by the Governance Body publishing a new
registry artifact (higher epoch) in which the entry is marked revoked or
omitted according to the registry's schema. Resolvers encountering a
deactivated entry MUST surface `deactivated: true` in DID document metadata
and MUST NOT return usable verification methods for it.

## 7. Security Considerations

**Root of trust.** All trust derives from a single RSK. During the
protocol's founding phase the RSK is a founding-placeholder keypair
generated and custodied via a documented offline ceremony; the mechanism is
final while the key's custody is transitional, upgrading to multi-party
Governance Body custody by a signed rotation when the Body forms. This
custody status is recorded in the protocol's public audit register and is
disclosed here deliberately.

**Rollback protection.** Epoch monotonicity prevents replay of superseded
registry artifacts; validity windows bound the lifetime of any artifact.
Resolvers MUST enforce both.

**Canonicalization.** Signatures cover JCS canonical bytes. Cross-
implementation byte-equivalence is enforced by frozen conformance vectors in
the protocol's reference implementations; the identifier character set (§4)
is restricted specifically to eliminate serializer-dependent escaping.

**Fail-closed resolution.** Every verification failure is a typed rejection,
never a warn-and-continue. A resolver that cannot verify MUST NOT resolve.

**Algorithm scope.** The method uses Ed25519 exclusively for registry and
attestation signatures in v1. Algorithm agility, if introduced, requires a
new registry schema version.

**Attack-surface summary.** Registry artifacts are public documents; eavesdropping yields nothing non-public, and confidentiality is not a goal of resolution. Insertion, modification, and man-in-the-middle are defeated by RSK signature verification over canonical bytes; deletion or withholding of artifacts produces fail-closed non-resolution rather than acceptance of substitutes; replay of superseded artifacts is prevented by epoch monotonicity (§6.2–6.3). The static-document profile exposes no resolution endpoint to deny service against or use for amplification; deployments using the fetched-registry profile inherit their distribution channel's availability properties and SHOULD mirror artifacts. Loss of an institutional key is remedied by governance rotation (§6.3); loss of the RSK is a catastrophic-recovery scenario governed by the Governance Body's custody procedures, out of scope here.

## 8. Privacy Considerations

**No personal data in the registry.** The verifiable data registry
enumerates institutions only. Holders are not registered, not enumerable,
and not resolvable. Holder-side identifiers are pseudonyms derived
per-institution inside the Holder's vault via domain-separated key
derivation; they are intentionally unlinkable across institutions, and no
correlation handle for a Holder exists in any registry artifact or DID
document.

**Resolution metadata.** Because the MVP profile distributes registry
artifacts as static signed documents, resolution requires no per-lookup
network request to a registry operator, and therefore generates no
resolution-time metadata trail about which subjects a verifier is
interested in. Deployments using the fetched-registry profile SHOULD obtain
the full registry rather than per-DID lookups for the same reason.

**Issuer visibility.** Issuer DIDs appear in cleartext in protocol messages
where verifiers must check issuer signatures; the protocol's proofs are
payload-hiding, not issuer-hiding, and this method makes no contrary claim.

**RFC 6973 summary.** Surveillance and correlation of Holders are structurally prevented as described above; enumeration of institutions is by design — the registry is a public roster. Compromise of stored registry data discloses only public institutional keys. The method generates no unsolicited traffic; misattribution is prevented by signature verification; secondary-use and disclosure concerns are limited to already-public institutional data. Exclusion — who is admitted to the registry — is a Governance Body accountability question, situated at the governance layer rather than the resolver layer.

## 9. Reference Implementation

The Casement protocol reference implementations (Rust cryptographic core, Go
protocol node, TypeScript verifier SDK) implement the registry signing and
verification mechanics described here, with cross-implementation
byte-contracts frozen as conformance vectors. Registry and resolver
interfaces conforming to this specification are under active development;
this specification will be revised as they mature.

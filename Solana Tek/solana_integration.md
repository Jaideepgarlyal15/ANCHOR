# Why Solana

## Summary

Anchor uses Solana because compliance verification is duplicated across firms today, and that duplication is expensive, slow and structurally broken.

The Solana integration is not a crypto feature for show. It is a shared proof layer for compliance events. Anchor keeps sensitive personal data off-chain, stores the full evidence package inside the firm's private workspace and writes privacy-preserving attestations to Solana so other authorised firms can verify that a compliance event occurred.

The result is a 10x improvement in client onboarding and compliance reuse.

## The Current Problem

Today, every regulated firm repeats the same work.

A client may be verified by:

- A conveyancer for a property purchase.
- A solicitor for legal advice.
- An accountant for tax structuring.
- A real-estate agent for a transaction.
- A finance broker for a loan.

Each firm asks for similar identity documents, beneficial ownership information and source-of-funds evidence. Each firm pays for checks. Each firm stores its own copy. Each client repeats the same process. The system creates cost without creating shared trust.

This gets worse after July 1, 2026 because more than 100,000 Australian firms will need to perform AML/CTF and customer due diligence workflows.

## What Anchor Puts On Solana

Anchor does not put personal information, identity documents or compliance files on-chain.

Anchor writes attestations that prove an event occurred.

Examples:

- KYC completed.
- Customer due diligence completed.
- Enhanced due diligence completed.
- AML/CTF program approved.
- Privacy controls approved.
- Annual compliance review completed.
- Compliance evidence package updated.

Each attestation includes:

- A hash of the off-chain record.
- A schema type.
- The issuing firm or Anchor issuer.
- A privacy-preserving subject reference.
- Timestamp.
- Review or expiry date.
- Revocation status.
- Optional pointer to permissioned off-chain evidence.

The full evidence remains in Anchor's tenant-isolated database and storage layer. Solana provides the timestamped, tamper-evident proof.

## Why Solana Specifically

Solana is the right chain for this use case because attestations must be cheap, fast and high-volume.

Anchor is not anchoring one document per month. In a scaled network, the system may anchor thousands or millions of compliance events: client verifications, review completions, risk decisions, approvals and revocations.

Solana provides:

- Low transaction costs suitable for high-volume attestations.
- Fast finality for real-time workflow confirmation.
- Mature wallet, RPC and indexing infrastructure.
- Strong developer tooling through Solana Web3.js, Helius and attestation tooling.
- A credible ecosystem for identity, payments and compliance infrastructure.

For Anchor, the chain acts like public compliance infrastructure. The user does not need to understand crypto, hold tokens or manage wallets in v1. The product abstracts the chain and exposes the benefit: verifiable, reusable compliance proofs.

## The 10x Improvement

Without Anchor:

- Every firm performs KYC from scratch.
- Every client uploads the same documents repeatedly.
- Every firm pays for duplicate checks.
- Audit trails live in disconnected folders and spreadsheets.
- Verification history cannot move across firms.

With Anchor:

- A completed KYC event creates a reusable attestation.
- A second firm can request permission to rely on the previous proof.
- The client avoids repeating unnecessary steps.
- The firm reduces onboarding time and cost.
- The audit trail is anchored, timestamped and tamper-evident.

The improvement is not marginal. If a client has already been verified through Anchor, the next firm can move from full re-verification to permissioned proof review. That can reduce onboarding from days to minutes while preserving firm-level responsibility.

## Cross-Firm Verification

Anchor's attestation flow works like this:

1. Firm A completes CDD on a client.
2. Anchor stores the evidence package privately.
3. Anchor writes a Solana attestation with a hash of the compliance event.
4. The client later engages Firm B.
5. Firm B requests permission to rely on the prior attestation.
6. The client authorises sharing of the relevant evidence package or proof summary.
7. Firm B reviews the proof, applies its own risk rules and logs its reliance decision.

This preserves the legal reality that each firm remains responsible for its own compliance decision. Anchor does not replace judgment. It reduces duplicated evidence collection and creates a trusted chain of prior verification events.

## Network Effects

The attestation network gets stronger with every firm and every client.

- More firms create more attestations.
- More attestations make client onboarding faster.
- Faster onboarding makes Anchor more valuable.
- More value attracts more firms.
- More firms create more coverage across the gatekeeper network.

This is the long-term moat. A template pack cannot create it. A closed enterprise database cannot create it across independent small firms without forcing everyone to trust one vendor. Solana gives Anchor a neutral, low-cost verification layer that can become shared infrastructure.

## Long-Term Infrastructure Benefits

The same attestation primitive can expand beyond AML/CTF.

Future use cases include:

- Privacy compliance approvals.
- Breach response evidence.
- Director identity and company verification.
- Modern slavery questionnaire attestations.
- Cyber incident response attestations.
- Cross-border compliance verification for UK and New Zealand expansion.

Over time, Anchor can become a compliance credential network for small regulated firms. The initial wedge is July 1, 2026 AML/CTF and privacy compliance. The enduring infrastructure is portable proof that regulated work was done correctly, at a specific time, by an accountable party.

# Technical Architecture

## System Overview

Anchor is a multi-tenant web application for AML/CTF and Privacy Act compliance. The product combines structured workflows, retrieval-grounded AI generation, deterministic validation, human approval and immutable audit logging.

The architecture is designed for speed, security and practical implementation by a small team.

Core stack:

- Frontend: Next.js, TypeScript, Tailwind CSS and shadcn/ui.
- Database: Postgres on Neon, with pgvector for regulatory retrieval.
- Authentication: Clerk for users, organisations, MFA and role-based access.
- Payments: Stripe for subscriptions, trials, invoices and GST handling.
- AI engine: Claude for drafting, classification, summarisation and agentic workflow execution.
- Storage: Object storage for generated PDFs, uploaded evidence and signed documents.
- Blockchain: Solana for compliance attestations, proof anchoring and cross-firm verification.

## Core Product Modules

### 1. Firm Workspace

Each customer operates inside a Clerk organisation mapped to a tenant in Postgres.

The workspace stores:

- Firm profile.
- Regulated services.
- Risk appetite.
- Staff and approval roles.
- AML/CTF controls.
- Privacy controls.
- Client records.
- Documents.
- Generated reports.
- Audit events.
- On-chain attestation references.

Postgres row-level security isolates tenant data. Every request includes the authenticated Clerk organisation ID, and all reads and writes are scoped to that tenant.

### 2. Compliance Intake

The intake workflow uses React Hook Form and Zod to collect structured information about:

- Firm type and services.
- Customer types.
- Geographic exposure.
- Transaction types.
- Delivery channels.
- Beneficial ownership risks.
- Data collection and storage practices.
- Third-party processors.
- Breach response readiness.

The intake is not just a form. It becomes the source of truth for both AML/CTF and privacy outputs. This avoids duplicated questioning and ensures that generated documents, risk controls and audit logs all reference the same underlying facts.

### 3. Regulatory Knowledge Base

Anchor maintains a structured corpus of AML/CTF and privacy materials in Postgres.

The corpus includes:

- AML/CTF Act and Rules.
- AUSTRAC guidance.
- Privacy Act obligations.
- Australian Privacy Principles.
- OAIC guidance.
- Internal policy templates.
- Risk typologies and red flag libraries.

Documents are chunked, embedded and stored with metadata:

- Source.
- Section.
- Jurisdiction.
- Regime.
- Effective date.
- Last reviewed date.
- Confidence level.

Claude receives only the retrieved passages relevant to the current task. This keeps outputs grounded, reduces hallucination risk and creates citations for firm workpapers.

## Agentic Workflow Design

Anchor agents operate through a constrained state machine rather than open-ended chat.

### Workflow: Intake To Compliance Output

1. Intake

   The user completes structured questions. Data is validated with Zod and stored in Postgres.

2. Retrieval

   The system searches the regulatory corpus using pgvector and filters by regime, document type and task.

3. Generation

   Claude drafts the requested output, such as an AML/CTF program, Privacy Policy, client risk rationale, suspicious matter report or data breach notification.

4. Deterministic Validation

   Rules that should not depend on an LLM are checked in code. Examples include missing fields, date calculations, retention windows, mandatory sections, unsupported risk scores and required approvals.

5. AI Validation

   A second Claude call reviews the output against the retrieved source material and the structured intake. It flags unsupported claims, missing controls and inconsistent risk logic.

6. Human Approval

   The firm principal or authorised staff member approves, rejects or requests edits. High-risk outputs are never finalised without human confirmation.

7. Logging

   Every material action is written to an immutable audit log: who acted, what changed, what source material was used, what model generated it, what validation occurred and who approved it.

8. Attestation

   For selected events, Anchor creates a privacy-preserving Solana attestation that proves the event occurred without exposing sensitive client data.

## Example Agent Workflows

### AML/CTF Program Generator

Input:

- Firm profile.
- Services offered.
- Client types.
- Jurisdiction exposure.
- Transaction risk.
- Delivery channels.

Output:

- Part A AML/CTF program.
- Part B customer due diligence procedures.
- Staff responsibilities.
- Escalation procedures.
- Record-keeping policy.
- Review calendar.

Validation:

- Mandatory sections present.
- Risk matrix aligns with intake answers.
- Unsupported legal claims removed.
- Principal approval required before export.

### Client Risk Rating

Input:

- Client type.
- Identity details.
- Beneficial ownership information.
- Source of funds.
- Jurisdiction exposure.
- Matter type.
- Sanctions and PEP results.

Output:

- Low, Medium or High risk score.
- Rationale.
- Required CDD steps.
- Enhanced due diligence triggers.
- Review date.

Validation:

- Risk score cannot be lower than deterministic red flag thresholds.
- Missing beneficial ownership data blocks final approval.
- High-risk clients require enhanced due diligence workflow.

### Incident Drafting

Input:

- Free-text incident note.
- Client record.
- Relevant timeline.
- Supporting documents.

Output:

- Suspicious matter report draft.
- Notifiable data breach draft.
- Internal incident record.
- Recommended next actions.

Validation:

- Deadline calculations performed in code.
- Draft marked as not submitted until user confirms external filing.
- All source evidence linked to workpaper export.

## Data Model

Key tables:

- organisations
- users
- firm_profiles
- compliance_intakes
- regulatory_sources
- source_chunks
- clients
- client_risk_assessments
- generated_documents
- incidents
- audit_events
- attestations
- subscriptions

The audit_events table is append-only at the application layer. Each event stores:

- Tenant ID.
- Actor ID.
- Entity type.
- Entity ID.
- Action.
- Before and after hashes where relevant.
- AI model metadata.
- Source chunk IDs.
- Timestamp.
- Optional Solana transaction signature.

## Claude AI Layer

Claude is used for tasks where language understanding and structured generation create real leverage:

- Drafting compliance documents.
- Explaining risk rationale.
- Extracting facts from uploaded documents.
- Classifying client or incident risk.
- Generating workpaper summaries.
- Checking draft outputs against source material.

Guardrails:

- The AI never performs legal date arithmetic or payment calculations.
- The AI cannot finalise a regulated output without user approval.
- All prompts include tenant-specific structured facts and retrieved source passages.
- Outputs are stored with model name, prompt version and retrieved source IDs.
- Risk scoring uses deterministic thresholds plus AI rationale, not AI discretion alone.

## Payments

Stripe manages:

- Free trials.
- Standard and Pro subscriptions.
- Plan upgrades.
- Invoices.
- Payment failure handling.
- GST-ready billing.

Billing state is synced into Postgres through Stripe webhooks. Access to paid workflows is controlled by subscription status and plan entitlements.

## Solana Integration

Solana is used for privacy-preserving compliance attestations, not speculative token mechanics.

Anchor stores sensitive customer data off-chain. Solana receives only hashes and attestations that prove a compliance event occurred.

Attestable events include:

- Client KYC completed.
- Customer due diligence performed.
- Enhanced due diligence completed.
- AML/CTF program approved.
- Privacy controls approved.
- Suspicious matter workflow initiated.
- Data breach workflow initiated.
- Annual review completed.

Each attestation can include:

- Hash of the off-chain compliance record.
- Attestation type.
- Issuer, represented by Anchor or an approved firm identity.
- Subject reference, represented by a privacy-preserving identifier.
- Timestamp.
- Expiry or review date.
- Revocation status.

## Cross-Firm Reuse

The Solana layer becomes valuable when multiple firms need to verify the same person or entity.

Example:

1. A buyer completes KYC with a conveyancer using Anchor.
2. Anchor stores the full evidence privately in the conveyancer's tenant.
3. Anchor writes a Solana attestation proving KYC was completed according to a defined schema.
4. The same buyer later works with an accountant or solicitor.
5. The second firm can request permission to rely on the prior attestation, inspect the relevant proof package if authorised and avoid repeating the full process.

This reduces duplicated KYC cost while preserving compliance control. Each firm still makes its own decision, but Anchor gives them a reusable proof layer rather than another PDF upload.

## Network Effects

The attestation network creates a product advantage that does not exist in template-based compliance.

- Every completed KYC creates a reusable proof.
- Every reusable proof makes future onboarding cheaper.
- Every cheaper onboarding flow makes Anchor more attractive to other firms.
- Every new firm increases the probability that a client has already been verified.

This is the reason Solana belongs in the architecture. The chain provides low-cost, high-throughput, tamper-evident attestations that can be reused across independent firms without requiring those firms to trust one shared database operator.

## Security And Compliance

Security controls:

- Clerk MFA and organisation-based access.
- Postgres row-level security.
- Encrypted database storage.
- TLS in transit.
- Signed document exports.
- Object storage access policies.
- Append-only audit logging.
- Model output traceability.
- Human approval for regulated actions.

The system is designed to make compliance defensible. A firm should be able to export a complete workpaper package showing what happened, when it happened, who approved it, what source material supported it and whether a proof was anchored on Solana.

# Demo Plan

## Grant Build Objective

During the grant period, Anchor will ship a working MVP that proves an agentic compliance copilot can automate the core AML/CTF and privacy workflow for small Australian firms while creating reusable Solana attestations for compliance events.

The demo will show a complete journey from firm onboarding to compliance output, risk rating, audit logging and on-chain proof.

## MVP Features

### 1. Firm Onboarding

The user creates an account, joins a firm workspace and completes a guided intake.

The intake captures:

- Firm type.
- Services offered.
- Customer types.
- Jurisdictions.
- Transaction types.
- Delivery channels.
- Staff responsibilities.
- Privacy and data handling practices.

The goal is to make onboarding feel like a 25-minute compliance interview, not a blank document.

### 2. Reporting Entity Checker

The user answers a short decision-tree questionnaire.

Anchor returns:

- Likely in-scope or out-of-scope status.
- Explanation.
- Source-grounded reasoning.
- Recommended next steps.

This acts as both a product feature and an acquisition funnel.

### 3. AML/CTF Program Generator

Anchor generates an AML/CTF program from the firm intake.

The output includes:

- Firm risk profile.
- Customer due diligence procedures.
- Enhanced due diligence triggers.
- Record-keeping policy.
- Suspicious matter escalation process.
- Staff responsibilities.
- Review schedule.

The user can review, edit and approve the draft before export.

### 4. Privacy Policy And Data Map Generator

Anchor reuses the same intake data to generate privacy outputs.

The output includes:

- Privacy Policy.
- Internal data map.
- Data collection summary.
- Breach response checklist.
- Notifiable data breach workflow.

This is a major product advantage because the same firm faces overlapping compliance work and does not want two separate systems.

### 5. Client Risk Rating

The user creates a client profile and enters relevant details.

Anchor returns:

- Low, Medium or High risk rating.
- Rationale.
- Required CDD steps.
- Enhanced due diligence triggers.
- Review date.
- Workpaper record.

The agent uses deterministic rules for hard thresholds and Claude for explanation, classification support and source-grounded reasoning.

### 6. Incident Drafting

The user enters a free-text incident note, such as a suspicious transaction concern or privacy breach.

Anchor generates:

- Internal incident summary.
- Suspicious matter report draft.
- Notifiable data breach draft where relevant.
- Timeline.
- Recommended next actions.
- Audit log entry.

The user must approve any final document before it is marked complete.

### 7. Audit Log And Workpaper Export

Every important action is logged:

- Intake submitted.
- Document generated.
- Risk rating completed.
- Human approval given.
- Incident draft created.
- Solana attestation issued.

The user can export a workpaper package showing the complete compliance history for a firm, client or incident.

### 8. Solana Attestation

The demo will include Solana testnet attestations for:

- KYC/CDD completed.
- AML/CTF program approved.
- Client risk assessment approved.

The on-chain record will contain only privacy-preserving hashes and metadata. The demo will show the transaction signature stored inside Anchor and linked back to the internal audit event.

## User Flow For The Demo

1. Sign up as a small conveyancing firm.
2. Complete the reporting entity checker.
3. Complete the firm intake.
4. Generate AML/CTF program.
5. Generate Privacy Policy and data map.
6. Add a new client.
7. Run a client risk rating.
8. Approve the CDD record.
9. Create a Solana attestation for the approved CDD event.
10. Export the audit log and workpaper package.

This shows the full loop: intake, generation, validation, human approval, logging and attestation.

## Agent Behaviour

The Anchor agent is constrained and task-specific.

It can:

- Ask follow-up questions when intake data is missing.
- Retrieve relevant regulatory passages.
- Draft compliance artifacts.
- Explain risk decisions.
- Flag missing information.
- Recommend next steps.
- Prepare workpapers.
- Create an attestation after approval.

It cannot:

- Submit reports to regulators without user action.
- Finalise high-risk decisions without human approval.
- Invent legal citations.
- Ignore deterministic risk thresholds.
- Put personal data on-chain.

This design makes the agent useful without making it reckless.

## What Will Be Ready By The End Of The Grant

By the end of the grant period, Anchor will have:

- Deployed Next.js application.
- Clerk authentication and firm workspaces.
- Neon Postgres database.
- Stripe subscription wiring.
- Claude-powered generation workflows.
- AML/CTF and privacy corpus retrieval.
- Compliance intake.
- Document generation.
- Client risk rating.
- Audit logging.
- Workpaper export.
- Solana attestation prototype.
- Demo video.
- Pilot pipeline.

The grant outcome is a working product, not a concept. The core question will be proven: can AI agents make regulated compliance workflows faster, safer and more reusable for small firms before the July 1, 2026 deadline? Anchor is built to answer yes with shipped software.

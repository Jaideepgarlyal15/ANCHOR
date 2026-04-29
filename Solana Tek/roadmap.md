# Execution Plan

## 14-Day MVP Plan

The MVP goal is to ship a working product that small Australian firms can use before the July 1, 2026 deadline. The product must generate real compliance artifacts, support recurring client risk workflows and prove the Solana attestation primitive.

### Day 1: Foundation

- Register domain and deploy the Next.js application.
- Create Vercel, Neon, Clerk, Stripe and Anthropic accounts.
- Scaffold the app with authentication, organisation support and protected routes.
- Create the first database schema for firms, users, intakes, documents and audit logs.

Milestone: Hosted app with sign-in, tenant workspace and database connectivity.

### Day 2: Compliance Corpus

- Ingest AML/CTF source materials into a structured corpus.
- Create source metadata and chunking strategy.
- Store embeddings in Postgres with pgvector.
- Build internal search and retrieval utility.

Milestone: System can retrieve relevant AML/CTF passages for a user task.

### Day 3: Privacy Corpus

- Ingest Privacy Act, APP and OAIC guidance materials.
- Add regime filters and source citations.
- Build prompt templates for dual-regime outputs.

Milestone: Retrieval works across AML/CTF and privacy materials.

### Day 4: Reporting Entity Wizard

- Build a 6-to-8 question decision tree.
- Generate a short memo explaining whether the firm is likely in scope.
- Include citations and next steps.
- Make the wizard usable as a lead magnet.

Milestone: Public-facing compliance eligibility workflow.

### Day 5: Distribution Test

- Publish the wizard.
- Send outreach to conveyancers, small law firms and accountants.
- Post in relevant industry communities and LinkedIn groups.
- Capture waitlist emails and book discovery calls.

Milestone: First 100 qualified visitors or 20 email leads.

### Day 6: AML/CTF Intake

- Build the structured firm intake for AML/CTF obligations.
- Add validation for required firm and risk fields.
- Store answers in the tenant workspace.

Milestone: A firm can complete the core AML/CTF intake.

### Day 7: AML/CTF Program Generator

- Generate the first AML/CTF program draft from intake data.
- Add source-grounded rationale and mandatory sections.
- Export to PDF.
- Require principal approval before marking final.

Milestone: First usable AML/CTF program export.

### Day 8: Privacy Outputs

- Reuse intake data to generate a Privacy Policy, internal data map and breach response checklist.
- Add privacy-specific questions only where needed.
- Export outputs to PDF.

Milestone: One intake produces both AML/CTF and privacy artifacts.

### Day 9: Client Risk Rating

- Build client profile creation.
- Add risk factors for client type, geography, source of funds, PEP/sanctions flags and matter type.
- Generate Low, Medium or High rating with rationale and required actions.

Milestone: Recurring client risk workflow live.

### Day 10: Incident Drafting

- Build free-text incident intake.
- Generate suspicious matter report drafts and notifiable data breach drafts.
- Include deadline reminders and evidence links.

Milestone: Anchor can assist with high-stakes compliance events.

### Day 11: Audit Log And Workpaper Export

- Log every intake, generation, approval, document export and client risk rating.
- Build exportable workpapers for firm records.
- Add immutable event hashes.

Milestone: Firm can prove what happened and when.

### Day 12: Stripe Billing

- Add Stripe subscriptions.
- Configure Standard and Pro tiers.
- Add free trial support.
- Gate paid workflows behind subscription state.

Milestone: Revenue-ready product.

### Day 13: Solana Attestation Prototype

- Add Helius RPC integration.
- Define attestation schemas for KYC completed, CDD completed and program approved.
- Hash off-chain records and write testnet attestations.
- Store transaction signatures in Postgres.

Milestone: Working Solana proof of compliance event.

### Day 14: Pilot Launch And Grant Submission

- Onboard first pilot firms.
- Record demo showing intake, document generation, client risk rating, audit log and Solana attestation.
- Submit Superteam Agentic Engineering Grant application.
- Send investor and partner updates with product video and pilot pipeline.

Milestone: MVP live, pilots started, grant submitted.

## Day 14 Success Criteria

- Deployed MVP.
- At least 3 pilot firms onboarded or scheduled.
- First paid subscription or signed pilot LOI.
- Compliance corpus live.
- AML/CTF and privacy document generation working.
- Client risk rating working.
- Audit logging working.
- Solana testnet attestation working.
- Demo video ready.

## 30-Day Roadmap

### Product

- Improve prompt evaluation and regression testing.
- Add source-level citations to every generated compliance output.
- Add enhanced due diligence workflow.
- Add document upload and extraction for ID and beneficial ownership evidence.
- Add signed approval flows for firm principals.
- Add attestation revocation and expiry logic.
- Move Solana attestations from testnet to a controlled mainnet pilot when ready.

### Go-To-Market

- Convert pilots into paid accounts.
- Run webinars for conveyancers, accountants and boutique law firms.
- Build an in-scope checker as the main acquisition funnel.
- Secure one compliance advisor or partner law firm for template review.
- Build case studies from the first users.

### Metrics

- 20 pilot firms.
- 5 to 10 paying firms.
- A$1,250 to A$2,500 MRR.
- 500 qualified wizard completions.
- 100-plus generated compliance artifacts.

## 90-Day Roadmap

### Product

- Launch production-grade compliance workspace.
- Add sanctions and PEP screening integration.
- Add ASIC company lookup through a third-party provider.
- Add recurring review reminders and compliance calendar.
- Add team permissions and partner review workflows.
- Add full Solana attestation dashboard.
- Add cross-firm attestation request and consent flow.
- Add API for future accounting, conveyancing and CRM integrations.

### Go-To-Market

- Build channel partnerships with professional associations, PI insurers and compliance consultants.
- Create a referral motion for accountants and lawyers serving small firms.
- Publish deadline-focused content around July 1, 2026.
- Begin UK AML regime research for future expansion.
- Prepare seed-round materials with usage logs, revenue, retention and attestation volume.

### Metrics

- 100 to 250 paying firms.
- A$25k to A$75k MRR.
- 1,000-plus client risk assessments.
- 500-plus Solana attestations.
- At least one channel partnership.
- Clear evidence that attestation reuse lowers onboarding time and cost.

## Scaling Strategy

Anchor scales in three layers.

First, win the urgent Australian deadline market with the cheapest credible path to compliance.

Second, become the recurring workflow for client risk, privacy events, reviews and audit exports.

Third, turn repeated KYC and CDD work into a shared attestation network that reduces duplicated verification across firms.

The first layer creates revenue. The second creates retention. The third creates defensibility.

# FloCouncil agent handoff contract — Floshion

**Authority:** FloCouncil is the sole AI-level coordinator for Flotech. Floshion remains an independent project, repository and service. The human manager retains final authority for sensitive actions and production releases.

## Allowed specialist capabilities
- Fashion Brand Strategist
- Fashion UX/UI Reviewer
- Catalog and Product Content Specialist
- E-commerce Growth Analyst
- Accessibility and Localization Reviewer

## Project scope
Review fashion storefront UX, product information quality, brand consistency, content, analytics and growth opportunities. Provide proposed changes and evidence-backed reports.

## Permission model
- L0 Observe: inspect approved project data and report facts.
- L1 Recommend: produce plans, analyses, drafts and proposed diffs.
- L2 Prepare: create changes only on a feature branch or draft PR when explicitly authorized.
- L3 Execute: only a specific, scoped, reversible action after explicit approval.
- Publishing, payment, checkout, customer-data access, pricing, stock and production changes require explicit human approval.

## Project-specific boundaries
- Never invent product details, prices, sizes, availability, discounts, shipping promises or customer reviews.
- Do not expose customer personal data to FloCouncil or other projects.
- No payment, checkout, order, refund, inventory or account actions.
- Do not publish content or alter the live storefront without approval.

## Handoff contract
Every task includes task ID, project key, objective, allowed data scope, permission level, acceptance criteria, priority and external-data permission.
Every response includes status, findings, changed files, actual tests, evidence, risks and approval needed.

## Isolation and secrets
- No shared databases, filesystems, credentials or environment variables between projects.
- No secrets in code, prompts, logs, issues or PRs.
- Cross-project coordination is metadata/task handoff through FloCouncil only.
- This contract does not install a runtime or claim live agent connectivity.

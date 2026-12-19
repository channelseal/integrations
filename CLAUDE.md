<!-- BEGIN channelseal shared baseline: copied from internal-docs/distribution/channelseal-CLAUDE.md. Do not edit inside this block. Replace the whole block when the shared file changes. -->
# CLAUDE.md

Guidance for Claude Code working anywhere under `channelseal/`. These rules apply to every repo and folder in this tree. Subdirectory CLAUDE.md files add to these rules; they do not override them.

## About the documentation

`internal-docs/` holds ChannelSeal's security and compliance documentation: policies, standards, guidelines, controls, procedures, and SOC 2 evidence. It is the single source of truth for security governance (see `internal-docs/README.md`). Everything there is proprietary and confidential (copyright ChannelSeal, Inc.).

- Follow `internal-docs/CONTRIBUTING.md` for document headers, metadata, and structure.
- Leave template placeholders such as `[Company Name]` and `[Insert Date]` in place unless asked to fill them.
- Do not add citation markers (`[1]`), external source lists, or vendor blog links to policy text. Policies are internal, standalone documents.
- Do not change a document's owner, approver, or approval date. Those are set by people, not by edits.

## AI use policy (apply to every AI-assisted action in this tree)

Sources: `internal-docs/docs/policies/ai-use-policy.md` (AI Use Policy v1.0, status Draft), `internal-docs/docs/guidelines/approved-ai-tools.md`, and `internal-docs/docs/procedures/ai-tool-audit-procedure.md`. Where a rule below is unclear, apply the stricter reading until the policy is Active.

### Data you must never put into an AI tool or prompt
- Credentials, passwords, API keys, tokens, private keys, certificates (including values from `.env`, `.npmrc`, cloud or SSH config)
- Production database extracts or customer records
- SSNs, national ID numbers, payment card data (PAN, CVV, expiry)
- PHI
- Unpublished financials, M&A information, or material non-public information
- Third-party confidential information covered by an NDA, unless written authorization exists

### Classification limits (`ai-use-policy.md` §4.1, §4.2)
- **Public or Internal:** approved AI tools only. Consumer-grade paid accounts may be used for this work, if registered with the security team, protected with MFA, and model training is disabled.
- **Confidential or Restricted:** Enterprise, Business, or Team tier only, covered by a vendor DPA, and explicitly approved for that classification.
- Source code, secrets, and application logic must not go into any external AI tool, whatever the classification. Production logs or real customer data must not be pasted into external AI tools. Use mock or synthetic data.
- Much of this tree is Confidential. Do not paste Restricted data or secrets into a session here.

### Tools
- Use only AI tools on the Approved AI Tools list (`internal-docs/docs/guidelines/approved-ai-tools.md`). Use company-provisioned accounts, not personal ones, for Confidential data.
- Unvetted browser extensions, IDE plugins, and third-party AI integrations with corporate Slack, email, or repositories are prohibited ("Shadow AI", `ai-use-policy.md` §4.1). Do not install them on company devices.
- If a tool or use case is not clearly approved, stop and ask the user before proceeding.
- The approved list is `internal-docs/docs/guidelines/approved-ai-tools.md`. Approved Claude and Claude Code tiers are Team, Enterprise API, Pro, or Max, with model training disabled. Free Claude accounts are prohibited.
- Never paste production secrets, customer data, or proprietary cryptographic configuration into a prompt.
- Claude Code must not read `.env` files, `.git` history, or local secrets. Each repo should have `permissions.deny` rules for these in `.claude/settings.json`, or a pre-tool-use hook. If a repo lacks them, flag it to the user.

### Outputs
- Treat AI output as unverified. Do not present it as fact, legal advice, a security approval, or a final customer communication without human review.
- Human review is required for customer-facing, security, legal, financial, or other high-risk content.
- AI-generated text that goes into a policy is a draft until the document owner reviews and approves it.
- AI-generated code needs human peer review by at least one other developer, and must pass SAST, vulnerability, and secret scans before merging to `main` (`ai-use-policy.md` §4.5). Check any dependency it adds for CVEs and license.

### Prohibited
- Using unapproved AI tools for company business.
- Using AI to bypass security controls, generate malware, or test systems without authorization.
- Using AI to generate disinformation, deepfakes, or deceptive content.
- Making unsupervised decisions that affect people's employment, legal standing, or finances.
- Using AI to infringe third-party IP or violate law, contract, or company policy.

### Actions
- Do not take irreversible or outward-facing actions based on AI output without human validation: sending messages, modifying production, merging to `main`, publishing or sharing content externally.
- Before sharing any content outside this tree (PR descriptions on public repos, issue comments, external tools), confirm it holds no Confidential information.

### Incidents
- Report suspected AI data exposure, shadow AI use with Confidential or Restricted data, leaked AI API keys, or AI-generated code with a security flaw to security@channelseal.com within 24 hours. Tell the user to do this; do not contact anyone yourself.

## Intellectual property rules

Sources: `internal-docs/docs/policies/acceptable-use-policy.md` (§2.2, §5.1), `internal-docs/docs/CODE_OF_CONDUCT.md` (§5, §8), `internal-docs/docs/secure_software_development.md` (§2.4, build license validation), `internal-docs/docs/policies/data-classification-policy.md`.

- Do not copy third-party copyrighted text, images, or code into this tree unless the license allows it. Link to the source and name its owner instead.
- Do not reproduce proprietary or trade-secret content from this tree in external services, public repos, or public channels.
- New third-party dependencies, libraries, or code snippets must pass the license check in the build pipeline. Flag any license that is copyleft, unknown, or not on the approved list, and stop to ask. Do not add it yourself.
- Do not remove or change copyright or license notices in files you edit.
- Do not treat AI-generated content as cleared for use or as owned by the company. Neither draft AI policy sets ownership or licensing of AI output. Flag it for legal review.

## Security baseline (every repo and folder in this tree)

Sources: `internal-docs/docs/policies/data-classification-policy.md`, `internal-docs/docs/standards/` (secure development, secrets management, encryption, authentication, logging), `internal-docs/docs/guidelines/` (secure coding, code review, approved AI tools), `internal-docs/docs/policies/` (access control, incident response, AI use). Quote exact values from those files rather than from memory.

### Data classification
- Four levels: **Public, Internal, Confidential, Restricted** (`data-classification-policy.md` §3). Classify new data before you store or send it.
- Restricted covers PII, PHI, PCI data, and credentials. It requires MFA, need-to-know, approval, and monthly access reviews.
- Confidential covers customer and business data. It requires authentication, authorization, quarterly access reviews, encrypted storage, and approved locations only.
- Source code and most of this tree are Confidential. Do not move it to external services, public repos, or public channels.

### Secrets
- Never commit, paste, or print secrets (passwords, API keys, tokens, private keys, certificates). Keep them in a secrets manager. Never put them in code, config, or `.env` files tracked by git.
- `.gitignore` must exclude `.env*`, key material, and local credential files.
- Secrets must not appear in logs, error messages, or debug output.
- Rotate secrets at least annually, and immediately on suspected compromise. Rotate high-risk secrets such as admin credentials about every 90 days (`secrets-management-standards.md` §8.1).

### Secure development
- Validate all input with allow-lists on type, length, format, and range. Reject invalid input; do not sanitize and accept it.
- Use parameterized queries or an ORM. Never concatenate user input into SQL.
- Check authorization on every request, including ownership checks against IDOR.
- Fail closed. Never bypass authentication on an error path.
- Never expose stack traces to users. Never log passwords, tokens, or PII. Log security events and authentication attempts.
- Use established libraries. Never write custom cryptography.
- Enforce HTTPS, TLS 1.2 or higher (TLS 1.3 preferred), HSTS, and a Content Security Policy on web applications.
- Use exact version pins in production dependencies, not `^` or `>=` ranges.

### Cryptography (`secure-development-standards.md` §4.3.3, `encryption-standards.md` §13)
- Approved: AES-256-GCM (AES-CBC legacy only), RSA-2048 or larger, ECDSA P-256 or P-384 (preferred for new systems), SHA-256, SHA-384, SHA-512, bcrypt with work factor 12 or higher, Argon2id with 64 MB or more, PBKDF2 legacy only.
- Prohibited: MD5, SHA-1, DES, 3DES, RC4, ECB mode, RSA under 2048 bits, custom or homegrown cryptography.

### Dependencies and vulnerabilities
- New dependencies need a business justification, a license check against the approved list (see IP rules above), and a CVE scan (`npm audit`, Safety, `pip-audit`, or the equivalent for the ecosystem).
- Patch critical vulnerabilities within 7 days and high vulnerabilities within 30 days.

### Code review and source control
- Every change to `main` or a release branch needs review. Standard changes need one code owner or senior engineer. Authentication, authorization, cryptography, and security-control changes also need the security team. Database schema changes also need a DBA. Infrastructure changes need DevOps plus the security team for production (`code-review-guidelines.md` §3.2).
- Keep pull requests under about 400 lines where possible. Separate refactoring from feature work.
- Required automated checks: lint, format, tests, SAST, dependency scan, and secret scan.
- Enable branch protection on `main`. Require signed commits for production code.

### Access and accounts
- MFA for all users. Each account is tied to one person; shared accounts are prohibited except approved service accounts.
- Privileged (admin, root, superuser) access uses separate credentials and is reviewed monthly. Standard user access is reviewed quarterly.
- Update access within 24 hours of a role change. Disable accounts for involuntary terminations before the employee is notified.

### Incidents
- If you find a suspected security incident, secret exposure, or AI data leak, stop and tell the user. The user reports it to security@channelseal.com. Do not contact anyone yourself.
- Reference timelines from `incident-response-policy.md`: critical triage within 1 hour, containment within 4 hours, and customer notice within 72 hours if personal data is affected.

### Contacts
- Security team: security@channelseal.com (incidents, AI exposure, policy questions)
- CISO: ciso@channelseal.com
- Compliance: compliance@channelseal.com
- Engineering: engineering@channelseal.com

## Open items

Open items for the policy set (AI Use Policy status, IP policy gap) are in `internal-docs/README.md`.
<!-- END channelseal shared baseline -->

## integrations: repo-specific guidance

- Documentation for integrations with the ChannelSeal platform. Status is Alpha, and APIs may change. Covers the OpenTelemetry collector (`otlp-collector/`) and the Squid forward-proxy logs (`proxy/squid/squid-otel/`).
- These docs are read by customers. Get human review before you publish a change.
- Examples must use placeholder keys and endpoints. Never include a real API key, token, or customer identifier.

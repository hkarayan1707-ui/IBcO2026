# IBcO 2026 Portal Blueprint

## 1. Product scope

### 1.1 Core user groups
- **Super Admin**: Full system control, role management, global settings.
- **Organizing Committee**: Publishes content, manages participants, reviews uploads.
- **Jury / Scientific Committee**: Uploads tasks, rubric files, sees restricted materials.
- **Team Leader / Observer**: Registers delegation members, views eligible resources, participates in votes when enabled.
- **Participant**: Accesses schedules, resources, submissions (if enabled), and profile.
- **Public Visitor**: Reads publicly visible announcements and results.

### 1.2 Feature domains
1. **Registration system**
   - Delegation registration forms
   - Document upload (passport, consent, visa docs)
   - Approval workflow and status tracking
2. **Content and document portal**
   - Upload tasks, lists, bulletins, rules
   - Versioning and publication controls
   - Access restrictions by role and phase
3. **Voting system**
   - Configurable ballots (single choice, ranked, yes/no)
   - Delegation-scoped permissions
   - Time-window based opening/closing
   - Immutable audit trail
4. **Rating and evaluation system**
   - Score input forms by role
   - Weighting rules
   - Ranking and tie-breaker logic
   - Export to CSV/PDF
5. **Translation system**
   - Multi-language UI (at minimum: English + host language)
   - Content-level translation states (draft, review, published)
   - Optional machine translation assist + human review
6. **Communication and notifications**
   - Email notifications for key lifecycle events
   - In-portal announcements
   - Optional push/Telegram integrations

---

## 2. Non-functional requirements
- **Security**: RBAC, MFA for admins, encrypted storage, signed URLs, audit logs.
- **Reliability**: Backups, disaster recovery, health checks, monitoring.
- **Performance**: < 300ms for typical dashboard views, pagination for large lists.
- **Compliance**: Consent capture and retention policy for personal documents.
- **Traceability**: Every sensitive action logged with actor, time, and before/after state.

---

## 3. Proposed architecture

```text
[Next.js Frontend]
      |
[API Gateway / BFF]
      |
[Auth Service] [Registration Service] [Content Service] [Voting Service] [Rating Service] [Translation Service]
      |
[PostgreSQL] [Redis] [Object Storage]
```

### 3.1 Why this split
- Keeps critical domains isolated (voting and ratings especially).
- Enables phased release without re-platforming.
- Supports stricter permissions around tasks and jury assets.

---

## 4. Domain model (high-level)

### 4.1 Main entities
- `User`
- `Role`
- `Delegation`
- `ParticipantProfile`
- `RegistrationApplication`
- `Document`
- `ContentItem`
- `ContentTranslation`
- `VoteSession`
- `VoteOption`
- `Vote`
- `RatingSession`
- `RatingEntry`
- `AuditLog`

### 4.2 Key relationships
- A `Delegation` has many `User` and `ParticipantProfile` records.
- A `ContentItem` has many `ContentTranslation` versions.
- A `VoteSession` has many `Vote`; one user can vote once per session (configurable).
- A `RatingSession` has many `RatingEntry` objects with formula metadata.

---

## 5. Security and governance
- Role-based policy checks at API boundary and service layer.
- Short-lived JWT + refresh token rotation.
- Optional SSO for committee accounts.
- Row-level restrictions for delegation-scoped data.
- Audit log cannot be altered through normal admin UI.

---

## 6. Phased delivery plan

## Phase 1 (MVP, 6–8 weeks)
- Authentication and RBAC
- Delegation and participant registration
- Document uploads + approval workflow
- Content portal for rules/lists/announcements
- Bilingual support with manual translation input

## Phase 2 (4–6 weeks)
- Voting module with ballot configuration
- Rating module with weighted scoring
- Reports and exports
- Notification templates and scheduler

## Phase 3 (3–5 weeks)
- Machine-translation assist workflow
- Advanced analytics dashboard
- Public results pages + hardened caching/CDN

---

## 7. MVP API sketch

### Auth
- `POST /api/auth/login`
- `POST /api/auth/refresh`
- `POST /api/auth/logout`

### Registration
- `POST /api/delegations`
- `POST /api/registrations`
- `PATCH /api/registrations/:id/status`
- `POST /api/documents/upload-url`

### Content
- `POST /api/content`
- `POST /api/content/:id/translations`
- `POST /api/content/:id/publish`
- `GET /api/content?visibility=public`

### Voting
- `POST /api/votes/sessions`
- `POST /api/votes/sessions/:id/cast`
- `GET /api/votes/sessions/:id/results`

### Rating
- `POST /api/rating/sessions`
- `POST /api/rating/sessions/:id/entries`
- `GET /api/rating/sessions/:id/leaderboard`

---

## 8. Risks and mitigations
- **Late requirement changes** → Keep module boundaries and versioned APIs.
- **Sensitive document leakage** → Private storage + signed links + strict authorization.
- **Voting disputes** → Immutable logs + result reproducibility reports.
- **Translation quality variance** → Human review gate before publish.

---

## 9. Immediate action checklist
1. Confirm language set (e.g., EN + host language + optional Russian).
2. Confirm registration fields and legal consent text.
3. Confirm who can vote in each scenario.
4. Confirm rating formulas and tie-break rules.
5. Finalize MVP acceptance criteria and start implementation sprint 1.


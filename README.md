# International Biochemistry Olympiad 2026 Portal

This repository now contains a practical implementation blueprint for building the **IBcO 2026 host-country portal**.

## Goal
Create one secure portal where organizers can:
- publish tasks, lists, announcements, and rules,
- run voting and rating workflows,
- support multi-language content and translation,
- register and manage participants, leaders, and observers.

## What is included right now
- Product + technical blueprint: `docs/portal-blueprint.md`
- Initial phased execution plan with MVP scope, architecture, and data model.

## Suggested next implementation step
Start with **Phase 1 (MVP foundations)**:
1. Set up authentication + role-based access control.
2. Implement registration and participant management.
3. Add content module for rules, lists, and official documents.
4. Add bilingual support (English + host language) with manual translation workflow.

## Proposed technology stack (recommended)
- Frontend: Next.js (TypeScript), Tailwind CSS
- Backend: NestJS or Next.js API routes (TypeScript)
- Database: PostgreSQL
- Cache/queues: Redis
- Storage: S3-compatible object storage
- Search/indexing (optional in MVP): PostgreSQL FTS or Elasticsearch
- Deployment: Docker + CI/CD

## Notes
This is designed to be modular so advanced features (voting, rating analytics, auto-translation, judge workflows) can be added safely after core registration/content workflows are stable.

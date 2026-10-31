# CLAUDE.md — Sovereign Link Shortener & Analytics Gateway
**Project Scope (Field Guide)**: App Development  
**Master Briefing Reference**: `/home/aria/projects/CLAUDE_PRIME.md`  
**Temporal Baseline**: October 2026 ($1 USD = 280,000 Tomans)  
**Operator**: Ariya Sarrafzadeh (HaroSS)

---

## 01 / STANDING BRIEF (PROJECT INSTRUCTIONS)
* **Outcome**: Lightweight self-hosted URL shortener with UTM campaign tracking, offline click geolocation, and privacy-preserving metrics.
* **Audience**: Campaign tracking for portfolio showcases, Telegram channels, and client outreach.
* **References**: requirements.txt, main.py, app/, tests/
* **Style**: FastAPI, SQLite/SQLAlchemy, structured REST API.
* **Done means**: pytest passes with 100% green tests, redirection latency under 15ms.
* **Missing inputs**: Verify route schemas and database models before writing controllers.
* **Ask before**: Altering database schema or wiping analytics tables.
* **Coordination**: Run tests before asserting success.

---

## 02 / STRICT OPERATIONAL GUARDRAILS (ZERO EXCEPTIONS)
1. **Strict ADHD Versioning (Never Overwrite)**:
   - Never overwrite existing working files, layouts, or build scripts in place.
   - Increment explicitly: `name_v1.ext` -> `name_v2.ext`.
2. **Minimal Code Discipline (YAGNI)**:
   - Shortest correct diff. No unsolicited refactors, no speculative abstractions, no added dependencies without prompt.
3. **Evidence Before Assertion**:
   - Never declare that code works or passes without running verification commands and observing clean output.
   - Verification command for this project: `pytest`.
4. **DEAD INITIATIVE BAN (n8n is DEAD)**:
   - n8n is completely ABANDONED. Never propose, discuss, build, or reference n8n workflows.
5. **Zero Plaintext Secrets**:
   - Never commit, push, or log credentials, private keys, or API tokens.

---

## 03 / RUNNING THE WORK (STEERING TOOLKIT)
- `PLAN FIRST`: Outline tasks and wait for operator approval before touching code.
- `START NOW`: Begin work using the stated scope immediately.
- `LIMIT PARALLEL WORK`: Favor at most two active threads.
- `REDUCE UPDATES`: Report completed work and blockers only.
- `CHECK STATUS`: List active threads, their results, and next steps.
- `KEEP IT SIMPLE`: Solve directly in the active thread; avoid spawning unnecessary subprocesses.
- `CONTINUE THE RIGHT TASK`: Reuse the existing thread for direct follow-ups.
- `REVIEW BEFORE CHANGES`: Describe proposed diffs before applying edits.

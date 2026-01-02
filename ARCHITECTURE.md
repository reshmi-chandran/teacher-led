# MVP1 Architecture — Classroom Feedback Pilot

Reliability-first, minimal web app for a real classroom pilot. Constraints drive every choice: no student accounts, no PII, auto-deletion at session end, and classroom reliability over polish.

## Goals & Hard Constraints
- Flow: teacher creates session → join code → students join (anonymous) → submit short text → AI drafts feedback → teacher approves/edits → student revises → end session deletes data.
- ~30 concurrent students; teacher approval gates all AI output.
- No PII stored; student identity is only a random slot token scoped to a session.
- All student data deleted when the session ends (TTL + cascading delete).
- Prioritize predictable behavior and failure transparency over UI polish or features.

## Scope of MVP1 (Working Slice)
- Single-class flow; one active session at a time per teacher.
- Anonymous student joins via code; no accounts, passwords, or names.
- Plain-text submission and feedback; no rich text or uploads.
- Polling over websockets; synchronous LLM calls with graceful fallback.

## Deliberately Out of Scope (MVP1)
- No student profiles or gradebook; no multi-school org model.
- No live collaboration or realtime presence indicators.
- No rubric builder or analytics dashboards; fixed prompt template only.
- No push notifications; no mobile apps.

## Proposed Stack (boring, reliable)
- Frontend: React (or Next.js pages) with minimal CSS; no heavy state management.
- Backend: Node.js + Express (or Next.js API routes) with REST.
- Data: PostgreSQL for simple migrations, FK cascades, and auditability. (Redis acceptable alternative if preferred; keep TTL discipline either way.)
- Auth/session: Teacher magic link or pre-shared admin code; students use join code only.
- Deployment: Single container/VM (Render/Fly/Heroku-equivalent) with HTTPS; no multi-service mesh.
- Observability: Structured logs (no bodies), request IDs, basic metrics, `/healthz`.

## Architecture Overview
```mermaid
flowchart LR
  TeacherUI[Teacher UI] -->|start session| API
  StudentUI[Student UI] -->|join and submit| API
  API -->|store & fetch| DB[(Postgres)]
  DB -->|data| API
  API -->|prompt| LLM[(LLM Provider)]
  LLM -->|draft feedback| API
  API -->|approved feedback| StudentUI
  StudentUI -->|revise response| API
```

## Session Flow (State Diagram)
```mermaid
stateDiagram-v2
  [*] --> SessionOpen
  SessionOpen: Teacher creates session, join code issued
  SessionOpen --> StudentJoined: Student enters code, gets sessionToken+slotToken
  StudentJoined --> ResponseSubmitted: Student posts text
  ResponseSubmitted --> DraftReady: API calls LLM (or returns "processing")
  DraftReady --> TeacherReview: Teacher sees draft, edits/approves
  TeacherReview --> FeedbackFinal: Final feedback stored
  FeedbackFinal --> StudentRevises: Student views and revises
  StudentRevises --> SessionOpen: (optional iteration)
  SessionOpen --> SessionEnded: Teacher ends or TTL expires
  SessionEnded --> [*]: Cascade delete of student data
```

## Data Model (minimal)
- `session(id, join_code, teacher_id, expires_at, created_at)`
- `student_response(id, session_id, slot_token, text, status[draft|approved|revised], created_at)`
- `feedback(id, response_id, draft_text, final_text, approved_by, approved_at)`
- `audit_log(id, session_id, event_type, meta_json, created_at)`

Retention: rows scoped to session; FK cascade + TTL job removes everything at `expires_at`. No student-identifying columns.

## Minimal API Surface
- `POST /api/session` (teacher) → `{ sessionId, joinCode, expiresAt }`
- `POST /api/session/:code/join` (student) → `{ sessionToken, slotToken }`
- `POST /api/response` (student, sessionToken) → `{ responseId }`
- `GET /api/review-queue` (teacher) → pending responses + drafts
- `POST /api/feedback/:responseId/draft` (server-triggered LLM call)
- `POST /api/feedback/:responseId/approve` (teacher) → `{ finalText }`
- `GET /api/feedback/:responseId` (student) → `{ finalText, status }`
- `POST /api/session/:id/end` (teacher) → deletes namespace and data
- `GET /healthz` → liveness check (DB + env)

## LLM Prompting Guardrails
- System prompt: concise teacher assistant, 2–3 sentences, no names/PII, no speculation.
- Inputs: student text + short rubric snippet (static template).
- Safety: low temperature, tight max tokens, explicit refusal instruction if insufficient info.
- Reliability: short timeouts, one retry, circuit breaker; on failure return “Unable to generate—please draft manually.”

## Reliability & Safety Tactics
- Teacher gate: drafts never exposed to students until approved.
- Concurrency: cap submissions per session; optimistic locking on feedback status to prevent double-approve.
- Backpressure: if LLM slow, surface “processing” and allow teacher to refresh; queue kept in DB table.
- Deletion: session TTL (e.g., 6h) + explicit “end session” button; background janitor enforces deletion and FK cascade.
- Logging: structured logs without payload bodies; redact join codes in logs; attach request IDs.
- Rate limiting: per IP/session for submission endpoints; small buckets sized for 30 students.
- Input limits: max characters per response; reject oversized payloads up front.
- Error transparency: friendly fallback messages; avoid silent failures.

## Security & Privacy Notes
- No PII fields; no names, emails, or device identifiers for students.
- Use HTTPS; secure cookies for teacher auth; session tokens scoped and short-lived.
- Secrets via environment; never log secrets or LLM prompts with student content.
- CORS locked to teacher/student origin.

## Operational Plan
- Deployment: single process, zero-downtime deploys; health checks for platform.
- Monitoring: error rate, LLM latency, response throughput; alert on elevated error/timeout.
- Backups: daily DB snapshot; but data TTL keeps footprint small.
- Runbook: steps to clear stuck sessions, rotate keys, and disable LLM temporarily (fallback to manual feedback).

## Testing Focus (fit for classroom)
- Happy path with 30 students submitting simultaneously (no accounts).
- LLM timeout/500 path returns manual-draft prompt.
- Session end actually deletes data (verify cascade).
- Double-approve race blocked; student never sees unapproved draft.
- Input limit and rate limit behaviors are friendly and clear.

## One Known Risk & Mitigation
- Risk: LLM latency/outage stalls feedback queue.  
  Mitigation: 5–8s timeout + one retry; surface “processing” state; allow manual teacher feedback; circuit breaker disables LLM until recovery flag is cleared.


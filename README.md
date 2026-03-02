Run Locally
npm install
npx prisma migrate dev
npm run dev

Eventually Consistent Form

A single-page Next.js application demonstrating:

Idempotent API design

Automatic retry with exponential backoff

Database-enforced duplicate prevention

Clear UI state transitions

Eventual consistency under failure conditions

Architecture
Client (React)
    │
    │  POST /api/submit
    │  x-idempotency-key: <uuid>
    ▼
API Route (Next.js)
    │
    │  create / find by idempotencyKey
    ▼
Database (SQLite via Prisma)
    └── UNIQUE(idempotencyKey)
Flow

Client generates a unique idempotencyKey.

Same key is reused across retries.

API attempts to create a record.

Database enforces uniqueness.

If a duplicate insert occurs, existing record is returned.

The database is the source of truth.

State Transitions
idle
  → pending
      → success
      → retrying
          → success
          → error
States

idle – before submission

pending – first request in flight

retrying – transient failure (503), retry in progress

success – submission committed

error – retry limit exceeded

The submit button is disabled during pending and retrying.

Retry Logic

Retries only on HTTP 503

Exponential backoff:

1s → 2s → 4s

Maximum retries: 3

Same idempotency key reused for all attempts

This makes retries safe and deterministic.

Duplicate Prevention

Duplicate protection is enforced at three levels:

UI Level
Prevents double-click submissions.

Network Level
Idempotency key identifies a logical submission.

Database Level (Critical)

idempotencyKey String @unique

Guarantees only one record can ever exist per submission.

Even under race conditions or concurrent retries, the database ensures correctness.

Why This Is Eventually Consistent

Requests may fail temporarily.

Clients retry safely.

The system converges to a single committed record.

No duplicates are ever created.


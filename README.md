# LedgerCore: Wallet & Payments Ledger Service

> Working name. A backend service where users hold wallets, deposit money, and transfer funds, with every movement recorded in an immutable double-entry ledger.

**Status:** Design phase (no code yet). Sections marked *(planned)* describe the intended implementation.

---

## 1. Why this project

Most backend portfolios show CRUD apps. This one focuses on the hard parts of financial systems:

- Money must never be created or lost (**atomicity**)
- A retried request must not charge twice (**idempotency**)
- Two simultaneous transfers must not overdraw a wallet (**concurrency control**)
- History must be auditable and never edited (**immutable ledger**)

---

## 2. Tech stack

| Area | Choice |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot (Web, Data JPA, Validation, Actuator) |
| Database | PostgreSQL |
| Cache / rate limiting | Redis |
| Migrations | Flyway |
| Build | Maven |
| Testing | JUnit 5, Mockito, Testcontainers |
| Packaging | Docker, docker-compose |

---

## 3. Scope

**In v1**
- Users and wallets (single currency, INR)
- Deposits, wallet-to-wallet transfers, balance lookup, paginated history
- Idempotent transfers, concurrency-safe balances, Redis rate limiting

**Later (optional)**
- JWT authentication
- Kafka events for completed transfers (with the outbox pattern)
- Multi-currency, React UI, hooking in trade settlement from a matching engine

---

## 4. Architecture *(planned)*

```
Client (Postman / curl)
        │
        ▼
Spring Boot application
 ├── Controller    REST endpoints, validation, Idempotency-Key header
 ├── Service       business rules, @Transactional boundaries
 ├── Repository    Spring Data JPA
 └── Rate-limit filter ──► Redis
        │
        ▼
PostgreSQL (source of truth)        Redis (rate limits, optional balance cache)
```

Layered design: controllers never touch repositories, and services own all transaction boundaries.

---

## 5. Data model *(planned)*

| Table | Key columns |
|---|---|
| `users` | id, name, email, created_at |
| `wallets` | id, user_id, balance, status, version, created_at |
| `transactions` | id, type (DEPOSIT / TRANSFER), status, amount, idempotency_key (UNIQUE), created_at |
| `ledger_entries` | id, transaction_id, wallet_id, direction (DEBIT / CREDIT), amount, balance_after, created_at |

Design rules:
- Amounts are stored as **integer paise**, never floating point.
- `ledger_entries` rows are **append-only**: no updates, no deletes.
- Every transaction has equal debits and credits. Deposits are funded from a system "cash-in" wallet so this always holds.
- `wallets.balance` is a fast copy of the ledger, updated in the same DB transaction.

---

## 6. API *(planned)*

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/users` | Create user |
| POST | `/wallets` | Create wallet |
| GET | `/wallets/{id}` | Get balance |
| POST | `/wallets/{id}/deposits` | Deposit money |
| POST | `/transfers` | Transfer between wallets (requires `Idempotency-Key` header) |
| GET | `/wallets/{id}/transactions?page=&size=` | Paginated history |

Error responses use consistent codes: `INSUFFICIENT_FUNDS`, `WALLET_NOT_FOUND`, `DUPLICATE_REQUEST`, `RATE_LIMITED`.

---

## 7. Transfer flow (the core of the project)

1. **Rate limit** check in Redis.
2. **Idempotency check:** same key + same payload returns the saved response; same key + different payload returns an error.
3. **Start a DB transaction** and lock both wallets (`SELECT ... FOR UPDATE`) in a fixed order (lowest id first) to avoid deadlocks.
4. **Validate:** both wallets active, different wallets, sufficient balance.
5. **Write:** insert the transaction, one debit entry, one credit entry; update both balances.
6. **Commit**, store the response under the idempotency key, invalidate cache.

The `UNIQUE` constraint on `idempotency_key` in PostgreSQL is the real protection against double processing. Redis is only an optimization.

---

## 8. Project structure *(planned)*

```
ledgercore/
├── src/main/java/com/.../
│   ├── controller/
│   ├── service/
│   ├── repository/
│   ├── model/         (entities)
│   ├── dto/
│   ├── exception/     (global handler)
│   └── config/        (Redis, rate limit filter)
├── src/main/resources/
│   ├── application.yml
│   └── db/migration/  (Flyway scripts)
├── src/test/java/...
├── docker-compose.yml
├── Dockerfile
├── pom.xml
└── README.md
```

---

## 9. Running it *(planned)*

```bash
docker compose up -d        # PostgreSQL + Redis
./mvnw spring-boot:run      # start the app
./mvnw test                 # run unit + integration tests
```

---

## 10. Testing strategy *(planned)*

- **Unit tests:** service logic with Mockito
- **Integration tests:** real PostgreSQL and Redis through Testcontainers
- **Concurrency test:** 100 parallel transfers on shared wallets; assert no negative balances and that the total money in the system is unchanged
- **Idempotency test:** send the same request 10 times; assert exactly one transfer happens

---

## 11. Skills this project demonstrates

**Java and Spring**
- Java 21 fundamentals: records, streams, `Optional`, exceptions, generics
- Spring Boot: dependency injection, auto-configuration, layered architecture
- Spring Data JPA and Hibernate
- Bean validation, global exception handling

**Backend and databases**
- REST API design, HTTP status codes, pagination
- Relational modeling and constraints (unique, foreign keys)
- Transactions and isolation levels, row-level locking
- Database migrations with Flyway
- Connection pooling (HikariCP)

**Distributed-systems thinking**
- Idempotency, safe retries, exactly-once *effects*
- Optimistic vs pessimistic concurrency
- Deadlock avoidance through lock ordering
- Rate limiting and caching with Redis

**Engineering practice**
- Integration testing with Testcontainers
- Dockerized local setup
- Observability basics (Actuator, metrics, health checks)

---

## 12. Interview preparation

### Core concepts to know cold

**Transactions and databases**
- ACID, and what each letter means for a ledger
- Isolation levels (PostgreSQL default is READ COMMITTED) and anomalies: dirty read, non-repeatable read, phantom read, lost update
- Pessimistic locking (`SELECT ... FOR UPDATE`) vs optimistic locking (`@Version`)
- Why lock ordering prevents deadlocks
- Indexes, unique constraints, and why the DB is the final guard

**Spring Boot**
- IoC / dependency injection, bean scopes, constructor injection
- What auto-configuration and starters do
- How `@Transactional` works (proxies), that it rolls back on unchecked exceptions by default, and the **self-invocation pitfall** (calling a `@Transactional` method from the same class bypasses the proxy)
- Layered architecture and DTO vs entity separation

**JPA / Hibernate**
- Lazy vs eager loading, the N+1 query problem and fixes (`JOIN FETCH`, entity graphs)
- Why entities shouldn't be exposed directly in APIs

**Money handling**
- Why floating point is wrong for money; integer minor units or `BigDecimal`
- Double-entry bookkeeping: every debit has a matching credit, and the ledger is append-only

**Design patterns and distributed concepts**
- Idempotency keys and how they differ from simple deduplication
- Rate limiting algorithms: fixed window, sliding window, token bucket
- Cache invalidation and why the DB stays the source of truth
- Outbox pattern, for when a DB write and an event publish must stay consistent (future work)

### Likely interview questions and short answers

**1. How do you prevent a double charge if the client retries?**
The client sends an `Idempotency-Key`. A unique constraint on that key means the second attempt cannot create another transaction. The server returns the stored result of the first one.

**2. Two transfers hit the same wallet at once. What happens?**
Each transfer locks the wallet rows with `SELECT ... FOR UPDATE` inside a transaction. The second waits until the first commits, then reads the updated balance and validates against it.

**3. How do you avoid deadlocks?**
Always lock wallets in the same order (lowest id first), regardless of transfer direction. Without this, A→B and B→A can each hold one lock and wait for the other.

**4. Why a ledger instead of just updating balances?**
A ledger is an audit trail. Balances can be rebuilt and verified from entries, and nothing is silently overwritten. The balance column is only a fast copy.

**5. Why store money as integers?**
Floating point can't represent values like 0.1 exactly, so errors accumulate. Integer paise (or `BigDecimal`) are exact.

**6. Pessimistic vs optimistic locking. Why did you pick which?**
Transfers on a hot wallet conflict often, so pessimistic locking avoids repeated retries and is simpler to reason about. Optimistic locking (`version` column) suits low-conflict updates like profile edits.

**7. What does `@Transactional` actually do?**
Spring wraps the bean in a proxy that opens a transaction before the method and commits or rolls back after. It rolls back on runtime exceptions by default, and it doesn't apply to calls made from inside the same class.

**8. What happens if Redis goes down?**
Correctness doesn't depend on Redis. The database enforces idempotency and balances. Rate limiting could fail open or closed depending on the policy chosen, and that's a deliberate trade-off to explain.

**9. How would you scale this?**
Stateless app instances behind a load balancer; PostgreSQL read replicas for history queries; partition or shard ledger data by wallet; move events to Kafka with the outbox pattern. Contention on very hot wallets is the hardest part.

**10. How did you test concurrency?**
A test spawns 100 parallel transfers through an executor, then asserts that no balance went negative and that the sum of all balances is unchanged.

**11. Offset vs keyset pagination?**
Offset is simple but slows down on deep pages. Keyset (e.g., `WHERE id < :last ORDER BY id DESC LIMIT n`) stays fast and is stable while new rows arrive.

**12. What would you do differently or add next?**
JWT auth with per-user wallet access control, Kafka events via the outbox pattern, multi-currency support, and reconciliation jobs that verify that balances equal the sum of ledger entries.

### Trade-offs to be ready to defend
- Pessimistic locking: simple and safe, but lower throughput under heavy contention
- Balance column plus ledger: faster reads, but two things must stay in sync (done in one DB transaction)
- Single database: strong consistency, but a scaling limit compared with sharded or event-driven designs

---

## 13. Roadmap

- [ ] Finalize design (scope, locking strategy, caching decision)
- [ ] Project setup (Spring Initializr, docker-compose, Flyway)
- [ ] Users, wallets, deposits
- [ ] Transfers with locking and ledger entries
- [ ] Idempotency
- [ ] Rate limiting with Redis
- [ ] Concurrency and idempotency tests
- [ ] README polish, API docs (OpenAPI/Swagger), demo screenshots
- [ ] Optional: JWT, Kafka, UI

---

## 14. Related work

Pairs with **FlowQ** (distributed job queue in C++) and **HydraEngine** (C++ order matching engine). The matching engine produces trades; this ledger is the system that could settle them.

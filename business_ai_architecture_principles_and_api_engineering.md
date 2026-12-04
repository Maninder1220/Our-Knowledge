# Business AI Platform — Architecture Principles and API Engineering

**Audience:** DevOps / Platform Engineer  
**Architecture:** Cloud-hosted, CPU-first, multilingual business AI service  
**Initial load objective:** 5 concurrent users  
**Growth objective:** 10–100 concurrent users  
**Languages:** Hindi, Marathi and English  
**Input modalities:** Text, audio and images  
**Output modalities:** Text and generated speech  
**Reference cloud:** Google Cloud Platform (GCP)  
**Application:** HTML/CSS/JavaScript + Rust/Axum  
**Data:** PostgreSQL + pgvector + object storage  
**AI:** Dedicated private CPU inference VM initially

---

## 0. Scope and architecture assumptions

This document explains the five architectural principles that govern the platform, with particular depth on APIs and service communication. It is an architecture and engineering-learning document, not an infrastructure deployment guide. It intentionally does not contain a complete OpenTofu implementation, Docker Compose deployment, or production sizing guarantee.

The current design assumes:

- The browser is the customer-facing client.
- The Rust/Axum service is the public application API and business orchestrator.
- PostgreSQL is the system of record for business data and job metadata.
- pgvector is an extension within PostgreSQL, not a separate database server.
- Object storage holds uploaded and generated media.
- A dedicated Compute Engine VM runs the initial CPU-based inference processes.
- The AI VM is not directly exposed to the public internet.
- Application capacity and AI inference capacity are managed independently.
- Longer-running model work can be submitted as an asynchronous job.

### Do not equate users with inference concurrency

Five concurrent users does not necessarily mean five simultaneous model generations. A user can be recording audio, uploading a file, waiting for a response, reading a result, or starting another request. Capacity planning must distinguish:

1. Concurrent authenticated users.
2. Requests arriving per second.
3. Simultaneous active inference jobs.
4. Queue depth and queue waiting time.
5. Audio duration and image size.
6. Model execution time and output length.
7. Database and object-storage operations.

A target such as “return an answer within 30 seconds” must be defined end-to-end. Decide whether it means P50, P95 or P99 latency, and define maximum audio duration, image size, output length and acceptable queue time. CPU and RAM specifications alone cannot guarantee that target.

---

# Part I — The Five Architectural Principles

## 1. Separation of concerns

### 1.1 Definition

Separation of concerns means dividing a system into components that have clear responsibilities, explicit boundaries and well-defined ownership. Each component should solve a coherent problem without taking responsibility for unrelated concerns.

It does **not** mean that every component must run on a separate VM, container or microservice. A logical architectural layer is not the same thing as a physical machine or deployment unit.

For this platform, use four primary domains:

| Domain | Main responsibility | Likely implementation |
|---|---|---|
| Presentation | Customer interaction | HTML, CSS, browser JavaScript |
| Application | Business rules and coordination | Rust, Axum |
| Inference | Model execution | llama.cpp, CTranslate2, PyTorch-based TTS |
| Data | Durable records and media | PostgreSQL, pgvector, object storage |

### 1.2 Presentation layer

The presentation layer is the code executing in the customer's browser.

Responsibilities:

- Render the user interface.
- Capture user input.
- Request microphone permissions and record audio.
- Select and preview images.
- Send HTTPS requests to the application API.
- Display job status and results.
- Play returned audio.

The frontend is an **untrusted client**. A user can inspect and modify browser JavaScript, alter requests, replay requests and call endpoints outside the UI. Therefore:

- Never trust a tenant ID, role, price, permission or ownership claim merely because the browser sent it.
- Never embed database credentials, cloud service-account keys or model-server credentials in frontend code.
- Enforce authentication, authorization, validation, limits and tenant ownership in the backend.
- Do not expose internal AI VM addresses or model-serving ports to browsers.

### 1.3 Application layer

The Rust/Axum application is the control plane for customer-facing business operations. It does not need to perform neural-network inference itself.

Responsibilities:

- Authenticate users and establish their tenant context.
- Authorize operations against tenant and user permissions.
- Validate input, metadata and upload references.
- Enforce request quotas and payload limits.
- Create and track AI jobs.
- Coordinate calls to inference services.
- Persist conversation, job and usage metadata.
- Deliver results to the customer.
- Emit logs, metrics and distributed traces.

The application layer should own business workflow and policy. The inference layer should own model execution. This separation prevents model-specific details from leaking into every application route.

### 1.4 Inference layer

The inference layer is a compute-intensive subsystem. Its purpose is to execute a model and return a result.

Candidate mapping:

| Capability | Candidate | Runtime / serving layer |
|---|---|---|
| Text generation | Qwen3-4B Instruct, compatible quantization | llama.cpp |
| Image understanding | Qwen2.5-VL-3B, compatible multimodal build | llama.cpp multimodal support, after compatibility testing |
| Speech-to-text | Faster-Whisper Small, INT8 | CTranslate2 |
| Text-to-speech | Selected Indic-TTS checkpoint | Its supported PyTorch/runtime stack |

These are candidates, not a blanket guarantee that every checkpoint, quantization or CPU build will perform adequately. Verify runtime compatibility, model licence, CPU support, memory use, language quality and throughput for the exact artifact being deployed.

The inference service should not own customer identity, tenant policy or billing rules. It should receive an authorized job and execute the requested capability.

### 1.5 Data layer

Use different storage systems for different data characteristics.

| Data | Storage | Reason |
|---|---|---|
| Users, tenants, roles | PostgreSQL | Relational integrity and transactions |
| Conversations and message metadata | PostgreSQL | Queryable structured records |
| AI job state | PostgreSQL | Durable job lifecycle and auditability |
| Embeddings | pgvector in PostgreSQL | Vector search alongside relational data |
| Uploaded images and audio | Object storage | Large binary objects |
| Generated audio/images | Object storage | Large binary objects |
| Temporary queue messages | Pub/Sub or a queue service | Asynchronous delivery |
| Short-lived cache/state | Optional Redis | Low-latency ephemeral coordination |

Do not store large audio or image binaries directly in ordinary PostgreSQL rows unless there is a specific reason. Store the object in object storage and persist its key, metadata, owner and lifecycle state in PostgreSQL.

### 1.6 Separation of concerns diagram

```mermaid
flowchart TB
    CUSTOMER[Customer]
    subgraph PRESENTATION[Presentation domain]
        WEB[Browser UI: HTML / CSS / JavaScript]
    end
    subgraph APPLICATION[Application domain]
        API[Rust / Axum API]
        POLICY[Auth, tenant policy, validation]
        ORCH[Business workflow and orchestration]
    end
    subgraph INFERENCE[Inference domain]
        LLM[llama.cpp: text / vision]
        ASR[CTranslate2: speech-to-text]
        TTS[PyTorch: text-to-speech]
    end
    subgraph DATA[Data domain]
        DB[(PostgreSQL + pgvector)]
        OBJ[(Object storage)]
        QUEUE[(Queue / message service)]
    end
    CUSTOMER --> WEB
    WEB --> API
    API --> POLICY --> ORCH
    ORCH --> LLM
    ORCH --> ASR
    ORCH --> TTS
    ORCH --> DB
    WEB --> OBJ
    ORCH --> OBJ
    ORCH --> QUEUE
```

### 1.7 Why this matters operationally

If TTS crashes, customer authentication and ordinary text requests should not necessarily fail. If the AI VM is under memory pressure, the frontend should still load and the Rust API should still be able to return a controlled “busy” or “processing” response. If the database is unavailable, the application should fail the operations that require durable state rather than silently pretending the request succeeded.

Clear responsibilities make these failure boundaries possible.

---

## 2. Loose coupling

### 2.1 Definition

Loose coupling means that one component depends on another component's **public contract**, not on its internal implementation.

For example, the Rust application should depend on a capability such as `synthesize_speech`, not on the internal Python class names, tensor formats, model paths or GPU/CPU implementation of a particular TTS checkpoint.

A component can be replaced as long as the replacement continues to honour the same contract.

### 2.2 API contracts are the main coupling boundary

An API contract defines:

- Operations supported by a service.
- Request fields and their types.
- Required and optional values.
- Authentication requirements.
- Response shape.
- Error shape and status codes.
- Timeout and retry behaviour.
- Compatibility and versioning rules.

Example: the application asks the speech service to synthesize text in Marathi. The service returns an audio object reference and metadata. The application does not need to know whether the service used Indic-TTS, another TTS model, CPU execution or a future GPU implementation.

### 2.3 Put an adapter between business logic and model runtimes

Use an internal adapter layer:

```mermaid
flowchart LR
    APP[Rust business application]
    CONTRACT[Internal inference contract]
    ADAPTER[Inference adapter]
    RUNTIME[Model runtime]
    MODEL[Model checkpoint]
    APP --> CONTRACT --> ADAPTER --> RUNTIME --> MODEL
```

Examples:

- `TextGenerationProvider` can call a llama.cpp server today and a vLLM server later.
- `SpeechRecognitionProvider` can call Faster-Whisper/CTranslate2 today and another ASR service later.
- `SpeechSynthesisProvider` can call an Indic-TTS service today and a different TTS implementation later.

The adapter converts a stable application-level request into the runtime-specific request and converts the runtime response back to a stable application-level response.

### 2.4 Avoid leaking model-specific detail into the public API

Bad public API design:

```json
{
  "model_file": "/models/qwen3-4b-q4.gguf",
  "llama_cpp_n_ctx": 8192,
  "n_gpu_layers": 0,
  "temperature": 0.4
}
```

This makes the customer-facing API dependent on llama.cpp and on a particular file layout.

Better application-level contract:

```json
{
  "input": {
    "type": "text",
    "text": "Explain this invoice in Marathi."
  },
  "response": {
    "language": "mr",
    "format": "text"
  }
}
```

Internal inference settings can exist in service configuration or a controlled internal request schema. They should not become accidental public API obligations.

### 2.5 Synchronous and asynchronous coupling

A synchronous call couples the caller's request lifetime to the downstream service's response time. An asynchronous job separates submission from execution.

Synchronous pattern:

```mermaid
sequenceDiagram
    participant A as Rust API
    participant I as Inference service
    A->>I: Request inference
    I-->>A: Model result
    A-->>A: Build customer response
```

Asynchronous pattern:

```mermaid
sequenceDiagram
    participant C as Browser
    participant A as Rust API
    participant D as PostgreSQL
    participant Q as Queue
    participant W as AI worker
    C->>A: Submit AI job
    A->>D: Create job (queued)
    A->>Q: Publish job reference
    A-->>C: 202 Accepted + job ID
    Q->>W: Deliver job
    W->>D: Mark running
    W->>W: Execute inference
    W->>D: Persist result / status
    C->>A: GET job status
    A->>D: Read job state
    A-->>C: completed + result reference
```

Use synchronous calls when the work is predictably short and can comfortably fit inside all relevant client, proxy and server deadlines. Use asynchronous jobs for audio, vision or multimodal processing when duration can vary, when retries are needed, or when the customer can wait for a result.

### 2.6 Version the contract deliberately

A versioned route such as `/v1/...` gives you a compatibility boundary. It does not mean every internal service must change version together.

Rules:

- Add optional fields where possible rather than changing the meaning of existing fields.
- Do not silently change a field's type or semantics.
- Do not remove a field until clients have migrated.
- Document deprecation windows.
- Version internal contracts independently when their consumers are controlled.
- Keep OpenAPI specifications in source control.

OpenAPI provides a language-independent description of HTTP API paths, operations, parameters, request/response schemas and security requirements. It can support documentation, validation and client generation. See the current [OpenAPI Specification](https://spec.openapis.org/oas/latest.html).

---

## 3. Independent scaling

### 3.1 Definition

Independent scaling means changing the capacity of one subsystem without requiring unrelated subsystems to scale in lockstep.

This is not only a cost optimization. It also reflects different workload characteristics.

| Component | Workload characteristic | Initial scaling strategy |
|---|---|---|
| Static frontend | Mostly file delivery and caching | Managed object hosting + CDN |
| Rust API | Mostly network I/O, validation and orchestration | Horizontal scaling |
| PostgreSQL | Stateful relational queries and transactions | Capacity tuning / vertical scaling initially |
| Object storage | Large file storage and transfer | Managed capacity growth |
| AI inference | CPU/RAM-intensive model execution | Fixed capacity initially; benchmark and upgrade deliberately |
| Queue | Buffers bursts and dispatches work | Managed queue or separately managed service |

### 3.2 Horizontal versus vertical scaling

**Horizontal scaling:** Add more instances of a service.

```mermaid
flowchart TB
    LB[Load balancer / Cloud Run routing]
    LB --> A1[Rust API instance 1]
    LB --> A2[Rust API instance 2]
    LB --> A3[Rust API instance 3]
    LB --> A4[Rust API instance N]
```

**Vertical scaling:** Increase the resources of one instance.

```mermaid
flowchart LR
    OLD[AI VM: 16 vCPU / 64 GB RAM]
    NEW[AI VM: larger CPU / RAM configuration]
    OLD -->|planned resize / replacement| NEW
```

The application service is a good candidate for horizontal scaling because requests should be stateless between calls. The AI VM is initially a fixed-capacity resource. Increasing API instances must not be mistaken for increasing AI throughput.

### 3.3 Keep the API stateless

A stateless API instance does not rely on its local memory or local disk as the only place where durable user state exists.

Avoid storing these as authoritative local-only state:

- User sessions.
- Conversation history.
- Job status.
- Uploaded file ownership.
- Idempotency records.
- Customer configuration.

Store durable state in PostgreSQL or object storage. If short-lived caching is useful, use a shared cache such as Redis, but keep the database/object storage as the durable source of truth.

Statelessness allows a load balancer or Cloud Run to send the next request to a different instance without losing the customer's state.

### 3.4 Cloud Run is not an AI scheduler

Cloud Run scales service instances according to request concurrency and resource behaviour. It does not know how many CPU cycles a model invocation on a separate VM will consume.

Therefore:

```mermaid
flowchart TD
    USER[Traffic increases] --> API[Cloud Run creates more API instances]
    API --> JOBS[More requests attempt to submit AI work]
    JOBS --> GATE[Inference admission controller]
    GATE -->|capacity available| AI[Fixed AI VM]
    GATE -->|at capacity| WAIT[Bounded queue / controlled rejection]
```

The API tier may grow while the AI tier remains unchanged. The admission controller is the boundary that protects the AI service.

### 3.5 Database connection multiplication

Autoscaling application instances can multiply database connections.

A simplified upper-bound calculation is:

`maximum API instances × pool size per instance + worker connections + administration/monitoring reserve`

For example, if the service is allowed to reach 5 instances and each instance opens a pool of 10 connections, the API tier alone could attempt to hold 50 database connections. This is why connection pools must be deliberately bounded. Cloud SQL documentation explains that each connection consumes client/server resources and that the instance has connection limits: [Manage Cloud SQL PostgreSQL connections](https://docs.cloud.google.com/sql/docs/postgres/manage-connections).

Do not increase API concurrency without considering:

- Pool size per instance.
- Maximum API instances.
- Worker connection count.
- Database max connections and memory.
- Transaction duration.
- Query latency.

### 3.6 Scale on workload metrics, not user count alone

Useful signals:

| Subsystem | Metrics |
|---|---|
| API | Request rate, active requests, P50/P95/P99 latency, error rate, instance count |
| Queue | Queue depth, oldest-job age, enqueue rate, dispatch rate |
| AI | CPU utilization, RAM, swap, active jobs, model latency, tokens/sec, ASR real-time factor, TTS real-time factor |
| PostgreSQL | CPU, memory, connections, slow queries, locks, storage, I/O |
| Object storage | Request latency, bytes transferred, failed uploads/downloads |

Do not upgrade to a GPU solely because the registered user count increases. Upgrade when measured inference latency, queue age, throughput or CPU saturation demonstrate that the current server cannot meet the agreed SLO economically.

---

## 4. Private networking and trust boundaries

### 4.1 Definition

Private networking defines which systems can reach one another over internal network paths. A trust boundary defines where identity, authorization and security controls must be applied.

Network reachability is not equivalent to authorization. A private IP does not prove that a caller is permitted to perform an operation.

Use both:

1. Network controls: VPC routing, firewall rules, private IPs, ingress settings.
2. Identity/application controls: service identities, signed tokens or another authenticated service-to-service mechanism, authorization and request validation.

### 4.2 Public and private zones

```mermaid
flowchart TB
    INTERNET[Public Internet]
    subgraph EDGE[Public edge]
        HTTPS[HTTPS Load Balancer / CDN]
        STATIC[Static frontend]
    end
    subgraph APP[Application boundary]
        RUN[Cloud Run: Rust API]
    end
    subgraph PRIVATE[VPC / private workload boundary]
        AI[AI VM: private IP only]
        SQL[(Cloud SQL private connectivity)]
    end
    GCS[(Cloud Storage API)]
    INTERNET --> HTTPS
    HTTPS --> STATIC
    HTTPS --> RUN
    RUN -->|VPC egress to private IP| AI
    RUN --> SQL
    RUN --> GCS
```

The intended access paths are:

- Browser → public HTTPS application endpoint.
- Browser → a time-limited object upload URL when uploading media directly to object storage.
- Rust API → PostgreSQL through the chosen secure Cloud SQL connection path.
- Rust API → AI VM through private VPC connectivity.
- AI VM → only the dependencies it actually requires.

The browser must not call the AI VM directly.

### 4.3 GCP: Cloud Run Direct VPC egress

For Cloud Run services and jobs, Direct VPC egress provides **egress** from the Cloud Run resource to a VPC without requiring a Serverless VPC Access connector. Google's documentation lists services and jobs as egress-only for this configuration; worker pools and instances have different ingress/egress capabilities. See [Direct VPC with a VPC network](https://docs.cloud.google.com/run/docs/configuring/vpc-direct-vpc).

Important implications:

- Direct VPC egress is how the Rust service can initiate a connection to the AI VM's private IP.
- It does not, by itself, make a Cloud Run service an inbound private service reachable from the VM.
- The AI VM must have a route and firewall rule permitting the required traffic.
- The VM should have no public IP unless there is a separately justified operational requirement.
- Use narrow firewall rules and network tags/identities where supported.

Google compares Direct VPC egress with Serverless VPC Access connectors and recommends evaluating Direct VPC egress for the simpler setup and performance characteristics: [Connect to a VPC network](https://docs.cloud.google.com/run/docs/configuring/connecting-vpc).

### 4.4 Network controls are not sufficient on their own

Even if the AI VM accepts traffic only from the application network path, the AI service should still authenticate its caller. Options include workload identity-backed service authentication, signed short-lived service tokens, or mutual TLS where justified by the operational model.

Do not invent a custom cryptographic protocol. Prefer cloud identity mechanisms or established TLS libraries and rotate credentials automatically.

### 4.5 Cloud SQL access

Cloud SQL can be accessed using supported private IP connectivity and/or the Cloud SQL Auth Proxy/connector pattern, depending on network and authentication requirements. The Auth Proxy provides a local connection endpoint and uses IAM to authorize the connection; it does not replace database users/privileges or application-level authorization. Do not bind a local proxy listener to a public interface. See [Cloud SQL Auth Proxy for PostgreSQL](https://docs.cloud.google.com/sql/docs/postgres/connect-auth-proxy).

### 4.6 Signed upload URLs

For audio and image uploads, avoid sending large binary bodies through the Rust API unless there is a specific reason to proxy them.

A common pattern is:

1. Browser asks Rust API for upload authorization.
2. Rust authenticates the customer and verifies tenant quota.
3. Rust generates a short-lived signed URL for a specific object and operation.
4. Browser uploads directly to object storage using that URL.
5. Browser submits the object reference to Rust for processing.
6. Rust checks that the object belongs to the authenticated tenant and has the expected status/metadata.

A signed URL is effectively a bearer capability: whoever possesses it can perform the permitted operation until it expires. Keep the expiry short, scope it to one object and method, and do not log the full URL. See [Cloud Storage signed URLs](https://docs.cloud.google.com/storage/docs/access-control/signed-urls).

---

## 5. Controlled processing: queues, concurrency and timeouts

### 5.1 Definition

Controlled processing means that the system admits work according to available downstream capacity rather than allowing every incoming request to start expensive inference immediately.

A request can be valid and authenticated while the AI server is temporarily at capacity. The system needs a safe way to represent that condition.

### 5.2 Why a queue is needed

The Rust API can scale horizontally. The AI server is fixed initially. Without admission control, ten API instances could all send model requests to the same CPU machine at once.

The AI VM could then suffer:

- CPU oversubscription and context switching.
- RAM pressure or out-of-memory termination.
- Increased P95/P99 latency.
- Long request queues inside model runtimes.
- Timeouts and duplicate retries.
- Starvation of one workload by another (for example, vision starving ASR).

### 5.3 Queue and worker architecture

```mermaid
flowchart TD
    API[Rust API] --> VALIDATE[Authenticate, authorize, validate]
    VALIDATE --> DB[Create durable job record]
    DB --> QUEUE[Queue / task service]
    QUEUE --> WORKER[AI worker / dispatcher]
    WORKER --> LIMIT{Per-model capacity available?}
    LIMIT -->|Yes| ASR[ASR worker]
    LIMIT -->|Yes| LLM[Text / vision worker]
    LIMIT -->|Yes| TTS[TTS worker]
    LIMIT -->|No| DELAY[Wait / retry later / reject on deadline]
    ASR --> STORE[Persist result and job state]
    LLM --> STORE
    TTS --> STORE
    STORE --> NOTIFY[Expose result to browser]
```

The queue buffers work. The worker/dispatcher and inference runtime enforce actual per-model concurrency. A queue service does not magically know how much RAM or CPU a loaded model consumes.

### 5.4 Queue choices: Cloud Tasks versus Pub/Sub

Choose based on the semantics of the work.

**Cloud Tasks** is useful for dispatching individual HTTP tasks to a worker with queue-level dispatch rate, maximum concurrent dispatches and retry configuration. This can be a good fit when the requirement is “send this job to this worker endpoint at a controlled rate.” See [Configure Cloud Tasks queues, limits and retries](https://docs.cloud.google.com/tasks/docs/configuring-queues).

**Pub/Sub** is a messaging/event service useful for decoupled publishers and subscribers, fan-out and event-driven workflows. It separates message producers from consumers. Messages can be redelivered if they are not acknowledged before the acknowledgement deadline; consumers must be safe against duplicate processing. See [Pub/Sub architecture](https://docs.cloud.google.com/pubsub/architecture), [Pub/Sub basics](https://docs.cloud.google.com/pubsub/docs/pubsub-basics) and [duplicate delivery troubleshooting](https://docs.cloud.google.com/pubsub/docs/pull-troubleshooting).

Do not use both merely because both are available. For a single AI worker pool where dispatch rate and concurrency limits are central, Cloud Tasks is a reasonable first candidate. If the platform later needs multiple independent subscribers reacting to events, Pub/Sub may be more suitable.

### 5.5 Durable job state

Use PostgreSQL as the durable source of truth for business-visible job state. Example lifecycle:

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> running
    queued --> cancelled
    queued --> failed
    running --> succeeded
    running --> failed
    running --> retry_wait
    retry_wait --> queued
    running --> cancelled
    succeeded --> [*]
    failed --> [*]
    cancelled --> [*]
```

Suggested fields:

- `job_id` (opaque identifier).
- `tenant_id` and `user_id`.
- `job_type` (text, transcription, vision, synthesis, multimodal).
- `status`.
- `created_at`, `started_at`, `completed_at`.
- `deadline_at`.
- `attempt_count`.
- `input_object_key` or validated request payload reference.
- `result_object_key` or structured result reference.
- `error_code` and safe user-facing error summary.
- `idempotency_key` or request deduplication reference.

Avoid storing sensitive raw content in queue messages. Prefer publishing a job identifier and enough routing metadata to retrieve the authorized job record.

### 5.6 At-least-once delivery and idempotency

Many queue systems can deliver the same work more than once. Pub/Sub documents redelivery when acknowledgements are not received before the deadline. Therefore, make the worker idempotent.

Example:

1. Worker receives `job_id=abc`.
2. Worker attempts an atomic transition from `queued` to `running`.
3. If the job is already `succeeded`, it does not run inference again.
4. Worker stores the result using a deterministic or unique result reference.
5. Worker atomically marks the job `succeeded`.
6. Worker acknowledges the queue message only after durable state is recorded.

There are race conditions to consider. Use database transactions, conditional updates, unique constraints or a lease/claim mechanism. Do not rely only on an in-memory “already running” map when multiple workers or restarts are possible.

### 5.7 Backpressure and admission control

Backpressure is the mechanism by which a busy downstream component signals that upstream producers must slow down.

Implement:

- Global maximum active AI jobs.
- Separate maximum concurrency per model capability.
- Per-tenant request rate and queued-job quotas.
- Maximum queue length or oldest-job age.
- Job deadline and queue deadline.
- Controlled rejection when the queue is full.
- Fairness so one tenant cannot monopolize all workers.

Possible responses:

- `202 Accepted`: the job is durably queued and has a job ID.
- `429 Too Many Requests`: a caller or tenant exceeded an allowed rate/quota.
- `503 Service Unavailable`: the service cannot accept work at this time; include `Retry-After` where appropriate.

### 5.8 Timeout hierarchy

Timeouts exist at multiple layers:

1. Browser/client timeout.
2. Load balancer or proxy timeout.
3. Cloud Run request timeout.
4. Rust outbound HTTP timeout.
5. Queue delivery/acknowledgement deadline.
6. Worker job deadline.
7. Inference runtime timeout or cancellation.
8. Database query/transaction timeout.

These need a coherent budget. A downstream timeout should normally be shorter than the total job deadline, leaving time to persist failure state and return a controlled result.

Cloud Run's request timeout closes the connection when it expires, but the container may continue processing the aborted request. This matters: a timed-out HTTP request does not necessarily mean the underlying inference operation stopped. Use explicit job cancellation/deadline handling rather than assuming the platform killed the computation. See [Cloud Run request timeout](https://docs.cloud.google.com/run/docs/configuring/request-timeout).

---

# Part II — API Engineering in Depth

## 6. What an API is

API means **Application Programming Interface**. It is a defined interface through which one software component requests data or an operation from another component.

An API is a contract, not a programming language and not necessarily a web page. APIs can be exposed through:

- HTTP/REST.
- gRPC over HTTP/2.
- Messaging systems such as Pub/Sub.
- Library/function interfaces inside one process.
- Other protocols and IPC mechanisms.

For your initial architecture, HTTP APIs with JSON are appropriate for the customer-facing application and most service-to-service requests.

### 6.1 API in the context of this platform

There are several API boundaries:

| Caller | Provider | API purpose |
|---|---|---|
| Browser JavaScript | Rust/Axum | Login, submit requests, query jobs, retrieve results |
| Rust/Axum | PostgreSQL driver | SQL operations using the database protocol, not a REST API |
| Rust/Axum | Object storage | Create signed URLs, read/write objects |
| Rust/Axum | AI inference service | Transcription, text generation, vision analysis, speech synthesis |
| Worker | Queue service | Receive/acknowledge jobs |
| Worker | PostgreSQL | Claim jobs and persist state |

The browser does not need to know whether the backend calls llama.cpp, CTranslate2 or PyTorch. It uses the public application API. The Rust service then uses internal service contracts to invoke inference.

## 7. HTTP request/response model

HTTP is a request/response application protocol. A client sends a request to a server; the server returns a response. HTTP itself does not require that the client and server be written in the same language or run on the same machine. HTTP semantics are specified by [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html).

### 7.1 A request travels through several layers

When JavaScript calls your Rust API using HTTPS, conceptually:

```mermaid
flowchart TB
    JS[Browser JavaScript]
    DNS[DNS: resolve api.example.com]
    TCP[TCP connection]
    TLS[TLS handshake and encrypted channel]
    HTTP[HTTP request: method, path, headers, body]
    ROUTE[Cloud edge / load balancer]
    AXUM[Rust Axum route and handler]
    JS --> DNS --> TCP --> TLS --> HTTP --> ROUTE --> AXUM
```

The request is not “calling a Rust function remotely” in the ordinary in-process sense. It is sending bytes over a network using a protocol. The Rust server receives, parses, validates and handles those bytes.

### 7.2 HTTP request anatomy

Example request:

```http
POST /v1/ai-jobs HTTP/1.1
Host: api.example.com
Authorization: Bearer <access-token>
Content-Type: application/json
Accept: application/json
Idempotency-Key: 9d5f0b2e-...
X-Request-ID: 7d2f...

{
  "input": {
    "type": "text",
    "text": "Explain this invoice in Marathi."
  },
  "output": {
    "language": "mr",
    "format": "text"
  }
}
```

The important pieces:

| Part | Meaning |
|---|---|
| `POST` | HTTP method; indicates the operation semantics |
| `/v1/ai-jobs` | Request target/path; identifies the API resource/collection |
| `Host` | Host name being addressed (HTTP/1.1 example) |
| `Authorization` | Credential presented by the caller |
| `Content-Type` | Format of the request body, here JSON |
| `Accept` | Response media types the client can accept |
| `Idempotency-Key` | Application-level key used to deduplicate retried submissions |
| `X-Request-ID` | Correlation identifier for logs/traces (application-defined convention) |
| Body | Structured input to the operation |

Headers are metadata and control information. The body contains the representation or input data.

### 7.3 HTTP response anatomy

Example response:

```http
HTTP/1.1 202 Accepted
Content-Type: application/json
Location: /v1/ai-jobs/job_01J...
Retry-After: 2

{
  "job_id": "job_01J...",
  "status": "queued",
  "status_url": "/v1/ai-jobs/job_01J...",
  "created_at": "2026-12-04T12:00:00Z"
}
```

The response includes:

- A status code describing the outcome at the HTTP layer.
- Headers describing the response and follow-up behaviour.
- A body containing data or an error representation.

`202 Accepted` means the server accepted the request for processing; it does not mean that inference has completed. The client should use the returned job ID/status URL to discover the result.

### 7.4 A status code is not the same as a business result

A request can be successfully accepted while the AI job later fails. In that case:

- HTTP request: `202 Accepted`.
- Job resource: `status = failed`.
- Job failure: a structured application-level error.

The HTTP status reports what happened to the HTTP operation. The job state reports what happened to the asynchronous business operation.

## 8. HTTP methods and resource design

HTTP methods have standard semantics. Use them consistently rather than inventing a different meaning for each endpoint.

| Method | Typical use | Safety/idempotency notes |
|---|---|---|
| `GET` | Read a resource | Safe; intended not to change server state |
| `POST` | Create a resource or perform processing | Not inherently idempotent |
| `PUT` | Replace the state of a resource | Idempotent by HTTP semantics |
| `PATCH` | Partially modify a resource | Semantics depend on patch format and design |
| `DELETE` | Delete a resource | Idempotent by HTTP semantics |
| `HEAD` | Read headers/metadata without response body | Safe |
| `OPTIONS` | Discover communication options, often used for CORS preflight | Does not perform the resource action |

RFC 9110 defines HTTP method semantics and idempotency. In particular, a client should not blindly retry a non-idempotent request after an ambiguous network failure unless the application has a deduplication mechanism. See [RFC 9110, HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html).

### 8.1 Model APIs around resources and operations

Prefer resource-oriented paths:

```text
POST   /v1/ai-jobs
GET    /v1/ai-jobs/{job_id}
DELETE /v1/ai-jobs/{job_id}
GET    /v1/conversations/{conversation_id}
GET    /v1/conversations/{conversation_id}/messages
POST   /v1/media/uploads
```

Avoid designing every URL as a verb phrase:

```text
/runAI
/doTranscription
/makeImageDescription
```

An API can still represent an action or operation, but resource-oriented naming gives the API a predictable structure.

### 8.2 Suggested public API surface

These are illustrative endpoint designs, not a final implementation contract.

| Method and path | Purpose |
|---|---|
| `POST /v1/media/uploads` | Create upload authorization and metadata record |
| `POST /v1/ai-jobs` | Submit an asynchronous AI job |
| `GET /v1/ai-jobs/{job_id}` | Read job status and result metadata |
| `DELETE /v1/ai-jobs/{job_id}` | Request cancellation if still cancellable |
| `GET /v1/conversations/{id}` | Read a conversation |
| `GET /v1/conversations/{id}/messages` | Read conversation messages |
| `GET /v1/media/{media_id}` | Read authorized media metadata or create download authorization |

Use a short synchronous response endpoint only for operations whose latency and failure behaviour are well understood. Do not create a public endpoint for every internal model process.

## 9. Status codes and error handling

Use HTTP status codes consistently.

| Status | Meaning | Example in this platform |
|---:|---|---|
| `200 OK` | Request succeeded | Read a job or return synchronous result |
| `201 Created` | Resource created | Create a conversation/resource |
| `202 Accepted` | Accepted for asynchronous processing | AI job queued |
| `204 No Content` | Succeeded with no response body | Successful deletion/cancellation with no body |
| `400 Bad Request` | Malformed request | Invalid JSON or missing required structure |
| `401 Unauthorized` | Authentication missing/invalid | Expired or invalid access token |
| `403 Forbidden` | Authenticated but not authorized | User lacks permission for an operation |
| `404 Not Found` | Resource not found or intentionally concealed | Job ID not visible to this tenant |
| `409 Conflict` | Conflicts with current resource state | Attempt to cancel an already completed job |
| `413 Content Too Large` | Payload exceeds accepted limit | Audio/image exceeds configured maximum |
| `415 Unsupported Media Type` | Unsupported content type | Unsupported upload format |
| `422 Unprocessable Content` | Content syntax understood but semantic validation fails | Unsupported language/operation combination |
| `429 Too Many Requests` | Rate or quota exceeded | Tenant request rate too high |
| `500 Internal Server Error` | Unexpected server error | Unhandled application failure |
| `502 Bad Gateway` | Upstream service returned an invalid response | Inference gateway received malformed upstream response |
| `503 Service Unavailable` | Temporarily unable to serve | AI admission controller refuses new work |
| `504 Gateway Timeout` | Upstream response deadline exceeded | Inference request exceeded gateway deadline |

Avoid returning internal stack traces, file paths, model paths, SQL errors, secrets or raw exception messages to the browser. Log diagnostic details securely and return a stable error code plus a safe message.

### 9.1 Consistent error representation

Example:

```json
{
  "error": {
    "code": "AI_CAPACITY_EXHAUSTED",
    "message": "The AI service is temporarily busy. Please retry shortly.",
    "request_id": "req_01J...",
    "retryable": true
  }
}
```

The error code is intended for programmatic handling. The message is safe for customer display. The request ID lets support/engineering locate the corresponding trace.

## 10. Authentication and authorization at API boundaries

### 10.1 Authentication versus authorization

- **Authentication:** Who is making this request?
- **Authorization:** Is that identity allowed to perform this operation on this resource?

A valid token does not mean the caller can read every job or object.

### 10.2 Browser-to-Rust authentication

For a browser application, use a well-understood identity/session approach. Depending on the selected identity provider, this can be an OIDC-based login flow and/or secure session cookies.

Security considerations:

- Use HTTPS.
- Validate token signature, issuer, audience and expiry.
- Rotate signing keys according to the identity provider's guidance.
- Keep access tokens out of URLs and logs.
- Use Secure, HttpOnly and appropriate SameSite cookie attributes when using cookies.
- Consider CSRF protection when cookie-based authentication is used.
- Apply per-user and per-tenant authorization in the Rust backend.

### 10.3 Tenant identity must come from trusted authentication context

Do not trust a request body like this as the only proof of tenant identity:

```json
{
  "tenant_id": "tenant_other_business",
  "job_id": "job_123"
}
```

Instead, derive the authenticated user's tenant permissions from validated identity/session data and use that trusted context in database queries.

For example, when retrieving a job:

```sql
SELECT *
FROM ai_jobs
WHERE job_id = $1
  AND tenant_id = $2;
```

Here `$2` must come from the verified caller context, not blindly from an untrusted browser field.

### 10.4 Service-to-service authentication

The Rust application calling the AI VM is a different authentication problem from a customer logging into the application.

Use a dedicated workload identity/service identity for the application. Authenticate the service-to-service request using an established mechanism such as a short-lived signed identity token or mutual TLS, depending on the service deployment model. Apply authorization at the AI service as well as network filtering.

Do not reuse customer access tokens as the credential for internal service calls.

## 11. API request/response contracts and OpenAPI

A contract should be explicit and machine-readable.

OpenAPI describes:

- Server URLs.
- Paths and HTTP methods.
- Parameters.
- Request bodies.
- Response schemas.
- Authentication schemes.
- Error responses.
- Data types and constraints.

For this project, keep an OpenAPI document alongside the Rust service source code. Review it with each API change. Use it to generate or validate client/server integration where practical.

Official source: [OpenAPI Specification](https://spec.openapis.org/oas/latest.html). Google's [API Design Guide](https://docs.cloud.google.com/apis/design) is also a useful reference for resource-oriented API design and consistency.

### 11.1 Example asynchronous job schema

Submission request:

```json
{
  "kind": "audio_question",
  "input": {
    "media_id": "media_01J..."
  },
  "response": {
    "language": "mr",
    "formats": ["text", "audio"]
  },
  "conversation_id": "conv_01J..."
}
```

Accepted response:

```json
{
  "job_id": "job_01J...",
  "status": "queued",
  "status_url": "/v1/ai-jobs/job_01J...",
  "created_at": "2026-12-04T12:00:00Z"
}
```

Later status response:

```json
{
  "job_id": "job_01J...",
  "status": "succeeded",
  "created_at": "2026-12-04T12:00:00Z",
  "started_at": "2026-12-04T12:00:02Z",
  "completed_at": "2026-12-04T12:00:21Z",
  "result": {
    "text": "...",
    "audio_media_id": "media_01K..."
  }
}
```

The response uses an opaque media ID instead of exposing the object's internal storage path. A separate authorized endpoint can issue a time-limited download URL.

---

## 12. Browser API versus internal inference API

These are two different trust and compatibility boundaries.

### 12.1 Public application API

The public API is designed for the customer-facing product. It should use business concepts:

- Users.
- Tenants.
- Conversations.
- Messages.
- Media.
- AI jobs.
- Usage and quotas.

It should not expose raw inference runtime configuration.

### 12.2 Internal inference API

The internal API is designed for controlled communication between the Rust application/worker and model-serving processes.

Illustrative internal capability routes:

```text
POST /internal/v1/text/generations
POST /internal/v1/vision/analyses
POST /internal/v1/audio/transcriptions
POST /internal/v1/audio/syntheses
GET  /internal/v1/health
```

A service could instead use a generic task schema. The important point is to keep the public business contract distinct from internal runtime details.

### 12.3 Adapter mapping

```mermaid
flowchart TB
    BROWSER[Browser]
    PUBLIC[Rust public API]
    ORCH[Business orchestrator]
    subgraph ADAPTERS[Internal capability adapters]
        TEXT[Text generation adapter]
        VISION[Vision adapter]
        ASR[Speech recognition adapter]
        TTS[Speech synthesis adapter]
    end
    subgraph RUNTIMES[Inference runtime processes]
        LLAMA[llama.cpp server]
        CT2[CTranslate2 / Faster-Whisper]
        TORCH[PyTorch TTS process]
    end
    BROWSER --> PUBLIC --> ORCH
    ORCH --> TEXT --> LLAMA
    ORCH --> VISION --> LLAMA
    ORCH --> ASR --> CT2
    ORCH --> TTS --> TORCH
```

The same llama.cpp runtime could serve text and multimodal vision processes, but those capabilities may use separate processes/model instances for memory and concurrency isolation. The adapter hides those details from the business layer.

### 12.4 Internal API request example

```http
POST /internal/v1/audio/transcriptions HTTP/1.1
Host: ai-private.internal
Authorization: Bearer <short-lived-service-token>
Content-Type: application/json

{
  "job_id": "job_01J...",
  "input_object": {
    "bucket": "business-ai-media",
    "object_key": "tenant-opaque/media_01J/input.wav"
  },
  "language_hints": ["hi", "mr", "en"]
}
```

The inference service should validate the caller and the input reference. If it needs object access, grant its workload identity the smallest necessary permission. Do not expose broad storage credentials to the process.

The internal API response should return a predictable result schema or a controlled error. It should include timing and model/runtime identifiers in internal telemetry, not necessarily in the public customer response.

---

## 13. Direct uploads: how the browser sends audio and images

Large binary files should generally not be embedded as Base64 inside a JSON request. Base64 increases payload size and makes the application API carry media transfer work that object storage is designed to handle.

Recommended upload flow:

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Rust API
    participant D as PostgreSQL
    participant S as Cloud Storage
    B->>A: POST /v1/media/uploads (file metadata)
    A->>A: Authenticate user and check tenant quota
    A->>D: Create pending media record
    A->>S: Sign a narrowly scoped upload request
    A-->>B: media_id + signed upload URL + required headers
    B->>S: PUT file directly to object storage
    S-->>B: Upload success
    B->>A: POST /v1/ai-jobs with media_id
    A->>D: Verify ownership and mark media available
    A-->>B: 202 Accepted + job_id
```

Important controls:

- Limit permitted file sizes.
- Restrict accepted media types.
- Verify actual file content server-side; do not trust the browser's filename or MIME type alone.
- Use opaque object keys.
- Scope signed URLs to one object and one operation.
- Set short expirations.
- Verify that the submitted `media_id` belongs to the authenticated tenant.
- Define retention/deletion rules.
- Consider malware scanning or content inspection appropriate to your threat model.
- Do not put signed URL query strings in logs.

Cloud Storage signed URL reference: [Signed URLs](https://docs.cloud.google.com/storage/docs/access-control/signed-urls).

---

## 14. Synchronous versus asynchronous API design

### 14.1 Synchronous request

The client sends a request and keeps the request open until the server returns the final result.

Appropriate when:

- The work is short and predictable.
- All client, proxy and server timeouts are aligned.
- A response can be returned without a long wait.
- Retry and cancellation behaviour is understood.

Example: read conversation metadata or run a small, bounded text operation that has been benchmarked.

### 14.2 Asynchronous job

The client submits work and receives a job identifier. Processing continues independently of the original HTTP connection.

Appropriate when:

- Audio duration varies.
- Image inference can be slow.
- The workflow includes ASR → LLM → TTS.
- Queueing may be required.
- The client can tolerate polling or an event notification.
- The service needs durable retry and recovery behaviour.

### 14.3 Polling, Server-Sent Events and WebSockets

**Polling:** Browser calls `GET /v1/ai-jobs/{id}` periodically. Simple and robust, but creates repeated requests.

**Server-Sent Events (SSE):** Server streams one-way updates to the browser over an HTTP connection. Useful for progress/status events when browser-to-server messages are not needed on that connection.

**WebSocket:** Persistent bidirectional communication. Useful for interactive/live communication, but adds connection lifecycle and scaling considerations.

For the initial record-and-submit voice workflow, asynchronous jobs plus polling or SSE are simpler than a full live WebSocket/real-time audio design. Real-time voice can be a later architecture increment.

### 14.4 Why not just increase the HTTP timeout?

A 30-second product target does not mean the browser should hold every request open for 30 seconds. A long synchronous operation ties up a request lifecycle and becomes harder to recover when the client disconnects.

Cloud Run documents a default request timeout of five minutes and a configurable maximum of 60 minutes, but the network connection can be closed at timeout while the container may continue processing. Therefore, increasing the timeout alone does not provide safe job execution or cancellation. See [Cloud Run request timeouts](https://docs.cloud.google.com/run/docs/configuring/request-timeout).

---

## 15. Idempotency, retries and duplicate work

### 15.1 Why this matters

Imagine the browser submits a voice job. Rust creates the job and queues it. The response is lost before the browser receives the job ID. The browser retries. Without deduplication, two jobs may be created and the CPU inference server may process the same audio twice.

### 15.2 Idempotency key

For a create/submit API, accept an `Idempotency-Key` generated by the client or SDK. Store it together with the authenticated tenant/user and operation. Enforce a unique constraint over the relevant scope.

On a repeated request with the same key:

- If the original operation completed, return the original result/reference.
- If it is still processing, return the same job reference.
- If the payload differs, reject the reuse of the key.

The server must define the retention period for idempotency records.

### 15.3 Retry rules

- Retry transient network errors only when the operation is safe to repeat or protected by idempotency.
- Use exponential backoff and jitter.
- Do not retry invalid input, permission failures or unsupported media.
- Respect `Retry-After` where supplied.
- Place an upper bound on attempts and total elapsed time.
- Avoid retry storms when an inference server is overloaded.

HTTP's idempotency rules are defined in [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html). Pub/Sub subscribers must also tolerate redelivery unless the chosen semantics and configuration provide stronger guarantees; see [Pub/Sub duplicate delivery guidance](https://docs.cloud.google.com/pubsub/docs/pull-troubleshooting).

---

## 16. Database and object-storage API boundaries

PostgreSQL is not typically called through a REST endpoint from the Rust backend. The Rust service uses a PostgreSQL driver and the PostgreSQL wire protocol to execute SQL.

Object storage exposes its own API. Rust may call it to create signed URLs or manage object metadata. The browser can then upload/download directly using those temporary authorizations.

### 16.1 PostgreSQL ownership

PostgreSQL owns structured, transactional state:

- Tenant and user metadata.
- Conversations and messages.
- AI job states.
- Media metadata and ownership.
- Usage records.
- Retrieval metadata and embeddings.

### 16.2 pgvector ownership

pgvector stores vector embeddings in PostgreSQL and supports similarity search. It is an extension, not another network service. Keep vector records linked to tenant and source metadata so retrieval can enforce authorization filters.

### 16.3 Object storage ownership

Object storage owns file bytes. PostgreSQL owns the business metadata and ownership mapping.

This split avoids treating a large file as a database row while retaining a transactional record of who uploaded it, when, and whether it is eligible for processing.

---

## 17. Observability across API and inference boundaries

Every request should be traceable across the system.

Use a correlation chain:

- `request_id`: one inbound API request.
- `job_id`: one asynchronous AI job.
- `trace_id`: distributed trace across services.
- `tenant_id`: internal tenant correlation field, subject to privacy/logging policy.

Example trace:

```mermaid
flowchart LR
    R[HTTP request] --> V[Validation/auth]
    V --> U[Upload lookup]
    U --> Q[Queue wait]
    Q --> A[ASR span]
    A --> L[LLM span]
    L --> T[TTS span]
    T --> P[Persist result]
    P --> D[Deliver response]
```

Measure each stage separately:

| Signal | What it tells you |
|---|---|
| API P50/P95/P99 latency | Customer-facing response performance |
| Queue wait time | Whether AI capacity is saturated |
| ASR real-time factor | How quickly audio is transcribed relative to its duration |
| LLM time to first token | How quickly text generation begins |
| LLM tokens per second | Text generation throughput |
| Vision duration | Image-processing cost |
| TTS real-time factor | Speech-generation throughput |
| CPU and RAM per process | Resource bottlenecks |
| Database connections | Risk of exhausting Cloud SQL connections |
| 4xx/5xx by route | Client errors versus service failures |
| Job retry count | Reliability and failure patterns |

Do not log access tokens, signed URLs, passwords, raw audio, private images or unrestricted prompt content. Use redaction and retention controls.

---

# Part III — Applying the Principles to the Business AI Platform

## 18. Complete logical architecture

```mermaid
flowchart TB
    CUSTOMER[Customer browser]
    DNS[Domain / DNS]
    EDGE[HTTPS load balancer / CDN]
    FRONT[Static HTML / CSS / JS]

    subgraph APPPLANE[Application plane — horizontally scalable]
        API[Cloud Run: Rust / Axum]
        AUTH[Authentication / authorization / tenant context]
        ORCH[Business API and orchestration]
        WORKER[Worker / job dispatcher]
    end

    subgraph DATAPLANE[Data plane — managed services]
        DB[(Cloud SQL PostgreSQL)]
        VECTOR[pgvector extension]
        MEDIA[(Cloud Storage)]
        QUEUE[(Cloud Tasks or Pub/Sub)]
    end

    subgraph AIPLANE[AI plane — fixed CPU VM initially]
        AIAPI[Private inference gateway]
        LLAMA[llama.cpp: Qwen text / vision]
        ASR[CTranslate2: Faster-Whisper]
        TTS[PyTorch: Indic TTS]
    end

    OBS[OpenTelemetry / SigNoz / Cloud Monitoring]

    CUSTOMER --> DNS --> EDGE
    EDGE --> FRONT
    FRONT -->|HTTPS JSON API| API
    API --> AUTH --> ORCH
    ORCH --> DB
    DB --- VECTOR
    FRONT -->|short-lived signed upload URL| MEDIA
    ORCH --> MEDIA
    ORCH --> QUEUE
    QUEUE --> WORKER
    WORKER -->|private VPC path + service authentication| AIAPI
    AIAPI --> LLAMA
    AIAPI --> ASR
    AIAPI --> TTS
    WORKER --> DB
    WORKER --> MEDIA
    API -. traces .-> OBS
    WORKER -. traces .-> OBS
    AIAPI -. metrics .-> OBS
    DB -. metrics .-> OBS
```

## 19. Example end-to-end workflows

### 19.1 Customer types a question

1. Browser sends HTTPS request to Rust.
2. Rust authenticates the user and resolves trusted tenant context.
3. Rust validates language, input length and customer quota.
4. Rust either performs a short synchronous operation or creates an AI job.
5. The worker calls the text inference adapter over the private network.
6. The inference process executes Qwen and returns generated text.
7. Rust stores the message/result metadata.
8. Browser receives text or a job result.

### 19.2 Customer submits audio and wants Marathi speech output

1. Browser asks Rust for upload authorization.
2. Rust checks identity, tenant quota and permitted file limits.
3. Browser uploads audio directly to object storage using a short-lived signed URL.
4. Browser submits the media ID and requested output language/format.
5. Rust creates a durable job and submits a queue message.
6. Worker obtains the job and marks it running.
7. Faster-Whisper/CTranslate2 transcribes the audio.
8. The application passes transcription and relevant context to Qwen.
9. The text answer is passed to the TTS adapter.
10. Indic-TTS produces speech; the worker stores the audio object.
11. Worker persists the completed job and result references.
12. Browser receives the text and an authorized audio playback reference.

### 19.3 Customer submits an image and asks for a Hindi explanation

1. Browser uploads the image directly to object storage.
2. Browser submits a job referencing the media ID and question.
3. Rust verifies tenant ownership and image metadata.
4. Worker sends image input to the vision inference adapter.
5. Model returns visual understanding.
6. The application prepares a Hindi explanation, optionally using the text model for language/style.
7. If voice is requested, the TTS service generates Hindi speech.
8. Results and media references are saved, then returned to the browser.

---

## 20. Failure modes and expected behaviour

| Failure | Correct behaviour |
|---|---|
| Browser disconnects after job creation | Job continues if policy allows; customer can query by job ID |
| API instance restarts | Durable job and conversation state remain outside instance memory |
| AI VM unavailable | Jobs remain queued or fail in a controlled way; do not retry forever |
| Model process crashes | Health check detects failure; worker stops dispatching to that model until healthy |
| Duplicate queue delivery | Worker uses job state/claim/idempotency to avoid duplicate execution |
| PostgreSQL unavailable | Do not acknowledge a job as durably completed when state cannot be committed |
| Object upload incomplete | Media remains pending/incomplete and cannot be processed as valid input |
| Signed URL expires | Customer requests a new upload/download authorization after ownership validation |
| Queue grows beyond safe limit | Apply admission control, per-tenant limits and controlled rejection |
| TTS fails after LLM succeeds | Persist partial stage state if useful; retry only the TTS stage when safe |

A single AI VM is a single point of failure during the initial phase. This may be an acceptable pilot trade-off, but it must be explicit. Keep model artifacts and configuration backed up, automate VM recreation, and define recovery objectives before making availability promises.

---

## 21. Architecture decisions for the initial phase

| Area | Initial decision | Why |
|---|---|---|
| Frontend | Static HTML/CSS/JS behind CDN | No frontend VM to maintain |
| Public backend | Rust/Axum on Cloud Run | Stateless API; managed horizontal scaling |
| Database | Cloud SQL PostgreSQL | Managed relational data service |
| Vector search | pgvector extension | Avoid a separate vector database initially |
| Media | Cloud Storage | Managed object storage and signed URLs |
| AI compute | One private Compute Engine CPU VM | Fixed inference capacity and simpler operations |
| AI runtimes | llama.cpp, CTranslate2, supported TTS runtime | Match runtime to model architecture |
| Queue | Choose Cloud Tasks or Pub/Sub based on dispatch/event semantics | Avoid operating unnecessary queue infrastructure |
| Networking | VPC path from Cloud Run to private AI VM | No public inference endpoint |
| Security | Workload identity, least-privilege IAM, service auth, tenant authorization | Separate user and workload identity |
| Observability | OpenTelemetry plus SigNoz/Cloud Monitoring | End-to-end diagnostics |
| Provisioning | OpenTofu modules | Reproducible independent infrastructure lifecycles |

### What not to introduce prematurely

For five concurrent users, do not automatically introduce:

- Kubernetes solely to run a few services.
- Multiple AI VMs without a demonstrated capacity or availability need.
- A separate vector database when pgvector is sufficient.
- A distributed cache without a cache use case.
- Multiple queues for the same workflow.
- Microservices for every small backend function.
- GPU infrastructure before CPU measurements justify it.

A modular monolith in Rust plus separate inference processes is a reasonable starting point. Separate deployment boundaries should exist where operational characteristics differ; that does not require splitting every domain into a microservice.

---

## 22. Engineering checklist before implementation

### API design
- [ ] Public endpoints and internal inference endpoints are distinct.
- [ ] OpenAPI contract is documented and version-controlled.
- [ ] Request and response schemas are defined.
- [ ] Authentication and authorization are specified.
- [ ] Tenant identity is derived from trusted authentication context.
- [ ] Error codes and safe error bodies are consistent.
- [ ] Idempotency is defined for job submission.
- [ ] Uploads use bounded, validated, short-lived authorization.
- [ ] Long-running work uses a job resource and status endpoint.

### Scaling and processing
- [ ] API maximum instance count is configured.
- [ ] Database connection pools are bounded across all instances.
- [ ] AI per-model concurrency limits are defined.
- [ ] Queue capacity/dispatch policy is defined.
- [ ] Queue age and wait time are monitored.
- [ ] Deadlines and cancellation semantics are defined.
- [ ] Retry behaviour is bounded and idempotent.

### Network and security
- [ ] AI VM has no public IP unless explicitly justified.
- [ ] Only required VPC sources/ports can reach inference services.
- [ ] Application-to-AI requests are authenticated as service calls.
- [ ] Cloud SQL network access is restricted.
- [ ] IAM service identities use least privilege.
- [ ] Secrets are not embedded in containers or source control.
- [ ] Signed URLs are short-lived and narrowly scoped.
- [ ] Customer data and media retention rules are defined.

### Reliability and observability
- [ ] Request ID, job ID and trace ID are correlated.
- [ ] Per-stage latency is measured.
- [ ] Model process health checks exist.
- [ ] Database backups and restore tests are planned.
- [ ] AI VM recovery procedure is documented.
- [ ] P95/P99 targets are agreed and load-tested.
- [ ] Failure scenarios have explicit behaviour.

---

## 23. Learning sequence

Study the subjects in this order:

1. **HTTP fundamentals:** request, response, methods, headers, body, status codes, content types, TLS.
2. **API design:** resources, endpoint naming, JSON schemas, versioning, OpenAPI, error contracts.
3. **Authentication and authorization:** sessions, OAuth 2.0/OIDC, JWT validation, service identity, RBAC, tenant isolation.
4. **Rust backend internals:** Axum routes, handlers, extractors, middleware, async I/O, connection pools, error conversion.
5. **Distributed-system behaviour:** timeouts, retries, idempotency, queues, duplicate delivery, backpressure.
6. **Cloud networking:** VPC, subnet, routes, firewall, Direct VPC egress, private service connectivity, DNS.
7. **Data engineering basics:** PostgreSQL transactions, indexes, migrations, connection budgets, pgvector, object storage.
8. **Inference serving:** runtime adapters, model loading, quantization, CPU thread management, concurrency and memory profiling.
9. **Observability:** metrics, logs, traces, SLOs, P95/P99 and correlation IDs.
10. **Reliability:** failure domains, SPOFs, backups, RTO/RPO, disaster recovery and load testing.

---

## 24. Primary references

Use official standards and vendor documentation as the source of truth. Cloud products evolve, so verify the current regional feature support, quotas, pricing and limits before provisioning.

### HTTP and API design

- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [Google Cloud API Design Guide](https://docs.cloud.google.com/apis/design)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)

### Cloud Run and networking

- [Cloud Run concurrency](https://docs.cloud.google.com/run/docs/about-concurrency)
- [Cloud Run request timeout](https://docs.cloud.google.com/run/docs/configuring/request-timeout)
- [Cloud Run Direct VPC egress](https://docs.cloud.google.com/run/docs/configuring/vpc-direct-vpc)
- [Compare Direct VPC egress and VPC connectors](https://docs.cloud.google.com/run/docs/configuring/connecting-vpc)
- [Cloud Run networking best practices](https://docs.cloud.google.com/run/docs/configuring/networking-best-practices)

### Storage, database and queues

- [Cloud Storage signed URLs](https://docs.cloud.google.com/storage/docs/access-control/signed-urls)
- [Cloud SQL PostgreSQL connection management](https://docs.cloud.google.com/sql/docs/postgres/manage-connections)
- [Cloud SQL Auth Proxy](https://docs.cloud.google.com/sql/docs/postgres/connect-auth-proxy)
- [Pub/Sub architecture](https://docs.cloud.google.com/pubsub/architecture)
- [Pub/Sub message basics and acknowledgements](https://docs.cloud.google.com/pubsub/docs/pubsub-basics)
- [Pub/Sub duplicate delivery troubleshooting](https://docs.cloud.google.com/pubsub/docs/pull-troubleshooting)
- [Cloud Tasks queue limits and retries](https://docs.cloud.google.com/tasks/docs/configuring-queues)

### Application and data components

- [Axum](https://docs.rs/axum/latest/axum/)
- [PostgreSQL documentation](https://www.postgresql.org/docs/)
- [pgvector](https://github.com/pgvector/pgvector)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [OpenTofu documentation](https://opentofu.org/docs/)

---

# Final architectural rule

**Scale the application according to incoming customer/API workload. Scale the database according to query, storage and connection demand. Scale inference according to measured model throughput, latency, queue age and CPU/RAM consumption.**

The Rust API is the policy and orchestration boundary. The inference API is the model-execution boundary. PostgreSQL is the durable structured-data boundary. Object storage is the binary-media boundary. The private VPC path is the network boundary. Queue admission control is the capacity boundary.

When those boundaries are explicit, you can replace models, inference runtimes, cloud compute sizes or even cloud providers without redesigning the entire business application.

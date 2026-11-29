# NotifiService

A Node.js notification service that accepts email notification requests over HTTP, persists them in MongoDB, and sends pending notifications through Gmail using a scheduled background task.

The API and scheduler run in the same process. MongoDB provides persistent storage for notification records; a cron job polls those records every two minutes and sends their plain-text content with Nodemailer.

> Creating a notification confirms that the record was saved. It does not confirm that an email was sent. The current implementation has no authentication, atomic job claiming, or delivery deduplication; review [operational limitations](#operational-limitations) before exposing it or running multiple instances.

## Contents

- [Capabilities](#capabilities)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Architecture](#architecture)
- [Notification lifecycle](#notification-lifecycle)
- [Local setup](#local-setup)
- [Configuration](#configuration)
- [API reference](#api-reference)
- [Data model](#data-model)
- [Scheduler and email delivery](#scheduler-and-email-delivery)
- [Development and verification](#development-and-verification)
- [Deployment and operations](#deployment-and-operations)
- [Operational limitations](#operational-limitations)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)
- [Documentation scope](#documentation-scope)

## Capabilities

- Create notification tickets containing a subject, plain-text content, and one or more recipient addresses.
- Retrieve all notifications, ordered by creation time from newest to oldest.
- Retrieve or delete a notification by MongoDB document ID.
- Manually update a notification's status.
- Poll `PENDING` records every two minutes and send email through Gmail.
- Record `SUCCESS` after the email transport resolves and the database update succeeds.
- Store creation and update timestamps automatically.

There is no frontend. This repository implements an HTTP API and its background mailer. SMS, push notifications, HTML templates, attachments, webhooks, and per-notification scheduled delivery are not implemented.

## Technology stack

The versions below are resolved in the committed `package-lock.json` at the documented revision. `package.json` uses caret ranges; use `npm ci` to install the locked dependency tree.

| Component | Locked version | Responsibility |
| --- | --- | --- |
| Node.js | No project version pin | CommonJS application runtime |
| Express | `5.3.0` | HTTP server and routing |
| body-parser | `2.4.0` | JSON and URL-encoded request parsing |
| Mongoose | `9.12.3` | MongoDB connection, schema, and persistence |
| node-cron | `4.6.0` | Recurring background email task |
| Nodemailer | `10.6.1` | Gmail email transport |
| dotenv | `18.0.10` | Load local `.env` configuration |
| nodemon | `3.1.14` | Restart the development process after file changes |

MongoDB is an external dependency. The repository contains no database server, message broker, or separate worker application.

Use Node.js **22 or later** for the setup below. The locked Mongoose/MongoDB driver packages require at least `20.19.0`, while some transitive dependencies accept Node.js `20` or `>=22`, excluding `21`. These constraints come from the lockfile; the project itself has no `engines` field, `.nvmrc`, or equivalent runtime pin.

## Repository structure

```text
NotifiService/
├── controllers/
│   └── ticket.controller.js      # HTTP handlers, response bodies, status codes
├── crons/
│   └── cron.js                   # Poll PENDING tickets and send email
├── middlewares/
│   └── ticket.middlewares.js     # Basic create-request validation
├── models/
│   └── ticketNotification.js     # Mongoose TicketNotification schema
├── routes/
│   └── ticket.routes.js          # Five notification routes
├── services/
│   ├── email.service.js          # Gmail Nodemailer transporter
│   └── notification.service.js   # Notification persistence operations
├── utils/
│   ├── constants.js             # HTTP status constants
│   └── responsebody.js          # Shared success/error response objects
├── .gitignore                   # Ignores .env and root node_modules
├── index.js                     # Express startup, DB connection, scheduler startup
├── package-lock.json            # Locked dependency tree
├── package.json                 # Dependencies and npm scripts
└── README.md
```

Create `.env` locally; it is ignored by Git and is not included in the repository. There is no committed `.env.example`, automated test suite, CI workflow, Dockerfile, Compose configuration, or standalone license file at the documented revision.

## Architecture

### Components and boundaries

```mermaid
flowchart LR
    Client[API client]
    DB[(MongoDB)]
    Gmail[Gmail SMTP]
    Recipients[Recipient mail systems]

    subgraph Process[One Node.js process]
        Parser[Express and body-parser]
        Routes[Notification routes]
        Validation[Create-request middleware]
        Controller[Ticket controller]
        Service[Notification service]
        Model[Mongoose TicketNotification model]
        Cron[Cron job every two minutes]
        Mail[Email service and Nodemailer]

        Parser --> Routes
        Routes -->|POST| Validation
        Validation --> Controller
        Routes -->|GET, PUT, DELETE| Controller
        Controller --> Service
        Service --> Model
        Cron -->|Find pending and save success| Model
        Cron --> Mail
    end

    Client --> Parser
    Model <--> DB
    Mail --> Gmail
    Gmail --> Recipients
```

The request path follows a route/controller/service/model separation. The scheduler accesses the model directly; it does not call the notification service or the HTTP API.

| Module | Responsibility | Important behavior |
| --- | --- | --- |
| [`index.js`](index.js) | Configure the app and start dependencies | Opens the HTTP listener before connecting to MongoDB; starts the scheduler after the connection succeeds |
| [`routes/ticket.routes.js`](routes/ticket.routes.js) | Register API routes | Uses the `/notiservice/api/v1/notifications` prefix; only POST has the custom request-validation middleware |
| [`middlewares/ticket.middlewares.js`](middlewares/ticket.middlewares.js) | Reject incomplete create requests | Checks truthy subject/content and a nonempty recipient array; does not validate email address syntax |
| [`controllers/ticket.controller.js`](controllers/ticket.controller.js) | Translate requests and errors to HTTP responses | Delegates persistence to the notification service |
| [`services/notification.service.js`](services/notification.service.js) | Create, list, find, update, and delete records | Converts create-time Mongoose validation failures into `422`; throws `404` for absent records |
| [`models/ticketNotification.js`](models/ticketNotification.js) | Define persisted fields | Supplies the default `PENDING` status and timestamps |
| [`crons/cron.js`](crons/cron.js) | Execute pending deliveries | Loads all pending records and processes them sequentially within each invocation |
| [`services/email.service.js`](services/email.service.js) | Configure and call the email transport | Uses `service: 'Gmail'` and credentials from environment variables |

### Startup sequence

1. Load application modules. The email service loads `.env` and creates its transporter during module initialization.
2. Create the Express application and load `.env` again in `index.js`.
3. Register JSON and URL-encoded parsers and the notification routes.
4. Open the HTTP listener on `PORT`, falling back to `3001`.
5. Inside the listener callback, connect Mongoose using `DB_URL`.
6. After a successful connection, register the mailer cron job.

If the initial MongoDB connection fails, the error is logged, the HTTP listener remains open, and the scheduler is not started. There is no application-level startup retry or readiness endpoint. Database operations issued before connection may wait in Mongoose's buffering layer and eventually fail.

### Create-and-send sequence

```mermaid
sequenceDiagram
    participant C as API client
    participant A as Express API
    participant D as MongoDB
    participant W as In-process cron
    participant S as Gmail transport

    C->>A: POST subject, content, recepientEmails
    A->>A: Validate request
    A->>D: Create ticket with default PENDING status
    D-->>A: Saved ticket
    A-->>C: 201 Created and ticket ID
    Note over W: Next scheduled two-minute boundary
    W->>D: Find all PENDING tickets
    D-->>W: Pending tickets
    loop Each ticket, sequentially
        W->>S: sendMail with text content
        alt Transport resolves
            S-->>W: Transport result
            W->>D: Reload ticket and save SUCCESS
        else Transport rejects
            S-->>W: Error
            W->>W: Log error and leave status unchanged
        end
    end
```

## Notification lifecycle

| Status | Meaning in this implementation | Selected by the mailer? |
| --- | --- | --- |
| `PENDING` | Waiting for a send attempt, or left pending after an unsuccessful attempt | Yes |
| `SUCCESS` | The transport resolved and the subsequent status save succeeded, or a client manually assigned this status | No |
| `FAILED` | A status that can be supplied by a client; the mailer does not automatically assign it | No |

For a normal ticket created without an explicit status:

```text
Create request → PENDING → transport resolves + status save succeeds → SUCCESS
                    │
                    └── transport error → remains PENDING → retried on a later run
```

A client can set a ticket to `FAILED` to exclude it from future polling, or reset it to `PENDING` to make it eligible again. Resetting a previously sent ticket can send the email again.

`SUCCESS` is an application status, not proof of inbox delivery. The mailer does not inspect per-recipient acceptance/rejection, receive delivery receipts, or process bounces. It also supports manual status assignment, so the status alone is not an immutable delivery audit.

## Local setup

### Prerequisites

- Git.
- Node.js meeting the dependency requirement above, with npm.
- A running MongoDB instance reachable from the application.
- For actual delivery, a Gmail or compatible Google account allowed to authenticate using an app password.
- Network access from the application to MongoDB and the configured Gmail transport.

### 1. Clone and install

```bash
git clone https://github.com/Manishthakur99/NotifiService.git
cd NotifiService
npm ci
```

Run the remaining application commands from this repository directory. `dotenv` reads `.env` from the working directory by default.

### 2. Provide MongoDB

Start your existing local MongoDB service or obtain a connection URI for a hosted MongoDB deployment. The local example in this README assumes MongoDB is available at `127.0.0.1:27017`.

If you already have the `mongod` binary and want a dedicated local instance, create a data directory outside the repository and start it in a separate terminal:

```bash
mkdir -p /tmp/notifiservice-mongodb
mongod --dbpath /tmp/notifiservice-mongodb --bind_ip 127.0.0.1 --port 27017
```

This example stores local development data in a temporary directory. Use a durable location for data you need to retain. If another MongoDB instance already uses port `27017`, use that instance or choose another port and update `DB_URL` accordingly.

There is no seed script or migration command. Mongoose uses the schema when creating records; a successful write creates the necessary database/collection if they do not already exist and the database user has permission.

### 3. Configure the environment

Create a `.env` file in the repository root:

```dotenv
PORT=3001
DB_URL=mongodb://127.0.0.1:27017/noti_db
EMAIL=your-account@gmail.com
EMAIL_PASS=replace-with-your-google-app-password
```

Replace the email placeholders before testing real delivery. Do not commit credentials.

For accounts that allow app passwords, enable 2-Step Verification and generate a dedicated app password. Availability depends on account policy and security settings; see [Google's app-password instructions](https://support.google.com/accounts/answer/185833). The repository does not implement OAuth authentication.

### 4. Start the service

```bash
npm start
```

`npm start` runs `nodemon index.js`. Expected startup messages after a successful database connection are:

```text
Notification Server Started on port 3001
Connected to MongoDB
Cron job started for processing pending notifications
```

The first line confirms only that the HTTP listener opened. Wait for the database and scheduler messages before relying on the service.

To run without the development file watcher:

```bash
node index.js
```

### 5. Create and inspect a notification

Use a recipient address you control in place of the example address:

```bash
curl -i -X POST http://localhost:3001/notiservice/api/v1/notifications \
  -H 'Content-Type: application/json' \
  -d '{
    "subject": "Welcome to NotifiService",
    "content": "Your first notification is ready to be sent.",
    "recepientEmails": ["recipient@example.com"]
  }'
```

Then list records:

```bash
curl -i http://localhost:3001/notiservice/api/v1/notifications
```

The new ticket starts as `PENDING` when no status is provided. After a scheduled send succeeds and its status is saved, it becomes `SUCCESS`. Failed transport attempts leave it `PENDING`; inspect application logs for the error.

## Configuration

| Variable | Required for | Default | Notes |
| --- | --- | --- | --- |
| `PORT` | Optional HTTP configuration | `3001` | Used by `app.listen()` |
| `DB_URL` | Database connection and scheduler startup | None | Full MongoDB URI, including the desired database name |
| `EMAIL` | Gmail authentication for sending | None | Account username passed to Nodemailer |
| `EMAIL_PASS` | Gmail authentication for sending | None | Password credential passed to Nodemailer; use an app password where supported |

The code does not validate these variables at startup. Missing or invalid email credentials can remain unnoticed until the first delivery attempt.

`DB_NAME` appears in the previous README but is **not read by the implementation**. Put the database name in `DB_URL`; setting `DB_NAME` does not select a database.

These settings are hard-coded and currently require source changes:

| Setting | Current value | Source |
| --- | --- | --- |
| API base path | `/notiservice/api/v1/notifications` | `routes/ticket.routes.js` |
| Polling schedule | `*/2 * * * *` | `crons/cron.js` |
| Email transport service | `Gmail` | `services/email.service.js` |
| Outgoing `from` field | `mba@support.com` | `crons/cron.js` |
| Email body format | Plain text via `text` | `crons/cron.js` |

`EMAIL` configures authentication; it does not replace the hard-coded `from` value. Before real use, align the sender in `crons/cron.js` with an address permitted by your email account/provider. SMTP host, port, sender, cron schedule, and batch size have no environment-variable controls in the current implementation.

## API reference

### Base URL and conventions

```text
http://localhost:3001/notiservice/api/v1/notifications
```

- Send JSON with `Content-Type: application/json`.
- Use the exact property name **`recepientEmails`**. This spelling is part of both the API and the persisted schema.
- Use a ticket's MongoDB `_id` as `:id`.
- No authentication or authorization is enforced by these routes.
- The API provides no pagination, filtering, search, or caller-defined sorting.

| Method | Path relative to base URL | Purpose | Success status |
| --- | --- | --- | --- |
| `POST` | `/` | Create a notification ticket | `201` |
| `GET` | `/` | Retrieve all tickets, newest first | `200` |
| `GET` | `/:id` | Retrieve one ticket | `200` |
| `PUT` | `/:id` | Update the ticket's status | `200` |
| `DELETE` | `/:id` | Permanently delete the ticket record | `200` |

### Response format

Successful controller responses use:

```json
{
  "data": null,
  "message": "Operation-specific message"
}
```

`data` contains a document for create/get/update, an array for list, and `null` for delete. Handled errors use an `err` property:

```json
{
  "err": "Notification not found"
}
```

Create-time schema validation errors use an object keyed by field name. Other internal errors are passed directly into `err`, so their serialized shape is not a stable public contract. Errors produced by Express/body-parser, including malformed JSON, are not normalized by a custom global error handler.

### Create a notification

```http
POST /notiservice/api/v1/notifications
Content-Type: application/json
```

| Field | Required | Expected type | Behavior |
| --- | --- | --- | --- |
| `subject` | Yes | String | Email subject; middleware checks truthiness, Mongoose handles schema casting/validation |
| `content` | Yes | String | Plain-text email body |
| `recepientEmails` | Yes | Array of strings | Must be a nonempty array at the HTTP middleware layer; addresses are not checked for valid email syntax |
| `status` | No | String | Defaults to `PENDING`; creation validates `SUCCESS`, `FAILED`, or `PENDING` |

The controller forwards the request body directly to the model through the service. A caller can explicitly create a ticket with `SUCCESS` or `FAILED`, which excludes it from the mailer's pending query. Omit `status` for normal queued delivery.

Example response, with illustrative ID and timestamps:

```json
{
  "data": {
    "subject": "Welcome to NotifiService",
    "content": "Your first notification is ready to be sent.",
    "recepientEmails": ["recipient@example.com"],
    "status": "PENDING",
    "_id": "507f1f77bcf86cd799439011",
    "createdAt": "2026-11-29T08:00:00.000Z",
    "updatedAt": "2026-11-29T08:00:00.000Z",
    "__v": 0
  },
  "message": "Successfully created a notification ticket"
}
```

Basic middleware checks return `400`, in this order:

| Condition | Exact `err` value |
| --- | --- |
| Falsy/missing `subject` | `No subject given for the email` |
| Falsy/missing `content` | `No content given for the email` |
| Missing, non-array, or empty `recepientEmails` | `No recepitent emails given` |

The last message preserves the spelling returned by the implementation. Whitespace-only strings and invalid email syntax are not rejected by these checks.

An invalid status on creation returns `422`:

```json
{
  "err": {
    "status": "invalid ticket status"
  }
}
```

### List notifications

```bash
curl -i http://localhost:3001/notiservice/api/v1/notifications
```

Returns `200` with an array in `data` and the message `Notifications fetched successfully`. An empty database returns `data: []`.

The service executes `find().sort({ createdAt: -1 })`. All records are returned in one response; query parameters do not implement pagination or filtering.

### Get a notification by ID

Replace the illustrative ID with one returned by a create/list request:

```bash
curl -i http://localhost:3001/notiservice/api/v1/notifications/507f1f77bcf86cd799439011
```

Returns `200` with the document and the message `Notification fetched successfully`. A valid ObjectId with no matching record returns `404`. A malformed ObjectId currently reaches Mongoose and is returned as `500`.

### Update a notification's status

```bash
curl -i -X PUT http://localhost:3001/notiservice/api/v1/notifications/507f1f77bcf86cd799439011 \
  -H 'Content-Type: application/json' \
  -d '{"status":"PENDING"}'
```

Returns `200` with the updated document and the message `Notification status updated successfully`.

- A missing or falsy `status` returns `400` with `{"err":"Status is required"}`.
- A valid ObjectId without a matching record returns `404`.
- The controller uses only the `status` property; this endpoint does not edit the subject, content, or recipients.
- Intended statuses are `SUCCESS`, `FAILED`, and `PENDING`.

**Current validation gap:** `findByIdAndUpdate()` is called without `runValidators: true`. A truthy arbitrary status string can therefore be stored despite the schema enum. This is a confirmed behavior, not a supported additional lifecycle state. Records with such values are excluded from pending polling. Mongoose documents this distinction in its [update-validation reference](https://mongoosejs.com/docs/validation.html#update-validators).

### Delete a notification

```bash
curl -i -X DELETE http://localhost:3001/notiservice/api/v1/notifications/507f1f77bcf86cd799439011
```

Successful response:

```json
{
  "data": null,
  "message": "Notification deleted successfully"
}
```

Deletion returns `200`, not `204`. A valid ObjectId without a matching record returns `404`. Deleting a record does not retract an email and does not reliably cancel a ticket already loaded by the scheduler.

### HTTP status summary

| Status | Current use |
| --- | --- |
| `200` | Successful list/get/update/delete |
| `201` | Notification document created |
| `400` | Basic create-request validation or missing/falsy update status |
| `404` | Well-formed document ID has no matching record |
| `422` | Mongoose validation failure during creation |
| `500` | Other controller errors, including malformed document IDs and database failures |

Some additional status codes exist in `utils/constants.js`, but there are no authentication routes or middleware that implement `401`/`403` behavior.

## Data model

Model: `TicketNotification`, defined in [`models/ticketNotification.js`](models/ticketNotification.js).

With Mongoose's default collection naming, this model uses the `ticketnotifications` collection in the database selected by `DB_URL`.

| Field | Schema type | Required/default | Purpose |
| --- | --- | --- | --- |
| `_id` | ObjectId | Automatically generated unless supplied | Record identifier |
| `subject` | String | Required | Email subject |
| `content` | String | Required | Plain-text body |
| `recepientEmails` | Array of String | Required in schema; nonempty enforced by POST middleware | Recipient list |
| `status` | String enum | Required; default `PENDING` | `SUCCESS`, `FAILED`, or `PENDING` |
| `createdAt` | Date | Automatic | Creation time |
| `updatedAt` | Date | Automatic | Last update time |
| `__v` | Number | Managed by Mongoose | Document version key |

The schema enables `{ timestamps: true }`. There are no application-defined indexes, unique constraints, expiration policies, or schema migrations. MongoDB provides its normal `_id` index.

The model does not record attempt counts, next-attempt times, send timestamps, provider message IDs, per-recipient results, failure reasons, or idempotency keys. Email content and recipient addresses are stored in the database as supplied/cast by the application; no application-level encryption or redaction is implemented.

## Scheduler and email delivery

### Schedule

[`crons/cron.js`](crons/cron.js) registers:

```javascript
cron.schedule('*/2 * * * *', async () => {
  // Fetch pending tickets, send email, and update status.
});
```

This is a wall-clock schedule on every even-numbered minute, rather than a separate two-minute timer for each notification. The application does not configure a timezone or trigger an immediate startup sweep.

A new pending ticket is eligible for a subsequent scheduler query. Actual send latency also depends on backlog, SMTP response time, database access, and whether the process is running.

### What each run does

1. Query all tickets whose status equals `PENDING`.
2. Iterate through the returned documents sequentially. There is no explicit pending-ticket sort or batch limit.
3. Construct one message per ticket with:
   - `from`: `mba@support.com`.
   - `to`: the complete `recepientEmails` array.
   - `subject`: the stored subject.
   - `text`: the stored content.
4. Await `sendMail()`.
5. If it resolves, log the transport result, reload the ticket by `_id`, set `status` to `SUCCESS`, and save it.
6. If sending or the subsequent reload/save fails, log the error and continue to the next ticket.

The initial pending-record query is outside the per-ticket `try/catch`. The application has no explicit handling or alerting around that query's rejection; any reporting by the scheduler library is not an application retry or recovery policy.

### Retry and recipient semantics

- Failed sends remain pending and can be retried on later runs without a maximum attempt count, delay escalation, or dead-letter state.
- One ticket produces one message addressed to the recipient array. The application does not construct separate messages or use BCC; do not assume recipient addresses are hidden from one another.
- A resolved transport call is treated as success without inspecting its `accepted` or `rejected` results. A partially accepted message can therefore result in ticket-level `SUCCESS`.
- Sending and saving the success status are separate operations. If sending succeeds but saving fails, a later run can send the same notification again.
- The job does not atomically claim records or mark an intermediate processing state. Overlapping runs or multiple application instances can select and send the same pending ticket.

These properties mean the implementation does not provide exactly-once delivery or a reliable per-recipient delivery guarantee.

## Development and verification

### Available commands

| Command | Actual behavior |
| --- | --- |
| `npm ci` | Install dependencies from the committed lockfile |
| `npm start` | Run `nodemon index.js` for development |
| `node index.js` | Run the service directly |
| `npm test` | Print `Error: no test specified` and exit with status `1` |

There is no build/transpile step, lint script, formatter configuration, automated test suite, or configured coverage target.

### Manual smoke check

Use a development database and controlled recipient addresses. A normal `PENDING` ticket can trigger real email delivery while the application is running.

1. Start MongoDB and the application; confirm all three startup messages.
2. POST a valid ticket and confirm `201`, an `_id`, timestamps, and default `PENDING`.
3. GET the collection and the returned ID; confirm `200` and the expected document.
4. Omit `subject`, omit `content`, and send an empty recipient array in separate create requests; confirm `400`.
5. Create with `status: "INVALID"`; confirm `422`.
6. With valid email credentials, allow a scheduler run and inspect both logs and the record status. Confirm recipient receipt separately from the API status.
7. PUT an existing ID with `{"status":"FAILED"}`, then reset to `PENDING` only if another send is intended.
8. DELETE the test ticket; confirm `200`, then `404` when fetching that ID.

For API-only checks, creating tickets with `status: "FAILED"` prevents their selection by this mailer. Do not use that setting when testing the default pending-delivery flow.

### Verification performed for this documentation

The locked dependencies installed successfully with `npm ci --ignore-scripts`. The API routes and database service were exercised against an isolated MongoDB **9.0.4** instance using Node.js **26.12.1**, including CRUD, default status, timestamps, required-field checks, invalid create status, malformed IDs, and the status-update validation gap.

The scheduler callback was invoked with a substituted email function to verify pending-only selection, its cron expression, sender/body construction, success handling, failure retention, and handling of partially accepted results. **No real email was sent.** This check did not establish Gmail authentication, inbox delivery, sustained-load behavior, other runtime/database combinations, or a production deployment. No automated tests were added to the repository.

## Deployment and operations

### Running the current service

The application is a long-running process with an internal scheduler. Deploy it to an environment that keeps the process alive between HTTP requests and permits outbound database/SMTP traffic. Request-only execution environments that suspend the process cannot be assumed to run the scheduler reliably.

For a basic deployment:

1. Check out the intended revision and install its lockfile with `npm ci`.
2. Provide `PORT`, `DB_URL`, `EMAIL`, and `EMAIL_PASS` through the deployment environment or a protected `.env` file.
3. Configure a permitted sender in `crons/cron.js`.
4. Ensure the application can reach its MongoDB deployment and Gmail transport.
5. Start `node index.js` under your platform's process supervisor/restart policy.
6. Check the database connection and scheduler startup logs, then perform a controlled end-to-end notification check.

Start with a single application instance. This reduces cross-instance races but does not prevent overlap between cron invocations in that instance. Configure TLS and access controls at your ingress/network boundary before making the unauthenticated API reachable by untrusted callers.

`NODE_ENV=production` does not disable the scheduler, add authentication, or select a different transport. There are no repository-provided container images, orchestration manifests, deployment scripts, or infrastructure templates.

### Readiness and shutdown

- There are no `/health`, `/ready`, or metrics endpoints.
- A listening HTTP port does not prove MongoDB connectivity or email readiness.
- `GET /notiservice/api/v1/notifications` performs a database operation but returns every record and its content; it is unsuitable as a general health endpoint.
- There are no `SIGTERM`/`SIGINT` handlers to stop accepting requests, stop cron scheduling, finish an in-flight send, or close MongoDB gracefully.
- A process restart leaves stored records intact, but a send interrupted before its success status was saved can be repeated.

### Logs and monitoring

Current observability consists of `console.log`/`console.error` output:

| Message/output | Meaning |
| --- | --- |
| `Notification Server Started on port ...` | HTTP listener opened |
| `Connected to MongoDB` | Initial database connection succeeded |
| `Cron job started for processing pending notifications` | Scheduler registered |
| `Executing Cron Again` | A scheduled callback started |
| Nodemailer result object | A send resolved; this log occurs before the success status is saved |
| Error object | Connection, send, or per-ticket update error, depending on context |

For an operated deployment, add monitoring for database availability, oldest pending-ticket age, pending backlog size, send error rate, and job duration/overlap. Avoid exporting raw provider results or error details without reviewing them for recipient/account information.

## Operational limitations

The following are implementation findings and proposed improvements. They are not existing features.

| Area | Current behavior and consequence | Suggested improvement |
| --- | --- | --- |
| Access control | All routes are unauthenticated; callers can create mail jobs, read content/addresses, alter status, and delete records | Add authentication, authorization, and appropriate network restrictions |
| Abuse prevention | No rate limiter, recipient quota, or application-specific input-size policy | Define allowed senders/recipients, quotas, and input limits |
| Duplicate requests | Repeating POST creates independent tickets | Introduce an idempotency key and uniqueness policy |
| Worker concurrency | No claim/lease, processing state, or configured overlap prevention | Claim jobs atomically and design lease recovery; separate API and worker roles if scaling |
| Retry policy | Failures remain pending indefinitely | Track attempts, next-attempt time, error categories, and terminal failures |
| Status validation | Update queries bypass the schema enum | Validate the API value and enable update validators |
| Input contract | Truthiness and array checks allow whitespace subjects and invalid email syntax; request body is forwarded directly to creation | Validate types/lengths/addresses and allowlist client-writable fields |
| Recipient outcomes | A resolved transport result marks the whole ticket successful | Inspect accepted/rejected recipients and persist delivery attempt outcomes |
| Persistence after sending | Email delivery and success-state persistence are separate | Design for retries/deduplication and explicitly document the chosen delivery semantics |
| Concurrent edits/deletion | A ticket already loaded by a cron run can still be sent after its status changes or it is deleted | Check/claim eligibility atomically and define cancellation semantics |
| Startup | HTTP opens before MongoDB is ready; initial DB failure does not stop the listener | Validate configuration, connect before readiness, and implement deliberate retry/failure behavior |
| Query scale | Polling and listing load all matching records; no application-defined indexes | Add bounded batches, suitable indexes, and list pagination |
| Error contract | Raw internal errors and invalid-ID `500` responses can reach clients | Normalize errors, map malformed IDs to client errors, and avoid exposing internals |
| Response construction | Controllers mutate exported shared response objects | Build a fresh response object per request to avoid shared mutable state |
| Operations | No graceful shutdown, readiness checks, metrics, or delivery audit | Add lifecycle hooks, structured logs, probes, and attempt history |
| Browser clients | No application CORS configuration | Configure explicit allowed origins if browser integration requires cross-origin access |
| Data retention | Notification bodies and addresses persist until explicitly deleted | Define retention/access policies and cleanup behavior |

## Troubleshooting

| Symptom | Likely cause or current behavior | Action |
| --- | --- | --- |
| `npm ci` reports unsupported engines | Node.js is below a locked dependency's requirement | Use a runtime satisfying the documented dependency requirement |
| `EADDRINUSE` | Another process is using the configured application or database port | Stop the conflicting development process or select another port and update the corresponding configuration |
| Startup prints the HTTP message followed by a MongoDB error | The listener starts before the database connection attempt completes | Check `DB_URL`, database availability, credentials, and network allowlists; restart after correcting the cause |
| Requests hang or fail with buffering/connection errors | Mongoose is not connected | Restore database connectivity; do not infer readiness from the open HTTP port |
| Ticket stays `PENDING` | No successful scheduled send/status save has occurred | Confirm scheduler startup, inspect send errors, check credentials/sender, and inspect backlog |
| No immediate email after POST | POST only saves the record; sending happens on a later cron sweep | Wait for a scheduled callback and inspect its logs |
| Gmail authentication fails | Missing/invalid credentials or account policy disallows the authentication method | Verify the configured account and its app-password availability using Google's guidance above |
| Email sender differs from the intended account | `from` is hard-coded independently of `EMAIL` | Update the sender in `crons/cron.js` and confirm the provider permits it |
| Ticket says `SUCCESS`, but a recipient has no message | Success does not prove inbox delivery and partial results are not inspected | Check spam folders and provider results; add per-recipient result tracking for reliable diagnosis |
| Duplicate messages | Repeated create requests, overlapping workers, or a successful send followed by a failed status save | Inspect request history/process count and implement idempotency plus atomic job claiming |
| Invalid status is accepted by PUT | Update validators are not enabled | Use only the intended values and address the validation gap before trusting external updates |
| Invalid ID returns `500` | No explicit ObjectId validation or cast-error mapping | Use an ID returned by the API; add client-error handling for malformed IDs |
| `npm test` exits with code `1` | The package contains a placeholder test script | Use the manual checks or implement a meaningful automated suite |
| `GET /` returns `404` | There is no root route | Call the documented notification API path |

## Contributing

1. Open an issue describing the problem or proposed behavior, especially for changes to delivery semantics or the public API.
2. Create a branch and keep changes focused on that behavior.
3. Follow the existing CommonJS module organization and route/controller/service/model boundaries.
4. Update this README when changing configuration, API fields, status semantics, or deployment behavior.
5. Verify database behavior with a development database and email behavior with controlled recipients or a stubbed transport.
6. Describe the checks performed and any remaining limitations in the pull request. There is no existing passing `npm test` gate to cite.

For future automated coverage, prioritize create/update validation, missing and malformed IDs, pending-ticket selection, send failures, partial acceptance, duplicate-send races, and recovery after a status-save failure.

## License

`package.json` declares `ISC`. A standalone `LICENSE` file is not present at the documented revision. Add the intended license text and copyright holder before relying on a complete repository-level license notice.

## Documentation scope

This README describes [Manishthakur99/NotifiService](https://github.com/Manishthakur99/NotifiService) at commit [`5c1db51a0aa596315b8157d35863449dbe886ce8`](https://github.com/Manishthakur99/NotifiService/tree/5c1db51a0aa596315b8157d35863449dbe886ce8), reviewed on November 29, 2026. Behavior statements are based on that source revision and the verification described above. Suggested improvements are identified separately from implemented behavior.

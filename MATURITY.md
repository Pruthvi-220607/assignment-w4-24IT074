# Richardson Maturity Model — Task Manager API Evaluation

## Evaluation Table

| Level | Criterion | Does our API satisfy this? | Evidence |
|-------|-----------|---------------------------|----------|
| **Level 0** — Single URI | All requests go to one endpoint | ✅ Exceeded (we have multiple endpoints, so Level 0 is fully surpassed) | Multiple routes defined: `/tasks`, `/tasks/:id` |
| **Level 1** — Resources | Separate URI per resource | ✅ Yes | `/tasks` for collection, `/tasks/:id` for individual task |
| **Level 2** — HTTP Verbs + Status Codes | Correct HTTP verbs and meaningful status codes | ✅ Yes | `GET`, `POST`, `PUT`, `DELETE` used correctly; `200`, `201`, `400`, `404`, `500` returned appropriately |
| **Level 3** — HATEOAS | Responses include hypermedia links | ⚠️ Awareness only | Links structure shown below; not fully implemented in code |

---

## Current Level: **Level 2**

### Justification

- **Level 0 ✅**: Our API does not use a single endpoint for all operations — it uses multiple, well-structured URIs.
- **Level 1 ✅**: Each resource has its own URI. The task collection is `/tasks` and individual tasks are `/tasks/:id`.
- **Level 2 ✅**: Every route uses the semantically correct HTTP verb:
  - `GET /tasks` → Read all (returns `200`)
  - `POST /tasks` → Create (returns `201`)
  - `PUT /tasks/:id` → Update (returns `200`, `404`)
  - `DELETE /tasks/:id` → Delete (returns `200`, `404`)
  - Invalid body returns `400`; server errors return `500`
- **Level 3 ⚠️ (HATEOAS — Awareness Only)**: No hypermedia links are embedded in responses yet. See section below.

---

## HATEOAS Awareness (Level 3)

If we were to implement Level 3, each task response body would include a `_links` field pointing to related actions:

```json
{
  "id": "123",
  "title": "Task A",
  "done": false,
  "_links": {
    "self":   "/tasks/123",
    "update": "/tasks/123",
    "delete": "/tasks/123"
  }
}
```

The two links we would add to every task response:
1. `self` → `/tasks/:id` — link to the task itself
2. `delete` → `/tasks/:id` — link to delete the task

No code implementation is required for awareness-level credit.

---

## Why Most Production APIs Stop at Level 2

Most real-world APIs (GitHub REST API, Stripe, Twitter/X API) stop at **Level 2** because:

- **HATEOAS adds complexity** — Clients must parse and follow links dynamically, making client code harder to write and debug.
- **No real browser/client support** — Most HTTP clients (Axios, Fetch, Postman) don't automatically follow hypermedia links, so the benefit is largely theoretical.
- **Versioning is simpler** — Teams prefer explicit versioned URLs (`/v1/tasks`) over discoverable link navigation.
- **Level 2 is sufficient** — Correct verbs + meaningful status codes already provide a clear, predictable contract between client and server.

HATEOAS is largely a **theoretical ideal** from Roy Fielding's dissertation, but Level 2 is the practical industry standard.

# TestGator — Webhooks

TestGator can notify an external system by sending an HTTP `POST` request whenever certain
things happen — a new project, a published test plan, a new answer, and so on. This is a
single, instance-wide webhook (one URL for the whole TestGator instance, not one per project)
implemented in `App\Services\WebhookService` and `App\EventListener\WebhookEventListener`.

---

## Configuring it

Webhooks are configured through the same generic key/value **Settings** resource used for the
rest of the instance config — there is no dedicated webhook entity or endpoint.

**From the UI:** Admin panel → **Webhooks** tab, which exposes two fields:

| Field           | Setting id             | Type    | Description                                    |
|-----------------|-------------------------|---------|--------------------------------------------------|
| Enable webhook  | `webhook.enable_webhook`| boolean | Turns delivery on/off.                            |
| Webhook URL     | `webhook.webhook_url`  | string  | The endpoint that receives the payload.           |

**From the API:** the same two rows can be read or written directly through the `Settings`
resource (`ROLE_ADMIN` required to write):

```
PATCH /api/settings/webhook.enable_webhook
{ "value": "true" }

PATCH /api/settings/webhook.webhook_url
{ "value": "https://example.com/hooks/testgator" }
```

Both `enable_webhook` and `webhook_url` must be set for anything to be sent — if the feature is
disabled, or the URL is empty, `WebhookService::dispatch()` returns immediately and nothing goes
out.

---

## What gets sent

Every dispatch is a single synchronous `POST` request built with PHP's native `curl` extension
(no queue, no async worker). The body is JSON:

```json
{
  "event": "TestPlanPublishedAppEvent",
  "date": "2026-07-20T14:32:05+00:00",
  "entity": {
    "id": 42,
    "name": "Checkout flow — v2.3",
    "description": "...",
    "state": "published"
  },
  "project": {
    "id": 7,
    "name": "Storefront",
    "description": "..."
  }
}
```

- `event` — the short class name of the domain event that fired (see [Application Events](./app_events.md)).
- `date` — ISO 8601, when the webhook was dispatched.
- `entity` — a serialised view of the entity the event is about (project, test plan, question, answer, tester...). Shape depends on the event; see `WebhookEventListener` for the exact fields per entity type.
- `project` — the related project, serialised the same minimal way (`id`, `name`, `description`). Empty (`{}`) for events that aren't tied to a single project (e.g. a dev account being created).

### Request headers

| Header           | Value                                   |
|-------------------|------------------------------------------|
| `Content-Type`     | `application/json`                       |
| `Accept`           | `application/json`                       |
| `User-Agent`       | `TestGator-Webhook-v{APP_VERSION}`       |
| `Content-Length`   | (set automatically)                      |

There is currently **no signature or secret header** (e.g. no HMAC signing of the body) — the
receiving endpoint should treat the `User-Agent` as informational only, not as authentication.
If you need to verify the caller, put a shared secret in the URL's path or query string when you
configure `webhook_url`.

### Timeouts, redirects, retries

- Connect timeout: 5 seconds. Total timeout: 10 seconds.
- Redirects are **not** followed (`CURLOPT_FOLLOWLOCATION` is explicitly disabled) — a 3xx
  response is just recorded as a failed delivery, never chased.
- There is **no retry logic**. One attempt is made per event; if it fails (timeout, connection
  error, non-2xx status, or the URL fails its safety check), the failure is logged as a warning
  and otherwise swallowed. A broken or slow webhook endpoint never affects the API request that
  triggered it — dispatch happens after the triggering entity is already persisted, and every
  failure mode inside `WebhookService::dispatch()` is caught.

---

## Security: SSRF protection

Because `webhook_url` is a value any `ROLE_ADMIN` can set, and the server itself will fetch it,
it's validated by `App\Services\Security\UrlSafetyChecker` — both when the setting is saved
(a `SafeUrl` constraint on `Settings::$value`) and again right before every dispatch (URLs can
start pointing somewhere unsafe after DNS changes, even if they were safe when saved). The
checker rejects:

- any scheme other than `http` or `https` (blocks `file://`, `gopher://`, etc.)
- hosts that don't resolve to any IP
- any resolved IP that is private (RFC1918), loopback, link-local, or otherwise reserved — this
  is what blocks cloud metadata endpoints like `169.254.169.254`

Once a URL passes the check, the outbound `curl` call is pinned to the exact IP that was
validated (`CURLOPT_RESOLVE`), so a DNS record that changes between the check and the request
(DNS rebinding) can't redirect the request to an internal address.

---

## Which events trigger a webhook

Every application event currently fires a webhook — the full list of events, their payload
entity, and exactly what triggers each one is documented in
**[Application Events](./app_events.md)**; nothing here duplicates that list; if it ever
changes, that's the file to check first.

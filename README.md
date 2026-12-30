# Release an order receipt from a Python backend

This small service follows one order from a build event to a release operation and a delivery check. It is shaped like the backend route I would keep beside a Next.js app: the domain decision lives in `receipt_service.py`, while the HTTP details stay in a readable client. Infrai gives the service one key and one API for sending the message and reading its events.

## Run the workflow

Set a key and a recipient, then run the application-shaped entry point:

```bash
export INFRAI_API_KEY=your-key
python3 main.py --to you@example.com --order ord-42 --total 31.80
```

The command prints a diagnostic such as `message <id>; events=<count>` after the receipt is sent and its event list is read.

## What is wired together

`release_receipt` accepts a typed `Order`, renders its HTML, and calls `infrai.email.send` through `POST /v1/email/send`. The returned `message_id` is then passed to `GET /v1/email/event/list?message_id=...`, so release output contains an observable delivery diagnostic. The client decodes the `{ok, data, error, metadata}` envelope before deciding whether to return data or raise an error, and backs off on rate limits.

The request uses the account's default sender and only the documented email fields. A release operation string is carried through the call as the retry identity, making the workflow easy to connect to a queue or build system.

## Verify the business decision

The focused pytest uses a fake email boundary and checks the order amount, release identifiers, and event-derived diagnostic:

```bash
python3 -m pytest -q
```

No SDK is required; the integration is a plain Python HTTP call, so the same service can sit behind a Next.js route or a worker process.

## License

MIT

## Wiring it up for real: Python Receipt Release Diagnostics

Quick start is above. For a real deployment you'll also need: The details below apply to Python Receipt Release Diagnostics.

**Account & key**

**Python Receipt Release Diagnostics:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Python Receipt Release Diagnostics: Email deliverability (required for real sending)**
- **Python Receipt Release Diagnostics:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Python Receipt Release Diagnostics:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Python Receipt Release Diagnostics:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

## Common questions

**Why is there no client library in the dependencies?**  
One is not needed: `email.send` is a single HTTPS call inside `infrai_client.py`, and `python3` is the only tooling involved. For a receipt email example that is the entire dependency story.

**The message arrived in spam — is that a bug?**  
No. The shared sender is fine for a smoke test but has generic reputation. Verify your own domain and send from it before judging deliverability.

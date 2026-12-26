# n8n Expense → ERP Sync (demo)

A small n8n workflow I built to practise integration patterns for finance systems: an approved expense comes in, gets validated, is mapped to an ERP vendor bill and is sent on safely.

![Workflow](screenshots/canvas.png)

## Flow
**Webhook → Code (validate + map) → IF → HTTP Request** (valid) / **Stop and Error** (invalid)

1. **Webhook** receives an approved expense as JSON.
2. **Code node** validates it (ID, approved status, positive amount, known cost centre) and maps it to a vendor bill:
   - cost centre → department code (`FIN → 100`)
   - amount stored in **cents**, to avoid rounding errors
   - `externalId = expense-<id>` for idempotency
3. **IF node** routes valid and invalid records.
4. **HTTP Request** posts the vendor bill to the ERP with an `Idempotency-Key` header and **retries** temporary failures.
5. **Stop and Error** fails invalid records with a clear message. A linked **error workflow** alerts the team.

## Safety features
- **Idempotent:** the same expense always gets the same external ID, so re-runs don't create duplicate bills.
- **Validation before writing:** bad data never reaches the ERP.
- **Retries** for temporary errors, and a clear error path for permanent ones.
- **No secrets in the workflow:** credentials would be stored in n8n's encrypted credentials.

## Try it
1. Import `expense-sync.json` into n8n.
2. Set the HTTP Request URL to your own test endpoint (e.g. webhook.site).
3. Click **Test workflow** and send a test expense (PowerShell):
```powershell
Invoke-RestMethod -Method Post -Uri "http://localhost:5678/webhook-test/expense-approved" -ContentType "application/json" -Body '{"id":"EXP-1001","employee":"anna@example.com","amount":"45.90","currency":"EUR","vat_rate":24,"cost_center":"FIN","date":"2026-12-20","status":"approved"}'
```
Change `cost_center` to `XYZ` to see the error path.

## What I'd add in production
- OAuth2 / token-based auth to the real ERP (e.g. NetSuite REST)
- Upsert by external ID on the ERP side
- Retries only for 429 / 5xx with backoff and `Retry-After`; 4xx straight to an error queue
- Alerts to Slack or email, and a nightly count check between the systems
- A short runbook for re-running failed records
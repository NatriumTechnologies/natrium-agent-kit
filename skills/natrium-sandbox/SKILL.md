---
name: natrium-sandbox
description: Safely test Natrium Encrypted Email API payloads, Idempotency-Key handling, and asynchronous 202 job polling against the zero-auth public sandbox without sending live emails.
---

# Test Workflows in the Natrium API Sandbox

Use this skill to validate outbound mail payloads, idempotency behavior, and async polling before touching any real mailbox credentials.

## Steps

1. Inspect sandbox status (`GET https://natrium.sh/api/v1/sandbox`) or run:
   ```bash
   npx natrium-cli sandbox
   ```
2. Trigger a dry-run simulation with `Idempotency-Key` and optional `async: true`:
   ```bash
   curl -i -sS -X POST https://natrium.sh/api/v1/sandbox \
     -H "Content-Type: application/json" \
     -H "Idempotency-Key: sbx-demo-001" \
     -d '{"action":"simulate_send","to":"sandbox@natrium.sh","subject":"Sandbox Test","async":true}'
   ```
   Or with `natrium-sdk`:
   ```js
   import { NatriumClient } from 'natrium-sdk';
   const client = new NatriumClient();
   const job = await client.simulateSend({ to: 'sandbox@natrium.sh', subject: 'Test', async: true, idempotencyKey: 'sbx-001' });
   ```
3. When `202 Accepted` returns a `Location` header (`/api/v1/jobs/{jobId}`), poll `GET https://natrium.sh/api/v1/jobs/{jobId}` until `status` completes.

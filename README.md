# Make.com Twilio Order SMS Demo

This repo contains a Make.com scenario blueprint for sending an immediate Twilio SMS when a new order comes in through a webhook.

No real credentials are included. Fill in your own Twilio and Google Sheets credentials after import.

## Files

- `blueprint.json` - Importable Make.com scenario blueprint.
- `sample-payload.json` - Sample order webhook POST body.
- `PORTFOLIO.md` - Short portfolio write-up.

## Google Sheets Setup

Create one Google Sheet with two tabs.

Order log tab name: `Order SMS Log`

| Timestamp | Order ID | Customer Name | Phone | Product | Amount | SMS Status |
| --- | --- | --- | --- | --- | --- | --- |

Error log tab name: `SMS Error Log`

| Timestamp | Order ID | Error Message | Raw Payload |
| --- | --- | --- | --- |

## Twilio Setup

Have these values ready from your Twilio account:

- Account SID
- Auth Token
- Twilio From number in E.164 format, for example `+15558675309`

If you use a Twilio trial account, the destination phone number usually must be verified in Twilio before SMS delivery works.

## Import the Blueprint

1. Log in to Make.com.
2. Create a new scenario.
3. Open the three-dot menu in the scenario builder.
4. Choose **Import blueprint**.
5. Select `blueprint.json`.
6. Open the webhook module and create or select a webhook.
7. Copy the generated webhook URL.
8. Open the Twilio HTTP module and replace:
   - `__TWILIO_ACCOUNT_SID__` with your Twilio Account SID.
   - `__TWILIO_AUTH_TOKEN__` with your Twilio Auth Token.
   - `__TWILIO_FROM_NUMBER__` with your Twilio sender number.
9. Open each Google Sheets module.
10. Connect your Google account.
11. Select the Google Sheet you created.
12. Confirm the sheet tabs:
   - Success log uses `Order SMS Log`.
   - Error log uses `SMS Error Log`.
13. Save and turn on the scenario.

## Send a Test Order

Replace `YOUR_WEBHOOK_URL` with the webhook URL from Make:

```bash
curl -X POST "YOUR_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  --data @sample-payload.json
```

Expected SMS text:

```text
Hi Sarah Johnson, your order #1042 for Running Shoes has been confirmed. Thank you!
```

Expected success response:

```json
{
  "ok": true,
  "message": "Order confirmation SMS sent",
  "order_id": "1042",
  "sms_status": "queued"
}
```

## Error Handling Test

To test the error route, use an invalid Twilio Auth Token or a phone number Twilio cannot send to. The scenario should append a row to `SMS Error Log` with the timestamp, order ID, error message, and raw webhook payload, then return a `500` JSON response.

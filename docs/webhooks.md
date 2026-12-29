# Webhooks and IPN

Webhooks provide real-time payment state updates.

## Register Webhook
`POST /webhooks`

```json
{ "url": "https://yourdomain.com/webhooks/xpayr" }
```

- URL must be HTTPS.
- Webhook secret is returned once.

## Read Webhook Config
`GET /webhooks`

## Send Test Event
`POST /webhooks/test`

## Remove Webhook
`DELETE /webhooks`

## Dynamic Callback Override
When creating payment sessions, you can pass `ipn_callback_url` in `POST /payments`.
If present, XPayr sends callback events to this URL instead of the global webhook URL.

This is recommended for multi-store setups (for example: WooCommerce + Shopware + custom checkout under one merchant account).

## Signature Verification (PHP)

```php
$raw = file_get_contents('php://input');
$header = $_SERVER['HTTP_X_XPAYR_SIGNATURE'] ?? '';
$signature = strtolower(preg_replace('/^sha256=/i', '', trim($header)));

// Fail closed: an empty secret would let anyone forge a valid HMAC.
if (!is_string($webhookSecret) || $webhookSecret === '') {
  http_response_code(503);
  exit('webhook secret not configured');
}
$expected = hash_hmac('sha256', $raw, $webhookSecret);
if (!preg_match('/^[a-f0-9]{64}$/', $signature) || !hash_equals($expected, $signature)) {
  http_response_code(401);
  exit('invalid signature');
}
```

## Bind the Event to Your Order
A valid signature proves that XPayr sent the event. It does not prove that the event belongs to the order you are about to fulfil. Before you mark anything paid:

1. Read the session from the API with your secret key: `GET /payments/{session_id}`. Use the API answer, not the webhook body, for `status`, `amount`, `currency` and `livemode`.
2. Check that the session is the one you stored for that order when you created it. Do not pick the order from webhook metadata alone.
3. Check that `status` is `completed` or `confirmed`, that `currency` is the one you asked for and that `amount` covers the order total.
4. On a live store, reject sessions where `livemode` is not `true` (test keys and testnet networks produce sandbox sessions).
5. Change only orders that are still awaiting payment. A `payment.failed` or `payment.expired` event must never undo a paid order.
6. If the API cannot be reached, answer `503` and let XPayr retry. Never fall back to the webhook body.

## Core Event Mapping
- `payment.completed`, `payment.confirmed` -> paid/processing/completed
- `payment.pending`, `payment.processing` -> pending
- `payment.failed` -> failed
- `payment.expired` -> cancelled/expired

## Reliability Notes
- Store `session_id` and `invoice_id` at create time.
- Treat callbacks as retryable and idempotent.
- Return 2xx only after durable write.

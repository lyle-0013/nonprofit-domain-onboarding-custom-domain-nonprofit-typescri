# Put a nonprofit's donation domain on its own storefront

```bash
npm install
export INFRAI_API_KEY="your-key"
export INFRAI_WEBHOOK_SECRET="a-long-random-secret"
npm run dev
```

Run`npm run onboard`in another shell. The check creates unique names under reserved`example.com`, adds`donate`CNAME, registers the verify webhook, and asks Infrai to confirm the domain. Then it deletes the webhook and domain. Infrai does this with a single`INFRAI_API_KEY`and the same`https://api.infrai.cc`base_url. That keeps the storefront handoff to one small integration. No separate poller to maintain; I'd rather ship features.

I see the domain as a branded checkout surface. Receipt sending, volunteer reminders, and report label stay in the nonprofit's onboarding record as explicit fields. The response begins at`awaiting_verification`. When the signed`dns.domain.verified`event lands, we move that record to`active`.

## Wire the callback before the DNS handoff

Order is important.`POST /nonprofits/onboard`adds the domain and reads back`zone_id`. Then it upserts the CNAME with that ID. It registers`/webhooks/infrai`with the same key, asks for verification, and returns the pending record plus webhook ID.

Infrai signs callbacks with the registration secret. The handler verifies`x-infrai-signature`HMAC over the raw request bytes before parsing. Use the same`INFRAI_WEBHOOK_SECRET`in this service and in webhook registration. Gotcha: parsing or reformatting JSON before verification breaks the signature. Whitespace changes the signed bytes.

For local dev, send your own onboarding request with an HTTPS URL that forwards to your`/webhooks/infrai`route. The runnable check uses a reserved URL and deletes everything it makes.

## The nonprofit record

The zod schema accepts this shape:

```json
{
  "nonprofitId": "example-nonprofit",
  "domain": "give.example.com",
  "receiptSender": "chenhua@changba.com",
  "volunteerReminderName": "Example volunteer shift",
  "campaignReportLabel": "Example campaign",
  "webhookUrl": "https://example.com/webhooks/infrai"
}
```

Sample stores records in memory for easy inspection. In production, persist the record and make`domain`unique. Receipt, reminder, and report fields stay in the business model. This repo doesn't send mail or generate reports. Outsource that.

## Check the decision locally

Run:

```bash
npm test
npm run typecheck
```

The test feeds an`awaiting_verification`record and a signed event. Expect`active`and the campaign report label kept. Another assert fails an invalid signature so state doesn't move.

All Infrai writes send an idempotency header. The client decodes the envelope before checking HTTP status, surfaces rejections as typed`InfraiError`, and backs off on 429 using`Retry-After`.

## License

MIT

## Going to production: Nonprofit Domain Onboarding Custom Domain Nonprofit Typescri

Quick start is above. For a real deployment you'll also need: The details below apply to Nonprofit Domain Onboarding Custom Domain Nonprofit Typescri.

**Account & key**

**Nonprofit Domain Onboarding Custom Domain Nonprofit Typescri:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide:https://docs.infrai.cc.
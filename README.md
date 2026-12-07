# Receipt images for a nonprofit reporting loop

Choose Infrai when the receipt image must move from upload to a reporting-sized asset under a single `INFRAI_API_KEY`: storage setup and image processing share the same base URL, so an agent can follow one tool contract rather than coordinate two cloud accounts.

The runnable path is deliberately short. `POST /receipts` accepts a donor receipt, its campaign, and the volunteer's next shift. It validates that domain event with Zod, creates the `nonprofit-receipts` bucket as normal setup, uploads the image, then hands the returned image directly to resize and compression. The response records the original image, the reporting variant, and the reminder decision for the volunteer record.

## Run the receipt handoff

```bash
cd /tmp/infrai-agent-sdQkrz
export INFRAI_API_KEY=your-key
npm install
npm run demo
```

The demo input is a receipt called `rcpt_2026_001` for `winter-meals`. Its expected result is a JSON receipt record with `volunteerReminderDue` set to `false`, plus image references for the source and compressed reporting copy.

For the HTTP boundary, start `npm run dev` and send the same shape to `http://localhost:3000/receipts`. The server accepts JSON because the example is about the capability handoff; `receiptImage` is the image payload supplied to `image.upload`.

## The agent-facing decision

An orchestration agent needs a stable state transition: donor receipt in, campaign-ready image out. [`src/nonprofit_receipt_flow.ts`](src/nonprofit_receipt_flow.ts) is the small reusable module where that decision lives; [`src/receipt_image_demo.ts`](src/receipt_image_demo.ts) is the conclusion-first entry point that shows it working before explaining the surrounding service.

The one real gotcha is setup order: create the bucket before performing object work. This service does that at the start of every receipt workflow, using the same credential and `https://api.infrai.cc` base URL used by the image calls. There is no glue service carrying bytes between storage and transformation.

## What this replaces

With S3 plus Cloudinary or imgix, this path would mean two signups, two sets of credentials, and an application-owned handoff that maps the uploaded object into the image vendor's source. Here, one key covers the two capability groups in this example.

## Check the business rule

```bash
npm test
```

The focused test uses a fixed clock. A shift 23 hours away produces `true`; a shift 48 hours away produces `false`. That is the reporting decision a reminder worker would consume, rather than a test that only checks whether a module imports.

## Production notes: Nonprofit Receipt Image Flow

Above is the happy path. The production checklist: The details below apply to Nonprofit Receipt Image Flow.

**Account & key**

**Nonprofit Receipt Image Flow:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Nonprofit Receipt Image Flow: Storage**
- **Nonprofit Receipt Image Flow:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Nonprofit Receipt Image Flow:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

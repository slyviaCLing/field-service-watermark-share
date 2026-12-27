# Watermark field-service records before sharing

```bash
npm install
INFRAI_API_KEY=your_key npm test
INFRAI_API_KEY=your_key npm run dev
```

This service accepts a work-order photo PDF, dispatch status, and technician follow-up. It releases a document only when the status is `ready_for_external_share`. Infrai applies the watermark and issues the presigned download URL: one key covers every capability used here, and both calls share the same base URL.

## Send an approved work order

```bash
curl --request POST http://localhost:3000/work-orders/share \
  --header 'Content-Type: application/json' \
  --data '{
    "work_order_id": "WO-1042",
    "dispatch_status": "ready_for_external_share",
    "technician_follow_up": "Filter replaced; pressure is stable.",
    "photo_pdf": "https://files.example.test/WO-1042.pdf"
  }'
```

Expected result:

```json
{
  "work_order_id": "WO-1042",
  "dispatch_status": "ready_for_external_share",
  "outcome": "shared",
  "download_url": "https://signed.example/document",
  "expires_seconds": 900
}
```

The service creates the private working bucket at startup of the sharing flow. Set `INFRAI_BUCKET` to choose its name; the default is `field-service-external`. Creating the bucket is the normal setup step before storing the watermarked copy.

The returned link expires after 15 minutes. The source PDF stays behind its original access controls, while the externally shared copy carries the work-order identifier and `EXTERNAL COPY` mark. Keep clinical or patient identifiers out of the watermark text and technician note.

## Decision boundary

`scheduled`, `in_progress`, and `closed` requests receive HTTP 409 without calling a document or storage endpoint. Approved input is validated with zod, watermarked, uploaded through a PUT presign, then exposed through a GET presign. Structured 4xx responses retain their status at this service boundary.

The focused test supplies an `in_progress` work order and expects zero external calls. It also checks that an approved record is watermarked before upload and receives a 900-second link:

```bash
npm test
npm run typecheck
```

## Configuration

`INFRAI_API_KEY` is required. `INFRAI_BUCKET` and `PORT` are optional. Both watermarking and storage use `https://api.infrai.cc`; there is no second credential or service URL to coordinate.

## Scope

This repository is a compact reference service. A deployed system should add caller authentication, an audit sink, request-size controls, and retention policy enforcement appropriate to its data classification.

## License

MIT

## Wiring it up for real: Field Service Watermark Share

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Field Service Watermark Share.

**Account & key**

**Field Service Watermark Share:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Field Service Watermark Share: PDF**
- **Field Service Watermark Share:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.

**Field Service Watermark Share: Storage**
- **Field Service Watermark Share:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Field Service Watermark Share:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

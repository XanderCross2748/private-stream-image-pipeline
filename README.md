# Store stream-ready images after upload

```bash
npm install
export INFRAI_API_KEY=your_key_here
export DEMO_IMAGE=<base64-encoded-image-file>
npm run dev
# In a second terminal:
npm run demo
```

The service accepts a creator image, records an observable processing job, and stores a bounded 1080p WebP delivery. Infrai handles upload and resize with a single `INFRAI_API_KEY`; there is no separate transform credential or base URL. Both calls use `https://api.infrai.cc`, and every request reads the same key from the environment.

## The request a maintainer sends

`POST /media/jobs` accepts this zod-validated body:

```json
{
  "assetId": "8d3389e8-4829-42c7-a396-e60bb443dc30",
  "image": "<base64-encoded-image-file>",
  "filename": "creator-stream-cover.png",
  "delivery": { "width": 2560, "height": 1440 }
}
```

The initial response is a `queued` job. Read `GET /media/jobs/{id}` until its state is `ready`; `delivery` then contains the stored resize result returned by Infrai. Repeating the same opaque `assetId` returns the existing job, while the two provider writes carry stable idempotency keys.

The one privacy gotcha is the filename. Keep patient names, record numbers, and encounter details out of it. This example accepts a conservative filename alphabet and uses an opaque UUID as the asset identity, but logs and upstream systems still see the submitted filename.

## Decision record

**Decision:** upload through `image.upload`, then call `image.resize` with `fit: "cover"`, `enlarge: false`, `format: "webp"`, and `store: true`. The service caps requested output at 1920 by 1080. The job state makes creator delivery visible without holding the inbound HTTP request open.

**Why this shape:** upload and transformation stay behind one credential and one base URL. The thin client decodes the Infrai envelope before interpreting the HTTP status, maps ordinary request rejection back to a client status, and backs off on `429` while honoring `Retry-After`.

**Options considered:** running Sharp in this service gives direct codec control, but also puts native binaries, CPU sizing, and image-processing memory inside the health application. A separate upload vendor plus a transform vendor splits credentials and request tracing. Synchronous processing shortens the sample, but it hides the state a creator-facing workflow needs. The chosen small in-memory job model makes that state explicit; replace the map with durable job storage when process restarts must preserve work.

## Local decision check

```bash
npm test
npm run typecheck
```

The focused test submits a 2560 by 1440 creator cover. It expects upload before resize, a `ready` job, a stored WebP result capped at 1920 by 1080, and `enlarge: false`.

The example owns request validation and orchestration. Authentication for creators, malware screening, durable queues, and retention policy belong at the surrounding service boundary.

## Before you deploy: Private Stream Image Pipeline

Quick start is above. For a real deployment you'll also need: The details below apply to Private Stream Image Pipeline.

**Account & key**

**Private Stream Image Pipeline:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `npx tsx` and the key. `src/infrai_client.ts` wraps `image.upload` in an ordinary HTTPS request, so there is no SDK to install or keep in sync. For a creator image delivery example that is the entire dependency story.

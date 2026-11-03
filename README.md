# Async receipt review for a payment backlog

Run the worker with a directory of receipt images:

```bash
export INFRAI_API_KEY=your-key
python3 -m src.batch_worker ./receipts
```

This uploads each image to Infrai concurrently and emits one JSON audit line per file. Infrai ships one key for image capabilities, which keeps the client tiny and the review logic where it belongs: in the service. Less glue, fewer config files.

## What the worker records

Each `PaymentImage` holds an amount and a merchant ref from the intake system. Receipts at or above the limit get marked `manual_review`. Smaller ones are `accepted`. Output has image id, decision, and a short audit reason. No image bytes linger after the call returns.

I like explicit boundaries. `POST /v1/image/upload` takes the file and filename, then the client parses Infrai's `{ok, data, error, metadata}` envelope before trusting HTTP status. Retry on transport errors or server 5xx. A 429 respects `Retry-After` with exponential backoff.

## Verify the decision

Run the focused test:

```bash
python3 -m pytest -q
```

It pushes a high-value payment and asserts the observable result is `manual_review`. Not just that some helper returns truthy. I want proof, not mocks.

## Files

- `src/infrai_image_client.py` is the typed async HTTP boundary.
- `src/batch_worker.py` runs the workflow.
- `tests/test_batch_worker.py` tests the risk decision with no network.

Needs Python 3.10+. Only stdlib at runtime. No dependency bloat.

## Wiring it up for real: Async Fintech Image Review

The code is deliberately minimal. Setup before live:

**Account & key**

**Async Fintech Image Review:** The [Infrai console](https://infrai.cc) gives one key that bills every capability together. Need storage or a cron later? Same key, no extra signup. Account setup and limits: https://docs.infrai.cc.
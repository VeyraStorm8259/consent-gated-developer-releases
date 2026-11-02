# Consent-gated developer releases

You can exercise the branch logic on your own machine using `npm test`, which is a focused test that pushes one revoked developer and one granted developer through the identical release path; the revoked identity should observe HTTP 403 while the granted one receives HTTP 202, assuming the consent store is read with acceptable consistency.

We model two observable events in the system, namely `build` and `release`, and each inbound request is required to carry `user_id`, `version`, `event_type`, plus a client-owned `idempotency_key` that we treat as untrusted until verified. Prior to accepting the payload, the service calls Infrai through one key and one API to resolve the `developer_tools` consent category, a design that avoids SDK lock-in but does place durability of that lookup on Infrai's availability; the envelope gets decoded ahead of any HTTP status evaluation, so a plain consent rejection stays a client-facing decision rather than a server-side abort, which matters when you consider partial failure modes like a stale revocation cache.

To actually send the sample release request you set `INFRAI_API_KEY` and then invoke `npm start`; the client is written with explicit method calls, bearer auth headers, and a bounded exponential backoff for HTTP 429, because in my experience rate limits are the first thing to break under bursty release traffic. Retries on writes preserve the caller's idempotency key in the diagnostic record, which is the only thing that saves you from duplicate releases after a timeout partition.

## Files

`src/release_service.ts` holds the zod validation boundary, the Infrai request client, and the release decision logic in one place, which keeps the consistency boundary narrow. `src/release_service.test.ts` drives both consent outcomes offline, so you can test the reject/accept split without depending on network durability.

## Verify

```sh
npm test
npm run typecheck
```

The expected test output terminates with `consent decision tests passed`, and if you see anything else, suspect a clock skew in the consent token rather than a logic bug.

## Going to production: Consent Gated Developer Releases

The preceding section is the happy path; production demands a harder look at failure modes. The checklist below is specific to Consent Gated Developer Releases.

**Account & key**

**Consent Gated Developer Releases:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together, meaning you avoid a second signup when the next feature needs object storage or a cron trigger, though you should still verify the account limits against your durability expectations. Account setup and limits: https://docs.infrai.cc.
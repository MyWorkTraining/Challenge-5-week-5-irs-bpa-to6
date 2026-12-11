# Is the endpoint answering? (part 4)

Read these from **Serving > trainer-case-selection > Metrics**, with the time range set to cover your burst (cell 11 prints when it started and ended, in UTC: right after the burst, **Last 30 mins** covers it). Hover over a point to read its value. `calls.json`, written by cell 11, keeps your twenty calls and what came back.

The endpoint is shared and its charts may not show your broken calls: `calls.json` is the record of your own failures.

| Number | Value | Unit |
|---|---|---|
| Request rate (chart: Response rate) | 0.283| per second |
| Error rate (chart: Response error rates; add the 4XX and 5XX lines) | 0.017| per second |
| Latency P50 (chart: Latency, p50) |58 | ms |
| Latency P99 (chart: Latency, p99) |29816 | ms |

My burst ran 2026-12-11 14:23:17 to 14:23:18 UTC. In `calls.json` my 17 unbroken calls all came back 200, taking 57 to 144 ms (median 106 ms) as timed by my code.

Failures I caused on purpose: 3 of my 20 calls: call 4 (a wrong token, 401), call 11 (a required field, agi_amt, left out, 400) and call 17 (a timeout far too short, 0.001 s, no status). Each returned "no score now".

Share of my unbroken calls that failed: 0% (0 of 17; cell 11 printed unbroken_failed_share 0.0)

Is the endpoint answering as it should, against the limits in README.md? Write yes or no after "Verdict:".

Verdict: yes

Why: 0 of my 17 unbroken calls failed (0%, limit 15%), and P99 latency is 29,816 ms, just under the 30,000 ms limit. The endpoint-wide error rate (0.017 of 0.283 per second, about 6%) is the shared class traffic and includes calls broken on purpose (a wrong token, a missing field, a too-short timeout), so it doesn't count against the endpoint. My own calls took at most 144 ms, so the slow P99 tail came from other traffic or a wake-up from scale to zero. It sits close to both the limit and get_score's 30-second timeout, so it is the number to watch next.

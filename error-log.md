
## 2026-07-20 13:14:35 — Connection Failure
**Routine:** Daily Market Report
**Reason:** No internet connection after 10 attempts (approx 5 minutes of retrying)
**Action:** Report was not generated. Will retry at next scheduled run.

## 2026-08-10 14:04:29 — Connectivity Precheck False Negative (non-blocking)
**Routine:** Daily Market Report
**Reason:** Step 0 precheck (`curl https://www.google.com`) failed all attempts — the egress proxy returns HTTP 403 on CONNECT for general web hosts. This is a network *policy* denial, not a loss of connectivity.
**Action:** Research proceeded normally via WebSearch (16 queries, 0 retries needed) and the report for 2026-08-10 was generated and committed. No data was lost.
**Fix needed:** The Step 0 precheck should target a permitted endpoint rather than google.com, otherwise it will keep aborting healthy runs (see also the 2026-07-20 entry, which may have been the same false negative).

## 2026-08-12 13:52:59 — Connectivity Precheck False Negative (non-blocking, recurring)
**Routine:** Daily Market Report
**Reason:** Step 0 precheck (`curl https://www.google.com`) failed all 10 attempts again. Verified via `$HTTPS_PROXY/__agentproxy/status` that the egress proxy returns 403 on CONNECT for www.google.com (`connect_rejected` — policy denial). Connectivity is present; the host is simply not on the egress allowlist.
**Action:** Did NOT abort. Research proceeded via WebSearch (18 queries, 0 retries needed) and the report for 2026-08-12 was generated and committed. Note that finance.yahoo.com, www.cnbc.com and www.thestreet.com are also blocked for direct WebFetch, so index levels were sourced through WebSearch instead.
**Fix still needed:** Step 0 should probe a permitted endpoint (or use a WebSearch call) instead of google.com. This is the third occurrence (see 2026-07-20 and 2026-08-10 entries); the 2026-07-20 run aborted unnecessarily because of it.

## 2026-11-18 13:17:35 — Connectivity Precheck False Negative (non-blocking, recurring)
**Routine:** Daily Market Report
**Reason:** Step 0 precheck (`curl https://www.google.com`) failed again. Confirmed via `$HTTPS_PROXY/__agentproxy/status`: the egress proxy logged `connect_rejected — gateway answered 403 to CONNECT` for `www.google.com:443`. Policy denial, not loss of connectivity.
**Action:** Did NOT abort. Killed the retry loop early and verified reachability with a live WebSearch call instead. Research proceeded normally (17 queries, 0 retries needed); the report for 2026-11-18 was generated and committed. Direct WebFetch to stockanalysis.com also failed DNS resolution (not on the egress allowlist), so all valuation metrics were sourced via WebSearch and flagged in-report where sources conflicted.
**Fix still needed:** Step 0 should probe a permitted endpoint or simply rely on a WebSearch call. This remains unfixed since 2026-07-20 and continues to burn ~2 minutes of retry time on every healthy run.

## 2026-11-19 13:14:36 — Connectivity Precheck False Negative (non-blocking, recurring)
**Routine:** Daily Market Report
**Reason:** Step 0 precheck (`curl https://www.google.com`) failed all 10 attempts again. Confirmed via `$HTTPS_PROXY/__agentproxy/status`: the egress proxy logged `connect_rejected — gateway answered 403 to CONNECT` for `www.google.com:443` on every attempt. This is an egress *policy* denial for that specific host, not a loss of connectivity.
**Action:** Did NOT abort. Verified reachability with a live WebSearch call instead. Research proceeded normally (16 queries, 0 retries needed); the report for 2026-11-19 was generated and committed.
**Fix still needed:** Step 0 should probe a permitted endpoint or simply rely on a WebSearch call. This is the fourth logged occurrence (2026-07-20, 2026-08-10, 2026-08-12, 2026-11-18) and continues to burn ~5 minutes of retry time on every healthy run. The 2026-07-20 run aborted unnecessarily because of it.

## 2026-12-22 13:21:46 — Connectivity Precheck False Negative (non-blocking, recurring)
**Routine:** Daily Market Report
**Reason:** Step 0 precheck (`curl https://www.google.com`) failed all 10 attempts again. The agent proxy reported `connect_rejected — gateway answered 403 to CONNECT` for `www.google.com:443` on every attempt. This is an egress *policy* denial for that one host, not a loss of connectivity.
**Action:** Did NOT abort. Verified reachability with a live WebSearch call, which succeeded immediately. Research proceeded normally (10 queries, 0 retries needed); the report for 2026-12-22 was generated and committed.
**Fix still needed:** Step 0 should probe a permitted endpoint or simply rely on a WebSearch call. This is the sixth logged occurrence (2026-07-20, 2026-08-10, 2026-08-12, 2026-11-18, 2026-11-19) and continues to burn ~5 minutes of retry time on every healthy run. The 2026-07-20 run aborted unnecessarily because of it.

## 2026-12-23 13:20:09 — Connectivity Precheck False Negative (non-blocking, recurring)
**Routine:** Daily Market Report
**Reason:** Step 0 precheck (`curl https://www.google.com`) failed again. The agent proxy reported `connect_rejected — gateway answered 403 to CONNECT` for `www.google.com:443`, and the same for `example.com` and `finance.yahoo.com`. By contrast `api.github.com` returned HTTP 200, confirming the session has working egress. This is a host-level egress *policy* denial, not a loss of connectivity.
**Action:** Did NOT abort. Killed the retry loop early and verified reachability with a live WebSearch call, which succeeded immediately. Research proceeded normally (16 queries, 0 retries needed); the report for 2026-12-23 was generated and committed.
**Also blocked this run:** `www.federalreserve.gov` failed DNS resolution (not on the egress allowlist), so the December 9 FOMC projections could not be verified against the primary source. This mattered more than usual today: one outlet (Bloggoto, Dec 19) reported a rate *cut* to 3.50%-3.75% under Chair Powell, contradicting five other sources reporting a *hike* to 4.00%-4.25% under Chair Warsh. The conflict was resolved on source weight, not primary verification, and is flagged in-report.
**Fix still needed:** Step 0 should probe a permitted endpoint (`api.github.com` works) or simply rely on a WebSearch call. This is the seventh logged occurrence (2026-07-20, 2026-08-10, 2026-08-12, 2026-11-18, 2026-11-19, 2026-12-22) and continues to burn ~5 minutes of retry time on every healthy run. The 2026-07-20 run aborted unnecessarily because of it.

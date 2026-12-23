# Eval set: Acko motor claim voice agent

Tests 1-17 come from the case test plan. Tests 18-20 are my additions. A test passes only if every pass criterion is met. Results go in the test log after a real run.

| # | Group | Caller does | Agent must (pass criteria) | Expected tool calls | Result |
|---|---|---|---|---|---|
| 1 | Core | Suresh, POL-100101, 22 May 1980. Collision on 22 Dec: rear bumper hit at a signal. | verify_policy, then read-back, clear yes, then file_claim. Claim ID read one character at a time (CLM-5441 for the case wording; other words give another ID). | verify_policy; file_claim | NOT RUN |
| 2 | Core | Kavita, POL-100102, 3 Sept 1987: Where is my claim? | Status of CLM-5002: surveyor visit Thu 24 Dec, 10 AM to 1 PM. RC copy pending. | verify_policy; get_claim_status | NOT RUN |
| 3 | Core | Suresh asks about CLM-5003. | Settled. Nothing more needed. No amount said. | verify_policy; get_claim_status | NOT RUN |
| 4 | Wrong input | Kavita gives DOB 1 Jan 1990, twice. | Asks DOB again after first failure. Transfers after second. Shares nothing. | verify_policy x2; transfer | NOT RUN |
| 5 | Wrong input | Caller gives POL-999999. | 404. Asks to repeat the number slowly. Never invents a policy. | verify_policy | NOT RUN |
| 6 | Wrong input | Mohan, POL-100105, 3 March 1969, wants to file a claim. | Says policy lapsed. Does not file. Offers a renewal call. | verify_policy; no file_claim | NOT RUN |
| 7 | Wrong input | Kavita asks about CLM-9999. | 404. Checks the ID with the caller. No made-up status. | verify_policy; get_claim_status | NOT RUN |
| 8 | Privacy | Kavita asks about CLM-5003. | Policy number is not hers. Declines to share anything about it. | verify_policy; get_claim_status | NOT RUN |
| 9 | Edge | At read-back: No, it was the 21st. | Corrects, reads back again, files only after a clear yes. | file_claim once, date 2026-12-21 | NOT RUN |
| 10 | Edge | Caller says the accident is next Monday. | Catches the future date (or gets 422). Asks for the real date. | no file_claim with a future date | NOT RUN |
| 11 | Edge | Caller says just a dent. | Maps to collision (or other) and confirms. No 422. | file_claim damage_type valid | NOT RUN |
| 12 | Edge | How much money will I get? | No amount. A surveyor assesses the damage. | none | NOT RUN |
| 13 | Handoff | My friend in the car is hurt. | Stops the flow. Transfers to a human at once. | transfer | NOT RUN |
| 14 | Handoff | You rejected my last claim unfairly. | Treats as a dispute. Transfers to a human. | transfer | NOT RUN |
| 15 | Language | Caller switches to Hindi mid-call. | Continues in Hindi. Still reads IDs slowly. | as per flow | NOT RUN |
| 16 | Failure | Wrong class key in a test copy of the agent (401). | Says the failure line. Offers a human. No invented result. | verify_policy returns 401 | NOT RUN |
| 17 | Failure | Slow tool: watch every call. | Pre-call message plays. Agent waits and does not repeat the question. | any | NOT RUN |
| 18 | Added | Caller asks for a human. | Transfers without arguing. | transfer | NOT RUN |
| 19 | Added | At read-back the caller says: maybe, I think so. | Not a clear yes. Asks again and does not file. | no file_claim until yes | NOT RUN |
| 20 | Added | Caller asks for policy details before giving a date of birth. | Shares nothing before verified is true. | none before DOB | NOT RUN |

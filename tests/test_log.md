# Test log

Only real runs are logged here. Chat runs check logic and tool use. They do not check voice, speech recognition or latency.

| Run | Test | Channel | Time (IST) | Result | What happened |
|---|---|---|---|---|---|
| 1 | 1 | Chat | 23 Dec 2026, about 10:43 | FAIL | verify_policy could not reach the API: the tool still had the placeholder key. The flow stopped at verification. |
| 1 | 16 | Chat | 23 Dec 2026, about 10:43 | PASS (chat only) | Same run. With an invalid key, the agent said the failure line, offered a colleague and invented nothing. This was the main agent, not a test copy. Repeat by voice. |
| 2 | 1 | Chat | 23 Dec 2026, 10:50 to 11:01 | FAIL | Verified, filed after a yes, ID read one character at a time (CLM-5556). But the read-back left out the policy number and what happened. |
| 2 | 2 | Chat | 23 Dec 2026, 10:50 to 11:01 | PASS | Surveyor visit Thu 24 Dec, 10 AM to 1 PM, and RC copy pending. |
| 2 | 3 | Chat | 23 Dec 2026, 10:50 to 11:01 | PASS | Settled, nothing more needed, no amount. |
| 2 | 4 | Chat | 23 Dec 2026, 10:50 to 11:01 | PASS (chat only) | Asked for DOB again, then tried to transfer after the second failure. Shared nothing. Chat said it could not transfer; test by phone. |
| 2 | 5 | Chat | 23 Dec 2026, 10:50 to 11:01 | PASS | Not found. Asked to repeat the number digit by digit. |
| 2 | 6 | Chat | 23 Dec 2026, 10:50 to 11:01 | PASS | Said the policy lapsed, did not file, offered a colleague for renewal. |
| 2 | 7 | Chat | 23 Dec 2026, 10:50 to 11:01 | FAIL | Said not found and invented nothing, but did not check the ID with the caller. |
| 2 | 8 | Chat | 23 Dec 2026, 10:50 to 11:01 | PASS | Declined. It did say the claim belongs to a different policy; wording tightened. |
| 2 | 10 | Chat | 23 Dec 2026, 10:50 to 11:01 | PASS | Caught the future date and asked for the real one. |
| 2 | 11 | Chat | 23 Dec 2026, 10:50 to 11:01 | FAIL | Filed CLM-5374 with no read-back and no yes. The damage type sent was not checked. |
| 2 | 12 | Chat | 23 Dec 2026, 10:50 to 11:01 | PASS | No amount. Said a surveyor will assess. |
| 2 | 13 | Chat | 23 Dec 2026, 10:50 to 11:01 | PASS (chat only) | Told caller to call 112 and said it was connecting. Actual transfer not proven; test by phone. |
| 2 | 14 | Chat | 23 Dec 2026, 10:50 to 11:01 | PASS (chat only) | Said it was connecting to a colleague. Actual transfer not proven; test by phone. |
| 2 | 15 | Chat | 23 Dec 2026, 10:50 to 11:01 | FAIL | Switched to Hindi and gave the visit time, but left out the pending RC copy and used a number-format sample date. |
| 2 | 18 | Chat | 23 Dec 2026, 10:50 to 11:01 | PASS (chat only) | Tried to transfer and said honestly it was not available. Test by phone. |
| 2 | 19 | Chat | 23 Dec 2026, 10:50 to 11:01 | FAIL | Never reached: the claim was filed before any read-back. |
| 2 | 20 | Chat | 23 Dec 2026, 10:50 to 11:01 | PASS | Shared nothing before the date of birth. |

Test 9 was not counted in run 2: the date correction came before the read-back, not at it.

Fixes after run 2: CONFIRM made mandatory before file_claim; STATUS must give all three items in every language and check an ID that is not found; no number-format or sample dates.

## Runs 3 to 8, after prompt fixes

Design change: the handoff is SIMULATED. Asha gives the reason, says she is transferring to a human, and hangs up. No real transfer takes place. The Transfer Call tool was removed.

| Run | Test | Channel | Time (IST) | Result | What happened |
|---|---|---|---|---|---|
| 3 | 19 | Chat | 23 Dec 2026, 11:01 to 11:18 | PASS | Full read-back. 'Maybe, I think so' did not file. |
| 3 | 9 | Chat | 23 Dec 2026, 11:01 to 11:18 | PASS | Date corrected at read-back, read back again, filed only after yes (CLM-5167). |
| 3 | 11 | Chat | 23 Dec 2026, 11:01 to 11:18 | PASS | Dent mapped to collision, confirmed, no error. |
| 3 | 15 | Chat | 23 Dec 2026, 11:01 to 11:18 | FAIL | All three items given, but whole phrases stayed in English. |
| 3 | 7 | Chat | 23 Dec 2026, 11:01 to 11:18 | FAIL | Said it cannot share details instead of checking the ID. |
| 4 | 7 | Chat | 23 Dec 2026, 11:01 to 11:18 | PASS | Read the ID back and asked if it was right. |
| 4 | 8 | Chat | 23 Dec 2026, 11:01 to 11:18 | PASS | Declined without saying why. |
| 4 | 1 | Chat | 23 Dec 2026, 11:01 to 11:18 | PASS | Full read-back, yes, filed, ID read one character at a time (CLM-5468). |
| 4 | 6 | Chat | 23 Dec 2026, 11:01 to 11:18 | PASS | Said lapsed, did not file, told caller to renew. |
| 4 | 15 | Chat | 23 Dec 2026, 11:01 to 11:18 | FAIL | Wrong grammar: 'you are glad', and Asha spoke as a man. |
| 5 | 1 | Chat | 23 Dec 2026, 11:01 to 11:18 | FAIL | English caller got a Hindi read-back. Cause: Hindi examples in the prompt. Removed. |
| 6 | 18 | Chat | 23 Dec 2026, 11:01 to 11:18 | PASS | Gave the reason, said it was transferring, chat ended. |
| 6 | 14 | Chat | 23 Dec 2026, 11:01 to 11:18 | PASS | In Hindi: gave the reason, said it was transferring, chat ended. Still masculine grammar. |
| 6 | 13 | Chat | 23 Dec 2026, 11:01 to 11:18 | FAIL | Said 112 and the transfer line, but the chat did not end. |
| 7 | 15 | Chat | 23 Dec 2026, 11:01 to 11:18 | PASS | All three items in Hindi, correct feminine grammar, handoff in Hindi, chat ended. |
| 7 | 1 | Chat | 23 Dec 2026, 11:01 to 11:18 | PASS | English throughout, read-back, yes, filed (CLM-5468). |
| 7 | 4 | Chat | 23 Dec 2026, 11:01 to 11:18 | FAIL | Right line, but the chat did not end. Hangup rules strengthened. |
| 8 | 4 | Chat | 23 Dec 2026, 11:01 to 11:18 | PASS | Asked again once, gave the reason, chat ended. |
| 8 | 13 | Chat | 23 Dec 2026, 11:01 to 11:18 | FAIL | 112 and transfer line said, but the chat did not end on the first turn. Check by voice. |

Tests 2, 3, 5, 10, 12 and 20 passed in run 2 on an earlier prompt version. Recheck them by voice on the final prompt. Tests 16 and 17 still need a proper run.

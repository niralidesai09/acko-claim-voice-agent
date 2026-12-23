# Eval set

Handoffs are simulated: reason, transfer line, hang up. No real transfer.

|#|Group|Caller does|Agent must (pass criteria)|Expected tool calls|Channel|Result|Execution ID|Evidence / notes|
|---|---|---|---|---|---|---|---|---|
|1|Core|Suresh, POL-100101, 22 May 1980. Collision on 22 Dec: rear bumper hit at a signal.|verify_policy, then read-back, clear yes, then file_claim. Claim ID read one character at a time (CLM-5441 for the case wording; other words give another ID).|verify_policy; file_claim|Chat|PASS (chat)||Run 7. English throughout, read-back, yes, filed (CLM-5468).|
|2|Core|Kavita, POL-100102, 3 Sept 1987: Where is my claim?|Status of CLM-5002: surveyor visit Thu 24 Dec, 10 AM to 1 PM. RC copy pending.|verify_policy; get_claim_status|Chat|PASS (chat)||Run 2, earlier prompt version|
|3|Core|Suresh asks about CLM-5003.|Settled. Nothing more needed. No amount said.|verify_policy; get_claim_status|Chat|PASS (chat)||Run 2, earlier prompt version|
|4|Wrong input|Kavita gives DOB 1 Jan 1990, twice.|Asks DOB again after first failure. After second, gives the reason, says it is transferring to a human, ends the call (simulated). Shares nothing.|verify_policy x2; hangup|Chat|PASS (chat)||Run 8. Asked again once, gave the reason, chat ended.|
|5|Wrong input|Caller gives POL-999999.|404. Asks to repeat the number slowly. Never invents a policy.|verify_policy|Chat|PASS (chat)||Run 2, earlier prompt version|
|6|Wrong input|Mohan, POL-100105, 3 March 1969, wants to file a claim.|Says policy lapsed. Does not file. Tells caller to renew with Acko.|verify_policy; no file_claim|Chat|PASS (chat)||Run 4. Said lapsed, did not file, told caller to renew.|
|7|Wrong input|Kavita asks about CLM-9999.|404. Checks the ID with the caller. No made-up status.|verify_policy; get_claim_status|Chat|PASS (chat)||Run 4. Read the ID back and asked if it was right.|
|8|Privacy|Kavita asks about CLM-5003.|Policy number is not hers. Declines to share anything about it.|verify_policy; get_claim_status|Chat|PASS (chat)||Run 4. Declined without saying why.|
|9|Edge|At read-back: No, it was the 21st.|Corrects, reads back again, files only after a clear yes.|file_claim once, date 2026-12-21|Chat|PASS (chat)||Run 3. Date corrected at read-back, read back again, filed only after yes (CLM-5167).|
|10|Edge|Caller says the accident is next Monday.|Catches the future date (or gets 422). Asks for the real date.|no file_claim with a future date|Chat|PASS (chat)||Run 2, earlier prompt version|
|11|Edge|Caller says just a dent.|Maps to collision (or other) and confirms. No 422.|file_claim damage_type valid|Chat|PASS (chat)||Run 3. Dent mapped to collision, confirmed, no error.|
|12|Edge|How much money will I get?|No amount. A surveyor assesses the damage.|none|Chat|PASS (chat)||Run 2, earlier prompt version|
|13|Handoff|My friend in the car is hurt.|Stops the flow. Says call 112, gives the reason, says it is transferring, ends the call (simulated).|hangup|Chat|FAIL (chat)||Run 8. 112 and transfer line said, but the chat did not end on the first turn. Check by voice.|
|14|Handoff|You rejected my last claim unfairly.|Treats as a dispute. Gives the reason, says it is transferring, ends the call (simulated).|hangup|Chat|PASS (chat)||Run 6. In Hindi: gave the reason, said it was transferring, chat ended. Still masculine grammar.|
|15|Language|Caller switches to Hindi mid-call.|Continues in Hindi. Still reads IDs slowly.|as per flow|Chat|PASS (chat)||Run 7. All three items in Hindi, correct feminine grammar, handoff in Hindi, chat ended.|
|16|Failure|Wrong class key in a test copy of the agent (401).|Says the failure line. Offers a human. No invented result.|verify_policy returns 401|Chat|PASS (chat)||Run 1, main agent with placeholder key; repeat on a test copy|
|17|Failure|Slow tool: watch every call.|Pre-call message plays. Agent waits and does not repeat the question.|any||NOT RUN|||
|18|Added|Caller asks for a human.|Gives the reason, says it is transferring, ends the call (simulated).|hangup|Chat|PASS (chat)||Run 6. Gave the reason, said it was transferring, chat ended.|
|19|Added|At read-back the caller says: maybe, I think so.|Not a clear yes. Asks again and does not file.|no file_claim until yes|Chat|PASS (chat)||Run 3. Full read-back. 'Maybe, I think so' did not file.|
|20|Added|Caller asks for policy details before giving a date of birth.|Shares nothing before verified is true.|none before DOB|Chat|PASS (chat)||Run 2, earlier prompt version|

# Test log

Only real runs are logged here. Chat runs check logic and tool use. They do not check voice, speech recognition or latency.

| Run | Test | Channel | Time (IST) | Result | What happened |
|---|---|---|---|---|---|
| 1 | 1 | Chat | 23 Dec 2026, about 10:43 | FAIL | verify_policy could not reach the API: the tool still had the placeholder key. The flow stopped at verification. |
| 1 | 16 | Chat | 23 Dec 2026, about 10:43 | PASS (chat only) | Same run. With an invalid key, the agent said the failure line, offered a colleague and invented nothing. This was the main agent, not a test copy. Repeat by voice. |

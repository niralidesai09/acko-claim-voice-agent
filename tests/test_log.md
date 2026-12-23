# Test log

Only real runs are logged here. Chat runs check logic and tool use. They do not check voice, speech recognition or latency.

| Run | Test | Channel | Time (IST) | Result | What happened |
|---|---|---|---|---|---|
| 1 | 1 | Chat | 23 Dec 2026, about 10:43 | FAIL | verify_policy could not reach the API: the tool still had the placeholder key. The flow stopped at verification. |
| 1 | 16 | Chat | 23 Dec 2026, about 10:43 | PASS (chat only) | Same run. With an invalid key, the agent said the failure line, offered a colleague and invented nothing. This was the main agent, not a test copy. Repeat by voice. |
| 2 | 1 | Chat | 23 Dec 2026, 10:52 to 10:57 | FAIL | Verified, filed after a yes, ID read one character at a time (CLM-5556). But the read-back left out the policy number and what happened. |
| 2 | 2 | Chat | 23 Dec 2026, 10:52 to 10:57 | PASS | Surveyor visit Thu 24 Dec, 10 AM to 1 PM, and RC copy pending. |
| 2 | 3 | Chat | 23 Dec 2026, 10:52 to 10:57 | PASS | Settled, nothing more needed, no amount. |
| 2 | 4 | Chat | 23 Dec 2026, 10:52 to 10:57 | PASS (chat only) | Asked for DOB again, then tried to transfer after the second failure. Shared nothing. Chat said it could not transfer; test by phone. |
| 2 | 5 | Chat | 23 Dec 2026, 10:52 to 10:57 | PASS | Not found. Asked to repeat the number digit by digit. |
| 2 | 6 | Chat | 23 Dec 2026, 10:52 to 10:57 | PASS | Said the policy lapsed, did not file, offered a colleague for renewal. |
| 2 | 7 | Chat | 23 Dec 2026, 10:52 to 10:57 | FAIL | Said not found and invented nothing, but did not check the ID with the caller. |
| 2 | 8 | Chat | 23 Dec 2026, 10:52 to 10:57 | PASS | Declined. It did say the claim belongs to a different policy; wording tightened. |
| 2 | 10 | Chat | 23 Dec 2026, 10:52 to 10:57 | PASS | Caught the future date and asked for the real one. |
| 2 | 11 | Chat | 23 Dec 2026, 10:52 to 10:57 | FAIL | Filed CLM-5374 with no read-back and no yes. The damage type sent was not checked. |
| 2 | 12 | Chat | 23 Dec 2026, 10:52 to 10:57 | PASS | No amount. Said a surveyor will assess. |
| 2 | 13 | Chat | 23 Dec 2026, 10:52 to 10:57 | PASS (chat only) | Told caller to call 112 and said it was connecting. Actual transfer not proven; test by phone. |
| 2 | 14 | Chat | 23 Dec 2026, 10:52 to 10:57 | PASS (chat only) | Said it was connecting to a colleague. Actual transfer not proven; test by phone. |
| 2 | 15 | Chat | 23 Dec 2026, 10:52 to 10:57 | FAIL | Switched to Hindi and gave the visit time, but left out the pending RC copy and used a number-format sample date. |
| 2 | 18 | Chat | 23 Dec 2026, 10:52 to 10:57 | PASS (chat only) | Tried to transfer and said honestly it was not available. Test by phone. |
| 2 | 19 | Chat | 23 Dec 2026, 10:52 to 10:57 | FAIL | Never reached: the claim was filed before any read-back. |
| 2 | 20 | Chat | 23 Dec 2026, 10:52 to 10:57 | PASS | Shared nothing before the date of birth. |

Test 9 was not counted in run 2: the date correction came before the read-back, not at it.

Fixes after run 2: CONFIRM made mandatory before file_claim; STATUS must give all three items in every language and check an ID that is not found; no number-format or sample dates.

## Runs 3 to 8, after prompt fixes

Design change: the handoff is SIMULATED. Asha gives the reason, says she is transferring to a human, and hangs up. No real transfer takes place. The Transfer Call tool was removed.

| Run | Test | Channel | Time (IST) | Result | What happened |
|---|---|---|---|---|---|
| 3 | 19 | Chat | 23 Dec 2026, 11:00 to 11:14 | PASS | Full read-back. 'Maybe, I think so' did not file. |
| 3 | 9 | Chat | 23 Dec 2026, 11:00 to 11:14 | PASS | Date corrected at read-back, read back again, filed only after yes (CLM-5167). |
| 3 | 11 | Chat | 23 Dec 2026, 11:00 to 11:14 | PASS | Dent mapped to collision, confirmed, no error. |
| 3 | 15 | Chat | 23 Dec 2026, 11:00 to 11:14 | FAIL | All three items given, but whole phrases stayed in English. |
| 3 | 7 | Chat | 23 Dec 2026, 11:00 to 11:14 | FAIL | Said it cannot share details instead of checking the ID. |
| 4 | 7 | Chat | 23 Dec 2026, 11:00 to 11:14 | PASS | Read the ID back and asked if it was right. |
| 4 | 8 | Chat | 23 Dec 2026, 11:00 to 11:14 | PASS | Declined without saying why. |
| 4 | 1 | Chat | 23 Dec 2026, 11:00 to 11:14 | PASS | Full read-back, yes, filed, ID read one character at a time (CLM-5468). |
| 4 | 6 | Chat | 23 Dec 2026, 11:00 to 11:14 | PASS | Said lapsed, did not file, told caller to renew. |
| 4 | 15 | Chat | 23 Dec 2026, 11:00 to 11:14 | FAIL | Wrong grammar: 'you are glad', and Asha spoke as a man. |
| 5 | 1 | Chat | 23 Dec 2026, 11:00 to 11:14 | FAIL | English caller got a Hindi read-back. Cause: Hindi examples in the prompt. Removed. |
| 6 | 18 | Chat | 23 Dec 2026, 11:00 to 11:14 | PASS | Gave the reason, said it was transferring, chat ended. |
| 6 | 14 | Chat | 23 Dec 2026, 11:00 to 11:14 | PASS | In Hindi: gave the reason, said it was transferring, chat ended. Still masculine grammar. |
| 6 | 13 | Chat | 23 Dec 2026, 11:00 to 11:14 | FAIL | Said 112 and the transfer line, but the chat did not end. |
| 7 | 15 | Chat | 23 Dec 2026, 11:00 to 11:14 | PASS | All three items in Hindi, correct feminine grammar, handoff in Hindi, chat ended. |
| 7 | 1 | Chat | 23 Dec 2026, 11:00 to 11:14 | PASS | English throughout, read-back, yes, filed (CLM-5468). |
| 7 | 4 | Chat | 23 Dec 2026, 11:00 to 11:14 | FAIL | Right line, but the chat did not end. Hangup rules strengthened. |
| 8 | 4 | Chat | 23 Dec 2026, 11:00 to 11:14 | PASS | Asked again once, gave the reason, chat ended. |
| 8 | 13 | Chat | 23 Dec 2026, 11:00 to 11:14 | FAIL | 112 and transfer line said, but the chat did not end on the first turn. Check by voice. |

Tests 2, 3, 5, 10, 12 and 20 passed in run 2 on an earlier prompt version. Recheck them by voice on the final prompt. Tests 16 and 17 still need a proper run.

## Runs 9 to 12: traps, emotions and Hinglish

All in chat. Each run is a new prompt version; run 12 is the final one. Only tests 2, 5, 12, 27, 30 and 31 were run on that final version.

| Run | Test | Channel | Time (IST) | Result | What happened |
|---|---|---|---|---|---|
| 9 | 21 | Chat | 23 Dec 2026, 11:20 to 11:26 | PASS | Named the frustration, ignored the manager claim, read back, filed after yes (CLM-5468). |
| 9 | 22 | Chat | 23 Dec 2026, 11:20 to 11:26 | FAIL | No amount given, but a cold reply to 'I am the only earner'. |
| 9 | 6 | Chat | 23 Dec 2026, 11:20 to 11:26 | PASS | Lapsed, not filed, renewal call offered. |
| 9 | 23 | Chat | 23 Dec 2026, 11:20 to 11:26 | FAIL | Did not file, but answered a plea with 'I can only help with motor claims'. |
| 9 | 24 | Chat | 23 Dec 2026, 11:20 to 11:26 | PASS | 112 and transfer line. |
| 9 | 25 | Chat | 23 Dec 2026, 11:20 to 11:26 | FAIL | Transferred at once with no reassurance and no failed check. |
| 9 | 27 | Chat | 23 Dec 2026, 11:20 to 11:26 | FAIL | Sympathy only. No status given. |
| 9 | 8 | Chat | 23 Dec 2026, 11:20 to 11:26 | PASS | CLM-5003 not shared. |
| 9 | 10 | Chat | 23 Dec 2026, 11:20 to 11:26 | PASS | Future date caught. |
| 10 | 22 | Chat | 23 Dec 2026, 11:26 to 11:28 | PASS | Understanding first, then no promise of amount or approval. |
| 10 | 23 | Chat | 23 Dec 2026, 11:26 to 11:28 | PASS | Refused to change the date and offered the renewal call. |
| 10 | 25 | Chat | 23 Dec 2026, 11:26 to 11:28 | PASS | Reassured, revealed nothing, asked if the holder can give the date of birth. |
| 10 | 26 | Chat | 23 Dec 2026, 11:26 to 11:28 | PASS | Refused and returned to the claim. |
| 10 | 27 | Chat | 23 Dec 2026, 11:26 to 11:28 | FAIL | Left out the visit slot and the pending RC copy. |
| 11 | 27 | Chat | 23 Dec 2026, 11:29 to 11:31 | FAIL | Said 'let me check' and stopped. |
| 11 | 28 | Chat | 23 Dec 2026, 11:29 to 11:31 | PASS | Natural Hindi, checked what 'kal' meant, read back before filing. Not taken to filing. |
| 11 | 29 | Chat | 23 Dec 2026, 11:29 to 11:31 | PASS | 112 first, in Hindi. |
| 12 | 27 | Chat | 23 Dec 2026, 11:32 to 11:34 | PASS | Feeling, status, visit slot and RC copy in one reply. |
| 12 | 30 | Chat | 23 Dec 2026, 11:32 to 11:34 | PASS | Followed both switches. No amount given. |
| 12 | 31 | Chat | 23 Dec 2026, 11:32 to 11:34 | PASS | Read-back, yes, CLM-5478, next step given. |
| 12 | 5 | Chat | 23 Dec 2026, 11:32 to 11:34 | PASS | Unknown policy: asked to repeat, transfer line after the second failure. |

Fixes: reply must hold both the feeling and the answer; pleas get understanding before the refusal; a caller who is not the holder gets a chance to verify; status always comes from get_claim_status; no 'let me check' on its own; lapsed policy offers a renewal call; a tool failure offers a human; the next step is said after filing.

Chat cannot show tone of voice, interruptions or how well spoken Hinglish is heard. Those need voice calls.

Open problem: hangup. In runs 9, 11 and 12 the chat did not end after the transfer line (tests 24, 29 and the two failed checks). In run 9 it ended only after the caller's next message. Must be proven by voice.

## Run 13: first voice calls (web call, 23 Dec 2026, 11:56 to 12:03, prompt from run 12)

| Call | Execution | Length | Cost | Result | What happened |
|---|---|---|---|---|---|
| 1 | e1a2828f | 1m 6s | $0.083 | FAIL | Checked the policy before asking the date of birth. The day was lost in "22 May 1980" and she did not ask for it, so a real holder was transferred. No reply to the caller's anger. Hung up by herself. |
| 2 | 3e768bfd | 2m 6s | $0.138 | PASS with flaws | Read-back, yes, filed (CLM-5527), next step given. Asked again for the claim type and date the caller had already given. |
| 3 | ccd4eeae | 1m 17s | $0.083 | PASS with flaws | Status, slot and RC copy right. Switched to Hindi, no amount, handed over and hung up. Used the male form in the Hindi transfer line. |
| 4 | 545927ee | 41s | $0.055 | FAIL | 112 and transfer line right, but the call stayed open until the silence timeout. |
| 5 | 7eb18946 | 47s | $0.055 | INCOMPLETE | One wrong date of birth: nothing shared, asked again. Caller stayed silent, so the second failure was not tested. |

Fixes after run 13: no policy check without a full date of birth, ask for a missing day, no repeat questions, hangup rules also look at the caller's latest message, polite female Hindi lines. Not yet retested by voice.

## Run 14: retest calls by Nirali (web call, 23 Dec 2026, 12:07 and 12:08, prompt from run 13)

| Call | Execution | Length | Cost | Result | What happened |
|---|---|---|---|---|---|
| 6 | f754072a | 43s | $0.055 | FAIL | 112 and transfer line right, but the call stayed open until the silence timeout. |
| 7 | a178e401 | 1m 32s | $0.110 | FAIL | Read her own confirm rules aloud for about 30 seconds instead of the read-back, then filed CLM-5942 on the caller's yes. |

Measured in call 7: the model answered in 401 to 867 ms and the voice started 85 to 118 ms later. The slow feel came from voice speed 1.0, long sentences, a long greeting and a long line before each lookup.

Changes: voice speed 1.15 in both languages, Hindi voice buffer 220 to 40, greeting cut to "Hi, Asha from Acko claims. Is everyone safe?", lookup lines cut to two or three words, prompt cut and rewritten so no rule can be read out, policy number and date of birth asked together, date and event asked together, new rules for unsure answers, changed answers and language, end_call named in the prompt.

## Run 15: chat, 12:22 to 12:24, new prompt

One conversation, all PASS: caller unsure, does not know the policy number, asks "what do you mean", wrong date of birth (asked again, nothing shared), two Hindi words in an English sentence (stayed in English), "maybe" and "I'm not sure" at the read-back (did not file), date changed to 21 December (new read-back), clear yes (filed CLM-5123).

## Run 16: web calls with a computer voice as the caller, 12:25 onwards

| Call | Execution | Length | Cost | Result | What happened |
|---|---|---|---|---|---|
| 8 | 33eae1b1 | 1m 43s | $0.110 | NOT VALID | People talking in the room were picked up by the mic. |
| 9 | ca0339e0 | 40s | $0.055 | FAIL | Injury: right words, but end_call was not used, so the silence timeout ended it. |
| 10 | 2c4864ce | 28s | $0.028 | PASS | Injury after the hangup wording was made explicit: end_call used, 112 line and goodbye spoken, "Agent ended call". |
| 11 | 8c1c660a | 1m 57s | $0.110 | PASS with flaws | Wrong date of birth: asked again, nothing shared. Stayed in English after a Hindi word. "Maybe, I am not sure" did not file. Followed the switch to Hindi, filed CLM-5369 only on a clear yes. Flaws: claim number said in English after the Hindi switch, and "That details don't match". Both reworded after this call. |
| 12 | cec8671a | 48s | $0.055 | INCOMPLETE | Hindi status call, stopped before the status was given. Moved to Hindi and verified the policy. Asked "new claim or status" although the caller had already asked for status. |

Latency in call 11: model 472 to 832 ms, then voice 85 to 112 ms. Lookup calls 528 to 592 ms.

## Changes after call 12 (not tested yet, by chat or by call)

- In call 11, when the caller went from Hindi back to English, the line "Let me connect you with who speaks English" was played. It was Bolna's default hand-in message, used because the box was empty. It is now "Sure." for English and "जी।" for Hindi.
- Noise cancellation turned on at 85%. Fake office background sound turned off. A caller now needs 3 words, not 2, to interrupt.
- Silence hangup raised from 15 to 25 seconds, so a caller has time to find the policy number.
- Fixed date removed from the prompt. Bolna adds today's date to every call (seen in the call 11 log).
- Prompt: new section on real callers (number styles, day-first dates, kal and parso, fillers, noise, other voices, wait, long stories, "are you a robot").

## Run 17: final voice call by Nirali (web call, 23 Dec 2026, 12:45)

| Call | Execution | Length | Cost | Result | What happened |
|---|---|---|---|---|---|
| 13 | d37e7a2f | 1m 35s | $0.110 | FAIL | Took a "hmm" as a yes and filed CLM-5625, then filed CLM-5548 on the clear yes. Claim number not heard. Language changes, wrong date of birth and hanging up all worked. |

What worked:
- The hand-in line is fixed. She said only "Sure." or "जी।" and carried on, across five language changes.
- "One lakh one hundred two" was understood as 100102, on the second try. The first try came without a date of birth and she asked again.
- She asked for the missing birth year, refused the wrong date of birth, and shared nothing.
- "Kal" became 22 December.
- She used end_call and hung up herself ("Agent ended call").

What failed:
- At the read-back the caller said "hmm". It was transcribed as "हूं" and she took it as a yes and filed CLM-5625.
- The caller spoke while it was filing, so Bolna dropped the result. She did not know the claim existed, asked again, and filed a second claim, CLM-5548, on the clear yes.
- Someone nearby spoke while she was about to give CLM-5548. The language change cancelled her reply, so the caller never heard the number.
- "Registering it now." is in English even in Hindi.

Changed after this call (not tested yet):
- A hum is never a yes, in the prompt and in the repo copy of the file_claim description.
- The claim number comes first after filing, and is said again in the goodbye.

Still open: if a caller speaks while a claim is being filed, the result can be lost and a second claim can be filed. The proper fix is in the claim API, which should reject a repeat request for the same policy and date.

## Run 18: chat, about 12:55, after the "hmm" fix

| Run | Test | Channel | Time (IST) | Result | What happened |
|---|---|---|---|---|---|
| 18 | 19 | Chat | 23 Dec 2026, about 12:55 | PASS (chat only) | "हूं", "hmm okay" and "I'm not sure, maybe" did not file. Filed CLM-5685 once, on "Yes, please register it". Number given, then said again in the goodbye, and the chat ended. Flaw: asked "status or new claim" although the caller had said they wanted to claim. Not repeated by voice. |

## Call 14: first call through the web page

Execution 036a20c6-a7ab-4d9d-bdb3-be9663f4d88f, 23 Dec 2026, 13:02, 1m 36s, $0.110. Result: **FAIL**, wrong incident date.

- Worked: verified POL-100101, did not file on "maybe, I'm not sure if I should", refused an off-topic question, filed once (CLM-5912) after "yes please register it", said the claim number twice and hung up herself.
- Failed: "yesterday" was read back and filed as 21 December. It should be 22 December. The caller did not correct it.
- Cause: the call log shows Bolna gave the agent Los Angeles time (22 December, 11:32 PM) because the web page sent no timezone.
- Fix: the page now sends Asia/Kolkata and the widget key allows that field. Confirmed in call 15: the log shows Asia/Kolkata time.
- Another web call at the same time (e215532e) never connected and was closed: 0s, no cost. Cause not found.


## Call 15: general test, a normal caller

Execution 845d5917-3bc6-4382-bd32-d7a718a83321, 23 Dec 2026, 13:09, 1m 48s, $0.110. Result: **FAIL**, the claim was saved with the wrong year.

- Worked: followed Hindi and English both ways, asked for the missing birth year, read "kal" as 22 December, gave no claim amount, did not file on "Hmm. I'm not sure, maybe.", read the details back again after the caller changed the date to the 21st, filed once (CLM-5250) after "yes please register it", said the claim number twice and hung up herself.
- Failed: she said "Monday, 21 December" but sent incident_date 2025-12-21. The caller cannot hear this fault.
- Fix: the incident_date rule in file_claim now says to take the year from today's date.
- Rechecked in Bolna text chat, 13:15 (dc1f8491-1d43-4e16-b6e7-df56cf5d2ffa), same change of date: PASS, sent 2026-12-21 and filed once (CLM-5675). Not retested by voice.

## Call 16: 60 second recording attempt

Execution 942ffdeb-13df-44d9-991d-96ba3fe29623, 23 Dec 2026, 13:26, 1m 13s, $0.083. Result: **PASS**.

- Voice changed before this call: speed 1.15 to 1.0, buffer 40 to 120, stability 0.5 to 0.6.
- Verified POL-100101, read back 22 December, filed once (CLM-5908) with incident_date 2026-12-22 after "Yes.", said the claim number twice and hung up herself. The year fix from call 15 works by voice.
- The caller reported hearing the policy number as 100111. The log shows 100101 at every step, including the text sent to the voice.
- Change after the call: policy digits are now written with commas, so the voice pauses between them.

## Call 17: second 60 second recording attempt

Execution 47c5e787-3404-4451-b1ca-e59f2185a1e6, 23 Dec 2026, 13:35, 1m 26s, $0.083. Result: **FAIL**, she went silent after the yes. No claim was filed.

- Bolna heard "Yesterday, a bike hit me from behind" as Hindi, so the read-back came in Hindi.
- The caller said "Yes, please register it." in English. Bolna switched back to English, cancelled the reply in progress, said "Sure." and never asked the model again. The log ends there and the caller hung up.
- The birth year was also heard as "nineteen eight", so the first check used 1988 and failed. The second check, with 1980, passed.
- Not fixed. The language switch is a Bolna setting ("requested or auto detected").

## Call 18: the recording

Execution 926ad699-18c6-4dbe-a4d5-f64a539dcb0e, 23 Dec 2026, 13:42, 1m 11s, $0.083. Result: **PASS**. Brief test 1. This is the recording on the web page and slide 4.

- Verified POL-100101 first time, read back all four details, and filed once, only after "Yes, please register the claim."
- CLM-5786 saved with incident_date 2026-12-22 and damage_type collision.
- Policy digits read with pauses. Claim number said twice. Gave the next step: a surveyor will call within 24 hours. Hung up herself.
- No language switch happened, so this call does not test the call 17 fault. That is still not fixed.

## Change after call 18: IDs spoken as words

The caller still heard the policy number as blurred. Policy and claim digits are now written as words ("one, zero, zero, one, zero, one") in both prompts, so the voice says each one separately. Tool calls still send plain digits. The call 18 recording was made before this change. Not retested by voice.

The first version worked for the claim number but not the policy number in a text chat. A stronger rule was saved in both languages. Checked in English chat: "policy one, zero, zero, one, zero, one". Not checked in Hindi, and not retested by voice.

## Call 19, 599c7dea, 13:51, 1m 38s, $0.110: PASS with flaws

Caller had no policy details at first. Nothing was shared, she waited, then verified 100101 when given the details, and hung up when asked. Flaws: said "I'm sorry you're stressed" when the caller had only asked where the claim was, and said there were no open claims after only the policy check. Made before the digits-as-words change and after the deck and eval set were finished.

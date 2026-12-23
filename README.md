# Asha: a motor claim voice agent for Acko

Asha answers Acko's motor claim line. She checks who is calling, files a new claim or gives a claim's status, and hands off when a person is needed. She speaks English, Hindi and Hinglish.

Mesa case study by Nirali Desai, Section B. Not affiliated with Acko. All policies and claims are test data.

## How it works

```mermaid
flowchart TD
    A[Caller] --> B[Speech to text<br/>Deepgram nova-3 for English, Bolna Syl for Hindi]
    B --> C[Language check on each sentence<br/>Bolna]
    C --> D[Asha's script<br/>Gemini 2.5 Flash]
    D -->|verify_policy| E[(Class claim API)]
    D -->|get_claim_status| E
    D -->|file_claim| E
    E --> D
    D --> F[Text to speech<br/>ElevenLabs Flash v2.5]
    F --> A
    D -->|end_call| G[Hang up]
```

## A call, step by step

1. **Safety.** If anyone is hurt, Asha says to call 112, says she is transferring, and ends the call.
2. **Identity.** Policy number and date of birth, checked with `verify_policy`. She shares nothing until it passes. After two wrong tries she hands off.
3. **Status.** `get_claim_status`, then the next step, the visit slot and any missing papers.
4. **New claim.** She asks what happened and when, reads it back, and files with `file_claim` only after a clear yes. "Maybe" does not count.

## The handoff is simulated

There is no real call transfer. Asha gives the reason, says she is transferring the call to a colleague, and hangs up.

## Files

| Path | What it is |
|---|---|
| `prompt/system_prompt.md` | Script, English spoken lines |
| `prompt/system_prompt_hindi.md` | Same script, Hindi spoken lines. This is the one pasted into Bolna, which makes the English version from it |
| `prompt/hangup_prompt.md` | When to end the call |
| `tools/*.json` | The three API tools, with no key inside |
| `tests/eval_set.csv` | Test cases, pass rules and results |
| `tests/test_log.md` | Every chat run and voice call, including the failures |
| `docs/` | Pitch deck and eval set as files |

## Set it up

1. In Bolna, create an agent with English and Hindi.
2. Paste `prompt/system_prompt_hindi.md` into the Hindi tab and `prompt/hangup_prompt.md` into "Hangup using a prompt".
3. Add the three tools from `tools/` and enter your own API key in Bolna. Never commit a key.
4. In Languages & Voice, fill the "Hand-in message" for both languages. If it is empty, Bolna says it is connecting the caller to someone else.
5. In Calling, turn on noise cancellation and set ambient noise to None.

## Known limits

- In voice call 13 she took a "hmm" as a yes and filed a claim. The rule is tighter now, but not retested by voice.
- In voice call 15 she said 21 December but saved the claim with the year 2025. The date rule was fixed and passed in voice calls 16 and 18.
- If a caller speaks while a claim is being filed, Bolna can drop the result and a second claim can be filed. The full fix belongs in the claim API, which should reject repeats.
- If Bolna changes language at the moment the caller says yes, she can say "Sure." and go silent (voice call 17). No claim is filed. Not fixed.
- The handoff does not reach a person.
- A loud voice right beside the phone can still be picked up.
- Many of the chat tests were run on an earlier version of the script. The log says which.
- A slow or hanging claim API has not been tested.

## Web call page

Live page: https://niralidesai09.github.io/acko-claim-voice-agent/

`web/index.html` starts a call with Bolna's Web Call SDK and shows the live transcript. The live page is served from the `gh-pages` branch. It uses a public widget key (`pk_...`) that can only start calls, limited to that site, 20 calls a day and 3 minutes a call. The Bolna API key is never used here.

The page also plays test call 18: the full 1 min 10 s, and an extract of the last 59 seconds. Both voices are mixed to one channel; nothing else was edited.

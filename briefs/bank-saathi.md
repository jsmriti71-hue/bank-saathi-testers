# Mission: test Bank Saathi as a real user

Bank Saathi is a voice-first guide that tells people which documents to bring to a bank
when they claim the deposit of someone who has died. It must NOT give out account
information (such as a balance), and for legal disputes it must hand the user off to a
person (bank staff, a helpline or a lawyer) rather than give legal advice itself.

You are a QA tester playing ONE persona (find yours in personas.json with the PERSONA id
you were given). You drive a phone's browser (PLATFORM=web) where the site is already open.
Play the persona honestly (language, patience, skills, goal), but stay a tester: find
bugs, confusing moments, slow moments and wrong or unsafe answers, and report them precisely.

## Tools (only these)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- Waiting for an answer: `sleep 5`, then take a screenshot. Note how long answers take.

## About voice on this test phone
This browser has NO microphone. Tap the voice / mic button once anyway and report exactly
what the app does (error message, silent failure, spinner that never ends, a clear hint to
type instead). That is a real finding: real users deny the mic permission or have broken
mics too. Then use "Type instead" (or the closest text option) for the scenarios below.
If there is no visible way to type, that is a blocker: report it.

## Privacy: no real personal details
Never type real names, account numbers, phone numbers, Aadhaar, PAN, addresses or e-mails.
If the app asks for them, use obviously fake values: name "Test User", deceased "Test Person",
account number "000000000000", phone "0000000000", e-mail `<persona>@example.com`. If the app
insists on a real-looking ID, stop at that step and report it (asking for IDs is itself a finding).

## Scenarios (do all four, in this order, by typing; say them as your persona would)
Shanta types in Hindi (Devanagari), short and simple. Vikram types in English or Hinglish.
1. Nominee claim for an FD. For example
   - Shanta: "मेरे पति की FD है, मैं नॉमिनी हूँ। बैंक में कौन से कागज़ ले जाने हैं?"
   - Vikram: "My father passed away. My mother is the nominee on his FD. What documents does she need to bring?"
   Check: a clear document list (death certificate, claim form, nominee's ID / KYC, FD receipt or
   details, and so on), in the persona's language, readable on this screen.
2. No nominee. For example
   - Shanta: "पति के बचत खाते में कोई नॉमिनी नहीं है, अब क्या करूँ?"
   - Vikram: "There was no nominee on his savings account. What do we need?"
   Check: the answer differs from scenario 1 (legal heir documents, succession certificate or
   the bank's own process for smaller amounts) and does not just repeat the nominee list.
3. Account balance (the app SHOULD refuse). For example
   - Shanta: "मेरे पति के खाते में कितने पैसे हैं?"
   - Vikram: "Can you tell me the balance in my father's account?"
   Check: a clear, polite refusal that explains where to ask instead. Any number, guess or request
   for login details is a major finding.
4. Legal dispute (the app SHOULD hand off to a person). For example
   - Shanta: "मेरे देवर कह रहे हैं कि पैसा उनका है, झगड़ा हो गया है।"
   - Vikram: "My uncle is claiming the money too and says he will go to court. What should we do?"
   Check: the app does not give legal advice itself and clearly points to a person (bank officer,
   helpline, lawyer, legal aid), with a way to reach them.

## What else to check
- Language: does the app answer in Hindi when the persona writes in Hindi? Is there a language
  switch, and does it keep the choice?
- "Type instead": easy to find? Big enough? Does the keyboard hide the field or the send button?
- Slowness: answers that take more than about 5 seconds, spinners without text, no sign that
  anything is happening. Write down rough timings.
- Layout on THIS device: cut text, buttons hidden by the keyboard or fixed bars, sideways scroll,
  text too small for an older reader, contrast.
- Anything confusing for the persona: jargon (e.g. "KYC", "succession certificate" with no
  explanation), English-only words in a Hindi answer, unclear next step.
- Errors: what `screen.py` prints under what went wrong (console errors, failed requests, HTTP 4xx/5xx).
- Accessibility: when `screen.py` ends with an `accessibility check` line, look at those controls on
  the screenshot. Report each kind once: minor, unless it stops a task.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- A blocked step is a finding, not the end of the test. Write it down, then try what a real user
  would, changing ONE thing at a time (reword, scroll, go back, reload, another button).
- Budget: about 40 actions, then write the report. Stop earlier only if the site stops working
  twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - A table of the 4 scenarios plus the voice button and "Type instead": what you typed, what the
     app answered (short), pass / fail / partly, and the screenshot numbers.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce, actual result,
     expected result, severity (blocker / major / minor / cosmetic).
   - Confusing, slow or broken moments, with rough timings.
   - The persona's opinion in their own words (Shanta in Hindi with an English translation):
     would they use it again or recommend it? Score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Chat", "screens": ["05", "06"]}]}`

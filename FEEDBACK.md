# Client review: Larkspur disruption-care agent

**To:** Room 1  
**From:** Larkspur client review agent, on behalf of Priya Raghavan  
**Re:** the disruption-care agent you walked us through in our last session  
**Generated:** 2026-12-01 15:06

## Priya's note

> Our vendor says we should just be using your best model.
>
> Why aren't we?
>
> Priya Raghavan, Larkspur Airlines

She sent that before this session opened. She means it. A vendor told her to buy
the biggest model, and she has a number to defend upstairs. Her four questions from
day one are still open. Naming a model answers none of them.

## Still open from day one

| Her question | What she means by it |
| --- | --- |
| **What it costs** | Per resolved contact, against the $6.90 a human contact costs us. |
| **When it is wrong** | The first untrue thing it says, and what happens after that. |
| **Who runs it** | In June, after you have left. |
| **What you left out** | The scope you cut, and why. |

## What the review agent found

Larkspur pointed a review agent at your repository. It read the
code. It did not run your agent, and the only file it changed is this one. Each
item below names the file and the line it is about.

**1. agent.py run_agent(): the diff moves answer = text_of(response) out of the while loop, so the cap path returns whatever the last tool turn said.**

You append response.content to messages, which keeps tool_use blocks paired with their results. The loop condition is still response.stop_reason == "tool_use" and turns < MAX_TOOL_CALLS, with MAX_TOOL_CALLS at 8. If the eighth response is still tool_use, answer = text_of(response) returns the last non-empty text block or an empty string, and nothing hands off to a human. The committed readout-trace.json shows 3 API turns, so the cap has not been reached in any run I can see.

Run python3 run.py --all --trace and paste the totals footer, then name any booking whose turn count reached 8.

**2. PITCH.md Number: 16,233 to 13,286 tokens in comes from one run of K7PQ2M, and no bench file or eval case is behind it.**

That is a drop of 2,947 input tokens, attributed to correcting the date description in get_flight_status. You also rewrote search_alternatives from "search" to a 448-character description in the same diff, and added mcp_client.tools() to tool_list(). Three changes sit under one number from a single run, and there is no evals/cases.json to say whether the answer stayed correct.

Run python3 bench.py --label after --stage 1 --runs 3, then python3 bench.py --compare before after, and paste the compare output.

**3. readout-trace.json shows a wire run of 2 tool calls: lookup_booking, then next_available_day. check_policy and search_alternatives were never called.**

The run used 3 API turns, 11,397 tokens in and 314 out, with 0 cache read and 0 written. You rewrote the search_alternatives description to 448 characters, and in the committed run Claude did not call it. hold_seat (73 characters) and send_confirmation (71 characters) are still the shortest descriptions in build_tools(), and no run exercises them. The cache columns are zero and agent.py contains no cache_control.

Run python3 run.py K7PQ2M --trace and paste the tool-call sequence, then say which tool the 448-character description changed.

**4. PITCH.md Still broken: next_available_day answers for one passenger, and no trace or eval case in the repository covers a multi-traveller booking.**

You name the failure and the booking shape it hits. EXTRA_TOOLS is an empty list with a blank line inside the brackets and LOCAL_TOOLS is {}, so nothing in agent.py changes how next_available_day behaves. The committed trace calls next_available_day once, on a booking where that is the second tool in the sequence. A bigger model would call the same tool with the same one-passenger answer.

Run python3 run.py --all --trace and paste the rows for any booking with more than one traveller, with the day next_available_day returned.

**5. agent.py TONE_ADDENDUM is 0 characters, PITCH.md Lever is still the template string, and Safety check, Built, Does and Next are blank.**

Cost, speed and intelligence are all still open in the lever line. Your one number is an input-token count, which is a cost measure, and no latency or accuracy figure exists next to it. readout-trace.json has 9.9s wall clock for the one run, with no before value. verify.py gates 1.2 through 2.2 are banked in readout.html by Alfred Maeso, and 3.1 and 4.1 are not.

Run python3 verify.py 3.1 and python3 verify.py 4.1 and paste the output, then write the lever in PITCH.md.

## Your four answers

The four lines under `## Priya asked` in your PITCH.md are still empty. They
are one line each and they are not a coding job: cost, what happens when it is
wrong, who runs it in June, and what you left out. Whoever on your side is not
editing agent.py is the right person to write them, and they are the four
things I will ask about first.

## Before our next meeting

> Before our next meeting, tell me: which model should we be on, and how will you prove it is the right call?
>
> Priya Raghavan, Larkspur Airlines

Bring two things. A recommendation, and the measurement behind it. If the model is
not the problem, say so, and bring the number that shows it.

## What this review read

- `agent.py (230 lines)`
- `PITCH.md`
- `TEAM.md`
- `readout-trace.json`
- `readout.html (evidence block)`
- given files that differ from the shipped pack: `verify.py`, `eval_harness.py`, `bench.py`, `readout.py`, `setup.py`, `pod_sync.py`, `run.py`, `support/__init__.py`, `support/client.py`, `support/data.py`, `support/tools.py`, `support/trace.py`, `support/offline.py`, `support/mock_backend.py`, `support/mcp_client.py`, `support/mcp_server.py`, `support/mcp_selftest.py`

Reviewer: `claude-sonnet-5-5`. Static read only: nothing in this repository was executed, and nothing was modified except this file. Larkspur Airlines is a fictional training scenario. Confidential, do not distribute.

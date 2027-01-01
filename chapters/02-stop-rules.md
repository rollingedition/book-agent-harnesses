---
chapter_id: stop-rules
---

# Stop the loop when it's done or stuck

By the end of this chapter you can say why any run stopped, from the one word the harness records for it, and add the two rules that end a run which has stopped making progress.

[Chapter 1](#tools-and-a-loop) built a loop that ends a run in one of three ways: the model calls `finish`, the run reaches its step cap of 8, or the model gives no call twice. That covers a model that finishes. It doesn't cover a model that keeps sending the same edit, which is what an edit that can't find its text invites. Chapter 1's tools have no edit, so that case comes from the book's task set. A task set is a fixed collection of jobs, each with a way to check the result, that an agent is run on to measure how well it works. Keeping it fixed makes different versions of the agent comparable. This one holds the 20 tasks that [testing the agent](#testing-the-agent) scores, first recorded with [tool set v1](#tool-schemas), whose tools include edits.

In the running case, unitcraft, a small units library whose visible suite gives a count after each change, a run stuck on one edit goes to the cap, and the only record of its end is that the cap ended it. Each lost step is a model call and a line in the transcript that a reviewer has to read. This chapter names the ways the loop ends a run, adds two rules that end a stuck run early, and measures what they do on the task set.

## Ways a run ends {#ways-to-end}

Every run ends for one stated reason, and the harness writes it down. In this book, `ended` is the field in the record of an agent's run that says why the run stopped: the agent said that it had finished, for example, or it reached the step limit, or it kept repeating the same call. Two of the reasons are the model's choice: it calls `finish` to end the run, or it calls `ask_user` with a question for the person. Three are limits the harness sets: the step budget, the repeated-call rule and the no-progress rule. The sixth, `no_tool_call`, is set by a model that gives no call. The loop sets these six, and [permission gates](#permission-gates) adds a seventh in chapter 6. The table lists the six.

| `ended` | Set when | Shown by |
| --- | --- | --- |
| `finish` | the model calls `finish`, which ends the run | the task-set counts |
| `ask_user` | the model calls `ask_user` with a question, and no change is made | the task-set counts |
| `step_cap` | the run reaches its step budget | `budget-stops-a-loop` |
| `repeated_call` | the same call comes three times in a row | `repeated-call-stops` |
| `no_progress` | two edits in a row leave the test counts where they were | `no-progress-stops` |
| `no_tool_call` | the model gives no call twice in a row | the task-set counts, where it is 0 |

The task-set counts are the lines the last example in [asking, stopping and counting](#ask-instead) prints. In tool set v1, which the task set uses, `finish` takes only a summary: it ends the run with a summary of the edits the run already made to its scratch copy, and it writes no file. Chapter 1's `finish` also wrote one file before it ended the run. The tool sets this chapter measures do not.

When more than one end applies on the same step, the loop checks them in a fixed order. A `finish` or `ask_user` call is handled first, then the repeated-call rule, then the no-progress rule. The budget applies when the loop runs out of steps, so it is checked last. The order matters only on the step where two ends meet, and the rest of the chapter keeps to the single case.

A reply with no call gets one retry. In this book, `no_tool_call` is the status that an agent's run ends with when the model replies twice in a row without calling a tool. No example in this chapter reaches it, so nothing here depends on it.

Each end is a value, not a sentence in the last reply, so a report can say which one happened without reading that reply. In production the difference between these ends is hard to see from outside. A run that ends at `step_cap` looks like a slow run that didn't finish, and a reviewer who reads only the final message can't tell it from a run that was about to finish. The `ended` value is what shows the difference in a report, and it is the first thing to check when a run costs more than its task should.

The names matter beyond this chapter. [Permission gates](#permission-gates) is where the change a `finish` call proposes waits until a person says yes. [Subagents and handoffs](#subagents-and-handoffs) turns a stop into a question for a person, and [testing the agent](#testing-the-agent) counts the endings. Each reads these values, so a name changed here would change there too.

We list the endings the harness can observe, not every reason a run can fail. A model that gives a wrong answer and calls `finish` ends as `finish`, and only the [check](#one-task), the hidden test that scores the final copy, shows that it failed. That is why the done count comes from the check and not from the `ended` value, a point the working rule below returns to. The Agent SDK's documentation, [How the agent loop works](https://code.claude.com/docs/en/agent-sdk/agent-loop), describes its ends the same way: a run that reaches its turn limit ends with a result whose subtype is `error_max_turns` and no final response.

The word turn needs care on that page. A turn is one exchange in a conversation with a model: a person's message and the reply to it. An agent may take many steps, each one a call to the model, within a single turn. This book keeps the word for that, an exchange with the person who gave the task. In the SDK, a turn is one pass through its loop, a model reply with its tool calls, and `max_turns` counts those passes plus one for the final text-only reply. Here that pass is one step. The same page warns that a loop with no limit can run for a long time on open-ended prompts. The book doesn't use the SDK, so we cite that page for the design, not for any code.

**Working rule:** Record one `ended` value with every run, and never report a run's result without it. Count a run as done by the rule in [the score](#score), never by its `ended` value alone.

## The budget counts steps {#step-budget}

A model that never calls `finish` gives the loop no reason to stop, so the loop needs a count that does. A [step](#the-loop) is one call to the model and the reply it returns. A step budget, or step cap, is a limit on the number of calls to the model that one run of an agent may make. The run stops at that number, finished or not, so an agent getting nowhere can't go on using tokens. Steps are counted, not timed: the loop reads no clock.

The [task set](#testing-the-agent), the 20 tasks this chapter's last example counts, runs on tool set v1 with a budget of {{out:stop-rules-over-task-set:task set step cap}} steps. Chapter 1 uses a smaller budget, 8.

The chapter 1 recording of T-01 shows the budget at work. The model, Qwen3-4B-Instruct-2507, is an open model, and its replies were recorded and are replayed here, so every run in this chapter gets the same output on every machine. In that recording the model did not finish within eight steps. Its last step was a malformed tool call, which the harness refused. Replay the run under the budget, with no other rule, and the output shows where the cap ends it:

[Example: budget-stops-a-loop](../examples/budget-stops-a-loop.py)

The run ends as {{out:budget-stops-a-loop:ended}} after {{out:budget-stops-a-loop:steps}} steps, with {{out:budget-stops-a-loop:tool calls}} tool calls, against a budget of {{out:budget-stops-a-loop:budget (steps)}}. The two counts match because each step made one request. The line to keep is the last one. The model's final reply was a call the harness could not parse, and the budget was the only thing that ended the run. Nothing in the record says the model had finished.

A step budget does not bound time, and it does not bound tokens. A tool that hangs holds its step open until it returns, so the timeout belongs to the sandbox, in [sandbox and secrets](#sandbox-and-secrets). A long reply uses more tokens inside a single step, and counting tokens is the work of [context budgets](#context-budgets). The budget bounds model calls and nothing else, so a run that reaches it has used its calls, and nothing more is known about why.

Malformed replies count too. A reply the harness cannot parse is still a model call, so it spends a step, and the budget counts it. A model that keeps producing calls the harness can't read reaches the budget as surely as one that keeps repeating a good call. Both end as `step_cap`, so only the last few steps show which of the two happened: a repeated good call, or calls the harness couldn't read.

**Working rule:** Set the step budget from runs on your own tasks, not from a guess. Take the most steps a passing run needed, leave room above it, and write in the code what that room is for.

## The same call, again {#repeated-calls}

A model that has seen a tool fail can send the same call again and again, and the loop will run each one until the budget ends the run. It is tempting to think the model will notice that it is looping. The ReAct paper, by Yao and colleagues (2022, published at ICLR 2023), reports repetition as a frequent error pattern: in its question-answering runs, the model repeatedly generated thoughts and actions it had already produced. The paper's tasks are question answering and decision making, not code, so it gives us a reason to watch for repetition and no rate for it. [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/html/2210.03629v3) is the source. The harness has to detect repetition itself.

What it can detect is an identical call. In an agent's run, an identical call is a tool call that repeats an earlier one, with the same tool and the same arguments in any order. Several in a row suggest that the agent is stuck.

The rule built on that is simple. In this book, repeated call is a stop rule: the run ends when the agent makes the same tool call, with the same arguments, three times in a row. The `ended` value is then `repeated_call`. The harness compares the tool name and the arguments with the keys sorted, and the sort matters. Two replies can carry the same arguments with the keys in a different order, and then the raw text differs even though the call does not. At the pinned Python, {{version:python}}, `json.dumps` gives two different strings for the same two keys in two orders, `plain dumps equal: False`, and one string when the keys are sorted, `sort_keys dumps equal: True`. That is a probe we ran, not an example in this book, so read it as a check you can repeat.

Three is this book's threshold, not a fixed one. It is a judgement, and the working rule below says when to change it. A parsed call that differs from the one before it starts the count again, and so does a reply with a malformed call block, which has no parsed call to compare. A reply cut off at the token limit, or a reply with no call, leaves the streak as it was. The loop skips the streak check on those replies, so identical calls on either side of one still count together.

T-01 never sends the same call three times in a row, so this example replays T-02, where the model does:

[Example: repeated-call-stops](../examples/repeated-call-stops.py)

Without the rule, the run ends as {{out:repeated-call-stops:without the rule, ended}}. With it, the run ends as {{out:repeated-call-stops:with the rule, ended}}. The point is in the last steps: the same `edit_file` call, sent again, failing each time with `old text not found in unitcraft/format.py`. The first of the identical calls came at {{out:repeated-call-stops:first of the identical calls}}, and the count reached {{out:repeated-call-stops:identical calls in a row}} in a row before the rule ended the run. The example asserts the ending and the step it stops on, so a change that moves the stop fails the run instead of quietly changing the printed output.

A model that alternates a read with an edit never trips this rule, because each read breaks the streak. The next rule is for that case.

The rule is about the same well-formed call coming back unchanged. A broken reply is a different failure, and [tool schemas](#tool-schemas) is where a bad call comes back as a typed error the model can read.

**Working rule:** Compare calls by tool name and sorted arguments, and end the run at three identical calls in a row. Raise the threshold only after your own traces show three identical calls in a row that were making progress. Then measure the higher number on your task set before you keep it.

## No progress across edits {#no-progress}

A model that alternates reads with edits never sends the same call three times in a row, so the [repeated-call rule](#repeated-calls) has nothing to count, even when the run goes nowhere. The signal that fits that case is the counts from the visible tests. Visible tests are the tests that a coding agent can see and run while it works. Hidden tests, which it never sees, are run afterwards to check that it solved the problem and didn't only satisfy the tests it could read. Here the visible tests are the case's own test suite. After each edit, the harness runs them on the [scratch copy](#one-task) and keeps the counts line of the summary it builds, such as `8 failed, 22 passed`. The model never sees that run. The harness keeps it for its own decision.

This is the kind of signal the guidance in [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) asks for. It says it is crucial for an agent to get ground truth from the environment at each step, and a test count is ground truth of that kind. The guidance is an opinion from a December 2024 article, not a measurement.

The rule keeps a count of edits in a row that leave the counts unchanged. The first edit is compared with the counts from before any edit was made. An edit that moves the counts resets the count to zero. A read doesn't touch it. Two in a row end the run as `no_progress`. A failed edit leaves the file as it was, so its counts stay the same, and the rule counts it as no progress.

Run T-01 from the task-set recording, which uses tool set v1 and whose edits fail, twice: once with no rules and once with the no-progress rule set to two edits. Read where each run ends:

[Example: no-progress-stops](../examples/no-progress-stops.py)

Without the rule, the run ends as {{out:no-progress-stops:without the rule, ended}}. With it, the run ends as {{out:no-progress-stops:with the rule, ended}}, on the second of two edits that left the counts unchanged. Those edits are at {{out:no-progress-stops:edits that left the counts unchanged, steps}}. Both failed with `old text not found`, so neither moved the counts, which stayed at {{out:no-progress-stops:counts after the last edit}}. The last two steps in the output are a read and that second failed edit. The read sits between the two edits and doesn't reset the count, which is why the rule can fire on edits that are not next to each other in the transcript.

The rule reads one line from the test summary: the counts line, such as `8 failed, 22 passed`. It doesn't read which test failed. An edit that fixes one test and breaks another, with the same count, therefore looks like no progress. Comparing the file doesn't help either. A failed edit leaves the file unchanged, but an edit that does change it can still leave the counts the same. We keep the counts because the harness can compare them without reading test names. Check that choice on your own runs, where a swap of one failure for another would show up as a stop.

Two failed edits are enough to stop this run, though a third edit might have worked. We chose two, and the book makes no claim about how often a run that stops this way would have gone on to succeed. In the task set, {{out:stop-rules-over-task-set:no_progress}} runs ended this way, and none of them is done, by the rule in [the score](#score).

The failed edit is the failure that [tool schemas](#tool-schemas) addresses. Chapter 3 changes what an edit that can't find its text returns: the nearest lines of the file, so the model can correct its text instead of sending it again, as [edit errors that name the nearest lines](#edit-errors) shows.

**Working rule:** Watch the counts the harness gets from the tests after each edit, not what the model says it changed. Stop a run after two edits in a row that leave the counts unchanged. Record it as `no_progress`, and keep the counts it stopped on beside the run.

## Asking, stopping and counting the endings {#ask-instead}

Once a rule ends a run, nothing in the loop asks the person who gave the task what to do next.

Only `ask_user` asks. The model calls it with a question, the harness hands the question back, and no change is made. The stop rules work differently. A `repeated_call` or `no_progress` stop records the rule that fired and the call or the counts it stopped on, and the run is over. Turning such a stop into a question for a person is the handoff in [subagents and handoffs](#subagents-and-handoffs). What a change may do without a person's yes is the gate in [permission gates](#permission-gates).

The last check in this chapter runs all 20 tasks twice, once as recorded and once with both rules, [repeated calls](#repeated-calls) and [no progress](#no-progress). It prints counts only:

[Example: stop-rules-over-task-set](../examples/stop-rules-over-task-set.py)

The rules cut stuck runs short without losing a done task. Without them, the budget ends {{out:stop-rules-over-task-set:step cap without the rules}} of the {{out:stop-rules-over-task-set:runs}} runs; with them, only {{out:stop-rules-over-task-set:step cap with the rules}} still reaches it.

With the rules on, the most common end was `no_progress`, at {{out:stop-rules-over-task-set:no_progress}} runs, and `finish` came next, at {{out:stop-rules-over-task-set:finish}} runs.

Each done task still passes with the rules on, and the example checks it. Of the {{out:stop-rules-over-task-set:done with the rules}} done runs, {{out:stop-rules-over-task-set:done with the rules, by finish}} end with `finish` and pass their check, and {{out:stop-rules-over-task-set:done with the rules, by ask_user}} ends with the `ask_user` on T-18, which is the fifth. The other {{out:stop-rules-over-task-set:finish but not done, with the rules}} `finish` runs fail their check, so they are not done.

Without the rules, {{out:stop-rules-over-task-set:ask_user but not done, without the rules}} runs asked a question and were not done. With the rules, {{out:stop-rules-over-task-set:of those, cut early with the rules}} of those runs ended earlier, and none of them asked. The one `ask_user` left with the rules on is T-18's, which the scorer counts as done; [chapter 10](#t18-path) shows that it counts only through a word in a path. A stop that ends a run early doesn't make the run right. It ends the run before the wrong question is asked, and that run is still not done. The rules cut the waste; they can't tell a right question from a wrong one.

You can check the output yourself. The six endings with the rules on add up to the number of runs, as the lines of the output show, and the done count is the same with the rules and without them. If the done count ever moves, a rule has cut a run that was going to pass, and the rule is the thing to change. If a run in your own work ends stuck, read it in this order: the `ended` value, then the last few steps, then the first step where a call began to repeat. Those reads take less time than reading the whole transcript.

{{fig:steps-with-and-without-rules}} draws each of the {{out:figure-steps-with-and-without-rules:runs}} runs as steps: an open circle for the run as recorded, a filled square for the run with both rules, and a line joining the two. A line that runs down is a run the rules shortened, and a square inside a circle, with no line, is a run whose steps did not change. The dashed line is the step cap, at {{out:figure-steps-with-and-without-rules:task set step cap}} steps, and the triangles along the bottom mark the done runs.

![The rules shorten many runs, and the done runs take the same steps with and without them](../examples/figures/steps-with-and-without-rules.svg "Steps each run took, as recorded and with both rules")

[Example: figure-steps-with-and-without-rules](../examples/figure-steps-with-and-without-rules.py)

The rules save {{out:figure-steps-with-and-without-rules:steps saved in all}} steps, and only the {{out:figure-steps-with-and-without-rules:runs the rules shortened}} runs they shorten change. Most of that saving, {{out:figure-steps-with-and-without-rules:steps saved on the runs that hit the step cap}} steps, is on the runs that reached the step cap without the rules.

The {{out:figure-steps-with-and-without-rules:done runs}} done runs take {{out:figure-steps-with-and-without-rules:steps of the done runs as recorded}} steps as recorded and {{out:figure-steps-with-and-without-rules:steps of the done runs with both rules}} with both rules.

**Working rule:** Count each run by the `ended` value it recorded, and report the counts with the rules on and off, next to the done count. A stop can only turn a run into one that is not done, so when you change a rule, check that the done count holds before you keep the change.

## Decisions in this chapter {#stop-rules-decisions}

Each of these is a default the book chose, and none is a law. The working rules say when to change one, and a change belongs on your own task set first, where you can count what it did to the done tasks before anyone else relies on it.

- The stop rules are optional and off by default in the loop. A run without them makes the same requests as chapter 1's loop.
- A repeated call is three identical calls in a row, compared by tool name and sorted arguments.
- In this book, no progress is a stop rule: the agent's run ends when two edits in a row leave the numbers of passing and failing tests unchanged. The counts come from the harness's own run of the tests, and the first edit is compared with the counts before any edit.
- A stop ends the run as a result. No stop rule asks a person, and the handoff waits for [subagents and handoffs](#subagents-and-handoffs).
- The step budget counts model calls, malformed replies included. This chapter doesn't count it as a limit on time or on tokens.
- The names of the six endings stay fixed. The gate adds one, in chapter 6.
- A stop that names its rule and its counts is one a reader can check, and a stop that names only the budget sends the reader back through every step.

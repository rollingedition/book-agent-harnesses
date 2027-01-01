---
chapter_id: subagents-and-handoffs
---

# Hand a subtask to a child, and hand back a stop

By the end of this chapter you can give a subtask to a child loop with a step budget of its own, and get back a summary and a stop reason in place of the child's whole transcript. You'll also make a stop reach a person: a run that the stop rules end as stuck goes to a parent, which puts the stop's question to the maintainer who filed the issue.

Take task T-02 from the case: in `unitcraft`, a small units library, a negative amount loses its thousands separator, and the maintenance agent has to fix it. The run reads `unitcraft/format.py` and makes two edits to it. Both edits fail, because the old text they name isn't in the file as written, so the test result stays where it was. [Chapter 2](#stop-rules) ends a run like that once the rules see no progress. [Harness v1](#v1-v2) ran T-02 to its step cap in the `task-set` recording. Replayed with both of chapter 2's stop rules, the same replies end this run as `{{out:summary-to-parent:child result}}`. The stop does its job, but it leaves the maintainer with a log and no account of what the agent was trying. Someone has to read the log to find out.

Size is the second problem. Finding where a rounding rule lives means reading several files, and every file the agent reads stays in the context its next step carries. A side task like that is better done in a context of its own, which returns only what the parent needs. [Anthropic's subagent documentation](https://code.claude.com/docs/en/sub-agents) describes that split for its product: the subagent does the work in its own context and returns only the summary.

This chapter builds the child for that case, which is the same loop with a budget of its own, and the handoff that the child ends with. A *handoff* is the point at which an AI agent stops working and passes the task to a person, with what it has found or a question to answer. Some frameworks also use the word for passing a task to another agent. In this book it goes to a person, as a question in place of a finish, and it comes about in one of two ways: the model calls `ask_user`, or a stop ends the run and the harness writes a structured handoff.

A structured handoff is a report in a fixed format that passes on an agent's unfinished task: why its run stopped, what it tried and what question it leaves open. A person or another agent can act on it without reading the whole run. Here the harness builds it from the run's own record. A child returns its handoff to its parent: how it ended, what it tried, which files it read and changed, and either its summary or the question it stopped on. It never returns its transcript. A stop that ends a child reaches the maintainer as a question.

## A child is a loop with its own budget {#child-loop}

A side task in the case, such as finding where a rounding rule lives, can take steps that the parent's budget should not pay for. A child, or subagent, is an agent started by another agent, its parent, to do one part of a task. It works in its own context and hands back only its result. Here it runs the loop from [chapter 1](#tools-and-a-loop), started in the middle of the parent's own run. It has the same tools and the same stop rules, and it keeps a transcript of its own.

What differs is the count. A child budget is the limit on model calls given to a subagent, counted apart from those of the agent that started it. A subagent stuck in a loop then runs out of its own budget, not its parent's. The count starts at the child's first call, so the parent's steps don't pay for the child's work. That is the count [chapter 5](#context-budgets) promised a child: its own steps, not the parent's.

A child's `run_tests` goes through the same sandboxed test runner as its parent's, with the caps, clean environment and no conftest files that [chapter 7](#sandbox-and-secrets) describes, because the child is given the same tool set. The path is `run_tests` in `lib/tools.py`, then `run_pytest` and `run_command` there, then `run_sandboxed` in `lib/sandbox.py`. No example runs a child's command any other way.

Give the child {{out:child-with-budget:child budget, steps}} steps and run it on T-01. The `task-set` recording's first steps, from the model of [chapter 1](#tools-and-a-loop), replay for it, so the child does what the recorded run did at the start.

[Example: child-with-budget](../examples/child-with-budget.py)

The budget, not the tools, ended this child: it used all its steps and never called `finish`. Its budget counts model calls, `{{out:child-with-budget:child steps}}` of them here against a budget of `{{out:child-with-budget:child budget, steps}}`, and the harness ends the child as `{{out:child-with-budget:child result}}`. Its tools are the full tool set v1, `{{out:child-with-budget:child tools}}`, so the budget is what holds the child back, not a smaller tool set.

Those `{{out:child-with-budget:child steps}}` steps are the child's whole run. It lists the files, reads one, tries an edit that fails because the old text isn't in the file as written, and reads the file again. Nothing in the budget cares which of those steps was useful. It counts them.

A parent can start the same child itself, through a tool. In the next example the parent is a loop with two tools, `start_child` and `ask_user`. It starts the child on T-02 under both stop rules, reads the child's handoff as the tool's result, and asks the person the question the handoff carries.

[Example: parent-starts-child](../examples/parent-starts-child.py)

The parent's question is the child's, word for word, and the child's file text is not in the parent's context. The child takes `{{out:parent-starts-child:child steps}}` steps of its own budget, and the parent takes `{{out:parent-starts-child:parent steps}}`, one to start the child and one to ask. The parent receives a handoff of `{{out:parent-starts-child:handoff in parent context, characters}}` characters, where the child's transcript holds `{{out:parent-starts-child:child transcript, characters}}`.

The end is a stop like any other. A child that reaches its budget ends without a finish, and the handoff in [the section on stops](#a-stop-handed-back) carries that end to the parent, which is where the next decision goes.

**Working rule:** Give each child a budget of its own, counted in its own model calls and never shared with the parent. Set it from runs that finished on the task set, not from a guess. A budget below what finished runs need turns finished work into stops.

## A brief with four parts {#brief}

A brief is the written task that a parent agent gives a subagent: what to do, what to work with and what to hand back. The subagent usually sees only this, not the parent's conversation. In this chapter's examples the child gets only the issue text: the T-02 child in `summary-to-parent` starts from the task's own issue, and nothing a parent wrote. [Anthropic's account of its multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) names four parts that each subagent's brief needs: an objective, an output format, guidance on the tools and sources to use, and clear task boundaries. Written to those four parts, a brief for a T-02 child might read:

```text
Objective: find out why the two edits to unitcraft/format.py left the test result where it was.
Output format: a short summary, then the files read and the files edited.
Tools and sources: read_file and run_tests on the scratch copy; edit_file only on unitcraft/format.py.
Boundaries: do not change a test or any file other than unitcraft/format.py. If the fix needs a public name changed, call ask_user instead of editing.
```

Each part guards against a failure the T-02 case makes likely. The objective keeps the child on the two edits, and off the rest of the library. The output format lets the parent read the result in one pass, with the files at the end, where it looks for them. The tools and sources line says which file the child may edit. The child in these examples has the full tool set v1, `write_file` included, so that line is text the parent writes and nothing here enforces it. The handoff's `files changed` line shows afterwards which files the child changed, and its `edits failed` line how many edits did not apply. The boundaries are the part a maintainer checks first, because the visible tests are the check, and an edit to a test would pass without a fix.

The brief is text the parent writes, and this chapter doesn't measure it. The same account reports, as an observation and not a measurement, that subagents given vague tasks sometimes duplicated one another's searches, and that an explicit brief was the vendor's fix. No example here tests a vague brief. What the brief does make checkable is the boundary. The handoff in [the section on what comes back](#what-comes-back) lists the files the child read and changed, and those can be set against the boundaries line by line.

**Working rule:** Write all four parts into a brief before a child starts, and write the boundaries as files and tools, not as intentions. A brief that can't say when the child is done, or which files it may edit, isn't ready to send.

## What comes back {#what-comes-back}

The T-02 run leaves a transcript of every file it read, every failed edit and every test run, and that is far more than its parent needs back. The parent needs the child's result, and enough of the child's path to judge the result. It doesn't need the reads. A stopped child needs the same treatment, with a stop reason and a question added.

Run T-02 as a child under both stop rules, with the task set's step cap, and print what the parent receives beside the size of the child's transcript.

[Example: summary-to-parent](../examples/summary-to-parent.py)

The parent gets the handoff, and nothing else. The child ended as `{{out:summary-to-parent:child result}}`, and the transcript it kept runs to `{{out:summary-to-parent:child transcript, characters}}` characters. The handoff the parent reads is `{{out:summary-to-parent:parent receives, characters}}` characters.

The handoff's files changed line reads {{out:summary-to-parent:files changed}}, and its edits failed line reads {{out:summary-to-parent:edits failed}}. Both edits named `unitcraft/format.py`, but the file's bytes did not change, so the changed line leaves it out and the failed count says the edits didn't apply.

In tokens, the same gap reads `{{out:summary-to-parent:child transcript, estimated tokens}}` against `{{out:summary-to-parent:parent receives, estimated tokens}}`. Those are estimates made with the rule from [chapter 5](#context-budgets), not counts from the model's tokenizer, and this chapter uses them only to compare sizes.

The handoff's lines come in a fixed order: the child's ID, how it ended, its steps against its budget, the tools it tried and how often, the files it read, the files it changed, the number of its edits that failed, then the stop reason and the question. A child that finishes gives its summary in place of the stop and the question. Finished children are counted, but their summaries are not printed, so that line appears in no output. The example checks that the issue's text doesn't appear verbatim in the handoff, so the parent works from what the child did, not from the task's wording.

What the parent does with the handoff is the parent's choice, and this chapter doesn't script it. This chapter's code builds one choice: the parent puts the question to the maintainer. The same wiring could start a second child with a narrower brief that names a file the handoff lists, or answer from the fields alone. No example builds either. Each of those leaves the child's transcript out of the parent's context, which is the reason for the handoff in the first place.

The child's own record is kept, and it is what [chapter 11](#traces-and-cost) traces. The parent doesn't open it.

**Working rule:** Return to the parent a child's ID, how it ended, its counts, its files and its stop or its summary, and nothing more. Keep the transcript in the child's own record, where a trace can read it.

## A stop handed back {#a-stop-handed-back}

The T-02 run ends stuck, and a stop alone doesn't tell the maintainer what to decide. [Chapter 2](#stop-rules) gave each stop a name and a reason, but someone still has to choose between taking the task from the agent, giving it more steps and trying another approach. That someone is the maintainer who filed the issue. So a stop that the harness can't resolve becomes a handoff to a parent, and the parent asks the maintainer.

The alternative is to log the stop and drop the run. That keeps the parent's context small, and it leaves the decision with nobody. The handoff keeps the decision with the maintainer, and costs the parent one short step in the runs below.

In this book, a stuck stop is the end of an agent's run that wasn't getting anywhere: it reached its step limit, repeated the same call or stopped making progress. Those are the three endings `step_cap`, `repeated_call` and `no_progress`. For each of them, the harness builds the handoff from the run's own record: its trace, its streak of repeated calls and its test counts. The stop reason, the counts and the question all come from that record. No model writes them, so a replayed run gives the same handoff every time. The parent is a loop of its own, with a small step budget and two tools, `ask_user` and `finish`. In a live design the parent would be a model that words the question to the maintainer. Here a scripted parent passes the question on exactly as the handoff gives it, so the run shows the wiring and not a model's judgement.

A child that ends some other way is not handed back. A run that ends as `no_tool_call`, for example, gives a handoff with no stop reason and no question, so the parent has nothing to put to the person. No run here ended that way (`{{out:handoff-on-stuck:no_tool_call}}` of the runs), so no example shows it.

Run every task-set run as a child under both stop rules. Each child that ends stuck goes to a parent, which asks the person its question.

[Example: handoff-on-stuck](../examples/handoff-on-stuck.py)

None of the runs a stop handed back was done. The rules hand back `{{out:handoff-on-stuck:handed back to a parent}}` of the `{{out:handoff-on-stuck:child runs}}` runs, and none of those is done. Each one reaches a parent, and the parents put the question to the person `{{out:handoff-on-stuck:parent asked the person, with the handoff's question}}` times, once for each. The stop that comes up most is `no_progress`, the same stop T-02 ended on.

The stop rules cost no finished work. `{{out:handoff-on-stuck:ended with finish or ask_user}}` runs ended with `finish` (`{{out:handoff-on-stuck:finish}}`) or with `ask_user` (`{{out:handoff-on-stuck:ask_user}}`), and all `{{out:handoff-on-stuck:done with the rules}}` done runs are among them, because none of the handed-back runs was done. The other runs in that group are not done, and none of them ended on a stop rule, so no handoff covers them. A run that ends with `finish` or `ask_user` never reaches a parent under these rules, whether or not it was right to end there.

The handed-back runs are `{{out:handoff-on-stuck:handed back, tasks}}`. Between them their children took `{{out:handoff-on-stuck:child steps, all handed back}}` steps, and their parents took `{{out:handoff-on-stuck:parent steps, all handed back}}` steps, one each, the call that asks the person.

The children's transcripts held `{{out:handoff-on-stuck:child transcripts, characters}}` characters, and the parents read `{{out:handoff-on-stuck:handoffs the parents read, characters}}` characters of handoff between them. Every handed-back child is checked to give a stop reason and a question. That checks the shape of the handoff, and it doesn't check that the question is the right one to ask.

The question for the T-02 run ends: "Should a person look at unitcraft/format.py, or should the agent keep going?" It names the file that both failed edits named, so the maintainer knows where to look without opening the transcript. The handoff's files changed line says no file changed, so the question points at a file the edits named but never changed.

One caveat, said once: a handoff says that a run stopped and why. It doesn't say the task could not be finished. This book counts a handed-back run as not done, as the example does.

**Working rule:** Hand every stuck stop (`step_cap`, `repeated_call`, `no_progress`) to a person as a question, with its stop reason, its counts and its files. A parent works from the handoff. The child's record stays with the child, where a trace can read it.

## Two designs, and whose numbers {#designs}

Which design a split should use depends on what the parent has to do with the child's result. Two designs are in wide use, and they differ in what happens to the conversation. In [this chapter's design](#what-comes-back), the child returns a result and stops. In an SDK handoff, the conversation moves to another agent. The SDK uses the word handoff for the second design, which is not this chapter's meaning of it. Nothing in this section was run here, and its figures belong to their sources.

The [OpenAI Agents SDK's documentation on handoffs](https://openai.github.io/openai-agents-python/handoffs/), for SDK 0.24.0 as fetched in November 2026, describes the second. A handoff is a tool the model calls, named after its target; its example is `transfer_to_refund_agent`. The receiving agent sees the whole earlier conversation unless an input filter changes what it sees. For a specialist that should return a result without taking over the conversation, the same page recommends wrapping the agent as a tool, with `Agent.as_tool`. Its nested history, which summarizes the earlier conversation, is an opt-in beta and off by default.

The [Claude Code subagent documentation](https://code.claude.com/docs/en/sub-agents), as fetched in November 2026, describes the first kind. A subagent has a limit on agentic turns, which this book would call steps, set as `maxTurns`. When a subagent reaches the limit, its output comes back marked partial, and the parent can resume it. The page says the partial marking "requires Claude Code v2.1.246 or later"; nothing here was run at that version. The built-in subagents inherit the parent's permission rules, and most run with a restricted tool set. A custom subagent has its own tools and independent permissions. The shape matches this chapter's budget, with the handoff playing the part of the partial result.

The measurement this section quotes comes from the company that built the system it measures. In June 2025, [Anthropic's account of its research system](https://www.anthropic.com/engineering/multi-agent-research-system) reported that "a multi-agent system with Claude Opus 4 as the lead agent and Claude Sonnet 4 subagents outperformed single-agent Claude Opus 4 by 90.2% on our internal research eval." That comparison sets a multi-agent system against one agent, with a different model in the subagents, on an eval whose metric the post doesn't name. The post says its evaluations favor breadth-first queries, where many independent directions can be pursued at once.

The same post gives a second measurement, on the BrowseComp evaluation: "token usage by itself explains 80% of the variance". It says that multi-agent systems work mainly because they spend enough tokens to solve the problem. Its own data put agents at about four times a chat's tokens and multi-agent systems at about fifteen times. It also says that some domains where agents must share one context, or depend on each other in many ways, are not a good fit, and that its lead agent ran subagents in batches, waiting for each set to finish. A split isn't parallel because it has several agents.

A widely read argument against splitting comes from [Walden Yan's essay "Don't Build Multi-Agents"](https://cognition.ai/blog/dont-build-multi-agents), published by Cognition in 2025. Its first principle is "Share context, and share full agent traces, not just individual messages." The handoff breaks it: it passes a child's fields and its summary or stop, and never its full trace. The essay's second principle is that actions carry implicit decisions, so agents working apart can act on conflicting ones. It's an essay, one practitioner's judgement.

The essay's simplest way to follow its principles is one linear agent with a continuous context. For very long tasks it proposes a model that compresses the history into key details, events and decisions, and it says that this is hard to get right. That is close to chapter 5's compaction and to this handoff. The essay also accepts a subagent that answers a well-defined question, usually without writing any code.

This chapter's example child does write code: T-02's child edits `unitcraft/format.py`, which is the case the essay argues against. Here one child edits and the parent doesn't edit that file, so the conflict the second principle describes doesn't arise in these examples. The child's reasons for its edits still don't reach the parent, and the essay's objection to that stands. The book builds the child anyway, because the T-02 case needs a child that can change the library. The split pays when a result can be used without the reasons behind it, which is the case the product documentation describes.

We recommend a child for a side task whose result stands alone, and one loop for work where the parent and the child would edit the same files.

**Working rule:** Use a child when its result can be used without its reasons: a fact, a list of files, or a stop with its question. Keep one loop when the parent must act on the files the child would edit. This book doesn't measure a split against one loop, so the rule rests on the argument above, not on a measurement.

## What goes wrong in production {#splits-in-production}

Splitting work brings failures that a single loop doesn't have. The first is a budget in the wrong unit. A budget counted in seconds stops a child for a slow test run as readily as for a loop, and a replay can't repeat it, because the same run takes a different time each time. That is why this chapter counts model calls and no time.

The second is a parent that decides for the person. The parent in [handoff-on-stuck](#a-stop-handed-back) has `finish` as well as `ask_user` among its tools, so a model that thinks it knows the answer can end a stuck run without asking anyone. In production, a parent handed a stop should have only the means to ask, and a stop that reaches it should always end with a question to the maintainer.

The third is a split the parent can't reconcile. Two children that edit the same file can each hand back a clean summary, and the parent then has to open both records to see that their edits disagree. The handoff doesn't show that disagreement by itself, which is the point of [the counter-view](#designs).

The fourth is cost that doesn't show. A child's tokens are its own, and the vendor's figure puts a multi-agent system at about fifteen times a chat's tokens. Trace each child's tokens on its own record, as [chapter 11](#traces-and-cost) does, or the cost of a split never reaches the parent's count.

The last is a rule the child can't enforce. A child told to enforce a rule can check it only against the facts it sees, so a child that never saw the records the rule reads may pass the change and report that all is well. One preprint found this in a multi-agent system that writes to health records, where no agent fetched the earlier record the rule needed ([Chen and Sun, arXiv:2612.17996v1, preprint, read Dec 21, 2026](https://arxiv.org/abs/2612.17996); reported by its authors, one benchmark, not reproduced here). So the parent hands the child the records the rule reads, as a file or a tool the child can call, and checks that the child's trace shows them being read.

**Working rule:** Count a child's budget in model calls, give its parent only the means to ask, and check each split's edits against the files the other children changed before you merge them. Trace each child's tokens on its own record, so a split's cost is counted where it is spent.

## Decisions this chapter made {#subagent-decisions}

For the maintainer, the change is that the T-02 stop now arrives as a question about one file. It used to end as a log that the maintainer had to read, with no decision attached. Under this design it reaches the maintainer with its files and a question that names the file to look at. Each choice below is open to change, and each one changes what the maintainer sees when a run goes wrong. The first three decide what a child may spend, what it returns and where a stop's reason comes from. The last three decide when a child is worth splitting off, and who answers when it can't finish.

- A child's budget counts its own model calls, and the parent's count doesn't include them.
- A child returns fields and its summary or stop, never its transcript. The transcript stays in its own record.
- A stop's reason, counts and question come from the run's record, built by code, so a replay gives the same handoff.
- A stuck child goes to a parent with a small step budget, which asks the maintainer who filed the issue through `ask_user`.
- A child is for a side task whose result stands alone. Work where the parent and the child edit the same files stays in one loop.
- A stop that reaches a person as a question is more useful than a stop that ends in a log. [Chapter 12](#when-an-agent-is-the-wrong-design) takes up the case where no split, and no agent, is worth its cost.

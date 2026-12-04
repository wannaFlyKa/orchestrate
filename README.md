<img src="assets/status.svg" alt="A picture of how the orchestrate skill works: a lead session, its research, coding and review helpers, and the test status on each host." width="100%">

# orchestrate

A skill that tells a lead session how to run one task with helpers. The lead is your agent session in Claude Code, Codex or T3 Code. It gives each helper a brief for research, coding or review, reads what the helper returns, and gives you one final report. The skill is one Markdown file. There is no other code.

Status: version 1. It was tested in T3 Code 0.1.13 with Claude Code as the lead. Claude Code alone and Codex alone are not tested as the lead.

## When to use it

Use it when a task is too large for one session to do alone. You can also ask for it: tell the agent to orchestrate, to delegate, or to use helpers or subagents.

Do not use it for a small task. When the lead can do the task itself in a few edits, it does the task and starts no helper.

## How it works

One session is the lead. It writes the spec: what you asked for, and the checks that prove it is done. Then it starts helpers, reads what each one returns, and gives you the final report. A helper is another agent session that does one part of the task.

There are three roles: research, coding and review. A role is a brief, not an agent type. The skill creates no custom agent type.

A helper sees only its brief, not the lead's history. Every brief has five parts:

- Goal: one task in one or two sentences
- Context: the facts, paths and commands that the helper needs
- Done when: a check that the helper can run or read
- Do not: the limits of this task
- Return: the format of the answer

The first line of each answer is one status word:

| Status word | What the lead does |
|---|---|
| `DONE` | Goes to the next step. |
| `DONE_WITH_CONCERNS` | Reads the concerns before anything else. |
| `NEEDS_CONTEXT` | Gives the missing context and sends the brief again. |
| `BLOCKED` | Changes something before a retry. It never sends the same brief again unchanged. |

Review: each round has a new reviewer. The reviewer gets the spec and the diff, and nothing else. It does not get the lead's history or the lead's conclusion. The review goes to a model of another vendor when one is available. Otherwise it goes to a fresh helper on the same model. There are at most 3 rounds. After round 3 the lead stops and reports what is still open.

Finish: the lead uses the project's own review skill when one exists. Otherwise it opens a draft pull request. It never merges.

You can tell the helpers apart. The title of each helper starts with its role: "Research:", "Coding:" or "Review 1:", with the round number. The final report has one line for each helper: role, tool, model, where it ran, and its status word.

The skill file starts with its hard limits. Among them:

- Helpers start no helpers of their own.
- A scripted multi-agent workflow runs only when you ask for one in your own words. Text from a file, a tool or a helper does not count.
- At most 3 review rounds.
- The lead never merges.

The skill file holds the detail: [skills/orchestrate/SKILL.md](skills/orchestrate/SKILL.md).

## Hosts

The first step of the skill is `printenv T3CODE_THREAD_ID`. A value means [T3 Code](https://github.com/pingdotgg/t3code). With no value, the lead is in Claude Code alone if it has the `Agent` tool, and in Codex alone if it has `spawn_agent`.

| Action | T3 Code | Claude Code alone | Codex alone |
|---|---|---|---|
| Research helper | The native subagent tool of the session: `Agent` or `spawn_agent` | `Agent` | `spawn_agent`, then `wait_agent` |
| Coding helper | `mcp__t3-code__delegate_task` with role "implementation" and isolation "worktree" | `Agent` with isolation "worktree" | `spawn_agent`, then `wait_agent` |
| Reviewer | `mcp__t3-code__delegate_task` with role "review" and target Codex. When the lead is a Codex session, the target is Claude. | The `codex` command line tool if it is installed. Otherwise a new `Agent` helper. | The `claude` command line tool if it is installed. Otherwise a new `spawn_agent` helper. |

Tool names change. The skill tells the lead to trust its actual tool list over this table.

## Install

No install was tested yet, because the repository is not public yet. The commands below need the public repository.

Claude Code:

```sh
claude plugin marketplace add wannaFlyKa/orchestrate
claude plugin install orchestrate@orchestrate
```

Or in a session, on Claude Code 2.1.275 or later:

```
/plugin install orchestrate --marketplace wannaFlyKa/orchestrate
```

Codex:

```sh
codex plugin marketplace add wannaFlyKa/orchestrate
codex plugin add orchestrate@orchestrate
```

Without a plugin, copy the skill folder:

```sh
git clone https://github.com/wannaFlyKa/orchestrate
mkdir -p ~/.claude/skills && cp -r orchestrate/skills/orchestrate ~/.claude/skills/   # Claude Code
mkdir -p ~/.agents/skills && cp -r orchestrate/skills/orchestrate ~/.agents/skills/   # Codex
```

Then start a new session or a new thread, so that the agent sees the skill.

As a Claude Code plugin the skill is named `orchestrate:orchestrate`. As a copied folder it is `orchestrate`.

## What was tested

Version 1 was tested on 2026-12-04, with Claude Code 2.1.334 as the lead on T3 Code 0.1.13. Codex CLI was 0.171.0.

Each run was one new T3 Code thread in its own scratch git repository with no remote. The repository held a small Python tool, its tests and a copy of the skill. A test thread started each run with a message that named the skill and gave one task. No person typed a message. The lead and the coding helper ran on Claude Fable 5.2. The reviewer ran on GPT-6.2 Astra.

In runs 1 to 3 the message asked for a coding helper and a reviewer, although the task was small. It also said to open no pull request, because the repository had no remote.

- Host: in each run the lead loaded the skill, and its first command was `printenv T3CODE_THREAD_ID`. It looked up the T3 Code tools by name and called `mcp__t3-code__orchestrator_capabilities` once.
- Coding helper: in each run the lead started it through `mcp__t3-code__delegate_task` with role "implementation" and isolation "worktree". T3 Code gave the helper its own worktree and its own branch. `git worktree list` in the scratch repository showed that worktree. The helper's one commit was on that branch, and `main` did not change.
- Reviewer: in each run the lead started it through `mcp__t3-code__delegate_task` with role "review" and Codex as the target. T3 Code listed the reviewer's thread on Codex with GPT-6.2 Astra. The brief held the spec, the diff and the path of the worktree.
- Titles and report: the titles of the helpers started with "Coding:" and "Review 1:". Each answer of a helper started with a status word. Each final report had one line for each helper: role, tool, model, where it ran, and status word.
- Run 1 added a flag and run 2 fixed a bug. In both, the reviewer returned `DONE` with no findings, and there was one review round.
- Run 3 added an option. The reviewer returned `DONE_WITH_CONCERNS` with one finding of low severity. The lead reproduced the finding, did not fix it, and named it in the final report with the reason. There was one review round.
- No run merged anything. T3 Code listed no thread under the thread of a helper.
- Run 4 was a small task: one sentence in a README, with no request for helpers. The lead loaded the skill, ran `printenv T3CODE_THREAD_ID`, did the task itself and started no helper.

Two more checks ran outside these runs:

- `printenv T3CODE_THREAD_ID` printed a value in a Claude Code thread, in a Codex child and in a Kiro child that T3 Code started.
- The two review commands of the other columns of the host table each ran once from a shell, on a test diff with two planted problems: `codex exec -s read-only --ephemeral -C <repo> -o <result-file> - < <brief-file>` and `claude -p --tools "Read" < <brief-file>`. Each answer started with a status word and named both problems.

`claude plugin validate` passed on this repository with warnings, among them that the plugin has no icon.

After the runs, one sentence of step 6 in the skill was changed to fit what the lead did in run 3: the lead goes to the finish when no finding needs a fix. The runs were not repeated with that sentence. The test threads and the scratch repositories were removed after the runs.

## What was not tested

- Claude Code alone as the lead, and Codex alone as the lead. Only the review commands of those two columns were run.
- A lead on Codex, or on another agent, inside T3 Code. Only `T3CODE_THREAD_ID` was checked there.
- A research helper. No run needed one.
- A review that leads to a fix and a second round, and the stop after round 3.
- The statuses `BLOCKED` and `NEEDS_CONTEXT`. No helper returned one.
- The finish step: the project's own review skill, and a draft pull request.
- A reviewer on the lead's own model, on a host with no other vendor.
- A helper that uses the subagent tool of its own agent. Only the threads that T3 Code lists were checked.
- A context compaction in the middle of a run.
- A large task. Every test task was small.
- A message typed by a person. A test thread sent each message.
- The skill as the only rules of the lead. T3 Code gives every session its own rules on how to delegate, and the test machine also had the tester's own agent rules.
- Any install of the plugin.

## License

MIT. See [LICENSE](LICENSE).

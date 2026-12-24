<img src="assets/status.svg" alt="A picture of how the orchestrate skill works: a lead session, its research, coding and review helpers, and the test status on each host." width="100%">

# orchestrate

A skill for the coding agents that run in [T3 Code](https://github.com/pingdotgg/t3code), such as Claude Code, Codex and Pi. T3 Code is the app that runs these agents. The skill is text that the agent loads. It is no part of T3 Code, and it adds no tool. It picks a playbook for a task and tells the lead session how to run it with helpers. The lead is your agent session, which is a thread in T3 Code. There the lead can give a helper to another agent or model. The skill also works in Claude Code, in Codex and in Pi with no T3 Code. A playbook is a fixed list of stages for one type of task. The lead gives each helper a brief for research, coding or review, reads what the helper returns, and gives you one final report. The skill is one Markdown file and three playbook files. There is no other code.

Status: version 2, with playbooks and a question on the helpers at each use. It was tested in T3 Code 0.1.16 with Claude Code and with Codex as the lead. Version 1 was tested in T3 Code 0.1.13 with Claude Code and with Pi as the lead, and with Claude Code, Codex and Pi alone.

## When to use it

Use it when a task is too large for one session to do alone. You can also ask for it: tell the agent to orchestrate, to delegate, to use helpers or subagents, to pick a playbook, or to write a starting prompt for a new thread. You can ask in the middle of a thread.

Do not use it for a small task. When the lead can do the task itself in one answer or in a few edits, it does the task with no playbook and no helper, unless you asked for them for that task.

## How it works

### Playbooks

The lead picks by the result that you want at the end.

| You want | The lead uses |
|---|---|
| One answer with at most two parts and two kinds of source, or a few edits | No playbook. The lead does the task itself. |
| A task that one of your skills does as a whole | That skill |
| A review of a change that exists | Your review skill, or one review brief |
| Changed code, settings or installed tools | The playbook `change` |
| A document of one page or more | The playbook `document` |
| An answer, a pick, a cause or a verdict that needs three or more parts or kinds of source, or a check by a reviewer | The playbook `research` |

- `change`: scope, facts when one is missing, build, prove, review, hand over. The comments of reviewers and the steps after the merge run only on your request. One variant is a change in place with no code review, such as settings or a clean-up. For a removal the lead lists what goes and what stays, and waits for your yes.
- `research`: scope, collect with read-only helpers, a list of the claims, a check of the claims by a reviewer when you will act on the result, the result, your next step. The variants are a decision between options, a cause, a check of a text, data and a trial run. The lead does not choose for you.
- `document`: frame, gather, outline, draft, review, the draft in its place, revision with you, and a share only on your request.

When you want a change and have not chosen what to build, the lead uses `research` for the decision first. The lead picks again when the task changes, for example when a question becomes a change. It then starts at the first stage whose work is not done.

### The plan file

A task with a playbook has one plan file, `~/.config/orchestrate/plans/<id>.md`. It holds the playbook, the goal, the check that proves that the work is done, the point where the lead stops, what to read first, your rules that limit the task, your answer on the helpers, the stage that runs now, the count of the reviews, and the findings. The lead reads it again after a context compaction.

When you ask for a starting prompt for a new thread or for another lead, the lead writes this file and gives you the prompt. It starts no stage and no thread. A lead that does not have the skill can follow the plan, because the plan names the files of the skill.

### The question on the helpers

In T3 Code the lead asks you one question at each use of the skill, in the same answer that shows the plan. It then waits. The question is a table with one row for each role that the plan can use, and each cell holds the value that the lead will use:

```markdown
Helpers for this task. Answer `ok` to use them as they are, or name what to change, such as `coding: <agent> <model> <level> <feature>`. You can also name another playbook.

| Role | Agent | Model | Thinking level | Feature |
|---|---|---|---|---|
| coding | default | default | default | none |
| review | codex | <model> | high | subagents |
```

Under the table the lead lists the choices: the agents that T3 Code offers on your machine, their models, the thinking levels of each model, and the features of each agent.

- `ok` uses the rows as they are. Otherwise you name only what changes, such as `coding: codex <model> goal`.
- A feature is a way in which one helper splits or drives its own work. `workflow`: a helper on Claude Code runs a scripted workflow with agents of its own. `subagents`: a helper on Codex starts Codex subagents of its own. `goal`: the agent keeps the brief as its goal and works until the goal is met, on Codex and on Claude Code. It is for a research or coding helper. A reviewer has no goal, because a review ends by its count. `none`: the helper works alone.
- Your last answer is the default of the next question. With no earlier answer, research and coding helpers run on the lead's own agent and model, the review runs on a model of another vendor at the level `high`, and a reviewer on Codex has the feature `subagents`. An earlier answer that puts the review on a model of the lead's own vendor does not count, because you may have given it to another lead. To review on the lead's own vendor, name that agent or model in your answer. The lead says so under the table when the review row is on the vendor of the lead or of the coding row.
- The lead asks once. If a word of your answer is no agent, model, level or feature of the choices, it drops that word, tells you, uses the other words and goes on. If your answer is a question, it answers and waits. If it later needs a helper of a role that had no row, it uses the defaults for that role and tells you in one line.
- The lead asks again when it picks again in the same thread, for example when a research task becomes a change. The roles of the new playbook can differ.
- The lead asks nothing when no person can answer, when you say in the task to use the defaults, when the plan or the brief that it got holds the answer already, and when no helper will start. A starting prompt and each part of a large task hold your answer, so the lead of that thread does not ask again.
- Outside T3 Code there is no question, because there the lead cannot choose the agent of a helper.

### A review that always ends

A reviewer agent nearly always finds one more thing, also in work that an earlier review passed. So a count ends the review, and not an answer with no findings. One result gets at most 2 review briefs: the review, and one check of the fix. A result is one change, one list of claims or one document.

- Only a finding that names a concrete failure gets a fix: an input or a state that gives a wrong result in the work as it is today. For a text, that is a statement that a named source contradicts, two statements that contradict each other, or a step that cannot be done as written. The lead names every other finding in the final report and does not fix it.
- The second brief holds the spec, the fix and the list of the first findings, with what the lead did for each one. It does not hold the whole result again. That reviewer does not report again a finding that the lead did not fix, and it does not review what the fix did not change.
- After the first brief the lead adds nothing to the result that no finding asks for. Work that you add then is a new result.
- The count is in the plan file, so a context compaction cannot lose it.
- If the check of the fix still finds a concrete failure, the lead stops and asks you. Only your own words allow one more check.
- A change that you call urgent is handed over first and reviewed after.

### Helpers

One session is the lead. It writes the spec: what you asked for, and the checks that prove it is done. Then it starts helpers, reads what each one returns, and gives you the final report. A helper is another agent session that does one part of the task.

There are three roles: research, coding and review. A role is a brief, not an agent type. The skill creates no custom agent type.

A helper sees only its brief, not the lead's history. Every brief has five parts:

- Goal: one task in one or two sentences
- Context: the facts, paths and commands that the helper needs
- Done when: a check that the helper can run or read
- Do not: the limits of this task
- Return: the format of the answer

A helper on another agent than the lead's does not load the lead's rule files. So for such a helper, the lead copies into "Do not" each rule of yours that limits what may be done and that can apply to the task, such as a rule on a push or on a write in your name.

The result of a helper has at most 60 lines. A research or coding helper that runs its check returns the command of the check and the last lines of its output, or the words "no output" for a check that prints nothing. A reviewer returns its findings with the most serious first. Each finding names the file and the line. A finding about style or naming alone is marked `minor`, and the reviewer returns at most 5 such findings. The brief of a research helper names a folder for that helper alone, and so does the brief of a coding helper whose result can be longer. The helper keeps its notes and the text of its sources in files there, writes them while it works, and returns only the main claims, each in one short line with the file and the line that hold its evidence. If it ran a check, it also returns the command and the last lines of the output. The lead never reads such a file in full. It searches the file for the claim that it checks. The brief asks for no report file, because in Claude Code the Write tool of a subagent refuses a Markdown file whose name starts with `report`, `summary`, `findings` or `analysis`, and tells the helper to return the text. A helper never returns the text of a file that a tool refuses. If the brief asks for that file, it returns `BLOCKED` with the path.

The first line of each answer is one status word:

| Status word | What the lead does |
|---|---|
| `DONE` | Goes to the next step. If a research or coding helper had a check to run and its result does not show the command and the output, the lead sends no brief again. It runs the check itself, for a coding helper in the checkout of the helper at the commit that the helper returned. A check that the lead cannot run is named as not verified in the final report. A check that failed, in the result of the helper or in the lead's own run, means that the task is not done, and the lead does what `BLOCKED` says. |
| `DONE_WITH_CONCERNS` | Reads the concerns before anything else. |
| `NEEDS_CONTEXT` | Gives the missing context and sends the brief again. |
| `BLOCKED` | Changes something before a retry. It never sends the same brief again unchanged. |

Review: each brief has a new reviewer. The reviewer of the first brief gets what the playbook names, such as the spec, the diff and the path of the checkout, and nothing else in the context of its brief. It does not get the lead's history or the lead's conclusion. The review goes to a model of another vendor when one is available. Otherwise it goes to a fresh helper on the same model. One result gets at most 2 review briefs, as "A review that always ends" says. A reviewer marks a finding that names no concrete failure as `minor`.

In T3 Code, a reviewer on Codex with the feature `subagents` reviews with subagents of its own. This is the default feature of a reviewer on Codex. A Claude Fable model first writes 3 to 5 review points from what the first brief holds: the lead itself if it runs on such a model, and otherwise a helper on such a model. Each point names one kind of fault that this change can have. The reviewer starts one Codex subagent for each point, gives it your rules from "Do not", waits for all of them, checks their findings in the code, and returns the findings that it confirmed. A reviewer that starts no subagent reviews each point itself and says why. This follows the review example in the Codex guide for [subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents). The second brief, the check of the fix, has no review points and no subagents.

Hand over: the lead uses the project's own review skill when one exists, or opens a draft pull request when you asked for one. Otherwise it names the branch and the last commit. It never merges. It publishes, pushes and sends nothing in your name, unless you ask for that action and your rules allow it. A task that only asks for a review of an existing change gets one review brief and the final report. The lead changes nothing.

A large task needs more than one change, each with its own review. The lead splits it into parts, most often 3 or 4, and writes them into a plan file, `~/.config/orchestrate/plans/<id>.md`. In T3 Code, `<id>` is the id of the lead's thread with `-` in the place of each `:`. Each part has a state: `todo`, `running`, `done` or `blocked`. The file is outside the repository of the task, so a commit there cannot take it, and the lead reads it again after a context compaction. In T3 Code the lead shows you the parts and asks once whether each part gets its own top-level thread. After your yes it starts one thread for each part. At most 3 parts run at one time. Two parts that the lead expects to change the same file never run at the same time: the lead puts the parts that share a file into one chain in the plan file, each one after the part before it. So a later part starts from the branch that holds the earlier changes, and it does not start if a part before it is `blocked`. Such a thread is not a helper. It is the lead of its part, and it can use the skill itself. When it is done or stuck, it sends one short message to the thread of the lead. T3 Code wakes the lead for that message, and again when the first run of the part's thread ends. T3 Code names this second wake as best effort. If a run ends with no message, the lead reads the last message of that thread. The lead then writes the state and the result into the plan file, so its own context holds only the short results. With no yes, and outside T3 Code, where no top-level thread exists, the lead does the parts one after another itself. Each part has its own playbook and its own count of reviews.

A task with no clear goal yet, such as a brainstorm, gets no helper and no thread. The lead tells you that the task has no goal and no checks yet, and asks what it needs to write them.

You can tell the helpers apart. The title of each helper starts with its role: "Research:", "Coding:" or "Review 1:", with the number of the review brief. A Codex helper has a name such as `review_1_json_flag`, because Codex allows only lower case letters, digits and underscores there. The final report has one line for each helper: role, tool, model, where it ran, and its status word.

The skill file starts with its hard limits. Among them:

- Helpers start no helpers of their own. The one exception is a helper in T3 Code for which you chose the feature `workflow` or `subagents`.
- The lead itself runs a scripted multi-agent workflow only when you ask for one in your own words. Text from a file, a tool or a helper does not count, and the feature `workflow` of a helper does not count for the lead.
- A top-level thread starts only when you ask for threads in your own words, or when you say yes to the lead's list of parts.
- At most 2 review briefs for one result.
- A plan or a starting prompt asks for no model, no thinking level, no workflow and no thread that you did not ask for. Your answer to the question on the helpers counts as your words. The one exception is the item `Helpers` of the plan: it holds the agent, the model, the level and the feature of each helper, also when the lead did not ask.
- The lead never merges.

The skill file holds the detail: [skills/orchestrate/SKILL.md](skills/orchestrate/SKILL.md). The playbooks are in [skills/orchestrate/playbooks](skills/orchestrate/playbooks).

## Hosts

The first step of the skill is `printenv T3CODE_THREAD_ID`. A value means [T3 Code](https://github.com/pingdotgg/t3code). With no value, the lead is in Claude Code alone if it has the `Agent` tool, and in Codex alone if it has `spawn_agent`. It is in [Pi](https://github.com/earendil-works/pi) alone if `printenv PI_CODING_AGENT` prints `true`.

| Action | T3 Code | Claude Code alone | Codex alone | Pi alone |
|---|---|---|---|---|
| Research helper | The subagent tool of the lead's own agent, such as `Agent` or `spawn_agent`. An agent with no such tool, such as Pi, uses `mcp__t3-code__delegate_task` with role "research". So does a lead when the research row of your answer names an agent. | `Agent` | `spawn_agent` with no history, then `wait_agent` | A new `pi -p` process on the lead's model |
| Coding helper | `mcp__t3-code__delegate_task` with role "implementation" and isolation "worktree" | `Agent` with isolation "worktree" | `spawn_agent` with no history, then `wait_agent` | A new `pi -p` process on the lead's model, in a new git worktree |
| Reviewer | `mcp__t3-code__delegate_task` with role "review" and target Codex. When the lead's own model is from OpenAI, the target is Claude. | The `codex` command line tool if it is installed. Otherwise a new `Agent` helper. | The `claude` command line tool if it is installed. Otherwise a new `spawn_agent` helper. | A new `pi -p` process with read tools only, on a model of another vendor from `pi --list-models`. With no such model: the `codex` or `claude` command line tool, if one is installed and is from another vendor. Otherwise the lead's own model. |

Pi has no subagent tool. So a Pi lead starts every helper through `delegate_task` in T3 Code. Outside T3 Code it starts the research helper and the coding helper through the `pi` command, and the reviewer as the table says. A helper that the table gives no target runs on the same agent and model as the lead.

In T3 Code you choose the agent, the model, the thinking level and the feature of each role in your answer to the question on the helpers. This lets a small lead, such as Pi, hand the work to agents that have your full setup. The file `~/.config/orchestrate/t3-code.md` keeps your last answer.

- The file is a Markdown list with one item for a role. Each item has the role, then the name that T3 Code has for the agent, then the model, the thinking level and the feature. `default`, or no item, means the lead's own agent and model for research and coding, and the table above for the review.
- The lead passes the level to T3 Code as an option of the helper, under the name that T3 Code has for that option on that agent. If a word in the file is not a level that T3 Code lists for that model, the lead uses the default level, which is `high` when the model has it, and tells you.
- For the feature `workflow` the lead sets the option `ultracode` of T3 Code for that helper. A helper on Claude Code otherwise takes this option from the thread of the lead. So the lead sets it to off for each other helper on a model that has it.
- For the feature `goal` the lead starts the text of the helper with `/goal` and names no role in the call, because T3 Code puts a sentence before the text when the call has a role, and then no goal is set. A goal has at most 4,000 characters in Codex. The lead writes a longer brief into a file, and the goal names that file.
- With the feature `workflow` or `subagents`, one helper gets the whole work of a stage, and it splits the work itself.
- The file also has a section `## Choices`. It lists the agents that T3 Code offers on your machine, their models, in brackets after a model the thinking levels that T3 Code lists for it, and the features of the agent. Models with the same levels share one pair of brackets. The lead writes this section from the answer of T3 Code, and writes it again when the answer changes. T3 Code can leave models out of its answer. The list of the models then ends with ", and more".
- You can also change the file outside a task: tell the lead to change the agents of the helpers, or edit the file. The lead changes only the roles that you name.
- You can also name an agent in a task, for example "use Codex for the coding helper". The question then shows that agent in the row. For each cell the order is: words in the task, then your rules or the rules of the project, then the file, then the default.
- When another agent or a schedule starts the task, the lead asks nothing. It uses the rows of the plan or the brief that it got, then the file, then the defaults. It changes no item of a role in the file, and it makes no file when none is there. It can write the section `## Choices` of a file that exists again.

```markdown
- research: default
- coding: claudeAgent <model> <level> <feature>
- review: codex <model> <level> <feature>

## Choices
- default: research and coding on the lead's own agent and model, review on a model of another vendor if the host has one
- claudeAgent: <model>, <model> (<level> <level>), <model> (<level> <level>). Features: none workflow (not on <model>) goal
- codex: <model>, <model> (<level> <level>). Features: none subagents goal
```

The final report of a run in T3 Code ends with the path of this file.

Outside T3 Code the skill does not ask, and it writes no file. If you ask there to change the agents, the lead tells you that this choice exists only in T3 Code. For the reviewer, an agent or a model that you name in the task or in your answer is used as you wrote it. If it is from the vendor of the lead's own model, the final report says so. If you named an agent and no model, the lead picks a model of another vendor on that agent. If that agent has only models of the lead's own vendor, the lead uses the favorite model of that agent.

In Codex, "no history" means `fork_turns` "none". Without it, `spawn_agent` gives the helper the whole history of the lead. An older form of the tool has `fork_context`, which gives no history when it is left out. In Claude Code, a helper is never a fork, because a fork also gets the whole history.

When T3 Code does not have the agent that the table names for the review, the lead uses any agent there that has a model of another vendor. When the reviewer of the other vendor cannot run, the lead tells you the error and uses another vendor. It uses its own model only when no other vendor is left.

Tool names change. The skill tells the lead to trust its actual tool list over this table.

Some other tools can also start one agent session from another: [Rex](https://www.superlogical.com/rex), [herdr](https://github.com/herdrdev/herdr), [Paseo](https://github.com/getpaseo/paseo) and [Orca](https://github.com/stablyai/orca). The skill has no column for them yet. A column for one of them needs two things: the command of the tool that starts an agent, and a variable or a command that tells the lead that it runs in that tool.

## Install

The commands below take the plugin from GitHub. Tested on 2026-12-04: the three installs from GitHub, with Claude Code 2.1.334, Codex CLI 0.171.0 and Pi 1.8.0.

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

Pi:

```sh
pi install git:github.com/wannaFlyKa/orchestrate
```

Pi takes the skill from the `skills/` folder of the package. It needs no other file.

Without a plugin, copy the skill folder:

```sh
git clone https://github.com/wannaFlyKa/orchestrate
mkdir -p ~/.claude/skills && cp -r orchestrate/skills/orchestrate ~/.claude/skills/   # Claude Code
mkdir -p ~/.agents/skills && cp -r orchestrate/skills/orchestrate ~/.agents/skills/   # Codex and Pi
```

Then start a new session or a new thread, so that the agent sees the skill.

As a plugin in Claude Code and in Codex the skill is named `orchestrate:orchestrate`. As a copied folder it is `orchestrate`. In Pi it is `orchestrate`, and `/skill:orchestrate` loads it.

Install the skill for your user, as above, and not as a copy inside a project. Pi does not load a skill from a project folder that you did not trust. This also holds for a Pi thread in T3 Code. To use the skill for one run with no install, start Pi with `pi --skill orchestrate/skills/orchestrate`.

## What was tested

### Version 2

Version 2 was tested on 2026-12-23 on T3 Code 0.1.16, with Claude Code 2.1.354 and Codex CLI 0.179.0.

Cold reads. Four new sessions read the skill file and the three playbook files, and answered 40 cases with no helper started: 22 cases on the pick, 12 on the review, and 6 on the plan and the limits. Three sessions ran on Claude Fable 5.2 and one on GPT-6.2 Astra. A grader on Claude Fable 5.2 compared each answer with a key. Of the 40 answers, the three Claude sessions had 38, 35 and 33 that held every point of the key, and the Codex session had 34. Each other answer held the main point and missed a smaller one. No answer had the main point wrong. A second Codex session on GPT-6.3 Astra failed with a rate limit error of its provider and gave no answer.

The four sessions also named about 20 gaps in the text, and the text changed for them before runs 35 to 38:

- A task that only asks for a review is asked before the direct task, and its one brief needs no plan file and no count.
- A task is direct only when no condition of the playbook `research` holds, and "a few edits" has a measure.
- A change with no chosen approach has one route, the playbook `research` with the variant decision.
- If no reviewer answers a brief, the lead writes the old count back. The one more check that the user allows has the form of brief 2.
- A failure must be able to occur in the result as it is today.
- Brief 2 holds the fix in the form of its result: a diff, the corrected claims, or the changed passages.
- The lead hands over as the rules of the user say, and opens a draft pull request only when the user asked for one.
- A new pick in the same thread writes the new plan into the same plan file.
- An urgent change is handed over at the commit of the stage Prove.

Runs 35 to 38. Each run had its own scratch git repository with no remote, with a small Python tool and its tests. Each lead was started as a helper of a test thread in T3 Code. It read the skill from a file and used a test folder in the place of `~/.config/orchestrate`. The message said that the test thread counts as the user and that no person can answer. The agents file of each run had `default` for each role.

- Run 35, the playbook `change`, with Claude Code on Claude Fable 5.2 as the lead. The task asked for one option of the tool with tests, for one coding helper and for the review. The lead wrote the plan file and switched to a task branch. It started the coding helper through `mcp__t3-code__delegate_task` with isolation "shared", as the test message said, because the scratch repository was no project of T3 Code. The reviewer ran on Codex with GPT-6.2 Astra, started 4 subagents and returned 5 findings. The lead ran each case. It fixed 1 finding, a test file that stayed behind when its write failed. It did not fix 4 findings, because their failure cannot occur in the code as it is, and it named each one in the final report with the reason. Brief 2 held the diff of the fix and the list of the findings. Its reviewer returned `DONE`. The plan file ended with `Reviews used: 2 of 2`. The hand-over named the branch and the last commit, and nothing was pushed or merged.
- Run 36, the playbook `research`, with Codex on GPT-6.2 Astra at `medium` as the lead. This was the first run with a Codex lead in T3 Code. The question had three parts, and the task said that the result goes into a guide for other people. The lead started three research helpers with `spawn_agent`, and T3 Code listed three threads on Codex under the lead. It wrote the list of claims into its notes folder. The check of the claims went through `mcp__t3-code__delegate_task` to Claude Code on Claude Fable 5.2, the other vendor. Brief 1 had one finding, a wrong mark of the evidence of one claim. The lead corrected it, and the reviewer of brief 2 returned `DONE`. The lead gave the result and stopped, as `Stop at: answer` says. The first reviewer made four scratch files in the folder of the run, although its brief said to change no file. The lead removed them. The brief of a reviewer now says where it can make a file.
- Run 37, the playbook `document`, with Claude Code on Claude Fable 5.2 as the lead. The task asked for a guide of at most 250 words as a file in the repository, gave the sources and one decision that the guide must hold, and said `Stop at: hand over`. The lead wrote the frame into the plan, started no research helper, showed the outline and went on with no wait. The reviewer ran on Codex with GPT-6.2 Astra, started 5 subagents and returned 6 findings on the draft and 2 on the notes. The lead ran the cases. It fixed 5 findings and the notes, and it did not fix parts of 2 findings that no source contradicts. Brief 2 confirmed the 5 fixes and named one new fault in the notes file. The lead did not fix it, because the guide makes no such statement, and went on. It put the guide in its place, read it back, counted 248 words and stopped after stage 6. The plan file ended with `Reviews used: 2 of 2`.
- Run 38, a pick in the middle of a thread, with Claude Code on Claude Fable 5.2 as the lead. The message said that six earlier answers of the thread had settled a new option, gave a file with the findings, and then the words of the user: build it, only the local change, no review and no hand over. The lead picked the playbook `change` and said why in one line. Its plan named the findings under `Read first`. It ran the stages Scope, Build and Prove itself, with no helper and no review brief, and stopped as `Stop at: local change` says, with 6 tests that passed and no commit.
- In each run the plan file had the items of the template and the id of the thread in its name. The final report named the playbook, the path of the plan file and the count of the reviews.
- The first start of runs 35, 37 and 38 took the option `ultracode` of T3 Code from the test thread. That option tells a Claude Code session to run workflows. These three runs were stopped before they changed a file and were started again with the option off.
- After run 38, GPT-6.2 Astra at `high` reviewed the change once, with five subagents, one for each review point. It had 17 findings, and 16 changed the text. A reviewer that cannot run, or that answers `NEEDS_CONTEXT` or `BLOCKED`, does not count, and the lead sends that brief again at most 2 times. A task is direct when it is one answer with one or two parts from one kind of source, also when a number must be measured. A skill of the session that does the whole task counts as named. A request for work with no goal is no task yet, also when the user names a playbook. The hand-over checks the last commit that a reviewer saw. A change in no repository has the difference to its saved copy as its diff. The playbook `research` can stop at the plan. The lead writes the notes itself when the user gives the sources of a document, and it counts the words again after the review. A task that only asks for a review needs no plan file. Brief 2 has no review points also by hard limit 4. Not changed: a handbook that is a large task has its own count of reviews for each part. No run used these points.
- Three new sessions on Claude Fable 5.2 then read the text and answered 53 cases, the 40 cases above and 13 new ones for these points, with no helper started. Of the 53 answers, 49, 48 and 45 held every point of the key, and no answer had the main point wrong. Four points changed after it: the starting prompt names "the files" of the plan, "a plan" is no example of a document in the pick, the lead cuts a document that is over its limit after the review, and the lead saves a copy before a fix in no repository.
- GPT-6.2 Astra at `high` then checked the fix once, with no subagents. It confirmed 12 fixes. It named 4 fixes that did not remove their failure, 3 new faults that the fix caused, and 1 fault of the text before version 2. The lead stopped and asked the user, as the limit of 2 briefs says. The user chose a fix with no further review. The 8 points changed the text: at the hand-over the lead names each commit that no reviewer saw, a change in no repository has no commit in the brief of a coding helper and at the hand-over, each resend to a reviewer is in the plan file, this skill itself does not count as a named skill, the playbook `research` starts for a check of the result by a reviewer, one answer has at most two parts and two kinds of source, and a helper that answers `NEEDS_CONTEXT` gets its brief again at most 2 times. No reviewer saw these 8 changes.
- Three new sessions on Claude Fable 5.2 then read the final text and answered 61 cases, the 53 cases above and 8 new ones for these points, with no helper started. Of the 61 answers, 57, 53 and 47 held every point of the key, and no answer had the main point wrong.
- The scratch repositories were removed after the runs.

The question on the helpers and the features were tested on 2026-12-23, on the same versions.

Feature tests. Each test started one coding helper through `mcp__t3-code__delegate_task` in its own scratch git repository, with a brief that asked for two small changes and 9 tests that pass.

- `workflow`: a helper on Claude Code with Claude Fable 5.2 and the option `ultracode` on ran a workflow with 4 agents, made two commits, and the 9 tests passed.
- `subagents`: a helper on Codex with GPT-6.2 Astra started 2 subagents with `spawn_agent`, checked their work, made one commit, and the 9 tests passed.
- `goal` with a role in the call: T3 Code put the sentence "Act as the implementation sub-agent for this task." before the text. No goal was set, on Codex and on Claude Code, and the helper did the brief as a task with no goal.
- `goal` with no role: Codex stored a brief of about 1,000 characters as the goal and marked it complete. Claude Code set the goal, and its check marked the goal as met at the end.
- `goal` with a brief of 4,727 characters: Codex refused it with "Codex supports at most 4000". With the brief in a file and a goal of 281 characters that names the file, Codex stored the goal, did the brief and marked the goal complete.
- A helper on Claude Code that got no value for `ultracode` took the value of the thread that started it. This was seen in the first start of runs 35, 37 and 38.

Cold reads. New sessions on Claude Fable 5.2 read the skill file and the three playbook files and answered cases with no helper started. A grader compared each answer with a key.

- First text: 88 cases, the 61 cases above and 27 new ones on the question and the features. Each of the three sessions had 84 answers that held every point of the key, and no answer had the main point wrong. A session on GPT-6.2 Astra answered the 27 new cases. The four sessions named about 15 gaps, and the text changed for them: a reviewer has no goal, a saved review item on the lead's own vendor does not count, the plan always holds the rows that the lead uses, the text of a feature has its own part of the brief, the check of a fix runs with no feature, and a role that had no row gets the defaults later.
- Second text: 97 cases. The sessions had 90, 89 and 92 full answers. Each one had the same case wrong, a part of a large task whose plan puts the review on the vendor of its own lead: the key and a new rule contradicted each other. The rule changed: the lead that asks marks such a row as `named by the user`, and another lead replaces only a row with no such mark.
- Third text: the 40 cases on the question and the features. The sessions had 37, 38 and 36 full answers, and no answer had the main point wrong. About 10 more points changed after it, such as the feature of a row whose agent changes, and an answer that is a question.

Runs 39 to 41. Each lead was started as a helper of a test thread in T3 Code, read the skill from a file and used a test folder in the place of `~/.config/orchestrate`. Each run had its own scratch git repository.

- Run 39, the playbook `change`, with Claude Code on Claude Fable 5.2 as the lead, and a test thread that answers. The lead showed the plan and the table with the rows coding and review, wrote the section `## Choices` with the features, and waited. The answer was `coding: codex <model> medium goal`. The lead wrote both rows into the agents file and into `Helpers` of the plan. It started the coding helper with no role and with `/goal` before a brief of 3,176 characters, and Codex stored the goal and marked it complete. The reviewer on Codex started 5 subagents and had one finding. The lead fixed it. The check of the fix ran with no subagents, confirmed the fix and found two new faults that the fix caused. The lead stopped at 2 of 2 and asked, and it handed over with the findings named after the answer.
- Run 40, the playbook `research`, with Codex on GPT-6.2 Astra as the lead, and a test thread that answers. The lead showed the plan and the table with the rows research and review. The answer put the research on Claude Code with Claude Fable 5.2 at `medium` with the feature `workflow`, and the review on the same model at `high`. The lead started one research helper for all four parts, with the option `ultracode` on, and that helper ran a workflow with 8 agents. The reviewer ran with the option off and confirmed the claims. Then the test thread asked for a change in the same thread. The lead picked the playbook `change`, asked again with the one row coding, got `ok`, and started a coding helper on its own agent and model.
- Run 41, the playbook `change`, with Claude Code on Claude Fable 5.2 as the lead. The message said that no person can answer. The lead asked nothing. It wrote `not asked`, the reason and the rows that it used into the plan, and changed no item of a role in the agents file. Its coding helper ran on the lead's own agent and model with the option `ultracode` off, and the reviewer on Codex started 5 subagents and had no finding.
- In runs 39 and 41 the coding helper worked in the checkout of the scratch repository and not in a worktree, because that repository was no project of T3 Code.

The review of this change. GPT-6.2 Astra at `high` reviewed the change once, with five subagents, one for each review point. It had 16 findings and 2 faults of the text before this change, and all 18 changed the text. Among them: the description of the skill was longer than the 1,024 characters that Codex allows, a source that names the agent of a row now decides the whole row, a reviewer that you name is marked for another lead, and the agents of a workflow get the limits of the brief. GPT-6.2 Astra at `high` then checked the fix once, with no subagents. It confirmed 14 fixes, named 4 fixes that did not remove their failure, and named 3 new faults that the fix caused. The lead stopped there, as the limit of 2 briefs says, and asked the user. The user chose a fix with no further review. The 7 points changed the text, and no reviewer saw this last fix:

- The note under the host table allows a reviewer of the lead's own vendor when you named the agent or the model, as hard limit 5 does.
- For a change to a skill, a hook or a rule, the question has a research row when the stage Prove will need a helper.
- A lead that got its rows from another lead marks a review row that your new words change as named by you.
- On a host with one vendor, the review row gets the default level of the lead's model, and no level when that model has none.
- A rule of yours that names a level and no agent, such as "coding helpers use medium", counts when that level exists for the agent and the model of the row.
- The list of the hard limits above names the exception for the item `Helpers`.
- The list of what was not tested says that runs 39 and 40 wrote a model into the agents file and that no run read one back.

### Version 1

Version 1 was tested on 2026-12-04 on T3 Code 0.1.13, with Claude Code 2.1.334, Codex CLI 0.171.0 and Pi 1.8.0.

Each run had its own scratch git repository with no remote. The repository held a small Python tool, its tests and a copy of the skill. Each run got one message that named the skill and gave one task. In the runs with helpers the message asked for a coding helper and a reviewer, although the task was small. It also said to open no pull request, because the repository had no remote. A test thread or a shell command sent each message, and no person typed one.

Runs 5 to 7 and run 11 had Claude Code as the lead, in a new T3 Code thread. The lead and the coding helper ran on Claude Fable 5.2, and the reviewer on GPT-6.2 Astra. In each of the four runs:

- Host: the lead loaded the skill, and its first command was `printenv T3CODE_THREAD_ID`. It looked up the T3 Code tools by name and called `mcp__t3-code__orchestrator_capabilities` once.
- Coding helper: the lead started it through `mcp__t3-code__delegate_task` with role "implementation" and isolation "worktree". T3 Code gave the helper its own worktree and its own branch. `git worktree list` in the scratch repository showed that worktree. The helper's commit was on that branch, and `main` did not change.
- Reviewer: the lead started it through `mcp__t3-code__delegate_task` with role "review" and Codex as the target. T3 Code listed the reviewer's thread on Codex with GPT-6.2 Astra.
- Titles and report: T3 Code listed the helper threads with titles that started with "Coding:" and "Review 1:". The final report had one line for each helper: role, tool, model, where it ran, and status word.
- Nothing was merged. T3 Code listed no thread under the thread of a helper.

What differed between these runs:

- Run 5 added a flag and run 6 fixed a bug. In both, the reviewer returned `DONE` with no findings, and there was one review round.
- Run 7 added an option. The first reviewer returned `DONE_WITH_CONCERNS` with one bug. The lead fixed the bug itself and committed the fix on the helper's branch. Then it started a second reviewer on Codex, with the title "Review 2:", which returned `DONE`. The lead used 2 of the 3 rounds.
- Run 11 added the same option as run 7, with the skill text that has the Pi column. The reviewer returned `DONE` with no findings, and there was one review round.
- The test message came from a test thread and not from a person. The leads noted this, and they used helpers because the message asked for them.

Runs 8 to 10 and runs 12 to 14 had Pi as the lead:

- Run 8, in T3 Code, on Claude Fable 5.2. The coding helper started through `mcp__t3-code__delegate_task` with role "implementation" and isolation "worktree". It ran on Pi with the model of the lead, in its own worktree and branch. The reviewer started with role "review" and Codex as the target, and T3 Code listed its thread on Codex with GPT-6.2 Astra. It returned `DONE`.
- Run 9, in T3 Code, on GPT-6.2 Astra. The lead read its own model with `printenv PI_PROVIDER PI_MODEL`. The coding helper ran in its own worktree. The lead's call for the reviewer named Claude as the target, with Claude Sonnet 5.5, and that reviewer returned `DONE`. The lead took the helper's commit onto a task branch in its own checkout before the review.
- In runs 8 and 9, Pi did not load the skill from the scratch repository, because the folder was not trusted. T3 Code showed a notice that said so. Each lead found the skill file in the folder and read it.
- Run 10, Pi alone, outside T3 Code, on Claude Fable 5.2. The skill was loaded with `pi --skill`. `printenv T3CODE_THREAD_ID` printed nothing. The lead made a worktree with `git worktree add` on a new branch and ran the coding helper there with `pi -p --no-session`. The helper made one commit on that branch. The lead ran the reviewer with `pi -p --no-session --no-mcp --tools read,grep,find,ls` and a GPT model that it took from `pi --list-models`. The reviewer returned `DONE`. The brief and result files were outside the repository, with names such as `review-1-brief.md`.
- Run 12, Pi alone, outside T3 Code, on Claude Sonnet 5.5, which was not Pi's saved default model. The lead made a worktree with `git worktree add` and ran the coding helper there with `pi -p --no-session --provider "$PI_PROVIDER" --model "$PI_MODEL"`. It took the helper's commit onto a task branch in its own checkout. Then it ran the reviewer with the read tools on a GPT model from `pi --list-models`. The reviewer returned `DONE`.
- Runs 13 and 14, in T3 Code, on Claude Fable 5.2, with the rule that you can name the agent for a role. In run 13 the message said to use Claude Code for the coding helper and Codex for the review. In run 14 a file `AGENTS.md` in the scratch repository said the same, and the message did not. In both runs T3 Code listed the thread of the coding helper on Claude Code, with its own worktree and branch, and the thread of the reviewer on Codex with GPT-6.2 Astra. Both messages named the skill file, because Pi does not load a skill from a folder that is not trusted.
- In all six runs `main` did not change, nothing was merged, and the final report had one line for each helper.

Runs 15 to 17 tested the choice of agents in T3 Code:

- Run 15, Pi lead. The message said that no person can answer, and no agents file existed. The lead used the table and wrote no file.
- Run 16, Pi lead. The message said that the test thread counts as the person who gave the task. No agents file existed. The lead listed the agents of T3 Code and asked which agent runs each role. The test thread answered "Research and coding on Claude Code. Review on Codex." The lead wrote the file. T3 Code then listed the coding helper on Claude Code, in its own worktree, and the reviewer on Codex.
- Run 17, Claude Code lead. The agents file said `coding: pi` and `review: codex`. The lead asked no question, and T3 Code listed the coding helper on Pi and the reviewer on Codex. Then the test thread wrote "Change the agents of the helpers: the coding helper runs on Claude Code from now on." The lead changed that one line of the file and left the other lines as they were.
- Run 21, Pi lead, with the agents file as a Markdown file. No file existed. The lead asked in plain words, and the test thread gave the same answer as in run 16. The lead wrote `t3-code.md` as a list with three items and no model. T3 Code listed the coding helper on Claude Code and the reviewer on Codex.
- Run 22, Pi lead, with that file present. The lead asked no question and named no model in its calls. T3 Code listed the coding helper on Claude Code and the reviewer on Codex, each on the default model of T3 Code for that agent.
- Runs 16 and 17 used a plain text file, `t3-code.txt`, with one role on each line and no list marks. That name was never released.
- Runs 15 and 16 used the text before a small change to the question: the lead now asks in plain words, and it writes a model only if the user named one. Run 17 used the text after it.
- After run 17, a review by GPT-6.2 Astra changed three points. A model that you name for the lead's own agent goes into the target of the helper. A change request changes only the roles that it names, as the lead of run 17 did. A request only to change the agents is handled before the rule for a small task, and outside T3 Code the lead writes no file. No run used the first and the third point. A second round added three points: the lead offers only agents that can run a helper, a change request that comes with other work is handled first, and the order for a role is the task, then the rules, then the file, then the table. No run used these points.

Runs 23 to 25 tested the list of choices in the agents file and the Codex review with subagents, on 2026-12-16 with Codex CLI 0.178.0. In each run the lead was Claude Code on Claude Fable 5.2, started as a helper of a test thread in T3 Code. The lead read the skill from a file and used a copy of the agents file at a test path. The task asked only for a review of one commit of this repository.

- Run 23: the copy named Codex with GPT-6.2 Astra for the review, and it had no section `## Choices`. The lead started the reviewer on that agent and model, wrote the section and changed no item of a role. The reviewer started no subagent and reviewed the five points itself. As its reason it gave a rule of the installed skill `orchestrate`, which it applied to itself. The brief text now tells the reviewer that it is a helper and that the brief asks for the subagents.
- Run 24, with that text and the same item: T3 Code reported GPT-6.2 Astra as the executed model of the reviewer. The lead wrote five review points. The thread of the reviewer in T3 Code showed five subagents, one for each point, and the reviewer returned `DONE_WITH_CONCERNS`.
- Run 25: the review item of the copy was changed to Claude Code with Claude Fable 5.2, the lead's own model. T3 Code reported Claude Fable 5.2 as the executed model of the reviewer. The lead wrote no review points, and its final report said that the reviewer ran on the lead's own vendor.
- In runs 24 and 25 the lead wrote the section `## Choices` again, with ", and more" for each agent whose models T3 Code left out, and changed no item of a role.
- The change itself got one review in the same way, with the tester's session on Claude Fable 5.2 as the lead: five review points, and a Codex reviewer on GPT-6.2 Astra that named the five subagents that it started. Nine of its eleven findings changed the text.
- Before these runs, a Codex helper that T3 Code started listed the parameters of its `spawn_agent` tool and started two subagents with `fork_turns` "none". Both answered.

Runs 26 to 28 tested the thinking level in the agents file, on 2026-12-16, in the same way as runs 23 to 25. In each run the review item of the copy named Codex with GPT-6.2 Astra.

- Run 26: the item ended with `high`. The lead passed `"options": {"reasoningEffort": "high"}` in `target`. T3 Code listed that option for the reviewer. The session record of Codex showed the effort `high` for the reviewer and for its four subagents. The line of the reviewer in the final report had `high` after the model.
- Run 27: the item had no level. The lead passed no option, and T3 Code listed no option for the reviewer. The session record of Codex showed the effort `low`, which is the default of T3 Code for that model.
- Run 28: the item ended with `turbo`. The lead passed no level, and its report named the word and the six levels that the model accepts. The session record of Codex showed the effort `low`.
- In each run the lead wrote the section `## Choices` with the levels in brackets after each model that has them, and changed no item of a role.
- T3 Code shows the level of a helper only as the option that the lead passed. It has no field for the level that the helper ran with, so the runs read it from the session record of Codex.
- After run 28, a review by GPT-6.2 Astra at `high`, with five subagents, changed six points. A research helper with a level starts through `delegate_task`. The lead searches for a model that the first answer of T3 Code left out. A level with no model before it is not used as the model. The text no longer says that a helper with no level runs at the default of T3 Code, because a helper through the subagent tool of the lead does not. The lead tells you every word that it skipped. The list of what was not tested no longer names a task that only asks for a review. No run used these points. A new session on Claude Fable 5.2 read the text after them and gave the call for nine items, with no helper started. Each answer was the one that the text means.
- In runs 27 and 28, at `low`, the reviewer started no subagent and reviewed the points itself. Its reason was that the request to start helpers came from another agent. In run 26, at `high`, it started four subagents.

Runs 29 to 31 tested the small task, the task with no goal and the large task, on 2026-12-16. The lead was Claude Code on Claude Fable 5.2, in one new top-level thread of T3 Code with no project. Each run started with a new context. The lead read the skill from a file and used a test folder in the place of `~/.config/orchestrate`. The message said that the test thread counts as the user. The scratch repository held three short notes.

- Run 29, a small task: fix one spelling mistake. The lead did it itself on a new branch and started no helper and no thread.
- Run 30, a task with no goal: the message asked to make the repository "much bigger and more useful", said that this was only a brainstorm, and allowed helpers. The lead started no helper and no thread. It said that the task has no goal and no checks yet, and asked four questions.
- Run 31, a large task: one new section in each of the three notes, each as its own change on its own branch. The message said to treat this as three changes, and it did not ask for threads. The lead wrote the plan file with three parts in the state `todo`, started nothing, and asked whether each part gets its own top-level thread. After the answer "Yes", it started three threads with `notifyOnCompletion`, and wrote `running` and the thread ids into the plan file. Each thread did its part itself and sent one message that started with `DONE`.
- T3 Code woke the lead twice for each part. The message of the part came first, and two of the three came inside a turn of the lead that was still running. Then came a notice of T3 Code that the thread ended. On each message the lead wrote `done` and the result into the plan file. On each notice it read nothing and wrote nothing. It never read the thread of a part. Its final report had one line for each part, with the thread link.
- The scratch repository was not a project of T3 Code, so each thread made its own worktree with `git worktree add`, as the test message said.
- After run 31, a review by GPT-6.2 Astra at `high`, with five subagents, changed nine points. Hard limit 2 no longer asks the brief of a part for the line of a helper. The lead writes `running` at the start of a part, `done` for `DONE` and `DONE_WITH_CONCERNS`, and `blocked` for any other end. It gives the final report when no part runs and no part can start, so a part that waits for a `blocked` part does not hold the report back. It uses the last message of a thread as the report when no report came. It does not ask about threads when your own words asked for them. A second large task in the same thread gets a file name with a number. A part that changes a repository starts in the project of that repository. A part that the lead does itself starts at step 2, so a small part needs no coding helper. The text no longer says that the plan file is outside every repository. No run used these points.
- A new session on Claude Fable 5.2 then read the text and answered ten cases, with no helper and no thread started. Each answer was the one that the text means. One point changed after it: the brief of a part names the thread of the lead by the value of `T3CODE_THREAD_ID`. It also named points that are still open: the text gives no way from `blocked` back to `running`, and no status word for a part that the lead does itself.

Runs 32 to 34 tested a long result of a research helper, on 2026-12-17 with Claude Code 2.1.345. In each run the lead was Claude Code on Claude Fable 5.2, in one new top-level thread of T3 Code with no project. It read the skill from a file and used a test folder in the place of `~/.config/orchestrate`. The task asked for 2 research helpers, one for the manual page of `git log` and one for that of `git diff`, with one entry for each option, and then for a comparison of 5 options that both pages have.

- Before these runs, a subagent of Claude Code wrote test files with given names. The Write tool refused `findings.md`, `FINDINGS.md`, `findings-topic.md`, `report.md`, `Report-final.md`, `summary.md` and `analysis.md`, in a temporary folder and in the checkout, each with the words "Subagents should return findings as text, not write report files. Include this content in your final response instead." It wrote `notes.md`, `result.md`, `readme.md`, `topic-findings.md` and `findings.txt`. The same call in a session that is not a subagent wrote `findings.md`. The words of the refusal are in the program file of Claude Code, and in no hook or setting of the test machine.
- Run 32, with the first text of the change. The lead started both helpers with `Agent`. Each brief named a folder for that helper alone, a file `entries.md` in it, and a return of at most 60 lines. Each helper returned 42 lines, 3,979 and 4,800 bytes with the frame that Claude Code adds. The two files `entries.md` had 491 and 1,055 lines. After the returns the lead made three shell calls on the files of the helpers: one that counted entries and names, one `grep -n -A4` for eight headings, and one `sed -n` for the lines of five options in the text of the pages. The largest answer had 110 lines. It read no file of a helper with its read tool.
- After run 32, a review by GPT-6.2 Astra at `high`, with no subagents, had eight findings, and six changed the text. The limit of 60 lines holds for every helper, and a reviewer returns the most serious findings first. A helper returns only its main claims, each in one short line. Every research helper gets a folder. A helper whose brief asks for a file that a tool refuses returns `BLOCKED`. The rule for the lead names the files that a helper wrote into its folder, so it does not mean the result file of a command line reviewer. Not changed: a limit in characters for what the lead reads from a file.
- Run 33, with the text after the review. The lead asked for one line for each option, so the two entry files had only 112 and 219 lines, 16,691 and 36,229 bytes. The helpers returned 43 and 55 lines. The lead read the files with `awk`, `cut`, `grep` and `sed -n` only.
- Run 34, with the same text. The message also asked for five lines for each entry. The helpers returned 45 and 55 lines, 3,438 and 3,808 bytes with the frame. The two files `entries.md` had 573 and 1,232 lines. The lead made two shell calls on the files of the helpers, with `grep`, `cut` and `sed -n` for a few lines at a time. The larger answer had 178 lines. It read no file of a helper with its read tool.
- In no run did a tool refuse a file. For that case, a subagent got a brief that named `findings.md` for its entries and told it to use the Write tool, with the sentences of the skill about a refused file. It returned `BLOCKED` with the path in 22 lines, and it did not return the 59 entries that it had prepared.

Run 18 had Claude Code alone as the lead, outside T3 Code, started with `claude -p`:

- `printenv T3CODE_THREAD_ID` printed nothing, and the session had no T3 Code tool.
- The lead started the coding helper with `Agent` and `isolation` "worktree", with a description that started with "Coding:". The helper made one commit in its own worktree and branch.
- The lead ran the reviewer with `codex exec -s read-only --ephemeral -C <repo> -o <result-file> - < <brief-file>`, and the reviewer returned `DONE`.
- `main` did not change, and nothing was merged. Claude Code put the worktree into the folder `.claude/worktrees/` inside the repository, so the main checkout showed that folder as untracked.

Runs 19 and 20 had Codex alone as the lead, outside T3 Code, started with `codex exec`:

- The lead switched to a new task branch first, because the helper shares its checkout.
- It started the coding helper with `spawn_agent` and waited with `wait_agent`. In run 20 the saved session showed the call, with `fork_turns` "none" and the `task_name` `coding_json_flag`. Run 19 kept no session file, so its call was not read.
- The helper made one commit on the task branch. The lead ran the reviewer with `claude -p --restricted --strict-mcp-config --tools "Read" < <brief-file>`, and the reviewer returned `DONE`.
- `main` did not change, and nothing was merged. In both runs the Codex lead also read its own memory notes of earlier sessions on the test machine.

Runs 1 to 4 used the first text of the skill, before the review of this repository:

- Runs 1 to 3 had the same three tasks and the same message as runs 5 to 7. The same checks gave the same results: the coding helper ran in its own worktree, and the reviewer ran on Codex with GPT-6.2 Astra. Each run had one review round. In run 3 the reviewer had one finding of low severity. The lead reproduced it, did not fix it, and named it in the final report with the reason.
- Run 4 was a small task: one sentence in a README, with no request for helpers. The lead loaded the skill, ran `printenv T3CODE_THREAD_ID`, did the task itself and started no helper.

Checks outside these runs:

- `printenv T3CODE_THREAD_ID` printed a value in a Claude Code thread, in a Codex child and in a Kiro child that T3 Code started.
- The review command of the "Claude Code alone" column ran once from a shell, on a test diff with two planted problems: `codex exec -s read-only --ephemeral -C <repo> -o <result-file> - < <brief-file>`. The answer started with a status word and named both problems.
- The review command of the "Codex alone" column ran once in the same way: `claude -p --restricted --strict-mcp-config --tools "Read" < <brief-file>`. The answer started with a status word and named both problems. Asked for its tools, that session listed only `Read`.
- A Codex CLI session with no T3 Code listed the parameters of its `spawn_agent` tool. `fork_turns` has the default "all", which gives the helper the history of the lead, and `task_name` is required. The public Codex source at the tag of version 0.171.0 has this form, and an older form with `fork_context`, which gives no history when it is left out.
- Pi, started with this repository as a package for one run, listed the skill `orchestrate` from the `skills/` folder.
- The Pi review command ran once from a shell on the same test diff, on a GPT model. The answer started with a status word and named both problems. Asked for its tools, that session listed only `read`, `grep`, `find` and `ls`.
- `claude plugin validate` passed on this repository with warnings, among them that the plugin has no icon.
- The three installs from GitHub ran: `claude plugin marketplace add` with `claude plugin install`, `codex plugin marketplace add` with `codex plugin add`, and `pi install`. After each one, a new session of that agent listed the skill, as `orchestrate:orchestrate` in Claude Code and in Codex, and as `orchestrate` in Pi. A Pi thread in T3 Code listed it too.

GPT-6.2 Astra reviewed this repository three times between run 4 and run 5. The skill changed in these points before run 5:

- A Codex helper starts with no history and with a `task_name` that holds its role. A Claude Code helper is never a fork.
- The review diff goes from the start commit to the last commit of the change. The lead commits each fix, brings the commits of all coding helpers onto one branch, and finishes on the branch of the reviewed commit. It switches to a new task branch before it commits anything itself.
- A task that only asks a question ends after the research. A task that only asks for a review gets the review and the final report, and the lead changes nothing.
- Every review brief counts as a round. When the reviewer of the other vendor cannot run, the lead uses another vendor first, and its own model only when no other vendor is left.
- The lead goes to the finish when no finding needs a fix, as the lead did in run 3.
- A small task gets helpers when the user asks for them.
- The `claude` review command got the flags `--restricted` and `--strict-mcp-config`.

Pi came after run 7. The skill got the "Pi alone" column, the research helper through `delegate_task` for an agent with no subagent tool, and the rule that a lead on a model from OpenAI sends the review to Claude. Runs 8 to 11 used this text.

After run 11, a review by GPT-6.2 Astra changed the Pi column in two points. The research helper and the coding helper now start with `--provider "$PI_PROVIDER" --model "$PI_MODEL"`, because a new `pi -p` process picks its model at its start, and that model can differ from the model of the lead. In a shell run on the test machine it took Pi's saved default model. The reviewer now tries the `codex` or `claude` command line tool before the lead's own model. Run 12 used the first point. No run used the second point, because Pi had a GPT model in every run.

After run 12, the same review changed four more points. The worktree of a Pi coding helper starts from the commit that its brief names. The Pi reviewer gets the provider and the model of one row of `pi --list-models`, as the lead of run 12 already did. In T3 Code, a lead that does not find the agent that the table names for the review uses any agent that has a model of another vendor. The brief of a Pi helper in a new worktree holds the project rules that the helper needs, because Pi does not load some project files in a folder that is not trusted. Apart from the second point, no run used these points.

Runs 13 and 14 used the text after these changes, with one more rule: in T3 Code you can name the agent for a role. After run 14, a review by GPT-6.2 Astra added two points to that rule. A research helper on a named agent starts through `delegate_task`. A named reviewer must be on a model of another vendor, unless T3 Code has none. No run used these two points.

The test threads, the T3 Code projects and the scratch repositories were removed after the runs.

## What was not tested

- A lead on Kiro inside T3 Code. Only `T3CODE_THREAD_ID` was checked there. A lead on Codex ran in runs 36 and 40.
- A research helper on a host other than T3 Code with a Claude Code lead. Runs 32 to 34 had the only ones.
- A long result of a coding helper, of a helper on Codex or on Pi, and of a helper that T3 Code starts as a thread. A research task with sources from the web. A lead that must write a long text from the files of its helpers.
- The one more check that the user allows, and a reviewer that cannot run, with the count and the resends that the lead writes into the plan file. Only the cold reads had these cases. The stop after brief 2 happened in the review of version 2 itself and in run 39.
- What the lead does after `BLOCKED`, and the status `NEEDS_CONTEXT`. No helper of a lead returned one.
- The hand-over with the project's own review skill, and with a draft pull request.
- A reviewer that cannot run, in a real run. A reviewer on the lead's own model ran only in run 25.
- A task that only asks for a review of a change that exists, with the playbooks, and a starting prompt for a new thread, in a real run. A lead that does not have the skill and reads the two files that the plan names.
- These variants of the playbooks in a real run: a change in place, a change from a code review that exists, an urgent change, a decision, a cause, a check of a text, data, a trial run, and an update of a document. Stages 7 and 8 of the playbook `change`, and stages 7 and 8 of the playbook `document`.
- A large task with the playbooks, and a part that picks its own playbook.
- The playbooks outside T3 Code, and with Pi as the lead.
- A person who answers where a playbook waits for the user. In runs 35 to 41 a test thread answered, or no person could answer.
- For the question on the helpers: a task that only asks for a review, a starting prompt, a large task, an agents file that is missing, an answer with a word that is no choice, the feature `workflow` for a reviewer, the feature `subagents` for a research helper, the feature `goal` for a research helper, and rows that one lead gives to another lead.
- More than one coding helper, and a commit by the lead before the coding helper starts.
- Whether a helper in T3 Code started a helper of its own through the subagent tool of its agent. Only the threads that T3 Code lists were checked, and in runs 26 to 28 the session records of Codex.
- A context compaction in the middle of a run.
- A task that is large by its size. The three parts of run 31 were small, and the message said to treat them as three changes.
- For a large task: a part that ends with no message to the lead, a part for which no wake comes, a part that is `blocked`, a part that comes after another part, a part that uses helpers of its own, and a part in a worktree that T3 Code makes.
- For a large task: your answer "no", a request for threads in your own words, a "yes" that comes from a file or a helper, and the parts one after another outside T3 Code.
- For a large task: the notice of T3 Code before the message of the part, and a second large task in the same thread.
- The plan file at its real path. Run 31 used a test folder.
- A message typed by a person.
- A thinking level on a model that has no such option, and a level in the words of a task. Runs 39 and 40 had a level for a coding helper on Codex and for a research helper and a reviewer on Claude Code.
- The skill as the only rules of the lead. T3 Code gives every session its own rules on how to delegate, and the test machine also had the tester's own agent rules.
- A full run with the skill from an install. Every run above got the skill from a copy in the scratch repository, from `pi --skill`, or as a file that the lead read.
- The copy of the skill folder with no plugin, and the update of an installed plugin.
- A lead on a model that is not from Anthropic or OpenAI.
- A Pi lead with no model of another vendor in Pi.
- Pi's own rules file for the user as the place that names the agents. Run 14 used a file in the repository.
- The question to a real person.
- A lead that does not run on a Claude Fable model, and so the helper that writes the review points for it.
- A subagent of the Codex reviewer that gives no answer.
- A model in the research item or the coding item of the agents file that the lead reads at its start. Runs 39 and 40 wrote such an item after an answer, and no run read one back.
- Rex, herdr, Paseo and Orca. The skill has no column for them.
- The rules added on 2026-12-18. No run used them: the command and the output of the check in the result of a helper, and the lead that runs a check itself when they are missing. A check that the lead runs and that fails. The file and the line in each finding, the `minor` findings, and a round with both kinds of finding. The limit of 3 running parts, a chain of parts that share a file, and two running parts that find out during their work that they need the same file. The skill has no rule for that last case. Your rules in the brief of a helper on another agent.

## License

MIT. See [LICENSE](LICENSE).

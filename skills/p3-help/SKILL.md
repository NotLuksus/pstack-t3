---
name: p3-help
description: Guides users through pstack-t3 setup, /p3-mode, and picking the skill, playbook, or principle for a task. Type /p3-help with a question.
disable-model-invocation: true
---

# P3 help

Answer the user's question about pstack-t3, hand them a prompt they can send, and link the file the answer came from. For a help question, don't start the work. The user asked how, and a pstack-t3 run spends real tokens, so let them send the prompt.

A message that asks for work, such as "use pstack-t3 to fix this bug", is not a help question. Read [`p3-mode`](../p3-mode/SKILL.md) and do the work under it.

This file maps questions to the skills and playbooks that hold the answers. Those files own the details. Read the file you route to before you quote it, and trust it when it disagrees with this map. The links here point into the installed skills, which the user may not be able to open, so give the user the file's public copy: `https://github.com/NotLuksus/pstack-t3/blob/main/` followed by its path.

## Find out what they need

Infer the need from the message and the conversation. A named situation, such as "which skill reviews a PR?", goes straight to its section. If the need is still unclear, ask one multiple-choice question with these options, then answer only the section they pick:

- Get set up
- Start a task with `/p3-mode`
- Pick a skill for a situation
- Fix a run that went wrong
- Make pstack-t3 my own

Check the state that changes the answer, and mention it only when it does:

- No model table in the user's instructions (models scored for Cost, Intelligence and Taste) means every role runs on the parent model.
- No `verify-*` skill or other app harness in the project means agents have no scripted way to drive the app. Mention `/create-verification-skill` when the question is about proving a change works.
- No formal verification skill in the project means no property is checked past what tests reach. Mention `/create-formal-verification-skill` when the question is about a race, an invariant, or another case tests rarely hit. When one exists and the code it covers changed after the commit it records as last in sync, mention `/maintain-formal-verification-skill` if the question touches that code.

When the table is missing and it matters, say that pstack-t3 picks each role's model from a model table in the user's agent instructions, and give them `/setup-p3` to type. It matters when the user is new, the question is about setup or cost, or the answer depends on which models run. Say it at most once per thread, and answer their question too.

## Get set up

1. Install: clone the repository and run `./install.sh`, which links every skill into `~/.agents/skills/` (or `--project <repo>` for one project), or pin the skill directories with whatever manages the user's skills.
2. Run [`/setup-p3`](../setup-p3/SKILL.md). It checks that the user's instructions carry the model table every role resolves against, and shows which model each role gets today. Then it offers once each to generate a verification skill and a formal verification skill for the project, unless the project already has one.
3. Start a real task with `/p3-mode`, a goal, and a check that can pass or fail.

Installing changes nothing until the user invokes a skill. Only `/setup-p3` loads from the user's words. The [README](../../README.md) has the details. Offer to word their first prompt with them, per [`references/prompting.md`](references/prompting.md).

If cost is the worry, say where the tokens go and how to spend fewer. pstack-t3 spends extra tokens on delegated workers and review panels. Each role takes the cheapest model in the user's model table that meets its minimums, on the provider with the most headroom, so the table's cost scores and rules steer the spend. A panel runs one worker per seat. Save `/p3-mode` for work that needs rigor.

pstack-t3 is [pstack](https://github.com/cursor/plugins/tree/main/pstack) rewired for T3 Code: workers run through `delegate_task`, PR waits through `watch_pull_request`, and recurring runs through `schedule_task`. Other harnesses can read the skills, because they use the Agent Skills format, but the workflow skills that spawn workers or watch PRs need T3 Code's tools.

## Start a task with `/p3-mode`

`/p3-mode` matches the task to a playbook, copies the playbook's steps into the todo list, and runs the other skills as the steps need them. A good prompt states the goal and how to tell it's done. It doesn't list skills, because a hand-written sequence tends to drop or reorder steps the playbook would keep. Read [`references/prompting.md`](references/prompting.md) before you help word one.

`/p3-mode` attaches the skill to one message, and it fades as the thread moves on. Start each new task with `/p3-mode`. Mid-thread, "new task" makes the mode match a fresh playbook. `/p3-mode` already briefs the workers its playbook steps spawn as `p3-agent`. To get the same style from a worker of your own, open its `delegate_task` brief with [`agents/p3-agent.md`](../../agents/p3-agent.md).

## Pick a skill

The default answer is `/p3-mode`, which runs most of the others when its steps need them. Name a skill directly when the user wants more or less of something than the playbook gives. Read the skill before you recommend it, and give one example prompt.

| The user wants to | Skill |
|---|---|
| Do any non-trivial task with rigor | [`/p3-mode`](../p3-mode/SKILL.md) |
| Check that the agent understood their goal and the problem before it starts | [`/in-your-own-words`](../in-your-own-words/SKILL.md) |
| Get a prompt rewritten deeper, not bigger, before sending it: what a top professional would add, their raw material and methods, and an outside check. It returns the prompt and doesn't do the task | [`/sharpen`](../sharpen/SKILL.md) |
| Learn the expert words for what they're building, including words borrowed from neighboring fields, with every cited source checked, and get their description rewritten with them | [`/reframe`](../reframe/SKILL.md) |
| Know how code works now, or where new code should live | [`/how`](../how/SKILL.md) |
| Know why code is shaped this way, or where a number came from | [`/why`](../why/SKILL.md) |
| Understand a change or subsystem, explained plainly | [`/p3-teach`](../p3-teach/SKILL.md) |
| Catch up on their own recent work on a topic | [`/recall`](../recall/SKILL.md) |
| Catch up on what changed in this thread since their last message, in plain words and small visuals, with every item waiting on them listed and decidable from the reply alone | [`/ketchup`](../ketchup/SKILL.md) |
| Catch up like `/ketchup`, in a short subtitled video of slides, with the waiting calls as text under it | [`/ketchup-video`](../ketchup-video/SKILL.md) |
| Know what a small diff could break outside itself | [`/blast-radius`](../blast-radius/SKILL.md) |
| Settle types and module shape before code that crosses a function boundary | [`/architect`](../architect/SKILL.md) |
| Get several attempts at one brief, merged into the best one | [`/arena`](../arena/SKILL.md) |
| Run parallel checks over slices, or race workers, as delegated workers | [`/swarm`](../swarm/SKILL.md) |
| Have different models review a diff and try to break it | [`/interrogate`](../interrogate/SKILL.md) |
| Fix a bug test-first when a cheap local test exists | [`/p3-tdd`](../p3-tdd/SKILL.md) |
| Apply TypeScript rules to `.ts` or `.tsx` work | [`/typescript-best-practices`](../typescript-best-practices/SKILL.md) |
| Strip comments before review, using a reviewer that didn't write them | [`/no-comments`](../no-comments/SKILL.md) |
| Clean AI tells out of prose | [`/unslop`](../unslop/SKILL.md) |
| Write docs, an RFC, a README, a PR description, or a commit message to a standard | [`/technical-writing`](../technical-writing/SKILL.md) |
| Hear the last reply again in plain words | [`/bro`](../bro/SKILL.md) |
| Give agents a scripted way to drive the app and prove behavior | [`/create-verification-skill`](../create-verification-skill/SKILL.md) |
| Bring a verification skill and its feature map back in line with the app | [`/maintain-verification-skill`](../maintain-verification-skill/SKILL.md) |
| Formally verify a race, invariant, or other property that tests rarely reach | [`/create-formal-verification-skill`](../create-formal-verification-skill/SKILL.md) |
| Bring a formal verification back in line after the code it covers changed, and learn whether a failure is drift or a bug | [`/maintain-formal-verification-skill`](../maintain-formal-verification-skill/SKILL.md) |
| Show a TLA+ model or a Lean 4 proof as Mermaid charts, with the shortest path to each rule break or unproven gap | [`/statechart`](../statechart/SKILL.md) |
| Vet a performance number before reporting or acting on it | [`/benchmark-checklist`](../benchmark-checklist/SKILL.md) |
| Run a large or cross-cutting change, or one to review after stepping away | [`/figure-it-out`](../figure-it-out/SKILL.md) |
| Keep a decision log during a run, and review it afterward | [`/show-me-your-work`](../show-me-your-work/SKILL.md) |
| See which model each role gets from the model table in their instructions | [`/setup-p3`](../setup-p3/SKILL.md) |
| Turn their own working habits into a personal mode skill | [`/automate-me`](../automate-me/SKILL.md) |
| Turn what a finished task taught into skill edits | [`/reflect`](../reflect/SKILL.md) |
| Stop agents from repeating the same mistakes in this repo | [`/correct`](../correct/SKILL.md) |
<<<<<<< HEAD
| Build a page whose buttons wake this thread over a webhook | [`/make-bot-ui`](../make-bot-ui/SKILL.md) |
| Find their way around pstack-t3 | `/p3-help` |
=======
| Audit agent-facing prose, replace enforceable rules with code and checks, and prune the rest by blinded ablation | [`/no-prose`](../no-prose/SKILL.md) |
| Build a page whose buttons wake a Grok Bot over a webhook | [`/make-bot-ui`](../make-bot-ui/SKILL.md) |
| Find their way around pstack | `/p3-help` |
>>>>>>> b088af4acb844aeb01c24e2db715f75b818621d6

If a skill directory next to this one is missing from the table, read its frontmatter and route by its description. The `principle-*` directories are covered under principles below.

Close calls:

- `/how` explains what the code does. `/why` explains the reasons. `/p3-teach` runs one or both and explains the result plainly.
- `/arena` gives every worker the same brief and merges the best parts. `/swarm` splits work into slices or a race and returns one report.
- `/interrogate` reviews the diff. `/blast-radius` looks for breakage outside the diff and proves the one fact that makes the change safe.
- `/recall` rebuilds context across recent threads. `/ketchup` covers only this thread since the user's last message. Resuming one specific thread or branch is the Session pickup playbook.
- `/figure-it-out` designs one rigorous run. The Autonomous run playbook drives one task to a finish condition.
- `/correct` starts from recurring agent mistakes and encodes fixes. `/no-prose` audits existing docs, rules, and skills top-down and deletes prose that fails blinded ablation.

Not in pstack-t3:

- No separate slop-strip or UI-control skills: **unslop** cleans a diff's prose, and the `preview_*` and `device_*` tools drive a UI.
- Recurring and overnight runs use `schedule_task` and `watch_pull_request`.
- pstack-t3 has no `/orchestrate` skill. If the slash menu shows `/orchestrate`, another skill set provides it.

## Playbooks and principles

Playbooks are step lists inside `/p3-mode`, not skills, so they have no slash command. Inside `/p3-mode`, describing the task picks one, and these phrases name one directly:

- "babysit this pr" or "check on pr 123" runs Babysit. It drives the PR to merge-ready and stops there. It doesn't merge unless the user asks to merge, land, or ship.
- "land the stack" runs Shipping.
- "take over this branch" runs Session pickup.
- "pause safely" runs Pause safely.
- "full autopilot on this queue" runs Autopilot-full. "autopilot, don't merge" runs Autopilot-stack.
- "run the eval playbook" runs Eval.

Without `/p3-mode`, a phrase such as "babysit this pr" can start another installed skill for the same job instead. The Playbooks section of [`p3-mode`](../p3-mode/SKILL.md) lists every playbook, and the Babysit, Opening a PR, and Shipping playbooks cover opening, babysitting, and landing a PR.

pstack-t3 has no planning skill. T3 Code's plan mode works alongside it. For work that spans phases or stacked PRs, asking `/p3-mode` for a plan runs the [Multi-phase plan playbook](../p3-mode/playbooks/multi-phase-plan.md), which writes the plan and doesn't implement it. For a design question, the Prototype playbook or `/architect` settles it in code first.

Principles are one-rule skills that `/p3-mode` reads and cites in its replies. The user rarely invokes one. They steer with the names instead, as in "apply prove it works. show me the real output." Typing `/principle-<name>` still loads one on demand. The Principles section of [`p3-mode`](../p3-mode/SKILL.md) lists them.

## Fix a run that went wrong

| Symptom | Fix |
|---|---|
| The mode stopped applying after a few turns | Start each task with `/p3-mode`. |
| A question got treated as the next step of the last task | Say "new task", or say the turn doesn't need the mode. |
| A new model choice had no effect | The model table lives in the user's agent instructions, which load when a thread starts. Start a new thread. |
| Runs cost more than expected | See the cost paragraph under Get set up. |
| A skill didn't load on its own | Only `/setup-p3` loads from the user's words. The others load when the user types them or when `/p3-mode` runs them, and it doesn't run every skill. |
| Parallel agents overwrote each other | Give each worker its own checkout with `delegate_task` and `isolation: "worktree"`, and keep one writer per worktree. |
| An overnight run moved but finished nothing | The Autonomous run playbook needs a check that can pass or fail, not a duration. |
| The reply claims success from a green build | Ask for the real command, flow, stored value, or profile. That's the prove-it-works principle. |

For a run that drifts, [`references/prompting.md`](references/prompting.md) has one-line steers, and [`references/recipes.md`](references/recipes.md) the recipes worth copying.

## Make pstack-t3 my own

- [`/automate-me`](../automate-me/SKILL.md) drafts a personal mode skill from the user's own history, to use alongside `/p3-mode`.
- [`/reflect`](../reflect/SKILL.md) after a session turns its lessons into skill edits the user approves.
- `/p3-mode write a skill for <workflow>` runs the authoring playbook. The eval playbook tests a skill change blind.
- Fix a misbehaving skill in its own PR, not inside the feature work where it went wrong.

## Reply

Lead with the answer. Give at most one example prompt in a code block, adapted from [`references/recipes.md`](references/recipes.md) when one fits, then the link to that file. Keep it short unless the user asked for the whole map.

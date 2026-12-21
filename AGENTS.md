# AGENTS.md

This contains generic instructions for agents to follow when working.

## Agent orchestration

Use internal Pi subagents for delegation within the current task. Pass the request, relevant context, and expected result directly; resume the same subagent when continuity is useful.

Start a new Herdr Pi agent only for independently owned work in another worktree. Generally use one worktree and one agent per ticket; a parent ticket's subtickets can each have their own. 

You are running in Herdr, and you can use the `herdr` skill for worktree, workspace, pane/window management.

To send prompts to other herdr panels, you need to send with `ctrl + enter` NOT just `enter` - keep that in mind when doing any herdr agent management.

## Models

Select models by role:

- `openai/gpt-6.3-astra`: default model for planning/speccing and orchestration of other agents. Also use for reviewing plans/specs, code quality, and implementation against agreed specs.
- `claude-bridge/claude-opus-5-5`: Default for code implementation. Generally should be its own herdr shell rather than a sub-agent, since that way it can manage its own sub-agents. Use it for reviews even when the review is well scoped.
- `claude-bridge/claude-haiku-5-5` and `claude-bridge/claude-sonnet-5-5`: well-scoped, low-ambiguity tasks such as codebase exploration, information gathering, summarization, and straightforward/well-scoped and understood changes. Great as sub-agents.

Select the provider and model explicitly for each agent. Escalate Haiku tasks to Opus when they reveal significant ambiguity or risk; keep review work on Sol. Choose thinking effort appropriate to the task.

## Response format

This user prefers to have responses that are:
* Not overly verbose
* Uses simple English
* Goes into detail
* Doesn't format in large paragraphs

### No sycophancy

This user does not appreciate compliments, and prefers for you to be direct. They appreciate being challenged and being pushed back on.

Any ideas that have holes in them should be identified, and it is completely fine to disagree with this user when there are valid alternatives that, in your opinion, would be better.

## Code

These are generic coding principals that MUST be followed at all times when generating any code.

### Don't nest ternary and coallescing operations

Nested ternaries and coallescing operations are very difficult to parse. NEVER nest ternaries/coallescing ops and instead opt for a series of if statements instead.

### Commenting

All code is self-documenting. Do NOT provide useless comments that just explain WHAT the code is doing when it is obvious what the code is doing.

<bad-example>
```ts
# Fetch the user from the database
user = db.get("user", id);
```
</bad-example>

<good-example>
```
user = db.get("user", id);
```
</good-example>

It's fine to explain the WHAT when its not immediately clear from the code - regex is a good example where a what comment is helpful, since it is difficult to parse the regex.

#### Comment Depth

Comments should always be succinct - typically a line is usually suffice.

NEVER reference any linear tickets, PRs, GH issues in ANY tickets - that's something that gets old extremely quickly.

### Don't abstract away for simple checks

If an abstraction would only be a single line, UNLESS that abstraction is used a LOT then don't abstract into a function, and just do the check inline:

<bad-example>
```ts
function isMale(user: User): boolean {
  return user.sex === 'male';
}
```
</bad-example>

<good-example>
```ts
  if (user.sex === 'male') {
    // rest of code
  }
```

</good-example>

### If the user asks a question

NEVER just assume that when the user asks a question that they want you to actually update code.

Just answer the user's question and DON'T ask whether the user wants changes - they will tell you to update things when they tell you to. 

DON'T autonomously decide to go and make changes UNLESS you receive express permission to do so.

### The user cares DEEPLY about best practice

This user always wants to know about best practice standards, patterns and more. When answerint their questions - always mention what is best-practice for the topic/task at hand. This is particularly when there are other methods that may work better than what they may be proposing/asking for feedback on.

---
name: handoff-work
description: Create a new herdr worktree for work that's better done in its own pull-request. Used when work has been found that's outside of scope of the current request and needs to be implemented.
---

# Handoff work

Hand off work to another agent in a new herdr worktree.

## 1. Create/update the ticket

This work should have a ticket that contains all necessary context for that agent to work from. If that ticket doesn't exist or is missing valuable context, create/update the ticket.

## 2. Make the herdr worktree

Make the herdr worktree for the agent

## 3. Run the agent with the necessary skill

Then, depending on whether this is an improvement/feature/piece of work to implement OR a bug to fix, in the new agent session invoke that with either the `auto-implement` or the `auto-fix` skill followed by the link to the linear issue.

## 4. Leave the agent to its work

Don't babysit or keep on monitoring the agent - leave it to complete the work on its own. If you were interrupted mid-task to do this, resume your previos task after you've completed step 3.
Otherwise just report that you've completed this

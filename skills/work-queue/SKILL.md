---
name: work-queue
description: Keep a project's work queue, a Queue/ folder with open/ and closed/ items, so that changes can be planned and written down with the user while something else is being built, then built one at a time, or by several agents that each own a separate area. Works in any project. Use when the user says "queue this", "add to the queue", "plan this for later", "what's in the queue", "build the next one", "work through the queue", "close/drop item N", "split the queue between agents", or wants to plan while a build, compile or other session is busy.
---

# Work queue

Planning and building are kept apart. Any number of sessions may plan at the same time,
because each plan is a file of its own. Building is limited: two sessions that build in one
project break each other through the same files, compiler, editor or test run.

What it is for:

- **The user keeps their train of thought.** They note the next change while the current
  one is still compiling. The questions come right then, not in the middle of a build,
  when they are thinking about something else.
- **Nothing depends on the memory of a chat.** Request, decisions and open questions are
  in a file that survives the end of a session and a compacted conversation.
- **Problems show up on paper.** A conflict with another change or an unclear rule costs
  a question while planning, and a rebuild later on.

It is too much for a single small change that can be made at once. Then just make it.

## Where it lives

`Queue/` in the root of the project. If the project is unclear, ask. If the folder is
missing, create it:

```
Queue/
  open/      items that are not finished
  closed/    items that are done or dropped
  images/    pictures that belong to items, named NNN-what.png
```

One file per item: `NNN-short-slug.md`. The number is the highest in `open/` and `closed/`
together plus one, and never changes. **List both folders right before writing the file:**
another session may have taken the number since you last looked. If it did so anyway, the
file that came second takes the next free number.

The folder is the only list. Do not keep a separate index, it goes out of date.

If the project uses git worktrees, all sessions use the one `Queue/` of the main checkout.
A copy in every worktree is several queues.

## Item format

```markdown
---
status: draft
priority: normal
after: []
created: YYYY-MM-DD
---
# Title

## Request
The user's own words, quoted.

## Plan
What changes for the people who use it, the decisions made and why, then the files and
systems it touches.

## Done when
- Things that can be checked.

## Open questions
- Only what the user must decide. Empty before the item is ready.
```

- `status`: `draft`, `ready`, `in-progress` or `blocked` in `open/`; `done` or `dropped`
  in `closed/`
- `priority`: `high`, `normal` or `low`
- `after`: numbers of items that must be done first, such as `[3, 5]`
- `area`: only with several builders, see [Several builders](#several-builders)

Leave out a section that has nothing to say. A small fix can be a title, a request and
one line of plan.

**Show who decided what.** Quote the user for their decisions. Mark your own additions
`[ours]`, and numbers that nobody has tried yet `[first guess]`. The user then sees at a
glance what they have not agreed to, and the builder knows what may be changed.

## Planning

1. **Read the open items first.** If one already covers the idea, extend it, as long as it
   is not `in-progress`. If the idea conflicts with one, tell the user.
2. **Read what the idea touches:** the code, the design documents, earlier decisions. The
   plan names real files. If the request is about a fault, look for its cause, and write
   down whether you found it in the code or saw it happen.
3. **Write everything down that was decided in the chat.** The builder may be a fresh
   session that knows only this file.
4. **Write the item as `draft` straight away,** then settle the open questions with the
   user and update the file as they answer. One item is one thing that can be built and
   tested alone. Split bigger ideas and link them with `after`.
5. **Set `ready`** only when the user says so, or asked for something so clear that no
   question is left. Say which it was.

**Plan only what was asked.** Do not add rules, limits or content, not even as proposals,
and do not ask about what comes later. Name a side effect in one line. If something needed
is missing, name the gap and leave it to the user.

**While planning, write only inside `Queue/`.** No code, assets, settings, compiling or
tests: another session may be using them. Reading is fine. Changes to design documents are
listed in the item and made when it is built.

## Building

Only when the user asks to build. Adding an item is not a request to build it.

1. **Check that nobody else is building.** If an item is `in-progress`, stop and tell the
   user which one and what its `builder` line says. Never take it over without their word,
   it may be a live session. Ask too if there are other signs of a session at work.
2. **Pick.** The item the user named, or else among the `ready` items whose `after` items
   are all in `closed/` as `done`: highest priority, then lowest number. Never build a
   `draft`.
3. **Claim it before touching anything else:** set `status: in-progress` and add
   `builder: <session title or id>, <date and time>`. Read the file again: if another
   builder is in it, that one has the item.
4. **Check the plan against the project as it is now.** Items built since may have changed
   the ground. Fix small differences and note them. Ask about any that change the design.
5. **Build it** by the project's own rules for tools, tests, documents and commits. The
   queue gives no permission to commit.
6. **Close it.** Remove `builder`, set `status: done`, add `closed: <date>` and a section:

   ```markdown
   ## Result
   What was built, where it differs from the plan, what the user should test, and
   anything not verified.
   ```

   Then move the file to `closed/`. Close only what is really built. If work stops halfway,
   keep the file in `open/`, write how far it got, and set `blocked` (say on what) or
   `ready`.

"Build the queue" repeats these steps, one item fully closed before the next is claimed.
Skip an item that becomes blocked and go on with those that do not depend on it. Stop if
the project no longer builds.

A problem found after closing is a new item that names the old one. Closed files are not
reopened. A dropped item gets `status: dropped` and one line of why, then moves to
`closed/`.

## Several builders

One builder is the default. Several can work at once when the project divides into areas
that do not share files, each with one owner. This needs the user's word and a file
`Queue/areas.md`. Read [references/parallel-builders.md](references/parallel-builders.md)
before setting it up or building in a project that has that file.

## Showing the queue

Read the front matter of the files in `open/` and answer with a short table: number, title,
status, priority, what it waits for. Put `in-progress` first, then `ready` in the order it
would be built, then `blocked` and `draft` with what they wait for. Mention `closed/` only
if asked.

# Several builders, one owner per area

> Not tried yet. The queue with a single builder has been used in a real project; this
> extension follows from it, but nobody has worked with it so far.

Several agents can build at the same time if no two of them ever write the same thing. The
queue takes care of that with **areas**: parts of the project with one owner each.

## When it fits

- The project divides into parts that rarely change together, such as server, web client
  and documentation.
- Every part can be built and tested without the others being finished.

It does not fit where all changes go through one thing that only one session can use, such
as a single running editor or one compile of everything. There, use the queue with one
builder. Planning in parallel works in any case.

## Queue/areas.md

Write it with the user. They decide the areas.

```markdown
# Areas

| Area | Owns | Checked with |
|---|---|---|
| server | `server/` | `make test-server` |
| web | `web/` | `npm test` in `web/` |
| docs | `docs/` | read through |

## Shared
Only one builder at a time, whatever the area:
- `api/schema.json`, `package.json`, lock files
- the database migrations
- the end-to-end tests
```

- Two areas never own the same path.
- What belongs to no area is shared. So is everything that only one can use at a time: a
  device, a port, an editor, a full build.

## Items

Every item has an `area` in its front matter:

```yaml
area: server
```

- **An item stays inside one area.** An idea that needs two becomes two items, linked with
  `after`. What passes between them, such as the shape of a request, is written in both,
  so that neither builder has to guess.
- **`area: shared`** is for an item that touches anything shared, or that cannot be
  divided. It is built alone, while no area is claimed.

## Claiming

`Queue/claims/` holds one folder for every area that is being built in. Creating a folder
either works or fails, so two builders cannot both get it.

1. If `Queue/claims/shared` exists, wait or stop.
2. Create `Queue/claims/<area>`, with a command that fails if it exists (`mkdir` without
   `-p`). If it fails, the area is taken: pick an item of another area or stop.
3. Look at `Queue/claims/shared` once more. If it has appeared, remove your own folder and
   stop.
4. Claim the item as usual, with `status: in-progress` and `builder`.

For an item with `area: shared`, create `Queue/claims/shared` first. Then wait until no
other folder is left in `Queue/claims/`, and only then begin.

Remove your folder when the item is closed, blocked or given back. Never remove the folder
of another builder without the user's word: compare it with the `builder` lines, and tell
them about a folder that no item in progress belongs to.

`Queue/claims/` describes this moment on this computer. Keep it out of version control.

## Rules for a builder

- Write only inside your area, and in the file of your own item.
- If the work turns out to need something outside, stop at that point. Write a new item for
  the other area, set your own to `blocked` with its number in `after`, and go on with
  another item of your area.
- Run the checks of your area. Checks of the whole project are shared.

## A coordinator

One session can hand out the work, if the user asks for it:

1. Read the open items and the areas. Show the user which items would run side by side.
2. Start one agent per area, each with the numbers of its items and this file. An agent
   builds its items one after another.
3. When all are finished, run the checks of the whole project. The areas were tested
   separately, so this is the first time that everything runs together.
4. Report what was closed, what is blocked, and what nobody has verified.

The coordinator does not answer the open questions of an item. Those belong to the user.
Only items that are `ready` are handed out, so a run does not have to stop for them.

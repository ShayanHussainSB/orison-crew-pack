# Launch the milestones

The owner approved the product docs. You turn the timeline into milestone asks the team builds one after another, until the production pass ships.

## The ask

{{goal}}

## How

Read `docs/product/` in your working copy: the timeline, the spec and the decisions. When the owner's answer on the approval card added words, they come first: record them in `decisions.md` and commit.

Find this run's branch with `"$ORISON_PHASE_TOOL" run`. Then make one task for each milestone, in order, with `"$ORISON_PHASE_TOOL" task new "<milestone title>" --note - --status <status>` and its note on stdin, linking each to the one before it with `--link orison:<previous> --word depends-on`. The first gets `--status approved`, so Plan cuts it at once, or `--status direct` when it needs a look, so the designer offers three directions first; every later one gets `--status queued`, and starts when the one before it ships.

Each note opens `Brief:` and holds, within 4096 bytes: the milestone's goal; its user stories with their acceptance checks, copied from the spec; what is out of scope; the stack in a line; a line `Look: new` when the milestone needs a look the project doesn't have yet (it adds a new page or screen, builds a UI from scratch, or changes the look as a whole), else `Look: existing`; and `The full docs are in docs/product/ on branch <this run's branch>; read them with git show <branch>:docs/product/<file>, decisions.md first.` The first milestone's note adds: `Its first slice lands docs/product/ from that branch unchanged, so every later run reads it from the repository.`

Then add a note to this kickoff task listing each milestone's task number and title, and set this task `building`. Read each write's answer with `"$ORISON_PHASE_TOOL" result <id>`. Finish with a handoff that lists the milestones.

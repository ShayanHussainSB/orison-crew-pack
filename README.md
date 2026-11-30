# crew

An Orison pack built on the release's `product-engineering`: the same Shape, Plan, Build, Ship,
Triage and Tend, run by a named crew that uses your own Claude Code skills, plus three new
workflows: Kickoff (from a whitepaper to a whole timeline), Direction (pick a look before new UI is
built) and Next (start the next milestone when one ships).

The operator's guide is [`guide.md`](guide.md): `orison pack install` shows it before the approval,
and `orison pack guide` prints it after.

## Install

```sh
git clone https://github.com/ShayanHussainSB/orison-crew-pack ~/packs/crew
cd <your project>
orison pack install ~/packs/crew </dev/null     # shows the panel; approves nothing
orison pack install ~/packs/crew --approve      # once you've read it and said yes
```

On a project with no `.orison/` yet, `orison init --pack ~/packs/crew` does the same.

## What it changes

| | product-engineering | crew |
|---|---|---|
| Models | Opus 5.5 at high effort on every agent step but Tend's first look, pinned by model ID | named by alias, so each step gets the newest you have. Opus for thinking and building; Sonnet for check, land, mark-done and board work; Sonnet at low effort for Tend's first look |
| Advisor | Fable 5.2 on every Opus step | Fable named only on build, debug, review, Shape, Plan, Direction and Kickoff's interview; other steps use your Claude Code default |
| A failed check or try-it | back to `build` | to `debug`, a fresh agent that finds the root cause first. Review's fails still go to `build` |
| Check | runs the project's checks | also breaks the code each new test guards, in a scratch copy, to prove the test can fail |
| New UI | built from the brief | Shape sends it to `direct` first: three working looks, you pick one |
| Starting a project | one ask at a time | `kickoff`: a whitepaper becomes user stories, a spec, a stack, phases and a timeline, then one ask per milestone, chained |
| Memory | task notes | Shape, Plan, Kickoff, Direction, build and debug read `docs/product/decisions.md` first and add the calls later work must follow |
| Parallel builds | as many as are ready | at most one per real core and one per 4 GB of memory (2 on a 2-core, 15 GB box). A slice over that waits, with no model |
| Tend | every 3 hours | every 6 hours |

## The crew

| Role | Where | Skills it uses |
|---|---|---|
| Tech lead | Shape, Plan, Kickoff | superpowers brainstorming, writing-plans |
| Frontend designer | Direction, Build for UI | impeccable, ui-ux-pro-max, frontend-design |
| Backend engineer | Build for data, services, APIs | superpowers test-driven-development, ponytail |
| Content writer | Build, for words a person reads | fact-checked in review |
| QA | check (Sonnet), try-it (Opus) | superpowers verification-before-completion, impeccable audit, pr-review-toolkit |
| Debugger | debug, Triage | superpowers systematic-debugging |
| Reviewer | review | ponytail-review, security-review on risky slices |

The steps name these skills, so install the plugins first: superpowers, impeccable, ui-ux-pro-max,
frontend-design and ponytail (pr-review-toolkit is optional). Untested without them.

## Status

Alpha, like Orison. Grew out of one project, a browser game built from an empty folder to a
shipped game and webpage, on Orison 0.1.0-alpha.27; earlier versions of this pack built most of it,
and crew took over for the last pieces. Kickoff and Next compile but haven't run on a real
project yet. The build-slot limit was tested by a dry run, not yet under load; since then it also counts a
build that has gone quiet (a long test run prints nothing for ten minutes), which it missed before.

Built on Orison's `product-engineering` pack. Its workflows, prompts and programs are Orison's,
changed as above.

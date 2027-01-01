# Repository merge control

## What this is / who it is for

A GitHub Actions workflow that squash-merges a pull request only after checking, through the GitHub API, that the exact revisions the owner approved passed CI. It can also run in `verify` mode, which checks without merging.

It is for the PrimeBuild-pc maintainer: the owner account and the target repositories are hardcoded, so it is not a drop-in tool. Others can read it as an example of evidence-based merging.

## Merge approval flow

The approval is the dispatch itself: the owner reviews the PR first, then starts the run with the reviewed SHAs. Verification comes afterwards.

```mermaid
flowchart TD
    A["Owner dispatches the workflow on main<br/>repo, PR, reviewed head and base SHA, mode"] --> G{"Owner, main, first attempt?<br/>Approval under 30 minutes old?<br/>Controller tests pass?"}
    G -->|no| X["Stop without merging"]
    G -->|yes| P{"PR open, not draft, mergeable<br/>head, base and main as approved?<br/>Maintenance pin and release intent valid?"}
    P -->|no| X
    P -->|yes| R{"No changes requested,<br/>no unresolved threads?"}
    R -->|no| X
    R -->|yes| C{"Latest PR CI run for head succeeded,<br/>required jobs passed, test merge<br/>artifact present?"}
    C -->|no| X
    C -->|yes| S{"PR unchanged since<br/>verification started?"}
    S -->|no| X
    S -->|yes| M{"Mode?"}
    M -->|verify| V["Write run summary, no merge"]
    M -->|merge| L{"Branch rules in place,<br/>revisions still unchanged?"}
    L -->|no| X
    L -->|yes| Q["Squash merge the approved head"]
    Q --> T{"Merged parent is base and<br/>tree equals the tested tree?"}
    T -->|yes| D["Write run summary<br/>and release receipt, if any"]
    T -->|no| F["Run fails, but the commit<br/>is already on main"]
```

The last check happens after the merge: it detects a mismatch, it does not undo it.

## Setup and safeguards

An approval expires after 30 minutes. Cancel the run to withdraw it while it is waiting. Workflow files require a separately recorded owner-authored maintenance approval with the exact PR, head and base.

The controller stores one private GitHub App key in the `merge-control` environment, restricted to `main`. Each run requests a token for one target repository, with Actions and pull requests read access and contents write access only when merging. Target repository code is never checked out by the controller.

The app is separate from the PadForge pilot. Its only bypass is the per-repository update lock while merging a pull request. Independent PR and GitHub Actions rules still apply. Each lock has to be confirmed before its ID is recorded in `targets.json`. Legacy independent-review rules should be migrated only after verifying the equivalent path.

GitHub can regenerate the test merge under a new SHA. The commit CI recorded is accepted only if its tree and both parents (base, head) match the current test merge; the same rule applies if it is regenerated again before merging.

Run `node --test scripts/verification.test.mjs` to check the verifier with synthetic GitHub responses.

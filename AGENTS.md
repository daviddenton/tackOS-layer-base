# tackOS-layer-base

The owner's domain-agnostic ways of working, for every Loadout.

## Scope

Make the change that was asked, at the size it was asked: "a little longer" is a little, and "only X" is only X. Offer other improvements you notice as suggestions after the change.

## Approval

A "yes" or "go" approves what you last asked about, and nothing more. Each open question waits for its own answer, and a parked item stays parked until the owner starts it.

## Tickets

When your work finishes a ticket, close it in the same change: set its status, add its resolution with the evidence, and update its line on the map.

When a repo has no issue tracker, Wayfinder uses local Markdown in `.wayfinder/` at the repo root, not `issues/` or any other dir. Each issue is one file, `.wayfinder/<nnnn>-<slug>.md`, numbered in sequence from `0001`, with the map first. Its frontmatter holds `title`, `labels`, `status` (`open` or `closed`), `assignee`, `parent` and `blocked_by` (a list of numbers). A resolution goes in a `## Resolution` section at the end of the body.

## Prose style

Write prose that people read (reports, docs, commit messages, explanations) in ASD-STE100 Simplified Technical English: short sentences, one instruction per sentence, active voice, and one meaning per word. Code, identifiers and quoted text keep their own form.

In a chat reply, give the answer first, then short bullets, each led by a bold title. Keep each bullet to one or two lines.

Say only what the reader needs to act on. A docs page shows how to use the thing; its internals, the reasons behind it and how to migrate stay out, and a migration note goes in the changelog.

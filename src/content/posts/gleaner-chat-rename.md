---
title: 'Find your Gleaner chats with better titles'
pubDate: 2026-12-11
description: 'Gleaner 2.15.17 introduces the Rename skill: suggest titles, preview individual or batch renames, and organize your private ChatGPT research without losing control.'
author: 'Shawn Sandy'
tags: ['gleaner', 'chatgpt', 'guide', 'plugins']
publish: true
---

Research is easier to find when its conversations have meaningful names.
Gleaner 2.15.17 brings a new **Rename** skill and first-save title suggestions
to ChatGPT. It also builds on the private Gleaner Clip Library, which can
now include links to verified Gleaner conversations alongside clip Pages.

## Get a title suggestion

When you save the first completed clip in an eligible new Gleaner-only
conversation, Gleaner proposes a descriptive title once. This includes
completed YouTube clips, even an authorized link-only clip. Later saves
and follow-ups do not keep suggesting new titles.

An automatic title change requires verified conversation identity, a
system-generated title, and a safe native conditional update. If those
conditions cannot be established, Gleaner offers a suggestion without
claiming that the chat was renamed.

You can also request a suggestion at any time:

> @gleaner suggest chat title

This is read-only.

## Rename one conversation

> @gleaner rename this chat

Or specify an exact title:

> @gleaner rename this chat to "Gleaner — Web Accessibility — Keyboard Testing"

Gleaner displays the current and proposed titles and the verified conversation
link. Review the preview, then explicitly confirm or cancel. If the current
chat cannot be identified, provide its conversation URL so Gleaner can verify
the target before proposing a change.

## Rename a group of conversations

> @gleaner rename my Gleaner chats in this project

Gleaner checks the requested scope for verified Gleaner activity and
previews eligible changes. Confirm only the conversations you want changed.
Manually assigned or unknown-origin titles are preserved unless individually
selected and approved. If a title changes after the preview, that row is
skipped and requires a fresh confirmation.

Cancellation makes no changes. After applying approved changes, Gleaner
reads back the saved titles and reports what was verified. It does not edit
conversation contents, saved clips, sharing settings, or preferences.

## Keep your research together

Use the Collection skill to find your private research library:

> @gleaner open my Gleaner collection

To add verified standalone Gleaner conversations:

> @gleaner add Gleaner chats to my collection

Chat links appear separately from clip Pages. Gleaner preserves the original
clips and only adds links with verified private access. If scope or privacy
cannot be verified, it reports the limit rather than guessing. New Page
saves can also include an original conversation backlink when the source
and private access are verified.

Read the [original collection guide](/posts/gleaner-page-collection) for the
Page-based workflow.

## Availability

Rename and Collection are ChatGPT-only. Explicit renaming depends on access
to a supported title capability or a permitted browser interface; it cannot
be guaranteed in every session. Claude Code's `/gleaner:rename` reports that
the workflow is unsupported there. Existing Claude clipping workflows are
unchanged.

Update Gleaner to version 2.15.17 using your workspace's plugin update process.

- [Gleaner release v2.15.17](https://github.com/shawn-sandy/gleaner/releases/tag/v2.15.17)
- [Gleaner usage guide](https://github.com/shawn-sandy/gleaner#usage-guide)
- [First-save naming changes](https://github.com/shawn-sandy/gleaner/pull/97)
- [Rename skill changes](https://github.com/shawn-sandy/gleaner/pull/98)

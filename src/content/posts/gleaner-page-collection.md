---
title: 'Your ChatGPT clips on one page'
pubDate: 2026-12-01
description: 'Gleaner 2.15.12 added a collection for ChatGPT: one private Page that links to your clips and chats as of your last refresh. Open, create, and refresh it, with original-chat links and chats-only refresh from 2.15.14.'
author: 'Shawn Sandy'
tags: ['gleaner', 'chatgpt', 'guide', 'plugins']
publish: true
---

In ChatGPT, Gleaner saves a clip as its own private, editable Page by default.
That is easy to save and easy to lose track of. Gleaner 2.15.12 added a
**collection**: a single Page, named **Gleaner Clip Library**, that links to
your clip Pages. It needs ChatGPT with native Page tools, so it is for ChatGPT
only. It hasn't been verified in the phone app yet: the release's own checklist
still lists an Android check.

## Open it

> open my Gleaner collection

Gleaner finds the collection and gives you its title and a link you can tap.
Opening only reads. It never scans your clips, creates a Page, or edits
anything. If a complete search finds no collection, it offers to create one. If
more than one qualifies, it shows you the links and asks which you mean.

## Create it

> create my Gleaner Page collection

Gleaner looks through your Pages first. If you already have a collection, it
reuses that one. If there is none, it creates one private Page, with a review
queue and topic headings that list your clip Pages. Your original clips stay
where they are. Asking twice gives you the same Page, not a second one.

## Refresh it

> refresh my Gleaner Page collection

Gleaner adds links to clip Pages the collection is missing, under the closest
existing heading. The collection only changes when you refresh it, so a clip
saved after your last refresh isn't listed until you ask again. It leaves everything you wrote or checked off alone: manual
text, checked and unchecked review items, and the order of existing links. It
doesn't remove a link because a scan no longer finds the clip. If there is no
collection yet, it tells you and offers to create one instead.

## Open the chat behind a clip

Since 2.15.13, a clip's entry also has **Open original chat** when Gleaner can
verify the conversation that made it. A refresh adds the link to older entries
too. A clip with no verifiable chat keeps just its Page link. Shared Pages never
get one.

## Add your chats

> add Gleaner chats to my collection

Since 2.15.14, the collection can also have a **Gleaner chats** section: one
entry per Gleaner conversation, even if it holds several clips or kept its clip
in the chat. This is a chats-only refresh. It leaves your clip Pages and
everything you wrote alone. It needs ChatGPT's conversation search or listing
tools. If they are missing or only partly work, Gleaner says so and changes
nothing it can't verify.

For better chat titles, see
[Find your Gleaner chats with better titles](/posts/gleaner-chat-rename).

## What it won't do

- **No sharing.** It only writes to a collection that is private to you. If the
  Page is shared, or Gleaner can't confirm who can see it, it stops and changes
  nothing.
- **No guessing.** A Page with the right title but the wrong contents isn't a
  collection. If more than one Page qualifies, Gleaner shows the links and asks
  which you mean.
- **No scheduling.** Nothing refreshes by itself. You ask when you want it.
- **No other index.** The collection is separate from the
  [Markdown clip index file](/posts/gleaner-find-saved-clips) and from the
  optional clip list. Asking to refresh the clip index still updates the file.
- **Partial lists are labeled.** If Gleaner can't read part of your Pages, it
  reports the gap instead of calling the collection complete.

Clips saved to Drive, Notion, or other destinations aren't included, and neither
are ChatGPT clips that fell back to a Markdown file because Page tools were
missing. The collection indexes the clip Pages Gleaner saved in ChatGPT.

## In Claude Code

`/gleaner:collection` exists, but it only explains that the workflow needs
ChatGPT Pages. It won't build a file in its place.

## Update

Gleaner 2.15.12 added the collection, 2.15.13 the original-chat links, and
2.15.14 the chats section. Update to 2.15.14 or later for all three. For ChatGPT setup, see
[Gleaner in ChatGPT and on your phone](/posts/gleaner-chatgpt-phone), then say
"open my Gleaner collection". The release notes are in
[the 2.13 to 2.15 post](/posts/gleaner-2-13-to-2-15).

---
title: 'Your ChatGPT clips on one page'
pubDate: 2026-12-01
description: 'Gleaner 2.15.12 adds a collection for ChatGPT: one private Page that links to your clip Pages as of your last refresh. How to open, create, and refresh it, and what it never touches.'
author: 'Shawn Sandy'
tags: ['gleaner', 'chatgpt', 'guide', 'plugins']
publish: true
---

In ChatGPT, Gleaner saves a clip as its own private, editable Page by default.
That is easy to save and easy to lose track of. Gleaner 2.15.12 adds a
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

Gleaner 2.15.12 is the release that added it. For ChatGPT setup, see
[Gleaner in ChatGPT and on your phone](/posts/gleaner-chatgpt-phone), then say
"open my Gleaner collection". The release notes are in
[the 2.13 to 2.15 post](/posts/gleaner-2-13-to-2-15).

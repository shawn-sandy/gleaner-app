---
title: 'A day with Gleaner: a quick guide to your daily reading routine'
pubDate: 2026-10-29
description: 'A five-minute guide to fitting Gleaner into your workday: save, collect, follow up, and review with a few plain phrases. Updated for Gleaner 2.15.10.'
author: 'Shawn Sandy'
tags: ['gleaner', 'guide', 'claude-code', 'chatgpt', 'plugins']
publish: true
---

Keep what you read without adding another app to your day. Say what you want
in plain words, and Gleaner writes a short, tagged clip. Here's one workday with
it, updated November 9, 2026 for Gleaner 2.15.10.

## Once: pick where clips go

In ChatGPT, select `@gleaner` and ask "set up my save preferences." In Claude Code, run `/gleaner:preferences setup`.

New, unconfigured ChatGPT clips default to private editable Pages when Page tools
are available, with the full clip and a verified link in chat. Claude defaults to
an HTML chat file. Pick **Google Drive** or **Notion** if you want clips stored and
searchable there. You can still send one clip elsewhere with `--to`, such as
`--to local` or `--to chat`. Chat-only clips can be found through conversation
search where your host supports it.

More on this: [where should my clips go?](/posts/gleaner-where-clips-go)

New to Gleaner? [Install it](/#install) first.

## Morning: clear your tabs

> save this page, for the onboarding rewrite

The words after the comma become the clip's **note**, which is how you'll find
it later. Got links instead of tabs? Say `save https://…`.

More on this: [Gleaner in ChatGPT and on your phone](/posts/gleaner-chatgpt-phone).

## While you work: keep just the good parts

> grab the part about animation lengths
>
> and this table too
>
> done

Parts can come from different tabs. Keep the same conversation open until you
say "done." After Claude answers a question about the page, say **"save that"**
to keep the answer.

More on this: [save the good parts, not the whole page](/posts/gleaner-save-good-parts).

## Lunch: save the talk

> save this video
>
> keep 3:10 to 5:40

You get a summary whose key moments link to the exact second. Clipping a time
range needs the transcript, which Gleaner reads best in your own Chrome. See
[what the YouTube skill can't do](/posts/youtube-skill-constraints) for the
workarounds.

More on this: [clip a video in three phrases](/posts/gleaner-clip-video).

## Afternoon: decide what's next

> what should I follow up on?

Gleaner suggests three next steps from the clip and saves them to it. Pick one,
and it starts on it.

More on this: [from clip to next step](/posts/gleaner-clip-next-step).

## End of day: look back

> show my clips from this week
>
> what did I save about Cowork?

You get a table of what you kept, newest first. On Fridays, say **"make me an
index sheet"** for a spreadsheet snapshot.

More on this: [find anything you saved](/posts/gleaner-find-saved-clips).

## The routine at a glance

| When      | Say                              |
| --------- | -------------------------------- |
| Once      | "set up my save preferences"     |
| Morning   | "save this page, for …"          |
| Working   | "grab the part about …" · "done" |
| Lunch     | "save this video"                |
| Afternoon | "what should I follow up on?"    |
| Evening   | "show my clips from this week"   |

Want every phrase and option? See the
[phrase cheat sheet](https://github.com/shawn-sandy/gleaner#phrase-cheat-sheet).

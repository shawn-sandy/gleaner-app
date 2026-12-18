---
title: 'Your ChatGPT clips on one page'
pubDate: 2026-12-01
description: 'Create, open, and refresh a private Gleaner Clip Library that links to saved ChatGPT Pages and verified original chats.'
author: 'Shawn Sandy'
tags: ['gleaner', 'chatgpt', 'guide', 'plugins']
publish: true
---

The **Gleaner Clip Library** is a private, editable ChatGPT Page with links to your saved clips. Your clips stay where they are. The library just gives you one place to find them again. It’s not the built-in ChatGPT file Library or Gleaner’s [Markdown clip index](/posts/gleaner-find-saved-clips).

## Create your library

1. [Set up Gleaner in ChatGPT](/posts/gleaner-chatgpt-phone). The collection skill requires a chat with native ChatGPT Page tools.
2. Type `@`, select **Gleaner**, and ask: **Create my Gleaner Page collection.**
3. Tap the **Gleaner Clip Library** link in the reply. Gleaner creates a private Page with clips grouped by topic and a review queue. If you already have a verified collection, it returns that Page instead of making another one.

## Save and add clips

1. Give Gleaner a URL or point it at the material you want to keep. Ask: **Save this as a ChatGPT Page.** This makes the save destination explicit, even if your usual destination is Drive or Notion.
2. Ask Gleaner: **Refresh my Gleaner Page collection.** This adds missing entries without changing the saved clips or your review queue. Where Gleaner can verify the original conversation, the clip gets an **Open original chat** link.
3. To update only the separate **Gleaner chats** section, ask: **Add Gleaner chats to my collection.** This can include verified conversations that don’t have a saved Page.

Creating the library doesn’t schedule a refresh. Refresh it whenever you want, or set up a separate recurring task if your ChatGPT workspace supports scheduled updates.

## Open it again

Ask Gleaner: **Open my Gleaner collection.** You’ll get a fresh link to the same Page. Opening doesn’t rescan your clips or change the library.

## What’s included

The clip catalog indexes native ChatGPT Pages saved by Gleaner. It doesn’t import files from Google Drive, Notion, or Markdown attachments. The separate chat section depends on access to conversation history. If Gleaner can’t verify a Page or conversation, it leaves the uncertain entry out and reports the gap.

Gleaner only writes to a collection it can verify is private to you. If more than one collection matches, it asks which one you want. The collection skill doesn’t run in Claude; it requires ChatGPT Pages.

The collection first shipped in Gleaner 2.15.12. See the [release roundup](/posts/gleaner-2-13-to-2-15) for its history.

---
title: Privacy policy · Noter
permalink: /privacy/
---

# Privacy policy

_Last updated: 2026-12-29 (the free trial, and buying Noter inside the app)_

Noter (listed on Google Play as Noter – notes & databases) shows and edits notes in **your own Notion workspace**. It has no server that keeps your data
(only a small sign-in helper, which remembers when a free trial started and nothing else, see below), no analytics, no advertising and no
crash reporting.

## What the app sends, and where

- The app talks to **Notion's API** (`api.notion.com`), with the personal access token you
  make yourself in Notion (or the key of an integration you made). With a personal access token it
  can read the pages and databases you can see in Notion; with an integration's key only the ones
  you shared with it. If you add tokens for several workspaces (Settings › Workspaces), each
  is used only for that workspace's pages, and searches ask every workspace. It reads the notes you open and the lists you show (Browse searches by
  title), and writes the changes you make (titles, properties, note content, photos and files you
  add, moving a note to Notion's trash, and taking a page out of it again: Undo after trashing, or Settings › Trash,
  which lists what Notion's trash holds for 30 days, and the views you add, rename or delete on a database, and the filters, sorts and view options you set on them).
  When you open a note's comments (and quietly when you open a note, to count them),
  it reads that page's comments from Notion, and those on the note's first lines (once per note while
  the app runs), and it writes, changes or deletes a comment only when you
  send, edit or delete one. Comments stay in Notion; the phone keeps them in memory only while the app runs.
- **Noter's sign-in helper**, only when you use **Connect to Notion** (OAuth) instead of pasting a
  token. Notion requires a secret for that sign-in that can't be kept inside an app, so a small
  helper run by the developer on Cloudflare Workers (`noter.wim.to`) adds it. When you allow access in Notion,
  Notion sends you to the helper, which asks Notion for your tokens and passes them straight back
  to the app, sealed so that only your phone can read them. Later, when Notion asks for a new
  token, the app sends the helper its refresh token and gets the new tokens back. The helper
  never stores your tokens, name or notes and keeps no logs of tokens; like any website, Cloudflare sees your IP address.
  Pasted tokens never go to the helper.
- **Your free trial.** When connecting starts the trial, the helper keeps one thing: the moment it
  started, under a code. That code is made from your Notion user ID with a secret key only the
  helper has, so that connecting again (after installing Noter again, or on a new phone) finds the
  same trial. Without that key the code can't be traced back to you, but it is still about you, so it
  counts as personal data. It is kept at Cloudflare and deleted one year after the trial started.
  Nothing is kept when you already bought Noter or only use pasted tokens. To have it deleted
  sooner, ask (see Questions below).
- **Google Play**, in the app from Google Play: Noter asks it whether you bought Noter and what it costs,
  through Google Play on your phone. Google's own purchase component inside the app can also send Google
  technical reports about how purchases work. Noter gives it nothing about you, your notes or your Notion account.
- **Images** in your notes (header images, image blocks and page icons that are pictures) and your own Notion profile
  picture (shown on Home, when Notion gives its link) are downloaded straight from where
  Notion keeps them: Notion's own file storage for images uploaded to Notion, or the website an
  image links to. Those websites see an ordinary image request from your phone (its IP address),
  as a browser would; nothing about you or your notes is sent with it. Files, videos and links
  in a note are only opened (in your browser) when you tap them. Links and embeds (also ones you
  add with the + above the keyboard) show only their address: the app never loads the website
  for a preview.
- **Photos and files you add to a note** (an image or file in the content, a file in a files
  property, a header image, a photo in a comment) are sent to Notion's API (`api.notion.com`) and stored in your
  workspace like a file you upload in Notion. You choose each one in Android's own photo picker or
  file picker, so the app can't see your other photos or files, or take it with your phone's own
  camera app, which saves that one photo in Noter's cache folder for Noter to send. The file is read once to send it
  and isn't kept on the phone (a photo you took is deleted once read, or after an hour if it was
  never sent); nothing is sent later without a connection.
- **Links you share to the app**: when you share a web link to Noter from another app, Noter
  downloads that one page from its website, once, to copy its text and images into the new note
  (the images themselves stay on that website, and Notion and your phone load them from there).
  The website sees an ordinary request from your phone (its IP address), as a browser would; no
  cookies, nothing about you or your notes is sent with it. Nothing is downloaded for text without
  a link, and no link is ever opened without you sharing it.
- Nothing else leaves your phone. Notion's own privacy policy applies to the data in your
  workspace: <https://www.notion.so/notion/Privacy-Policy-3468d120cf614d4c9014c09f6adc9091>.

## What the app stores on your phone

- **Your tokens** (with each workspace's name, whether it is a personal access token, and the link to your profile picture), and which workspaces you folded away on Home, encrypted with the Android Keystore. For Connect to Notion also its refresh token and Notion's ID
  of the workspace, and during a sign-in a one-time key to open what the helper sends back. They
  are never included in a backup. When the Keystore of a phone keeps failing, the tokens are kept in the app's own
  folder without that encryption (other apps can't read it) until it works again.
- **Which Notion workspaces are connected** (Notion's own IDs of them), so that the copies of one account never show under another. Never in a backup.
- **The people of each workspace** (their Notion ID and name, or their e-mail address when Notion gives no name), so that person properties and mentions show who is
  meant. Never in a backup, and deleted when you remove the workspace.
- **A copy of your notes** (titles, properties and content of the notes and pages you have seen),
  the list of databases and pages Home shows (their names and icons), the views of the databases you opened (their names, filters, sorts and settings, and which notes they showed), the custom emojis of your workspace (names and image links), which workspace each page and
  database is in (marked with a short code made from the token, not the token itself), and the list of changes that
  still have to be sent to Notion, so the app opens instantly and works offline. This copy is
  never included in a backup; Notion is the real copy.
- **Images you have seen**, in the app's cache folder (up to 100 MB), so they don't have to be
  downloaded again. Android may clear this folder when space runs low; it is never backed up.
  Removing a workspace deletes them (all of them: images still needed are downloaded again).
- **Shortcuts** to a note or database (hold Noter's icon): their name and icon are kept by Android's launcher. One you dragged to the home screen stays
  there until you remove it, also after you removed its workspace.
- **Whether you bought Noter and when your free trial ends**, so that Noter also opens offline. Never in a backup.
- **Your settings**: per database, the Notion view it shows and the order you dragged its view tabs into; the databases you
  pinned (their IDs, names and icons), pinned notes and pages, the databases and pages you hid from Home (their IDs, names and icons),
  how many columns a view shows, theme and dynamic colour.
 Only these settings may be included in
  Android's own backup (to your Google account, if you turned that on) and in a transfer to a new
  phone.

## Buying Noter

After the free trial you buy Noter once, inside the app, through Google Play and under
[Google's terms and privacy policy](https://policies.google.com/privacy). Google handles the payment: Noter never
sees your payment details. It only learns from Google Play whether you bought it, and that stays on your phone.

## Permissions

- **Internet**, to reach Notion's API and the sign-in helper, download the images in your notes and download a page
  you share to the app.
- **Google Play billing**, to sell Noter and find your purchase again.
- **View network connections**, which comes with Google's purchase component: it checks whether there is a connection.

No other permissions: photos and files are chosen in Android's own pickers, and photos are taken
with the phone's own camera app, which need none.

## Deleting your data

- *Settings › Workspaces › Remove* removes that workspace's token and everything the phone kept
  of that workspace: the copies of its notes, pages and databases, the images downloaded for them, its pins and hidden entries, and
  changes that were still waiting to be sent to it (they are not sent). Removing the last one
  removes every copy.
- Uninstalling the app removes everything it stored on your phone. The start of your free trial at the
  sign-in helper stays until a year after it began.
- To stop the app's access to Notion completely, revoke the token at
  <https://www.notion.so/developers/tokens> (or delete the integration, if you used one). For
  Connect to Notion, remove Noter in Notion under **Settings › Connections**.

If this changes, this file will be updated **before** the change is released.

Questions: open an issue in this repository.

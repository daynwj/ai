# The Dojang: set up your own copy

Created: 2026-12-05 · Written for: Opus 5.5 · Replaces: none (new file)

`the-dojang.html` tracks your kids' martial arts classes, the school's events and testing dates, and each kid's belt and black stripes. It runs inside Claude as an artifact, so each copy belongs to whoever publishes it, with its own storage. It starts empty: no school, no schedule, no kids, nothing of mine.

How it was built: https://daynwj.github.io/ai/dojang/

## Setup (about ten minutes)

1. **Download the file.** On your phone, tap Download on the article page (or grab `the-dojang.html` from this folder) and save it to Files.
2. **Open Claude and attach the file.** Use the Claude app or claude.ai, signed in on a plan that can publish artifacts.
3. **Paste this prompt:**

   > Publish this file as an artifact for me. Then declare these capabilities on it: user, downloads, dictation, sample with images turned on, and db with two rules: path "family" with read admin and write admin, and path "studio" with read view and write admin. Send me the link when it's done.

4. **Add your school's schedule.** Class schedule tab > Update from photo, then a picture of the printed schedule. Check the list and save.
5. **Add your kids** on the Kids tab, then check the classes each one goes to.
6. **Add events** from a photo of the whiteboard, a flyer or the newsletter on the Events tab.
7. **Share it with your partner** from the artifact's Share menu as an **Editor**. Kids are visible only to you and your Editors.
8. **Put it on your Home Screen.** Open the link in Safari, then Share > Add to Home Screen. The icon will most likely be Claude's.

The first time you read a photo, Claude asks you to allow it.

## What each capability does

- **db (with the two rules):** keeps your kids private to you and your Editors (`family`), and keeps the schedule and events (`studio`) editable by you and your Editors.
- **user:** tells the page whether you can edit, so the add and photo buttons show up for you.
- **sample (with images):** Claude reads the schedule and events from your photos, and the workshop (Haiku) fixes what it read. Only what you check and save is kept, not the picture.
- **dictation:** lets you talk to the workshop instead of typing, in Chrome or the Claude desktop app.
- **downloads:** the Add to calendar file on each event.

## Questions?

Questions? Find me on LinkedIn: https://www.linkedin.com/in/daynjohnson/

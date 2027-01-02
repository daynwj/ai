# ai

Created: 2026-11-18 · Written for: Opus 5.5 · Replaces: 2026-10-16 single-page version

Dayn Johnson's AI practice portfolio: how I architect systems, handle permissioning, and turn real failures into permanent rules. Live at https://daynwj.github.io/ai/

## Layout

```
index.html                    the hub
apps/index.html               Apps: one card per tool, linking to the tool and its write-up
unpack-ai/index.html          Everyone I've helped with AI started by talking it out
living-knowledge/index.html   Every project reads the same source now
design-time-logic/index.html  Digital Sous Chef
focus-room/index.html         Pit Wall Focus Room write-up
creature-adventure/index.html Creature Adventure write-up (images load from the game's repo)
vocab-practice/index.html     School Vocab Practice write-up (screenshots in assets/img, names blurred)
vocab-practice/school-vocab-practice.html + README.md   empty starter copy of the app, with setup steps
dojang/index.html             The Dojang write-up (screenshots use stand-in kids)
dojang/the-dojang.html + README.md   empty starter copy of the app, with setup steps
agenda/index.html             Family Agenda write-up (private app, no copy; first screenshots blurred, later ones use made-up data)
family-list/index.html        Family List write-up (private app, no copy; screenshots use made-up data)
chores/index.html             The chores app write-up (private app, no copy; real screens with made-up kids and chores)
link-library/index.html       Link Library write-up (private app, no copy; screenshots use made-up links)
reserve-driver/index.html     My second AI: how Claude keeps Google Docs current for Gemini
connect/index.html            Connect write-up (the card itself lives in the connect repo)
wrapped/2026/index.html       AI Wrapped 2026 write-up, with the story embedded
wrapped/2026/story/           the 13-slide story itself (self-contained page + img/); next year goes in wrapped/2027/
go/<app>/index.html           home-screen launchers for private Claude apps (open with ?stay to add to the home screen)
assets/site.css               one stylesheet for every page
assets/site.js                back-to-top button
assets/img/                   SVG figures, two PNG share images (LinkedIn needs PNG), and JPG app screenshots
```

Plain HTML, no build step. The nav and footer are repeated in each page, so a change to them means editing every page (eighteen now; the story page has no nav). The nav is Articles · Apps · Resume.

## Off-shoots (their own repos)

Each tool keeps its own repo and its own address, and the Apps page links to it. When a new tool ships, add a card to `apps/index.html`; don't move the tool into this repo.

- Pit Wall Focus Room (the tool): https://daynwj.github.io/pit-wall-focus-room/
- Creature Adventure (the game): https://daynwj.github.io/creature-adventure-game/

## Old addresses

`unpack-ai`, `living-knowledge`, and `design-time-logic` used to be their own repos. Each now holds a one-line page that forwards to the new address here. Don't delete those repos: links shared before the move still point at them.

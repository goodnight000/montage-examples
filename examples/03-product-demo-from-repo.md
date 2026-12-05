# A product demo from your own repo

The prompt is from Montage's guide for Codex and Cursor: https://trymontage.ai/guide/codex-cursor-video. It works from any agent that has your repo open and Montage connected.

## The prompt

```
Read our landing page and screenshots in ./public/screens.
Make a 30-second product demo video in Montage showing the 3 core workflows.
Use our brand palette and real UI text. Show me a first cut before adding music.
```

## Why it's written this way

- It points the agent at real files, so the video uses your actual UI text and screens.
- "A first cut before adding music" keeps generated sound, which counts extra against your usage, out of the first pass.
- Three workflows in 30 seconds is about ten seconds each. If the first cut feels rushed, say so in a note and cut one.

## Notes you might send

My own illustration, not from a real project.

- "Workflow 2 shows a screen I don't recognise. Use the real export dialog from ./public/screens/export.png."
- "The cursor zoom on workflow 3 hides the button. Pull back so the whole button is visible."

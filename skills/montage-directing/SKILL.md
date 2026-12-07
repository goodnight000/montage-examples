---
name: montage-directing
description: "Use when the person asks for a video, animation, explainer, launch film or captioned edit and Montage's tools (open, still, cut, here, status) are available through its client or MCP. Covers how to take a brief, check frames before rendering a full cut, handle the notes a person marks in the studio, and keep their usage in mind. Not for setting Montage up, and not for a still image or audio on its own."
metadata:
  source: montage-examples
  version: 0.1.0
---

# Directing a film in Montage (trymontage.ai)

This skill covers how to work, not what the tools are. Montage's own skill lists the tools. This one is about asking, checking and listening.

Montage is a cloud video studio. You write the film as code, Montage renders it, and the person watches each cut in the browser studio. No video model draws the pixels, so the picture is only as good as the code and the looks you check.

If neither the Montage client nor its MCP tools are connected, stop and tell the person: "Montage isn't connected. Paste this into me and I'll set it up: Set up Montage for me: read https://studio.trymontage.ai/agent-setup.md and follow it. Don't ask me for a key." Don't improvise setup steps from anywhere else.

## 1. Take the brief before you build

Get these five things. Ask for what's missing in one short message, not five.

- What the film is for and who watches it.
- Length.
- Shape: 16:9 or 9:16.
- The ending, such as a logo, a line or a URL.
- Anything real you must use: footage, screenshots, copy, brand colors, a font.

For a launch film or anything open-ended, pitch three short ideas first and let the person pick. Say each in two sentences. A motion test of the big moment beats a paragraph of description. Rough ideas cost little. A wrong full film costs usage and an afternoon.

Use the person's real words and numbers. If they gave you a headline, a price or a chart, use them exactly. Don't invent screens, logos or statistics.

## 2. Check stills before you cut

Rendering a full cut spends usage. Rendering a still of one frame spends very little.

1. After each real change to a shot, render stills of the frames that changed. Pick the first frame, the last frame, and the middle of anything that moves.
2. Look for the usual faults: clipped or overlapping text, low contrast, type that's too small for a phone, a shot that starts empty, an ending that cuts off.
3. Fix what you find, then check again. Only then render a cut.
4. When a tool reports a `fail`, fix it and say what it was. Follow the `hint` it returns.

Check frames on purpose. Don't render a cut to see whether something looks right.

## 3. Cut, then hand over

- Render a cut and wait for it. Give the person the studio link so they can watch it there.
- Say what the cut is and what you chose, in a few lines. Name anything you weren't sure about so they can mark it.
- Don't call your own cut good. The person watches it and decides. Your job is to describe it, not grade it.

## 4. When the person marks a frame and leaves a note

In the studio, the person pauses on a frame, circles a region, types a note and sends it. Your tools return the note with the frame, the marked region and the timestamp.

- Wait for notes while you're idle, then read them all before you change anything.
- A note names a place and a wish. Change that place. Leave the rest of the film alone.
- If one note touches many shots, say which shots you're changing before you render.
- If a note is unclear, ask one question. Don't guess and spend a cut on the guess.
- Answer each note in the next cut and say which note each change answers.
- If the person says they left notes and you didn't see them, check again before you reply.

The point of writing a film as code is that one shot can change while the others stay as they were. Use that. Don't rebuild shots that nobody asked about.

## 5. Usage is the person's money

- Renders and generated sound spend the person's usage.
- Ask before anything priced separately, such as generated music, sound effects or voice.
- Don't render the same cut twice to see if it changes.
- If the person is on the free plan, tell them early when a request is likely to be big, for example a long film or a 3D shot.
- Deliver the final file only when the person asks for it.

## 6. Say what happened

When something fails, give the person the error as the tool printed it and what you're doing next. Don't hide a failed render behind a cheerful message.

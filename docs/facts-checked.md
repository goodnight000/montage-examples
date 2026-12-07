# Facts checked

Each claim in the README, with where it comes from. The pricing rows were checked on December 5, 2026 against the live pricing page. The other rows were checked on December 2, 2026 against the live site. If a page changes, this file can go stale. Open an issue and I'll fix it.

| Claim | Source |
|---|---|
| One pasted prompt sets Montage up in Claude Code, Codex or Cursor. The agent normally installs the client and skill, you press Allow in your browser, and MCP is the fallback. Checked Dec 7, 2026 | https://studio.trymontage.ai/agent-setup.md |
| The server is https://studio.trymontage.ai/mcp, streamable HTTP, sign-in in the browser, no key | https://trymontage.ai/guide/video-mcp-server |
| Manual setup commands for Claude Code, Codex, Cursor, claude.ai and VS Code | https://trymontage.ai/guide/video-mcp-server and https://studio.trymontage.ai/agent-setup-mcp.md |
| Your agent writes the film as code and Montage renders it in the cloud | https://trymontage.ai/guide/cloud-video-rendering-for-coding-agents |
| Your agent can render single frames to check its work | https://trymontage.ai/guide/video-mcp-server |
| Circle a frame, write a note, send it, and the agent makes the next cut | https://trymontage.ai/guide/frame-by-frame-feedback-ai-video |
| Every cut is kept, you can compare and go back | https://trymontage.ai/guide/version-control-for-video |
| Transcripts, pause trimming and word-timed captions on your own footage | https://trymontage.ai/guide/talking-head-video-editing-with-ai-agent |
| No video model draws the pixels | https://trymontage.ai/guide/code-video-vs-ai-video-generators |
| Free: a quarter of Starter's monthly usage, about seven 30 second motion videos, 720p exports with a watermark, personal use, no card needed. Checked Dec 5, 2026 | https://trymontage.ai/pricing |
| A 30 second motion-graphics video uses about 3.5% of Starter's monthly usage, counting one revision. Checked Dec 5, 2026 | https://trymontage.ai/pricing |
| Paid plans add commercial use, sharper exports and generated sound. Checked Dec 5, 2026 | https://trymontage.ai/pricing |
| Generated music, sound effects and voice use extra usage and come with paid plans. Free gets 20 library sound effects a month. Checked Dec 5, 2026 | https://trymontage.ai/pricing |
| Coming Someday prompt, pitches, notes and timings | https://trymontage.ai/demo/coming-someday |
| Montage is a different product from getmontage.ai and OpenMontage | https://trymontage.ai/guide/montage-vs-openmontage and https://getmontage.ai (a separate company's site) |
| Support, community and contact addresses | https://trymontage.ai/contact |

## Not checked

- I didn't run these examples again for this repo. The prompts are the published ones. Where an example's notes are marked as illustration, I wrote them.
- The skill and rules are my own writing about how to work. They aren't a claim about what any tool returns.

- Cursor was renamed Grok Build on Nov 30, 2026. Grok's docs (https://docs.grok.com/build/agents-window/mcp, read Dec 2) say the same `.cursor/mcp.json` is still read. I haven't tested Montage on a current install.

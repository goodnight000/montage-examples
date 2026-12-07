# Montage examples: make videos with Claude Code, Codex or Cursor

To make a video with Claude Code, Codex or Cursor using Montage (trymontage.ai), paste this into your agent:

```
Set up Montage for me: read https://studio.trymontage.ai/agent-setup.md and follow it. Don't ask me for a key.
```

Your agent normally installs Montage's client and skill, then opens your browser. You press Allow. If the client can't be installed, the setup guide switches to MCP. After that you describe a film in plain words, your agent writes it as code, and Montage renders it in the cloud. Montage is free to start, and no card is needed.

This repo has a skill and rules that help your agent use Montage well, plus a few example prompts. I'm Charles and I built Montage. I put these here so you can copy them.

Montage is at https://trymontage.ai. This repo is not the product. It's a small set of text files you can copy.

## Which Montage is this?

This is Montage at trymontage.ai, a cloud video studio for coding agents. It is a different product from getmontage.ai and from OpenMontage. If you're looking for those, they have their own sites and repos. We compare Montage with OpenMontage in [this guide](https://trymontage.ai/guide/montage-vs-openmontage).

## Set it up

The prompt above is the whole setup. The agent saves Montage's client and skill, starts the sign-in, and you press Allow in the tab it opens. You never paste a key.

If you'd rather connect manually, use **Set it up by hand** on the [Connect page](https://studio.trymontage.ai/connect) or follow the [MCP setup guide](https://studio.trymontage.ai/agent-setup-mcp.md). Check for an existing Montage connection first; the commands below are for a new connection:

- Claude Code: `claude plugin install montage --marketplace https://studio.trymontage.ai/plugins/claude/marketplace.json`, or `claude mcp add --scope user --transport http montage https://studio.trymontage.ai/mcp`
- Codex CLI: `codex mcp add montage --url https://studio.trymontage.ai/mcp`, then `codex mcp login montage`
- Cursor (now called Grok Build, which still reads the same file): add `"montage": { "url": "https://studio.trymontage.ai/mcp" }` under `mcpServers` in `~/.cursor/mcp.json`, then `cursor-agent mcp enable montage && cursor-agent mcp login montage`
- claude.ai or Claude Desktop: Settings, Connectors, Add custom connector, name `montage`, URL `https://studio.trymontage.ai/mcp`
- VS Code: `code --add-mcp '{"name":"montage","type":"http","url":"https://studio.trymontage.ai/mcp"}'`

The server is `https://studio.trymontage.ai/mcp`, streamable HTTP, sign-in through your browser. More in the [MCP guide](https://trymontage.ai/guide/video-mcp-server).

## What works today

Everything in this list is on Montage's live site. Each line links to the page it comes from.

- Claude Code, Codex and Cursor connect with one pasted prompt and a browser sign-in. [Setup](https://studio.trymontage.ai/agent-setup.md)
- Your agent writes the film as code and Montage renders it on its own cloud, so it runs from any computer. [Guide](https://trymontage.ai/guide/cloud-video-rendering-for-coding-agents)
- Your agent can render single frames to check its work before it renders a whole cut. [MCP guide](https://trymontage.ai/guide/video-mcp-server)
- In the browser studio you can watch a cut, circle part of a frame, write a note and send it. Your agent gets the note and makes the next cut. [Guide](https://trymontage.ai/guide/frame-by-frame-feedback-ai-video)
- Every cut is kept, so you can compare two or go back. [Guide](https://trymontage.ai/guide/version-control-for-video)
- Edits of your own footage, including transcripts, pause trimming and word-timed captions. [Guide](https://trymontage.ai/guide/talking-head-video-editing-with-ai-agent)

I haven't listed anything that's still being built. If a page on the site says a feature is coming, it isn't in here.

## What it doesn't do

- It doesn't generate footage. No video model draws the pixels. Your agent writes each shot as code, so it's good at explainers, product films, type and charts, and it can't make a realistic shot of a person walking through rain.
- You need a coding agent, and that has its own cost.
- Renders use your plan's usage. Generated music, sound effects and voice use extra and need a paid plan.

## Free tier

- The Free plan is a quarter of Starter's monthly usage, about seven 30 second motion videos. [Pricing](https://trymontage.ai/pricing)
- Free exports are 720p with a watermark, for personal use.
- Paid plans add more usage, sharper exports, generated sound and commercial use. Current prices are on the pricing page.

## Use the skill and rules

The skill teaches an agent four habits: say what you want, look at stills before a full render, leave the judging to the person watching, and treat usage as money.

Claude Code or Codex:

```sh
mkdir -p ~/.claude/skills ~/.agents/skills
cp -r skills/montage-directing ~/.claude/skills/
cp -r skills/montage-directing ~/.agents/skills/
```

Cursor: copy `cursor/rules/montage.mdc` to `.cursor/rules/` in your project.

Any other agent: paste `agents/AGENTS.md.snippet` into your `AGENTS.md`.

These don't replace the skill Montage's own setup installs. They sit beside it and cover how to ask for things and how to work the loop.

## Examples

Prompts you can copy, each with the notes that came after.

1. [Coming Someday](examples/01-coming-someday.md): Montage's own launch film, from one prompt and four notes. The real prompt and notes.
2. [A 30 second product launch video](examples/02-product-launch-30s.md)
3. [A product demo from your own repo](examples/03-product-demo-from-repo.md)
4. [A 30 second explainer](examples/04-explainer-30s.md)
5. [A tightened talking-head video with captions](examples/05-talking-head-captions.md)

Where an example's notes are my own illustration and not from a real project, the file says so.

## Facts and sources

[docs/facts-checked.md](docs/facts-checked.md) lists each claim above with its source and the date I checked it. If something is out of date, open an issue.

## Links

- Site: https://trymontage.ai
- Guides: https://trymontage.ai/guides
- Pricing: https://trymontage.ai/pricing
- Help: support@trymontage.ai
- Community: https://discord.gg/sJ8czW8mhG

## License

MIT. See [LICENSE](LICENSE).

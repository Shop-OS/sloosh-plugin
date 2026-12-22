# Sloosh for Claude

![Tell Claude the idea. Sloosh makes it.](assets/readme/hero.png)

Product photos, ads, films, brand kits and plans, made from a chat. The skills know how to make them well. Your brand memory, the Warehouse, keeps them looking like you.

**[Install](#install)** · **[Pick a pack](#pick-a-pack)** · **[Startups](#starting-a-company)** · **[Try saying](#try-saying)** · **[What it sends](#what-the-plugin-sends)** · **[Docs](https://sloosh.ai/docs/mcp)**

## Install

In Claude Code:

```
/plugin install sloosh --marketplace Shop-OS/sloosh-plugin
```

Then run `/mcp`, select sloosh and sign in. Now ask for something:

> Make a studio photo of my water bottle on a clean white background.

<details>
<summary><b>An older Claude Code</b></summary>

Add the marketplace first:

```
/plugin marketplace add Shop-OS/sloosh-plugin
/plugin install sloosh@sloosh
```

</details>

<details>
<summary><b>The Claude app</b></summary>

1. Download the Sloosh plugin ZIP from the Sloosh MCP page.
2. In Claude, open Customize, then Plugins, then select Add and Upload plugin. Choose the ZIP.
3. Open the plugin's Connectors tab. Select Add if Sloosh is not added yet, then select Connect.
4. Sign in to Sloosh and authorize the workspace you want to use.

On a Team or Enterprise plan, an Owner must add the Sloosh connector for the organization before members can connect.

</details>

<details>
<summary><b>The connector without the plugin</b></summary>

In Claude, open Customize, then Connectors, and add a custom connector with this URL: https://mcp.sloosh.ai/mcp. Sign in to Sloosh and authorize your workspace. You get the Sloosh tools without the skills.

</details>

<details>
<summary><b>Codex, Cursor, Gemini CLI and other agents</b></summary>

Each skill is a folder with a SKILL.md file in the open Agent Skills format. Other coding agents can install some or all of the skills. The skills call the Sloosh tools. First connect the Sloosh server in that agent, then install the skills. In Claude Code, use the plugin. Do not also copy the skills into `~/.claude/skills`.

#### Connect the Sloosh server

Add the Sloosh server with this URL: https://mcp.sloosh.ai/mcp. Then sign in to Sloosh and authorize your workspace.

- Codex: run `codex mcp add sloosh --url https://mcp.sloosh.ai/mcp`. Codex opens the Sloosh sign-in. If it does not, run `codex mcp login sloosh`.
- Cursor: add `{"mcpServers":{"sloosh":{"url":"https://mcp.sloosh.ai/mcp"}}}` to `~/.cursor/mcp.json`.
- Gemini CLI: run `gemini mcp add --transport http -s user sloosh https://mcp.sloosh.ai/mcp`. Start Gemini CLI in a folder that you trust, then run `/mcp auth sloosh`.
- Muse Code: add `"sloosh":{"transport":"streamable_http","url":"https://mcp.sloosh.ai/mcp","enabled":true,"mode":"optional"}` to the `mcp_servers` block in `~/.config/muse/settings.json`. A new file must also set `"schema_version": 1`. Then run `muse mcp login sloosh`.

#### Install skills with the skills CLI

List the skills in this repository:

```
npx skills@1.7.2 add Shop-OS/sloosh-plugin --list
```

Install the skills you want for the agents you name. With `-g`, the CLI puts one copy in `~/.agents/skills`, which Codex, Cursor and Gemini CLI all read:

```
npx skills@1.7.2 add Shop-OS/sloosh-plugin --skill product-imagery product-video -a codex cursor gemini-cli -g -y
```

Always name the agents with `-a`. Without it, the CLI installs the skills into every agent it supports, Claude Code included. The skills CLI is a third-party tool. It sends this repository's name and the skill names to skills.sh. Set `DISABLE_TELEMETRY=1` to stop this.

Some skills hand work to other skills. Install them together:

- `product-video`, `ad-variants`, `ugc-storyboard` and `remix-video` use `product-imagery`.
- `ugc-storyboard` uses `product-video`.
- `ad-variants` and `ugc-storyboard` can use `published-spaces`.
- `product-imagery`, `product-video`, `ad-variants` and `published-spaces` hand changes to a result you have seen to `creative-iteration`.

#### Install the plugin in Codex

Codex can install the whole plugin from this repository, with the ten skills and the Sloosh server:

```
codex plugin marketplace add Shop-OS/sloosh-plugin
codex plugin add sloosh@sloosh
codex mcp login sloosh
```

</details>

## How it works

![You say yes before it spends. Ask, see the price, make it, keep it.](assets/readme/how.png)

| | |
|---|---|
| **Ask** | Say what you need in your own words. The router picks the skill. |
| **See the price** | Claude shows the credits and waits for your yes. Planning is free. |
| **Make it** | Sloosh makes it in your workspace. Say what to change and it keeps the rest. |
| **Keep it** | Approve a rule once. Every later piece follows it. |

Sloosh uses the credits and the daily spending allowance of the workspace you connect. Sloosh blocks paid calls above your "Ask before spending more than" amount until you approve. You set the daily allowance in Sloosh settings. Claude cannot raise it, buy credits or change your plan.

## Start here

Three installs cover most teams:

```
/plugin install sloosh@sloosh
/plugin install sloosh-startup@sloosh
/plugin install sloosh-warehouse@sloosh
```

The first one makes things. The second decides what to make. The third remembers what you decided. Add other packs when a job needs them. Claude tells you which.

## Starting a company

![Start with your website. We'll find the next step. Know, read, position, kit, launch, run, learn.](assets/readme/startup.png)

Say "Here is our website. Where do we start?" Claude works out which stage you are at, does the next useful thing and keeps a one-page plan.

| Stage | What you get | Skills it uses |
|---|---|---|
| **Know** | Your brand kit, and what you can prove | `brand-kit-extract`, `brand-truth` |
| **Read** | How a brand grows, and what its buyers say | `rev-growth`, `competitor-creative-teardown` |
| **Position** | Why you, in one sentence | `brand-truth`, `creative-strategy` |
| **Kit** | A logo, product images and profiles that match | `product-imagery`, `social-profile-kit`, `recurring-cast` |
| **Launch** | A dated plan, a film and the ads | `launch-campaign-plan`, `explainer-video`, `ad-variants` |
| **Run** | Three bets, each with a number that ends it | `ad-concepts`, `creative-testing-plan` |
| **Learn** | One honest page a week | `warehouse-week`, `creative-performance-retro` |

## Pick a pack

Each pack is a separate plugin and needs the core plugin. Install one with its name, such as `/plugin install sloosh-ads@sloosh`. In Codex, use `codex plugin add sloosh-ads@sloosh`.

### Decide

| Pack | What it does |
|---|---|
| [`sloosh-startup`](packs/sloosh-startup/README.md) | Takes a company from a website to a weekly rhythm. Finds and checks outside skills when Sloosh has none. |
| [`sloosh-strategy`](packs/sloosh-strategy/README.md) | Creative strategy, competitor teardowns, launch plans, campaigns in rounds. Its planning is free. |
| [`sloosh-taste`](packs/sloosh-taste/README.md) | One clear creative choice before you spend, and a separate review after. |

### Make

| Pack | What it does |
|---|---|
| `sloosh` | The core. Product images, ad variants, short videos, remixes, Spaces, batches, fixes. |
| [`sloosh-ads`](packs/sloosh-ads/README.md) | Hook grids, comparison and testimonial ads, seasonal creatives, test plans, growth teardowns. Never posts. |
| [`sloosh-brand`](packs/sloosh-brand/README.md) | Brand kits, logos, icons, brand boards, mockups, social profiles. |
| [`sloosh-ecommerce`](packs/sloosh-ecommerce/README.md) | Listing sets, white backgrounds, colourways, try-on, lookbooks. |
| [`sloosh-shopify`](packs/sloosh-shopify/README.md) | Catalog images, launch ads and product page videos for a Shopify store. Reads only. |
| [`sloosh-image`](packs/sloosh-image/README.md) | Retouching, new backgrounds, reframing, style transfer, upscaling. |
| [`sloosh-social`](packs/sloosh-social/README.md) | Carousels, Reels and Shorts, thumbnails, greeting cards with a song. |
| [`sloosh-video`](packs/sloosh-video/README.md) | Product films, talking heads, captions, soundtracks, upscales and, in preview, microdramas. |
| [`sloosh-studio`](packs/sloosh-studio/README.md) | Music, dubbing, cheap video drafts, recurring characters, new Spaces, explainers. |

### Make on your computer

These run commands on your computer, so they need an agent such as Claude Code. They ask before they install anything.

| Pack | What it does | What it needs |
|---|---|---|
| [`sloosh-motion`](packs/sloosh-motion/README.md) | Stylised short films: reveals, beat-synced edits, kinetic type | Python 3.9 or later with numpy, OpenCV and SciPy, ffmpeg, Playwright |
| [`sloosh-launch-film`](packs/sloosh-launch-film/README.md) | A launch film cut to your voiceover, in Remotion | Node.js, ffmpeg, Python 3 with numpy and Pillow. Larger companies need a Remotion licence |
| [`sloosh-blender`](packs/sloosh-blender/README.md) | A shot planned in your own Blender, then a finished video | Claude Code, Node.js 20 or later, Blender 4.2 or later |

### Remember

| Pack | What it does |
|---|---|
| [`sloosh-warehouse`](packs/sloosh-warehouse/README.md) | Decision traces, approved rules, a tidy Warehouse with a map for agents, and a weekly review. |

## Try saying

- "Here is our website. Where do we start?"
- "Use Sloosh to run /rev-growth on [brand]."
- "Create three 9:16 ad variants for my summer sale on this sneaker."
- "Turn my latest product image into a short video clip."
- "Write a UGC storyboard for my face serum and make the shots."
- "The label on that last image is wrong. Fix it and keep the rest."
- "Find a Space in my workspace that makes product ad grids and tell me what a run costs."
- "Dub our launch film into Spanish."
- "Save what we decided today."
- "How did we run this week?"

<details>
<summary><b>Remixing a video</b></summary>

The remix skill runs the Shadow Clone Space on a short clip you give it. Your character takes the place of the person in the clip, with the same motion, camera and timing. The clip must be 4 to 30 seconds long and at most 64 MiB, as an .mp4 or .mov file. Upload the file, share a direct link to it, or paste a link to a public Instagram Reel or post or an X post, and Sloosh imports the clip. TikTok and YouTube links do not work yet: save the clip with the platform's own option first.

</details>

## What the plugin sends

The core plugin runs no code on your computer and ships no scripts. Claude calls the Sloosh server at https://mcp.sloosh.ai/mcp with the prompts, files and choices you give it, using the access you grant when you connect. Sloosh stores the images, videos and audio it makes in your workspace.

- Voice cloning uploads the voice samples you give it. Claude asks you to confirm you are the speaker or have the speaker's consent before it clones. Sloosh stores the cloned voice in your workspace, under My voices in Sloosh Studio's Audio page (https://sloosh.ai/studio/audio), where you can delete it.
- Calypso runs editing scripts on your files in a private Sloosh sandbox on Sloosh servers, for your session only, and saves the finished video to your library.
- Importing a social post fetches the public Instagram or X post you paste and saves its media to your workspace.
- Importing a link fetches the public file at the HTTPS link you give and saves it to your workspace.

Each pack's README says what that pack sends and reads.

One pack has a hook. In Claude Code, `sloosh-warehouse` prints a fixed reminder after Sloosh work so Claude offers a save. It reads nothing and sends nothing. [See what it runs](packs/sloosh-warehouse/hooks/hooks.json).

## Support

[Documentation](https://sloosh.ai/docs/mcp) · [Support](https://sloosh.ai/docs/support) · [Privacy policy](https://sloosh.ai/privacy-policy) · [Terms of use](https://sloosh.ai/terms-of-use)

<p align="center">
  <img src="assets/logo-wordmark.png" alt="Soundza" width="280">
</p>

# Soundza MCP server

Search free sound effects, music and ambience from your AI assistant or your code, or generate new ones with AI. Ask for "a coin pickup and a jump sound for my platformer" and it finds them on [Soundza](https://soundza.com/developers?utm_source=github&utm_medium=readme), downloads the files and wires them in. If the library has nothing that fits, ask for "a laser shot with a metallic ring" and it generates a new sound effect from your prompt. You can also ask for a music loop or a full track for your game.

Thousands of sounds · AI sound effect and music generation · 35 metadata fields per sound · free for commercial use

## Connect

**Claude** (web, desktop, phone): [Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Soundza&connectorUrl=https%3A%2F%2Fmcp.soundza.com%2Fmcp%2Foauth), then sign in to Soundza. Or add a custom connector with:

```
https://mcp.soundza.com/mcp/oauth
```

**ChatGPT**: Plugins → add a custom MCP server with the same URL and keep OAuth. Some plans need Developer mode turned on.

**Claude Code**:

```sh
claude mcp add --transport http soundza https://mcp.soundza.com/mcp/oauth
```

Then run `/mcp`, choose soundza and sign in in the browser.

**Codex, Cursor, VS Code and other agents**: use `https://mcp.soundza.com/mcp/oauth` if the client supports sign-in. Otherwise use `https://mcp.soundza.com/mcp` with the header `Authorization: Bearer <key>`; get a free key at [soundza.com/developers/keys](https://soundza.com/developers/keys?utm_source=github&utm_medium=readme).

## Tools

| Tool | What it does |
| --- | --- |
| `search_sounds` | Search by words and filters: type, length, tempo, key, mood, what it's good for |
| `get_sound` | One sound's full metadata |
| `search_packs` / `get_pack` | Themed packs and their sounds |
| `download_sound` | A link to the full-quality file, a ready `curl` command and the sound's page |
| `generate_sound` | A new sound effect from a text prompt, up to 10 seconds, made with AI: free, 250 a week |
| `vary_sound` | Variations of one sound, like footsteps or hits that don't repeat, made with AI |
| `generate_music` | A seamless music loop or a full track from a prompt, made with AI: free, 15 loops and 8 full tracks a week |
| `get_generation` / `get_music` | Check on a generation that is still running |

## Claude Code skill

The [soundza skill](skills/soundza/SKILL.md) teaches Claude Code (and other agents that read skills) to list the sounds a project needs, let you pick from previews and wire the files in:

```sh
npx skills add soundza/soundza-mcp
```

## REST API

The same library over HTTP, with a free API key: `https://api.soundza.com/v1`. [Docs](https://soundza.com/developers?utm_source=github&utm_medium=readme) · [OpenAPI](https://soundza.com/openapi.json) · [llms.txt](https://soundza.com/llms.txt)

## Examples

[Godot](examples/godot) · [Phaser](examples/phaser) · [Python](examples/python)

More copy-paste examples for the REST API (curl, JavaScript, Python, Godot, Phaser), including 20 sample sounds you can download with no key: [soundza/free-sound-effects-api](https://github.com/soundza/free-sound-effects-api).

## Free to use

Every sound is free to use in personal and commercial projects, with no attribution needed. We'd love a link back to soundza.com when you share what you make: [how to credit](https://soundza.com/developers#credit). Generated sounds are made with AI and say so. The example code in this repo is MIT licensed.

Questions: admin@soundza.com

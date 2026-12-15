<p align="center">
  <img src="assets/logo-wordmark.png" alt="Soundza" width="280">
</p>

# Soundza MCP server

Soundza gives your assistant 20,000+ sound effects, music beds, ambience and producer loops, free for commercial use, no attribution. Searching needs no key. Sign in once (free) to download, generate new sound effects or music, remove vocals or split stems, master a song, or trim, fade, add reverb and mix files.

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-1C1917?style=for-the-badge&logo=claude&logoColor=D97757)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Soundza&connectorUrl=https%3A%2F%2Fmcp.soundza.com%2Fmcp%2Foauth) [![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-1C1917?style=for-the-badge&logo=cursor&logoColor=white)](https://cursor.com/install-mcp?name=soundza&config=eyJ1cmwiOiJodHRwczovL21jcC5zb3VuZHphLmNvbS9tY3Avb2F1dGgifQ%3D%3D) [![Add to VS Code](https://img.shields.io/badge/Add_to-VS_Code-1C1917?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iIzNEQTZGNSIgZD0iTTIzLjE1IDIuNTg3TDE4LjIxLjIxYTEuNDk0IDEuNDk0IDAgMCAwLTEuNzA1LjI5bC05LjQ2IDguNjMtNC4xMi0zLjEyOGEuOTk5Ljk5OSAwIDAgMC0xLjI3Ni4wNTdMLjMyNyA3LjI2MUExIDEgMCAwIDAgLjMyNiA4Ljc0TDMuODk5IDEyIC4zMjYgMTUuMjZhMSAxIDAgMCAwIC4wMDEgMS40NzlMMS42NSAxNy45NGEuOTk5Ljk5OSAwIDAgMCAxLjI3Ni4wNTdsNC4xMi0zLjEyOCA5LjQ2IDguNjNhMS40OTIgMS40OTIgMCAwIDAgMS43MDQuMjlsNC45NDItMi4zNzdBMS41IDEuNSAwIDAgMCAyNCAyMC4wNlYzLjkzOWExLjUgMS41IDAgMCAwLS44NS0xLjM1MnptLTUuMTQ2IDE0Ljg2MUwxMC44MjYgMTJsNy4xNzgtNS40NDh2MTAuODk2eiIvPjwvc3ZnPg%3D%3D)](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522soundza%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.soundza.com%252Fmcp%252Foauth%2522%257D)

Server URL:

```
https://mcp.soundza.com/mcp/oauth
```

## Install

**Claude** (web, desktop, phone): [Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Soundza&connectorUrl=https%3A%2F%2Fmcp.soundza.com%2Fmcp%2Foauth), then sign in to Soundza. Or add a custom connector with the server URL above.

**ChatGPT**: Plugins → add a custom MCP server with the same URL and keep OAuth. Some plans need Developer mode turned on.

**Claude Code**:

```sh
claude mcp add --transport http soundza https://mcp.soundza.com/mcp/oauth
```

Then run `/mcp`, choose soundza and sign in in the browser.

**Cursor** and **VS Code**: use the buttons above. They add the server URL; sign in to Soundza when the editor asks.

**Codex and other agents**: use `https://mcp.soundza.com/mcp/oauth` if the client supports sign-in. Otherwise use `https://mcp.soundza.com/mcp` with the header `Authorization: Bearer <key>`; get a free key at [soundza.com/developers/keys](https://soundza.com/developers/keys?utm_source=github&utm_medium=readme).

## What you can ask

**Game devs**
- "Add a jump, coin and hurt sound to my Godot project."
- "Make 6 footstep variations so they don't repeat."
- "Make a seamless boss-fight music loop."

**Video editors**
- "Find three whoosh transitions and a riser for my YouTube intro."
- "Put this music under my voiceover and fade it out at the end."

**Music producers**
- "Find lo-fi drum loops at 90 BPM in A minor."
- "Split the song at this link into vocals and instrumental."
- "Master my song for Spotify."

**App and web devs**
- "Find soft click, toggle, success and error sounds for my app."

**Podcasters**
- "Make a calm 30-second background track for my podcast intro."

Your assistant searches the library first. When nothing fits, it can make a new sound or track with AI and tells you it did.

## Tools

Searching, looking things up, listing audio effects and sending feedback work without a key. The rest need a free sign-in. Limits are per account.

| Tool | What it does | Sign-in needed | Free limit |
| --- | --- | --- | --- |
| `search_sounds` | Search by words and filters: type, length, tempo, key, mood, what it's good for | No | Without a key: 3 pages per search, lighter results |
| `get_sound` | One sound's full details | No | |
| `search_packs` | Find themed packs of sounds | No | |
| `get_pack` | One pack and its sounds | No | |
| `download_sound` | A link to the full-quality file, a ready `curl` command and the sound's page | Yes, except 20 free sample sounds | 500 different sounds a week |
| `generate_sound` | A new sound effect from a text prompt, up to 10 seconds, made with AI | Yes | 250 a week, shared with `vary_sound` |
| `vary_sound` | Variations of one sound, like footsteps or hits that don't repeat, made with AI | Yes | Each variation counts as one generation |
| `get_generation` | Check on a `generate_sound` or `vary_sound` job that is still running | Yes | |
| `generate_music` | A seamless music loop or a full track up to 3 minutes, made with AI | Yes | 15 loops and 5 full tracks a week |
| `get_music` | Check on a `generate_music` job that is still running | Yes | |
| `separate_audio` | Remove vocals, or split a song or video into 2, 4 or 6 stems, from a direct link to the file | Yes | 50 splits a week, up to 10 minutes each |
| `get_separation` | Check on a `separate_audio` job that is still running | Yes | |
| `master_audio` | Master a finished song or mix: streaming (-14 LUFS, the default), balanced or loud | Yes | 50 masters a week |
| `process_sound` | Trim, fade, EQ, reverb, loudness and format changes, on Soundza sounds or your own files | Yes | 1,000 calls a week |
| `list_devices` | The effects `process_sound` and `mix_sounds` can use, with their settings | No | |
| `mix_sounds` | Combine up to 8 sounds into one file, each with its own start time, gain in dB and effects | Yes | 1,000 mixes a week |
| `send_feedback` | Tell the Soundza team about a missing sound, wrong results, a bug or a limit | No | 10 a day |

Need higher limits? Ask at [soundza.com/developers/keys](https://soundza.com/developers/keys?utm_source=github&utm_medium=readme) or admin@soundza.com.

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

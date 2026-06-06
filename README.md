# 🎶 internet-radio-music-player

Internet radio stream player via **Foobar2000**. Smart 4-level relevance sorting by genre. Supports play/stop/next/prev/resume, playback history with filters and export.

Requires the [Internet Radio Music DB](https://github.com/dynamicsAlex/internet-radio-music-db) skill.

## 🌐 WebUI Plugin (Recommended)

The easiest way to manage playback is the [internet-radio-music-webui](https://github.com/dynamicsAlex/internet-radio-music-webui) plugin:

```bash
openclaw plugins install "clawhub:internet-radio-music-webui"
openclaw gateway restart
```

Features: playback controls, mood-based genre selector, stream database management, webchat embed.

## Requirements

- [Internet Radio Music DB](https://github.com/dynamicsAlex/internet-radio-music-db) skill (required!)
- Foobar2000 installed
- Python 3.x

## Install

```bash
openclaw skills install internet-radio-music-db
openclaw skills install internet-radio-music-player
openclaw gateway restart
```

## Usage

```bash
# Play by mood/genre
python scripts/play_music.py play -m jazz
python scripts/play_music.py play -m relaxing

# Playback controls
python scripts/play_music.py stop
python scripts/play_music.py next
python scripts/play_music.py prev
python scripts/play_music.py resume

# Status & history
python scripts/play_music.py status
python scripts/play_music.py history

# Detailed history
python scripts/show_history.py --today
python scripts/show_history.py --stats
python scripts/show_history.py --export csv
```

## How It Works

1. User specifies a mood (e.g. "play happy music")
2. Skill determines suitable genres from the mood map
3. Streams are fetched from the Internet Radio Music DB
4. Streams are sorted by relevance to the requested genre
5. Stream availability is checked (HTTP request)
6. Foobar2000 is launched with the found URL
7. History is saved to `state.json`

## Stream Selection Algorithm

4-level relevance sorting:
1. **Exact genre match** — highest priority
2. **Related genres** — from mood-to-genre mapping
3. **Same language** — Russian streams for Russian requests
4. **Bitrate** — higher bitrate preferred within same relevance level

## Mood → Genre Mapping

| Mood | Genres |
|---|---|
| happy | pop, dance, funk |
| relaxing | ambient, chillout, new age |
| energetic | rock, metal, punk |
| romantic | r&b, soul, jazz |
| focus | classical, instrumental, ambient |

## Links

- **ClawHub**: https://clawhub.ai/dynamicsalex/internet-radio-music-player
- **WebUI Plugin**: https://github.com/dynamicsAlex/internet-radio-music-webui
- **Music DB**: https://github.com/dynamicsAlex/internet-radio-music-db

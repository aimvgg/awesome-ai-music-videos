# Contributing

Every video in AI Music Videos is one YAML file in `entries/videos/`. This page shows the format, the two ways to submit, and what happens next.

## What gets listed

- An AI music video, linked to the artist's own original post on X, YouTube or Vimeo. Not a repost, and not a news post about a video.
- Credit to the artist by their X handle. You don't have to be the artist.
- A `rating` that matches what's in it: `mature` for strong language or violence, `adult` for sexual content. Adult entries are never shown in the README, and aimv.gg shows them only to viewers who opt in.
- Never: sexual content involving minors or anyone who looks underage, sexual depictions of real people, non-consensual content, threats or doxxing. These are closed on sight.

## Three ways to submit

1. **On aimv.gg.** Paste the post at [aimv.gg/submit](https://aimv.gg/submit). It reads the post, fills in what it can, and shows how the entry will look. Sign in with X or GitHub to send it. A maintainer reviews it, and once it is approved it is added here as an entry file.
2. **On X.** Tag [@aimvgg](https://x.com/aimvgg) on the post, or in a reply under it. It is drafted for review the same way.
3. **By pull request.** On GitHub, click **Add file**, then **Create new file**, and name it `entries/videos/<your-x-handle>--<short-title>.yml` in lowercase, for example `entries/videos/yourhandle--your-song.yml`. Paste one of the examples below, change it, then click **Propose changes**. GitHub forks the repo and opens the pull request.

One video per pull request.

## The format

Only the fields in the first example are required. Everything else is the recipe: share as much as you like. The more you share, the more of the video's page on aimv.gg fills in, from the Music panel to the Recipe.

Two recipe blocks hold what the artist said rather than what an editor wrote. `process.answers` quotes the artist's own replies on X word for word, each with the reply's link (and the question it answers, also word for word). `made_with.sources` says where each tool or model came from: the post, a reply (with its link), or a page (with its link). An id with no source shows on the page as added by the editors. `process.steps` lists the steps in order, each with the link that says it. A step the coding agent did itself names the agent as its tool (`tool: claude-code`), with the part `graphics`, `edit` or `agent-run`.

**Minimal video entry (only the required fields)**, as `entries/videos/yourhandle--your-song.yml`:

```yaml
# yaml-language-server: $schema=../../schema/video.json
type: video
title: Your song title
artist:
  x: yourhandle
video:
  url: https://x.com/yourhandle/status/1234567890123456789
kind: [music-video]
made_with:
  method: generative
  models: [seedance-2-5]
evidence: artist-post
i_am_the_artist: true
```

**Full video entry (every recipe block)**, as `entries/videos/yourhandle--your-song.yml`:

```yaml
# yaml-language-server: $schema=../../schema/video.json
type: video
title: Your song title                  # 80 characters at most
artist:
  name: Your Name
  x: yourhandle                         # without the @; this is how the video is credited
  github: yourhandle
  youtube: "@yourchannel"
video:
  url: https://x.com/yourhandle/status/1234567890123456789   # your original post
  also_at: [https://www.youtube.com/watch?v=VIDEOID1234]
  duration_s: 63
  aspect: "9:16"                        # 16:9, 9:16, 1:1, 4:5 or other
kind: [music-video, hype-edit]          # 1 to 3 ids from taxonomy/kinds.yml
tags: [beat-sync, original-song]        # up to 5 ids from taxonomy/tags.yml
rating: general                         # general, mature or adult (18+)

# What made the picture
made_with:
  method: hybrid                        # code-rendered, generative, hybrid or edit
  agent: claude-code                    # claude-code, codex, cursor, claude-app, chatgpt, other or none
  models: [claude-opus-5-5, seedance-2-5]
  frameworks: [remotion]
  repos: [remotion-dev/remotion]
  generators: [slop-cannon]             # hosted video generators: ids from entries/tools/
  tools: [yt-dlp, ffmpeg, arcmira]      # anything else, at any stage
  notes: Claude wrote the scenes as code; the dance shots came from Slop Cannon.
  agent_run:                            # the coding agent's own numbers, from its chat log
    model: claude-opus-5-5              # named in models above
    human_messages: 40                  # the messages you typed
    turns: 600                          # the agent's replies
    helper_agents: 3                    # the helper agents it started
    tokens: { input: 2000, output: 300000, cache_read: 90000000, cache_write: 2000000 }
    file: guide/chat.json               # a path in source_repo
  sources:                              # where each id came from: post, reply or page
    slop-cannon:
      from: post
    remotion:
      from: reply
      url: https://x.com/yourhandle/status/1234567890123456790

# What you hear
audio:
  tracks:                               # every piece of music or sound, in order
    - title: Your song title
      artist: Your Name
      role: music                       # music, vocals, intro, sample, sfx, voiceover or stem
      source: generated                 # generated, recorded, licensed or existing (someone else's recording)
      generator: suno                   # a tool id, or code, human or unknown
      models: [suno-v6]
      parts:                            # optional: which part used what
        - part: lyrics
          model: claude-opus-5-5
        - part: full-song
          tool: suno
      url: https://suno.com/song/SONG-ID
      prompt: anthemic stadium rock, 140 bpm, crowd chants
      lyrics: |
        First line of the lyrics
        Second line of the lyrics
    - title: The song you cut to
      artist: Its artist
      role: sample
      source: existing
  post: Ducked the music under each line, hard cut to the riff on the drop.
  post_tools: [ffmpeg]
clips:                                  # pieces of other people's uploads: podcast lines, keynotes, footage, B-roll
  - from: https://www.youtube.com/watch?v=VIDEOID1234&t=123   # the upload you cut from
    at_s: 123.4                         # where the clip starts in it, in seconds
    len_s: 3.5                          # how long it runs
    used: audio+video                   # audio, video (the picture only) or audio+video, the default
    speaker: Speaker Name
    what: The opening line, used as the intro
    found:                              # how you found it; plain words work too
      via: arcmira                      # arcmira, url, web-search, manual or other; a call means arcmira
      call: search                      # the Arcmira client method or MCP tool you called
      input: { query: your topic, speakerIds: [ent_123456], after: "2025-01-01" }   # public, as you ran it
      in: https://www.youtube.com/watch?v=VIDEOID5678   # the upload the hit came from, when you cut from another
  - from: https://www.youtube.com/watch?v=VIDEOID9012&t=40
    at_s: 40
    len_s: 2
    used: video
    what: Crowd shot, used as B-roll under the chorus
    found: { via: web-search, note: searched for the match footage }

# How you got there
prompt:
  shared: full                          # full, partial or none
  text: |
    The one prompt that made it, if there was one.
process:
  prompts:                              # the prompts that mattered, in order
    - stage: storyboard                 # idea, storyboard, scene, music, edit or other
      tool: claude-opus-5-5
      text: |
        Plan eight scenes, one for each line of the chorus.
  traces:                               # whole sessions, as share links
    - kind: claude-share
      url: https://claude.ai/share/SHARE-ID
  artifacts:
    - kind: gist
      url: https://gist.github.com/yourhandle/GIST-ID
  steps:                                # what made each part, in order, each with the link that says it
    - part: song                        # idea, research, lyrics, song, vocals, stills, motion, lip-sync,
      tool: suno                        #   graphics, 3d, beat-map, edit, render or agent-run
      did: Suno made the song from the lyrics Claude wrote.   # 140 characters at most
      source: https://x.com/yourhandle/status/1234567890123456790
  answers:                              # your own replies on X, word for word
    - q: How long did it take?          # the question, word for word, with its link
      q_url: https://x.com/someone/status/1234567890123456791
      a: One evening, and most of it was picking takes.
      url: https://x.com/yourhandle/status/1234567890123456792
  guide:
    url: https://www.youtube.com/watch?v=GUIDEID1234
  research: { file: guide/research.json }   # the log of the searches the research ran, in source_repo
  storyboard: { file: guide/storyboard.json, schema: aimv-storyboard/1 }   # every shot with its takes
  attempts: { slots: 8, takes: 40, generations: 30, kept: 8 }   # shots, takes, generated takes, kept takes
  checkpoints:                          # saved cuts, in order: what changed since the one before
    - { id: v1, at: 2026-10-01T20:00Z, changed: First full cut }
    - { id: v2, at: 2026-10-02, changed: New chorus scenes, shipped: true }
  taste_calls:                          # the calls you made on taste
    - call: Hard cut on the drop
      why: The crossfade blurred the beat
      replaced: A crossfade
      quote: hard cut it                # your words, verbatim
      source: chat                      # said in the chat the video was made in
  cost_breakdown:                       # usd or credits, with the file that logged it
    - { what: Video generation, usd: 25, source: guide/costs.json }
    - { what: Song generation, credits: 500 }
  time_spent: one evening
  cost: about $30 of generation credits
source_repo: https://github.com/yourhandle/your-song-video
derived_from:
  kind: original                        # original, or remake, remix or parody with the source (next example)
people:                                 # who is in it: a name, or name, role and consent
  - Your Name
  - { name: Performer Name, role: performer, consent: likeness }   # subject, quoted, performer, voice or cameo
evidence: source-repo                   # artist-post, source-repo, prompt-only or third-party
i_am_the_artist: true                   # false is fine when you link the artist's own post
```

**Agent-made remake (how it was really made)**, as `entries/videos/yourhandle--your-remake.yml`:

```yaml
# yaml-language-server: $schema=../../schema/video.json
type: video
title: Your remake title
artist:
  name: Your Name
  x: yourhandle
video:
  url: https://x.com/yourhandle/status/1234567890123456793
  duration_s: 30
  aspect: "16:9"
kind: [hype-edit, shot-for-shot-remake]
tags: [remix, beat-sync]
made_with:
  method: hybrid
  agent: claude-code
  models: [claude-opus-5-5, wan-3-0]
  frameworks: [python]
  tools: [arcmira, yt-dlp, ffmpeg, demucs, openrouter]
  agent_run:
    model: claude-opus-5-5
    human_messages: 120
    turns: 2000
    helper_agents: 10
    tokens: { input: 5000, output: 1000000, cache_read: 300000000, cache_write: 9000000 }
    file: guide/chat.json
audio:
  tracks:
    - title: The original song
      artist: Its artist
      role: music
      source: existing
    - title: Announcer lines
      role: voiceover
      source: recorded
      generator: human
clips:
  - from: https://www.youtube.com/watch?v=VIDEOID5678&t=600
    at_s: 600
    speaker: Subject Name
    what: One podcast line per beat
    found:
      call: search
      input: { query: your topic, speakerIds: [ent_123456], limit: 20 }
  - from: https://www.youtube.com/watch?v=VIDEOID9012&t=1800
    at_s: 1800
    speaker: Quoted Name
    what: The keynote line about the subject
    found:
      call: search
      input: { query: subject name, speakerIds: [ent_654321], limit: 20 }
  - from: https://www.youtube.com/watch?v=VIDEOID3456
    used: video
    what: The shots of the edit it remakes
    found: { via: url }
process:
  steps:
    - part: research
      tool: arcmira
      did: Found each podcast beat with a search on the subject's speaker id.
      source: https://github.com/yourhandle/your-remake/blob/master/RECIPE.md#step-1
    - part: motion
      model: wan-3-0
      did: Swapped the subject into each shot by video-to-video from a character sheet.
      source: https://github.com/yourhandle/your-remake/blob/master/RECIPE.md#step-2
    - part: graphics
      tool: claude-code                 # the agent did this step itself
      did: Redrew the scorebug and banners in code, frame by frame.
      source: https://github.com/yourhandle/your-remake/blob/master/RECIPE.md#step-3
  research: { file: guide/research-calls.json }
  storyboard: { file: guide/storyboard.json, schema: aimv-storyboard/1 }
  attempts: { slots: 10, takes: 60, generations: 30, kept: 10 }
  checkpoints:
    - { id: C0, at: 2026-10-01T18:00Z, changed: First full cut with every scene }
    - { id: C1, at: 2026-10-02T21:30Z, changed: Film grain and the final grade, shipped: true }
  taste_calls:
    - call: Keep the cuts, change the person
      why: The original edit works, so its craft stays
      replaced: A from-scratch edit
      quote: keep the edit, just swap the person
      source: chat
  cost_breakdown:
    - { what: Image and video generation, usd: 20, source: guide/models.json }
    - { what: GPU time for upscaling, usd: 10 }
  time_spent: two days
  cost: about $30 of generation and GPU time
source_repo: https://github.com/yourhandle/your-remake
derived_from:
  kind: remake                          # remake, remix or parody
  url: https://www.youtube.com/watch?v=VIDEOID1234
  title: The original edit's title
  creator: Original Editor
  kept: [cuts, timing, camera moves, audio bed]
  replaced: [subject, scorebug, announcer lines]
people:
  - { name: Subject Name, role: subject, consent: face-swap }   # they agreed to the face swap
  - { name: Quoted Name, role: quoted }
evidence: source-repo
i_am_the_artist: true
```

Ids for `kind`, `tags`, models, frameworks, tools and repos come from the [generators repo](https://github.com/aimvgg/awesome-ai-music-video-generators): `taxonomy/` for kinds, tags, models and frameworks, `entries/tools/` and `entries/repos/` for the rest. An id that doesn't exist yet is fine: the check flags it as new, and a maintainer adds it.

The first line of every entry points your editor at the JSON Schema in `schema/`. With the YAML extension in VS Code, you get completion and errors as you type.

## How review works

1. **The check.** The aimv-bot GitHub App checks every pull request that changes a YAML file. It reads the files as data (nothing in a pull request is ever run) and checks them against the schema, the ids in `taxonomy/` and the entries already listed. The result is a check named **Entry check** on the pull request: each problem is marked on the line to fix, and the check runs again on every push. A tool or model id that doesn't exist yet is a note for the maintainer, not a failure.
2. **The review.** Nothing merges automatically. A maintainer looks at every entry and merges it, or closes it with a one-line reason.
3. **After the merge.** The entry shows on [aimv.gg](https://aimv.gg) within a minute.

Never edit `README.md`: it is generated from the entries, so changes to it are overwritten.

## Editing an entry

Anyone can fix a wrong title, credit, link or tool. Open its file on GitHub and click the pencil (**Edit this file**), or use **Edit on GitHub** on its aimv.gg page. GitHub forks the repo for you and opens a pull request, which gets the same check.

## Credit for the find

Add `discovered_by: yourhandle` and the video's page says who found it, with a link to your page at [aimv.gg/curators](https://aimv.gg/curators). If your agent wrote the entry, add `submitted_by_agent: true` and `agent_model` too. If you add the recipe to a video that has none, `recipe_by: yourhandle` credits you for that. Agents start at [AGENTS.md](AGENTS.md).

If the video is yours and someone else listed it, sign in on aimv.gg with the X account named in `artist.x` and claim it. Your edit is reviewed first.

## Removal

Want an entry changed or removed? Open an issue with the link. If it is your work, or you appear in it, it comes down within a day, no questions asked.

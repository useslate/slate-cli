# CLI Reference

Always add `--json` when another agent needs to parse output.

## Projects

```sh
slate projects list --json
slate projects list --board any --json     # the channel's shorts on its Shorts boards (--board <id> for one board)
slate projects get <id> --json
slate projects idea <id> --json            # the project's idea and its moodboard
slate projects create --data '{"name":"..."}' --yes --json
slate projects update <id> --data '{"name":"..."}' --yes --json
slate projects delete <id> --yes
slate projects search <query> --json
```

## Ideas, Moodboard Items, And The Vault

```sh
slate ideas project-ideas list [--search "<words>"] [--status proposed,pinned,active,dismissed] --json
slate ideas project-ideas get <id> --json
slate ideas project-ideas create --data '{"name":"...","tags":["..."],"board_id":"<uuid>"}' --yes --json
slate ideas project-ideas update <id> --data '{"name":"...","status":"pinned"}' --yes --json
slate ideas project-ideas delete <id> --yes
slate ideas ideation-boards list --json
slate ideas ideation-boards get <id> --json
slate ideas items create --idea-id <id> --note "Angle: ..." [--title "Hook"] --yes --json
slate ideas items create --data '{"idea_id":"<uuid>","type":"note","data":{"content":"..."}}' --yes --json
slate ideas items update <item-id> --data '{"data":{"content":"..."}}' --yes --json
slate ideas items resolve <url> --yes --json
slate ideas items delete <item-id> --yes
slate vault videos list [--purpose idea|title|thumbnail] [--platform youtube|tiktok|instagram] [--limit 50] --json   # videos the creator saved
slate vault videos get <id> --json
slate vault channels list [--category inspiration|competitors] --json          # channels the creator saved
slate vault channels get <id> --json
```

## Content Production (AI capabilities)

These run Slate's AI operations server-side (same as the webapp/agent). Slow synchronous calls; the CLI uses no client timeout by default.

```sh
# Ideation
slate ideate --yes --json

# Packaging — you write the packages (a title and its thumbnail concept)
slate packaging brief --project-id <id> --json                         # how a package is written + everything it is written from
slate packaging titles --project-id <id> --want "<a want>" [--against auto|script|notes] --yes --json  # titles for a want you name, read against the video
slate packaging titles --project-id <id> --data '{"wants":[{"want":"<a want>","soldTitles":[{"title":"<title>","channel":"<channel>","lift":2.4}]}]}' --yes --json  # each want with the published titles that sold it
slate packaging check-titles --project-id <id> --title "<title>" --thumbnail-words "<its words>" [--against auto|script|notes] --yes  # your own titles read against the video
slate packaging strangers "<a want>" --search "<what a stranger types>" [--search …]  # real packages that won and lost on it (1-4 searches)
slate packaging add --project-id <id> --file packages.json --yes --json  # save title + concept pairs; each concept is sketched
slate packaging changes <packaging-id> --data '<json>' --yes --json      # incremental packaging edits without replacing whole lists

# Thumbnails
slate thumbnails pool "<frame>" [--project-id <id>] --json  # proven thumbnails for a frame, the project's own (or the linked folder's) first
slate thumbnails library "<moment>" [--gaze left|right|up|down] [--ground-light left|right|even] --json  # the creator's photos a concept can be built on
slate thumbnails view video:<id> pool:<id> library:<id> --json  # viewable URLs, up to six
slate thumbnails channel --json                          # every upload of the channel: title, views, date, length
slate thumbnails channel --readings                      # the same, with each read thumbnail's words, ink, plate and font in short
slate thumbnails channel --sheet <dir> [--videos <id,...>]  # every long-form upload's thumbnail on labelled contact sheets
slate thumbnails picture <video id|photo:<id>|clean:<id>> [--full] [--out f.jpg]  # one picture, 640 wide or full size
slate thumbnails photos --json                           # the creator's photos for this channel, with what Slate knows of each
slate thumbnails reading <video id> --json               # what Slate read off one thumbnail (words, colours, nearest font)
slate thumbnails clean <video id|photo:<id>> --yes       # an old thumbnail cleaned into a photo (paid)
slate shelf [<path>] [--out f]                           # the shelf: pages, cards of real thumbnails, sheets, reports
slate shelf search <words>                               # the cards holding every word
slate thumbnails asset "<thing>" --json                     # real image candidates from the web: a person, a logo, a product, a place
slate thumbnails asset "<thing>" --pick <1-3|none> --yes --json   # keep one as an element
slate thumbnails add --project-id <id> --file concepts.json --yes --json

# Thumbnails — a picture you made, kept as a take the card shows (nothing drawn or charged)
slate thumbnails take <packaging-id> --thumbnail-id <id> --image <file> [--sketch] [--from <take-id>] [--change "..."] --yes --json
slate thumbnails take <packaging-id> --concept "..." [--title "..."] [--sketch] --image <file> --yes --json

# Thumbnails — lower-level, entity-blind (include `entities` in --data to composite a face)
slate thumbnails sketch <packaging-id> --thumbnail-id <id> --concept "..." [--source-version-id <take-id>] [--change "..."] --yes --json
slate thumbnails render <packaging-id> --thumbnail-id <id> --instructions "..." [--source-version-id <take-id>] [--wait] --yes --json
slate thumbnails status <packaging-id> --thumbnail-id <id> [--take-id <take-id>] --json

# Posts — the creator's other platforms (nothing here posts or publishes)
slate posts brief --json                                          # what a post is written from
slate posts list [--project-id <id> | --video <youtube id>] [--platform <p>] --json  # Slate's posts for a video, or the channel's
slate posts write --project-id <id> --video <youtube id> [--ask "<the creator's words>"] --yes --json  # a posts run per video named, each reading the ask (incurs credits)
slate posts write --ask "<the creator's words>" --yes --json     # one run that writes what they asked for, from the whole channel

# Dailies — the creator's iPhone app for carousels and reels
slate dailies send <pictures and videos…> [--caption "..." | --caption-file <file>] [--title "..."] [--shape 4:5|3:4|1:1|9:16] --yes --json  # a carousel, one slide each
slate dailies send <folder> --yes --json    # photos and videos by name, or .html slides (at the top or in slides/) with their pictures, videos and caption.txt
slate dailies send <project folder> --yes --json   # a folder with a 9:16 main.vml: a reel
slate dailies send cover.jpg <project folder> <project folder> --yes --json   # among other slides, or inside a carousel's folder, each folder with a main.vml is one animated or edited slide (60 seconds at most, in the carousel's shape)
slate dailies send <post folder> --yes --json   # a post as Dailies keeps one (post.json, slides/, photos/), with its looks and empty places
slate dailies list [--limit <1-200>] --json   # what Dailies shows from Slate, in all channels, newest first

# Script voice
slate scripts voice-context --json

# Audits (read-only quality gates)
slate audit voice --project-id <id> [--override "intentional brief choice"] --json
slate audit voice --idea <idea-id>|--board <board-id> [--reference-channel <channel-id>] [--override "..."] --yes --json  # a moodboard, or against another of the account's channels
slate audit packaging --project-id <id> --json
slate audit broll --project-id <id> --json

# Generic & CLI maintenance
slate capability list --json
slate capability schema <name> --json
slate capability call <name> --data '<json>' --yes --json
slate update [--check] [--force]
```

`packaging add` runs the same `addPackages` executor the webapp chat, routines and the connector use: each title, its concept and their pairing in one write, then each concept sketched as the packaging editor does. `thumbnails add` runs the same `addThumbnails` executor for a concept on its own; `thumbnails render` turns the sketch the creator picks into the finished thumbnail. In a concept, the creator is `[the creator](attachment:att-me)`, and a concept built on one of their photos names it with `[label](attachment:att-p-<asset id>)`.

## YouTube Research

```sh
slate youtube search "productivity systems" --max-results 20 --json
slate youtube outliers "productivity systems" --top 5 --json
slate videos search "productivity systems" --json
slate videos search "productivity systems" --platform youtube,tiktok --max-results 10 --json
slate videos search --source mine ["<words>"] | --source channel --youtube-channel <id|@handle|url> [--sort recent|popular|outliers] | --source saved [--platform tiktok] --json
slate videos get <url-or-id> [--analysis] --json      # details read as the creator: their private and scheduled uploads too
slate videos transcript <url-or-id> [--offset <n>] [--max-chars 12000]   # YouTube, TikTok or Reel, a range at a time
slate videos timeline <url-or-id> | --query "<words>" --json   # a reference edit as VML, made on first ask; TikTok and Reels too
slate videos inspect "https://www.youtube.com/watch?v=<video-id>" --json
slate videos ask "https://www.youtube.com/watch?v=<video-id>" "How does the opening hook work?" --json
slate youtube video get <video-id> --json
slate youtube video transcript <video-id> [--offset <n>] [--max-chars 12000]   # the text a range at a time; --json the timed segments
slate youtube video comments <video-id> [--query "<terms>"] [--order relevance|time] [--max-results 20] --json
slate youtube channel get <channel-id> --json
slate youtube channel videos <channel-id> --max-results 20 --json
slate x posts <handle> [--query "<words>"] [--limit 20] [--offset 0]   # one X account's posts (X has no search across accounts)
slate web search "<query>"                                             # the web, for current information
```

`videos search` uses Slate's agent-facing unified discovery path. It searches `youtube`, `youtube_shorts`, `tiktok`, and `instagram` by default and returns one normalized list with `platform` on every row; YouTube rows retain Breakout Lift fields. `--max-results` applies per platform. `youtube outliers` uses Slate's channel-relative `lift-v1` computation and returns the ranked score, tier, confidence, baseline views, and comparison count. It searches a wider pool than the requested `--top` count so the result is a ranking rather than a re-labeling of the first few search hits. `videos search --source mine|channel|saved` lists the creator's own uploads, a channel's uploads (each with its outlier score, tier and URL) or the saved videos, as Slate's agent lists them. `videos inspect` combines the existing YouTube details, transcript, visual-breakdown, and reconstructed-timeline paths. `videos ask` answers a question about a YouTube video, a TikTok or a Reel by watching it, as Slate's agent does. `videos transcript`, `videos timeline` and `videos get` are Slate's agent's own reads; `youtube video transcript|get` and `youtube timeline get` stay as the YouTube routes answer them (a stored breakdown only, never a new one).

## Scripts And Annotations

Authoring or editing a project's canonical script (headings, spoken paragraphs, and planned b-roll/graphic annotations):

```sh
slate workspace init <project-id>        # creates script/script.slate.md and .slate/config.json (persists active profile & channel)
# Edit script/script.slate.md directly
slate workspace check                    # validate syntax and annotations offline
slate workspace push [--dry-run]         # push changes to Slate with optimistic CAS
slate workspace pull                     # fetch remote script updates
```

A picture at `script/sketches/<shot id>.png` (or `.jpg`, `.jpeg`, `.webp`, `.gif`) is that shot's storyboard sketch: `workspace push` keeps it before it sends the script, so Slate never draws or charges for that shot, and sends a picture again only when it or its shot's words changed. `push --dry-run` lists the pictures it would keep.

Canonical script block state:

```sh
slate scripts blocks list --project-id <project-id> [--full] --json
slate scripts sketches --project-id <project-id> [--out <dir>] --json
slate scripts annotations candidates --project-id <project-id> --limit 5 --json
slate scripts annotations apply --file replacements.json --yes --json
```

Legacy script rows:

```sh
slate scripts list --project <project-id> --json
slate scripts get <id> --json
slate scripts create --data '{"project_id":"...","name":"...","content":"..."}' --yes --json
slate scripts update <id> --data '{"content":"..."}' --yes --json
slate scripts delete <id> --yes
```

Pages (an outline or an older draft beside the script, or any other project Page), with their markdown in `data.content`:

```sh
slate pages list --project-id <project-id> --json
```

When run inside a linked folder, script block commands infer the project from `.slate/link.json`. `scripts sketches` lists the storyboard sketch Slate draws of each planned b-roll and stock-footage shot and each graphic, with its `category`, its state (`ready`, `drawing`, `waiting`, `refused`, `none`) and, once drawn, its picture's `url`; `--out <dir>` saves each drawn sketch there as `<n>-<assignmentId>` with its picture's extension (`.jpg` for one Slate drew), numbered in script order, and names it in `file`. `scripts annotations candidates` is the low-level candidate surface over the project's clips and builds one query per placeholder annotation from its label/description; for local edit workflows, prefer `slate edit reconcile b-roll`.

## Clips

```sh
slate clips list --project-id <project-id> --limit 100 [--full] [--include-embeddings] --json
slate clips list --project-id <project-id> --processing-phase completed --type b_roll --json
slate clips list --scope all --processing-phase completed --type b_roll --json
slate clips search "query" [--type b_roll,a_roll,music,sfx,image] [--scope both|project|library] [--threshold 0.4] [--limit 12] --json
slate clips search "query" --project-id <project-id> --type b_roll --json   # only this project's clips
slate clips search --data '{"query":"query","projectId":"...","matchCount":10,"matchThreshold":0.3}' --json   # a raw /clips/search body
slate clips download <clip-id> [clip-id...] --out ./selected-clips --yes --json
slate clips get <id> --json
slate clips sync <clip-id> <clip-id>... [--wait] --json   # pair camera clips with a separate sound recording (max 100)
slate clips unsync <clip-id> --json                       # use camera sound again; stops automatic sync on this clip
slate clips set-type <id> a_roll --yes --json
slate clips set-type <id> b_roll --yes --json
slate clips process <id> --yes --json
slate clips process <id> --force --yes --json   # analyse again even after a successful analysis
slate clips cancel <id> --yes --json
slate clips delete <id> --yes
```

`clips search` runs Slate's agent's clip search once per kind `--type` names, every kind unless named: footage answers its `moments` (start and end seconds into the clip, what happens there), `shape` and `objectPosition`; music its `duration`, `beats` and `pulse` (`bpm`, `beats`); every clip whether it is in the project and where the script plans it. `clips search` and `clips list` cover the whole library unless `--project-id` is passed, also inside a linked folder, where the folder's project comes first. For recorded-footage reconciliation in a local edit, prefer `edit reconcile b-roll` plus `clips list --project-id <project-id>`. Use `clips set-type` when analysis clearly misclassified A-roll vs B-roll. Use library-wide `clips search` to find past footage for shots the recording did not cover. Use `clips download` when the user has manually chosen specific library clips to materialize; it is not a replacement for `sync b-roll`, which follows the project's external-media plan.

Slate syncs a project's camera clips with their separate sound recordings by itself after analysis. Run `clips sync <clip-id>... [--wait] --json` for files outside a project, a video whose sound could match two recordings (pass just the camera clip and the recording you want), or a pair to redo. Without `--wait`, it queues and returns `{ id, status }`; with `--wait`, it polls until done and returns `{ id, status, paired, unpaired, error }` (each `paired` item gives `clipId`, `soundClipId`, `offsetSeconds`, and `driftPpm`; each `unpaired` item lists each recording's outcome, such as `no_match`, `overlap_too_short`, `no_signal`, `ambiguous`, or `matched` when more than one recording matched). `clips get <id>` shows a synced clip's `sound` (`{ clipId, offsetSeconds }`, or the recording's filename, id, and offset in plain output). `clips unsync <clip-id>` puts the clip back on its own camera sound, re-analyses it, and tells Slate not to sync it automatically again.

## Media

```sh
slate link
slate link --project-id <project-id> [--path <folder>] [--footage <path>]... --yes --json
slate link folders [--path <folder>]... --json
slate status --local --json
slate media local [--path <folder>] --json
slate sync media --proxy --yes --wait --json
slate sync media --proxy --prioritize-a-roll --yes --wait --json
slate sync b-roll --mode reference --yes --json
slate sync b-roll --mode download --yes --json
slate sync script --yes --wait --json
slate media upload <file-or-folder> --project-id <project-id> --early-audio --yes --json
slate media uploads --json
slate media resume <upload-id> --json
slate media generate music --prompt "warm lo-fi piano bed" --duration 30 --yes
slate media generate sfx --prompt "distant city traffic ambience" --duration 6 --yes
slate media generate footage --prompt "aerial establishing shot of a foggy coastline at dawn" --duration 8 --yes
slate media snap --path "Music/track.mp3" --json
slate media snap --path "SFX/whoosh.wav" --min-onset-gap-ms 50 --json
slate sounds search warm lofi --kind music --json
slate sounds search whoosh transition --kind sfx --limit 5 --json
slate sounds get <track-id> --json
slate sounds get <track-id> --out ./Audio --json
```

`slate link` ties a folder to a project: the folder keeps the video's edit, and everything in it is the video's footage unless `--footage <path>` (repeatable) names which files and folders are, in the folder (relative) or anywhere else (whole path). `sync media`, `edit make` and `media local` then take exactly that, and a clip is matched by name to a file only there. `sync edit` also sends a file elsewhere in the folder once the edit plays it. Linking the same project again without the flag keeps the list, with it replaces it, and `--footage .` goes back to the whole folder. A folder that holds far more than one video (home, Desktop, Documents, Movies, a drive or a synced drive's top folder) is refused. How to choose: `local-link-and-sync.md`.

`slate link` records the Slate account the folder was linked under in `.slate/link.json` (`userId`, `userEmail`). Any command run in that folder while signed in to a different account prints one warning to stderr naming the project, the account that holds it and the account in use, and says to pass `--profile <profile>` (when the link names another profile) or to sign in to that account. A link made before this is matched through the profile it names, when this Mac is signed in under that profile.

`link folders --json` lists the folders on this computer linked to Slate projects: every folder `slate link` linked and every linked folder a slate command ran in, while it is still linked to that project, plus each `--path` folder that is linked (`folders[]` with `path`, `projectId`, `projectName`, `channelId`), the first linked first. It needs no sign-in. Slate for Mac passes its recent folders with `--path` and opens a project from its list in the first folder linked to it, which holds its footage, and shows that folder under the project.

`sync media` uploads the linked folder's media to Slate Cloud, into the linked project, with each take's sound sent ahead so its words come back first; files Slate already has are reported under `alreadyInLibrary` and not uploaded again. Add `--proxy` for local Slate edits so Slate probes/renders use lightweight local cache media while originals stay canonical. Add `--prioritize-a-roll` when building a local edit so files whose relative path or name looks like A-roll are uploaded first; this lets A-roll assembly begin while remaining B-roll is still being analyzed. `media upload` uploads any files or folders the same way. A file is read in full once for its fingerprint; later runs use the kept fingerprint until the file changes. One media run goes per folder: `sync media` holds `.slate/media.lock` while it runs, and a second run in the same folder fails with "this folder's media is already being sent by process N (its log is …)". Proxies go in `.slate/proxies`, which is marked so Dropbox leaves it out of sync (they are this Mac's own copies); a proxy that disappears right after being made is reported as an error.

`status --json` includes `mediaRun` (`running`, `pid`, `startedAt`, `finishedAt`, `error`, `log`) for the folder's current or last media run. `error` is why the last run stopped short; `slate sync media --proxy --yes` again goes on from where it stopped.

`media local --json`, run in a linked folder or any folder inside it, lists this video's footage, wherever the link says it is (`--path <folder>` does the same for a linked folder, and lists any other folder as it is), by the same rule `sync media` sends them by: hidden folders such as `.slate` and the `External Media` folder Slate downloads into are left out, with editing apps' libraries, caches and proxies, and links are not followed. `totalBytes` is the size of it all, `onlineOnlyBytes` how much of that a synced drive (Dropbox, iCloud Drive) still keeps online, and `missingFootage` the places the link names that are not there now, such as a drive that is not connected. Each item has `path`, `kind` (`video`, `audio` or `image`), `size`, `modified`, and `proxy` (the path of its local proxy when one has been made and still matches the file), and `onlineOnly` when reading it would download it first. It opens no file and needs no sign-in. Slate for Mac reads it for its Media drawer, and plays each file's `proxy` in its viewer.

`media snap` extracts audio snapping points from any audio or video file so transitions can land on the beat and sound effects start exactly where the sound does. It prints `{ backend, duration, snapPoints, onsets, tempo }`: `snapPoints` is the merged, time-sorted list of `{ time, kind: "onset" | "beat", strength }` — the field to read when you want the nearest snap target to a desired time; `onsets` is every detected attack with a strength; `tempo` is `{ bpm, confidence, beats }` (`bpm` is `null` for speech or ambient audio with no clear pulse, which is correct). Times are seconds, `strength` is 0–1. Tuning flags: `--min-onset-gap-ms` (default 30), `--min-bpm`/`--max-bpm` (default 60/200). Works out of the box with no extra install — Slate ships its own onset + beat detector built on ffmpeg.

Optional upgrade: if the [`aubio`](https://aubio.org) CLI is installed (`brew install aubio`), `media snap` uses it automatically. aubio is the established standard for onset and beat tracking; Slate's built-in detector is good for onsets and steady tempo, but its beat grid is a single global fixed-tempo estimate with no drift tracking, so aubio tracks real music — tempo changes, live playing — more accurately. Reach for it when you're snapping cuts to the musical pulse and the built-in grid drifts on the track. Force a backend with `--backend native|aubio|auto` (default `auto` prefers aubio when present); the chosen backend is reported in the `backend` field and logged to stderr.

`sounds` is Slate's sound library: royalty-free music beds and sound effects Slate made (ElevenLabs) or sourced (CC0, Freesound), free to use in a monetized video with no attribution. They are Slate's, not the creator's: none of them is in the Media Library, and `clips search` never finds them. Reach for the creator's own music and sounds first (`clips search --type music|sfx`); use `sounds` when nothing of theirs fits. `sounds search [words]` ranks tracks by the query's words in their title and tags, then their description (`--kind music|sfx`, `--limit`); a track with none of the words is left out, and no words lists every track. Each result has `id`, `kind`, `title`, `description`, `tags`, `length`, `bpm` and `license`. `sounds get <id...>` downloads tracks into the linked folder's `.slate/editor/stock-audio/` and answers each one's `asset` path: declare it in the edit as `<Asset file="stock-audio/…">`. Keep it there: `slate sync edit` uploads media outside `.slate` as the creator's own footage. `--out <dir>` downloads anywhere else instead. A track already downloaded is not fetched again. Inside a cloud edit, both read the library the round was handed.

`media generate` fills missing media on demand: `music` and `sfx` use ElevenLabs, `footage` uses Seedance 2.0 (cinematic clips, good for establishing shots). Footage is generated silent (visual b-roll) — layer in audio with the `music`/`sfx` commands. Run it from a linked project folder. The generated file is downloaded into `<local root>/Generated/`, then registered as a searchable clip with the prompt as its title/description; audio registers as an audio clip and footage is analyzed like any other b-roll. `--duration` is in seconds and clamped per model (music 3–600s, sfx 0.5–22s, footage 4–15s); omit it for the model default. `footage` also accepts `--standard` (higher-quality, slower tier) and `--aspect-ratio` (default `16:9`). The command waits for generation to finish (footage can take minutes) and prints `{ clipId, filePath, kind }`; pass `--no-wait` to submit and get `{ requestId }` without blocking.

## Local Edit Engine

```sh
slate edit init --json
slate edit make --yes --incremental --json
slate edit hydrate --json
slate open [dir] [--install] --json            # open a folder in Slate for Mac (--install downloads and installs it when it is not installed)
slate sync edit --json                         # bring the folder's VML edit and the one Slate holds together
slate edit status --json
slate edit recommend a-roll --json
slate edit assemble a-roll --paragraph-id <paragraph-id> --clip-id <clip-id> --incremental --json
slate edit reconcile b-roll --limit 5 --json
slate edit apply b-roll --file replacements.json --mode reference --yes --json
slate edit apply b-roll --file replacements.json --mode download --yes --json
slate edit catalog --json
slate edit context --format md
slate edit validate --json
slate edit validate --fix --json   # apply the edits the warnings propose, then re-check
slate edit plan --json
slate edit ops --at 12.345s --json
slate edit export --out .slate/editor/export/main.fcpxml --target fcpxml --json
slate edit probe --at 12.345s --out .slate/editor/export/probe.jpg --json
slate edit comments --json                     # the creator's open review comments, in timeline order
slate edit comments --all --json               # resolved ones too
slate edit comments resolve <id> --reply "<what changed>" --json  # resolve a comment and tell the creator what changed
slate edit comments reply <id> "<why>" --json  # answer a comment and leave it open
slate edit render --out .slate/editor/export/draft.mp4 --json
slate edit sync fcp --dry-run --json
slate edit sync premiere --dry-run --json
slate edit sync fcp --handoff --json
slate edit sync premiere --handoff --json
slate edit sync fcp --discard-editor-changes --yes --json
slate edit sync premiere --discard-editor-changes --yes --json
slate edit import premiere <project.prproj> --json                    # list a Premiere project's sequences, likeliest edit first
slate edit import premiere <project.prproj> --sequence <uid> --json   # import that edit as a VML editing reference
slate edit import premiere <project.prproj> --sequence <uid> --video <YouTube link> --json   # name the published video to watch, when Slate finds none
slate edit references --json                                          # the creator's past edits in the reference library
slate edit references pull --limit 3 --json                           # bring their recent edits saved in Slate into the library
```

In standalone editor workspaces, authored edit decisions live in `.slate/editor/main.vml` and `.slate/editor/**/*.vmlt`. `sync edit` keeps them and the edit Slate holds of the project together without the editor open; `edit make` and `edit apply b-roll` end with it. The VML commands (`validate`, `plan`, `ops`, `probe`, `render`, `export`, `resolve`, `sync edit`) run on Slate's toolchain: the installed Slate app's, else the one the CLI installer puts under `~/.local/share/slate/toolchain`. `main.vml.json`, compiled plans, probe frames, renders, and native editor artifacts are generated or host-provided facts, not the authored edit language.

The older `.slate/sequences/*.json` engine remains for the existing Go hydrate/render/native-sync path. Treat it as transitional when VML files exist.

`edit comments` reads the comments the creator left while watching the edit in the Slate video editor, kept in `review.json` beside the entry source. Each has `id`, `sequence`, `at` (seconds on that sequence's timeline), `end` (where the stretch ends, on a comment about one), `said` (what was being said there, when anything was), `point` (where on the frame they clicked, as `{x, y}` fractions from the top left, when they did), `text`, `reply` (the agent's answer, once there is one), `resolved`, and `anchor` (the editor's record of where it is in the footage; never write it). The open editor keeps `at` and `end` on the comment's moment as the edit changes. `edit comments resolve` marks the named comments resolved and `--reply` sets what the creator reads under each; `edit comments reply` answers one and leaves it open. The editor shows both as soon as the file changes.

`edit make` is the one-command local orchestration surface. Run it from a linked media folder after recording. It initializes the local edit workspace, syncs/analyzes media with likely A-roll first, calls Slate's A-roll assembly engine, materializes B-roll, and hydrates the local timeline. Use `--incremental` to fetch A-roll recommendations on the client, assemble one paragraph at a time, and hydrate after each paragraph so the local editor can hot reload progressively. Use `--b-roll-mode reference` when you only want to inspect the external-media plan. `edit make` works sound first and returns fast. It sends each new take's sound (a small audio extract made on this Mac) to Slate and reserves each file as a clip; it uploads no original itself. Right after, it starts a background media run: a separate `slate sync media --proxy` process in its own session that uploads the originals (kept in Slate and analysed for what they show) and makes the local proxies. It outlives the command and the terminal, and writes to `.slate/media.log` in the folder. Meanwhile Slate files each take from stills taken on this Mac and hears its words from its sound (nothing is transcribed on the Mac), cuts the A-roll, the cut comes into the folder's edit (`main.vml`), then the B-roll is done (`--b-roll-mode download|reference`) and the command returns, so the agent can keep editing while the media run goes. `--json` gives `mediaRun` (`running`, `pid`, `startedAt`, `log`) for the run it started, `heard` per take (`path`, `clipId`, `type`, `words`, `error`), and `next` when some take can't be cut from its sound alone (Slate couldn't hear it, or it has no picture to file it by); those takes are cut once their originals are in and analysed, so run `slate edit make` again after `slate status` shows the media run finished. When a media run is already going for the folder, the command does not send media again: it reports that run under `media.run` and still cuts and syncs, without waiting for the takes that run is still sending; `next` says to run `slate edit make` again once it is done. `--background=false` keeps everything in one process: after the cut it uploads the originals and makes the proxies itself, waits, and cuts again with every original in. `--wait` waits for that cut to finish; with the media run in the background, it waits for the first cut when no take is left to come with its original. A take whose sound is over 20 MiB can't be heard from it.

`edit recommend a-roll` returns each A-roll clip's recommended script-paragraph matches and any paragraphs already assembled from it. `edit assemble a-roll` is the Slate-owned paragraph assembly surface for local agents. Run either from a linked folder, or pass `--project-id`; assembly calls the same A-roll assembler used by Slate's project agent. Use `--comment "..."` when retrying a paragraph with a suspicion about the selected take, and `--concurrency <1-16>` only for callers that submit more than one assignment through the API.

`edit reconcile b-roll` returns one set per filmable placeholder (graphics are made in the edit and left out): `match` is the clip of the project's own shoot Slate confirmed shows the shot, or null; `candidates` are the project's closest clips and `libraryCandidates` the whole library's. It writes nothing; the calling agent prepares an explicit replacement payload, taking `match` where set. `edit apply b-roll` patches those replacements into the Slate script, runs the B-roll materialization phase (`reference` or `download`), then hydrates the local edit workspace by default.

Editor handoff workflow:

```sh
# agent edits
slate edit status --json
slate edit validate --json

# user takes over in Final Cut or Premiere
slate edit sync fcp --handoff --json
# or: slate edit sync premiere --handoff --json
# open the returned editorProject in the requested desktop editor

# user finishes editor edits; agent resumes before touching Slate JSON
slate edit sync fcp --json
# or: slate edit sync premiere --json
```

If status reports `owner: "editor"`, only `status`, `status --editor`, `catalog`, `sync <same-editor>`, and `unlock` are safe. Resume or discard the handoff before any Slate edit/render command.

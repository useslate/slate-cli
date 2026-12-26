# Local Link And Sync

A **link** ties one folder on this computer to one Slate project. That folder is the video's folder: Slate keeps the
edit in it (a hidden `.slate/` and, for reused clips, `External Media/`). The link also says where the video's footage
is, which can be that same folder, parts of it, or places elsewhere. Everything the link counts as footage is uploaded
to Slate, so a link that is too wide sends the creator's other work up. Linking moves, renames and copies nothing.

Every creator keeps their files differently. Your job is to fit Slate into what they already have, not to reorganize it.

## 1. See Whether It Is Already Linked

```sh
slate link folders --json          # folders on this computer already linked, and to which project
slate projects list --json         # the Slate projects, when you were not given one
```

If a folder is already linked to this project, use it. Do not link a second folder to the same project.

## 2. Find The Footage, Reading Only

Ask where the creator keeps their videos if they have not said; one short question beats scanning the whole Mac.
Otherwise look where it is likely, by name, date and size. Do not open or play files, since opening a file a synced
drive keeps online downloads it.

```sh
pwd; ls
ls /Volumes                                                     # camera cards and drives
ls ~/Movies ~/Desktop ~/Documents
ls ~/Library/CloudStorage ~/Dropbox 2>/dev/null                 # Dropbox, Google Drive, OneDrive
find "<folder>" -maxdepth 4 -type f \( -iname '*.mov' -o -iname '*.mp4' -o -iname '*.m4v' -o -iname '*.mxf' -o -iname '*.wav' \) -exec ls -lhT {} + | head -80
```

`slate media local --path "<folder>" --json` lists the files Slate would take from a folder, before anything is linked.
A Mac has no `ffprobe` of its own: `afinfo` reads a file's length.

macOS may ask the creator to let the terminal read a folder; tell them what the prompt is for. Look at how their other
videos are laid out too: this one should follow the same pattern.

## 3. Choose The Link

The linked folder must belong to this one video. The footage is only the files of this shoot. Finished exports, other
videos, and stock libraries are not footage.

| How they keep it | Link |
| --- | --- |
| A folder per video, all footage inside | That folder. No `--footage`. |
| A folder per video, with exports, project files or old versions in it too | That folder, with `--footage` naming the footage subfolders |
| One big folder with every video's files together | The folder where their edits live, or a new one named for the video where they would expect it; `--footage` for each file or subfolder of this shoot |
| Dropbox, Google Drive, OneDrive, iCloud Drive | The video's own folder in it, never the drive's top folder. Files kept online are downloaded as they are read: say how much (step 5) |
| Still on a camera card | A folder for the video on the Mac or their working drive, with `--footage /Volumes/<card>/...`. Never link the card: it gets erased, and the edit with it. Ask whether they want the files copied off first, since the edit needs them there |
| Camera on one drive, sound or B-roll on another | The video's folder, with one `--footage` for each place |
| A Final Cut Pro or Premiere project | The folder around it. Slate skips Final Cut and iMovie libraries, so name footage that lives inside one only after the creator exports or reveals it |

Slate refuses a folder that holds far more than one video: home, Desktop, Documents, Downloads, Movies, a drive or a
synced drive's top folder.

## 4. Say It Back, Then Link

Tell the creator in plain words which folder, which footage, and where a new folder would go, and ask once:

> Your clips for this video are in Dropbox/YouTube/2026-12 Desk Setup, in "A-cam" and "Broll". I'll link that folder to your
> Slate project and use only those two. Your files stay where they are. OK?

Ask about anything you could not tell from the files (which of two shoots, whether the B-roll folder is shared by
several videos). Then:

```sh
slate link --path "<folder>" --project-id <project-id> --yes --json
slate link --path "<folder>" --project-id <project-id> --footage "A-cam" --footage "Broll" --footage "/Volumes/SSD/Audio/Dec 12" --yes --json
```

`--footage` takes a file or a folder: a path in the linked folder is relative to it, anywhere else is the whole path.
Without it, everything in the linked folder is footage. Running `slate link` again with other `--footage` replaces the
list; running it without the flag for the same project keeps it, and `--footage .` goes back to the whole folder.

## 5. Check Exactly What Slate Takes

Always do this before anything uploads:

```sh
cd "<folder>"
slate media local --json
```

It lists every file Slate will take, with `totalBytes`. Read the list:

- Another video's files, exports or duplicates in it: link again with a narrower `--footage`.
- `missingFootage`: a place the link names that is not there now. Ask the creator to connect that drive or card.
- `onlineOnlyBytes`: how much a synced drive has to download first. Say so when it is large, and check there is room
  on the disk (`df -h`).
- Nothing listed: the footage is somewhere else. Go back to step 2.

Tell the creator the count and the size, and that the upload goes on in the background while you edit. Then run the
commands below from the linked folder too.

The list is what goes up on its own. A file you or the creator put in the edit goes up with it, wherever in the linked
folder it is (a song from `Music/`, a graphic), because the edit has to play on their other devices. So take takes from
the listed footage, never from an export that has a take's name.

The sync waits for Slate to read the files the cut plays, components' files included, and sends nothing while one of
them can't be taken. Don't write over a file while it goes up: the sync stops, and the same command again takes the
new one.

This Mac remembers the folder, so Slate for Mac opens the project in it from its list of projects.

## Upload Recorded Media

After recording:

```sh
slate sync media --proxy --yes --wait --json
```

This uploads the video's footage (every file `slate media local` lists) to Slate Cloud, into the linked project. Each take's sound goes up ahead of the file, so Slate has its words while the original is still uploading; Slate then prepares and analyses each file. `--wait` waits until every uploaded file is analysed. A file Slate already has is reported under `alreadyInLibrary` with its clip id and is not uploaded again.

Suggest `--proxy` when the user is preparing a local Slate edit from recorded video, especially for large or high-resolution footage, or when a previous edit loop felt slow. Proxies are local cache files for Slate `probe` and `render`; they are not uploaded, do not affect server analysis, and are not used for FCP/Premiere handoff.

An interrupted upload resumes with `slate media resume <upload-id>`; `slate media uploads --json` lists the ones still on their way.

Only one media run goes per folder. `slate sync media` holds `.slate/media.lock`; a second run in the same folder fails and names the process that holds it and its log. `slate status --json` reports the folder's current or last run under `mediaRun` (`running`, `pid`, `startedAt`, `finishedAt`, `error`, `log`); if it stopped short, run `slate sync media --proxy --yes` again to go on from where it stopped.

## From An SD Card To A Cut

When the user plugs in an SD card and asks for an edit, link a folder on the Mac or their working drive with the card's shoot as `--footage` (above), then run `slate edit make --yes --json` in it. Tell them to keep the card in until `slate status --json` says the media run has finished; to keep editing on this Mac after that they need the files on a disk that stays, so offer to copy them into the video's folder first. It returns fast with the cut in: it sends each take's sound, starts the media run in the background (originals and proxies; log in `.slate/media.log`), has Slate file and hear the takes, cuts the A-roll and brings it into the folder's edit. Keep editing while the originals and proxies continue. Check them with `slate status --json`. When the media run has finished, run `slate edit make` again for takes the output's `next` said could not be cut from their sound alone, and for new B-roll.

Useful inspection commands:

```sh
slate status --local --json
slate media local --json
slate clips list --processing-phase completed --limit 100 --json
slate clips search "hands typing at laptop" --type b_roll --limit 10 --json
```

After media analysis, verify clip categorization before building A-roll:

```sh
slate clips list --processing-phase completed --limit 100 --json
slate clips set-type <clip-id> a_roll --yes --json
slate clips set-type <clip-id> b_roll --yes --json
```

Only recategorize when the analyzed metadata clearly disagrees with the user's footage: A-roll should be primary narration/talking-head material; B-roll should be supplemental visuals.

## Separate Sound Recordings

When a project has both camera video and a separately recorded sound file with speech (lav mic, field recorder), Slate syncs them by itself after analysis: each matched camera clip plays the recording's sound and takes its words and pauses.

Run `slate clips sync` yourself only for files outside a project, a video whose sound could match two recordings (pass just the camera clip and the recording you want), or a pair to redo:

```sh
slate clips sync <video-clip-id> <audio-clip-id> --wait --json
slate clips get <video-clip-id> --json
slate clips unsync <video-clip-id> --json
```

With `--wait`, read `paired` (recording id, `offsetSeconds`, `driftPpm`) and `unpaired` (why each video wasn't paired). `slate clips get` reports `sound` (`{ clipId, offsetSeconds }`, or `null`). `slate clips unsync` restores the clip's own camera sound and keeps Slate from syncing it automatically again.

If the reconciled script uses clips from outside this project, materialize them before edit hydration:

```sh
slate sync b-roll --mode reference --yes --json
slate sync b-roll --mode download --yes --json
```

Ask the user before the download step because it may copy real media files into `External Media`.

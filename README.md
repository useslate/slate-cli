# Slate CLI

`slate` is the command-line tool for [Slate for YouTube](https://useslate.app). It lets Claude Code, Codex or your own terminal research a video, write its titles and thumbnails, read your script, and cut your footage into an edit you can open in Final Cut Pro or Premiere. Everything belongs to a project in Slate, which holds one video's idea, title, thumbnail, script and footage.

This repository holds the agent skill, the install steps and the command reference. The `slate` program itself is downloaded from useslate.app.

## Install

You need a Mac and a [Slate account](https://useslate.app/pricing). Slate has no free plan; every paid plan has a 30-day money-back guarantee. Editing also needs an Apple silicon Mac. Everything else runs on Intel Macs too.

In the terminal:

```sh
curl -fsSL https://useslate.app/api/v1/cli/install | sh
slate auth login
slate doctor
```

If the installer ends with a note about your PATH, run the line it gives you before `slate auth login`. If it says the editing tools need Node, install Node 22 or later and run the installer again.

`slate auth login` opens your browser to approve the sign-in. The installer puts the skill in `~/.claude/skills/slate` and `~/.agents/skills/slate`, so Claude Code and Codex find it the next time they start.

### Only the skill

Your agent can install the CLI for you once it has the skill. In the terminal, with Node installed:

```sh
npx skills add useslate/slate-cli --skill slate --global --agent claude-code --agent codex
```

Or as a plugin, inside Claude Code:

```text
/plugin marketplace add useslate/slate-cli
/plugin install slate@slate-cli
```

## Ask your agent

Open Claude Code or Codex and say what you want. To edit, open it in the folder with your footage:

- "Start a Slate project for my video about morning routines."
- "Edit the footage in this folder for my morning routines project."
- "Find videos about morning routines that did far better than usual for their channel."
- "Write five title and thumbnail ideas for this project and save them."
- "I left comments on the cut. Go through them."
- "Hand this edit over to Final Cut."

To cut a video, Slate uploads the footage in that folder to your Slate account and keeps it there, so you can use it again. `slate media local` lists what it would take before anything uploads. The cut follows the project's script, so write that first. The agent asks before it links a folder, replaces shots in your script, or downloads footage from your library.

## Or run it yourself

Where a command takes a project's id, `slate projects list` shows it. The editing commands run inside the linked folder.

| What you want | Command |
|---|---|
| Videos that beat their channel's usual views | `slate youtube outliers "productivity systems" --top 5` |
| A video's transcript and shot-by-shot breakdown | `slate videos inspect "https://www.youtube.com/watch?v=<id>"` |
| Video ideas for your channel | `slate ideate --yes` |
| What Slate knows about you and the video, for writing titles and thumbnails | `slate packaging brief --project-id <id>` |
| Connect a folder of footage to a project | `slate link --path "<folder>" --project-id <id>` |
| Upload the footage and make a first cut | `slate edit make --yes --incremental` |
| Comments left on the cut | `slate edit comments` |
| Open the edit in Slate for Mac, the editor (macOS 26, beta) | `slate open --install` |
| Hand the edit to Final Cut Pro or Premiere | `slate edit sync fcp --handoff` or `slate edit sync premiere --handoff` |

`--yes` skips the confirmation. Add `--json` to any command for output a script can read. Commands that use Slate's AI, such as ideas and edits, count toward your plan's monthly allowance. The [command reference](skills/slate/references/cli-reference.md) has the rest.

## Update

Run the install command again. It replaces both the program and the skill it installed. If you added the skill as a Claude Code plugin, update that in Claude Code.

## No Slate account?

[useslate/youtube-skills](https://github.com/useslate/youtube-skills) is a free set of YouTube skills for Claude Code and Codex that needs no account. There are also [free browser tools](https://useslate.app/tools).

## Help

Run `slate doctor` first; it checks your sign-in and connection. Then open an issue here or write to hello@useslate.app. Leave tokens and project links out of public issues.

## License

The skill and the documents in this repository are under the [MIT License](LICENSE). The `slate` program is covered by [Slate's terms](https://useslate.app/terms).

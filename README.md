<p align="center">
  <img src="assets/hero.jpg" width="100%" alt="Tell Claude Code to edit your video. A mannequin cuts a long ribbon of film with a giant pair of scissors.">
</p>

<h1 align="center">Slate CLI</h1>

<p align="center">
  <b>Your agent cuts your footage to your script, then hands you the edit in Final Cut Pro or Premiere.</b><br>
  Slate is where you plan, write and edit your YouTube videos. This puts it in Claude Code, Codex and your terminal.
</p>

<p align="center">
  <img alt="Runs on macOS" src="https://img.shields.io/badge/macOS-ff9d2e?style=for-the-badge&logo=apple&logoColor=0d0a0a">
  <img alt="Works with Claude Code" src="https://img.shields.io/badge/Claude_Code-works-ff9d2e?style=for-the-badge&labelColor=0d0a0a">
  <img alt="Works with Codex" src="https://img.shields.io/badge/Codex-works-ff9d2e?style=for-the-badge&labelColor=0d0a0a">
  <a href="https://useslate.app/pricing"><img alt="Needs a paid Slate account" src="https://img.shields.io/badge/Slate_account-paid-ff9d2e?style=for-the-badge&labelColor=0d0a0a"></a>
</p>

<p align="center">
  <img src="assets/edit.webp" width="100%" alt="Animation. Someone types “Edit the footage in this folder”. Nine takes appear, the four bad ones drop away, the rest line up on a timeline, b-roll lands on top, the cut plays, and it goes to Final Cut Pro or Premiere.">
</p>

<p align="center"><sub>An illustration of the steps. With a few short takes, the first cut is usually ready in a minute or two. More footage takes longer.</sub></p>

## Before you install

- **A paid Slate account.** There is no free plan, and every [paid plan](https://useslate.app/pricing) has a 30-day money-back guarantee. Not ready to pay? Try our [six free YouTube skills](https://github.com/useslate/youtube-skills).
- **A Mac.** Editing needs Apple silicon. Watching the cut in Slate for Mac also needs macOS 26. Everything else runs on Intel Macs too.
- **A script in Slate.** The cut follows it. Paste yours in, or write it with your agent.
- **Your footage gets uploaded.** Slate uploads the footage in the folder you're editing and keeps it in your account, so you can use it again. That counts toward your plan's storage and credits.

## Install

```sh
curl -fsSL https://useslate.app/api/v1/cli/install | sh
```

If it ends with a note about your PATH, run the line it gives you. Then sign in, which opens your browser:

```sh
slate auth login
```

Restart Claude Code or Codex. The installer gave them the Slate skill, and they pick it up when they start.

<details>
<summary>If something goes wrong</summary>

- **"The editing tools need Node":** install Node 22 or later and run the installer again.
- **Anything else:** `slate doctor` checks your sign-in and connection.

</details>

<details>
<summary>Install only the skill</summary>

Your agent can install the CLI for you once it has the skill. In the terminal, with Node installed:

```sh
npx skills add useslate/slate-cli --skill slate --global --agent claude-code --agent codex
```

Or as a plugin, inside Claude Code:

```text
/plugin marketplace add useslate/slate-cli
/plugin install slate@slate-cli
```

</details>

## Ask your agent

Slate keeps each video in a project, with its idea, title, thumbnail, script and footage. Your agent works on all of it.

### "Find videos about productivity systems that blew up."

<img src="assets/outliers.jpg" width="100%" alt="32.7 times the channel's usual views. 168,690 views for The Productivity Psychologist. The channel usually gets 5,156.">

That's the top result of a real search: ["15 Systems That Took Me From Overwhelmed to Organized"](https://www.youtube.com/watch?v=svxQm3rS2tg).

### "Start a project for my video about morning routines, and write five title and thumbnail ideas."

They're saved in the project, where you can see them in Slate too.

### "Edit the footage in this folder for my morning routines project."

You get a cut that keeps the best take of each line, with your b-roll over it. To see what would upload first, run `slate media local`.

### "I left comments on the cut. Go through them."

<img src="assets/notes.jpg" width="100%" alt="An illustration of a frame from a video with a comment on it at 0:42: Hold this shot a beat longer.">

Watch the cut in Slate for Mac, leave comments where something's off, and your agent makes the changes.

### "Hand this edit over to Final Cut."

It opens as a timeline you can keep editing. Premiere works too.

The agent asks before it links a folder, replaces shots in your script, or downloads footage from your library.

## Or run it yourself

Where a command takes a project's id, `slate projects list` shows it. The editing commands run inside the linked folder.

| What you want | Command |
|---|---|
| Videos that beat their channel's usual views | `slate youtube outliers "productivity systems" --top 5` |
| A video's transcript and shot-by-shot breakdown | `slate videos inspect "https://www.youtube.com/watch?v=<id>"` |
| Video ideas for your channel | `slate ideate --yes` |
| Start a project | `slate projects create --data '{"name":"Morning routines"}' --yes` |
| Connect a folder of footage to a project | `slate link --path "<folder>" --project-id <id>` |
| Upload the footage and make a first cut | `slate edit make --yes --incremental` |
| Comments left on the cut | `slate edit comments` |
| Watch and edit the cut in Slate for Mac, which is in beta | `slate open --install` |
| Hand the edit to Final Cut Pro or Premiere | `slate edit sync fcp --handoff` or `slate edit sync premiere --handoff` |

`--yes` skips the confirmation, so `slate edit make --yes` starts uploading right away. Add `--json` to any command for output a script can read. Commands that use Slate's AI, such as ideas and edits, count toward your plan's monthly allowance. The [command reference](skills/slate/references/cli-reference.md) has the rest.

**To update,** run the install command again. It replaces both the program and the skill it installed. If you added the skill as a Claude Code plugin, update that in Claude Code.

## No Slate account?

[**useslate/youtube-skills**](https://github.com/useslate/youtube-skills) is six free YouTube skills for Claude Code and Codex, no account needed. There are also [free browser tools](https://useslate.app/tools).

## Help

Open an issue here or write to hello@useslate.app. Leave tokens and project links out of public issues.

## License

This repository holds the agent skill, the install steps and the command reference, under the [MIT License](LICENSE). The `slate` program itself is downloaded from useslate.app and is covered by [Slate's terms](https://useslate.app/terms).

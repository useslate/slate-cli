# Install And Auth

## Install

Check first:

```sh
slate version
```

If the shell cannot find it, it may be installed and off this shell's PATH. Try this before installing again:

```sh
export PATH="$HOME/.local/bin:$PATH"
slate version
```

If `slate` is missing, run the official installer:

```sh
curl -fsSL https://useslate.app/api/v1/cli/install | sh
```

If you are a coding agent with shell access, run the installer yourself. Do not ask the user to paste shell commands just because install is a mutation. The user should only need to approve the browser sign-in step when Slate opens it.

Then verify:

```sh
slate version
slate doctor
```

The installer also puts down Slate's editing tools: the Slate editor's engine, run without its
window, under `~/.local/share/slate/toolchain` (they need an Apple silicon Mac and carry everything they run
on, so there is nothing else to install; if the installer says they need Node 22, install Node and run it again), with the `vml`, `vml-render`, `vml-library` and `vml-transcribe` commands beside `slate`.
Editing never needs the Slate app open; when the app is installed, the CLI uses its engine.

When the user wants to watch the timeline live, preview playback, or leave comments in Slate, open the linked folder with:

```sh
slate open --json           # opens the folder in Slate for Mac
slate open --install --json # when it isn't installed, installs it first, then opens the folder
```

Slate for Mac reuses the CLI's sign-in automatically. It carries the CLI too: **Slate → Install Command Line Tools…** puts `slate` and the VML commands in `/usr/local/bin` and installs this skill.

It also installs this skill from the CLI (`~/.claude/skills/slate`, `~/.agents/skills/slate`),
so the skill always matches the CLI version, and the VML skills (`vml`, `vml-edit`,
`vml-components`) from the editing tools beside it. After updating the CLI, refresh them with:

```sh
slate skill install
```

## Auth

Start device auth:

```sh
slate auth login
```

Run this command yourself too, unless `slate auth status --json` says the user is already signed in. If it opens a browser approval page, tell the user to approve that page, then keep polling/checking status from the terminal.

Then check:

```sh
slate auth status --json
```

`baseUrl` there is the server this CLI talks to. It should be `https://useslate.app`.

Use `--base-url` only when the user is intentionally targeting a non-production Slate server, and then under its own profile, so production stays signed in:

```sh
slate auth login --profile local --base-url http://localhost:3000
slate --profile local projects list --json
```

Each profile remembers the server it signed in to. Commands without `--profile` use the `default` profile.

A command that names a project (`--project-id`) runs in that project's channel. Other commands use the channel saved with `slate channels use <channel-id>`. An account with several channels has to say which: until one is saved, `slate projects list` and the like need `--channel <channel-id>` (`slate channels list --json` names them).

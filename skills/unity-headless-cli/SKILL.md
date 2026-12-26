---
name: unity-headless-cli
description: Use when the user wants to "set up headless Unity", "drive Unity from the terminal", "add the unity CLI to this project", or run Unity in CI. Sets up the current Unity project to be driven headless from the terminal (no GUI, no MCP server), then uses that workflow. On invocation it adds com.unity.pipeline, writes docs/unity-cli-ref.md, and points CLAUDE.md at it, so this and future Claude sessions can create GameObjects, add components, edit assets, run tests, and evaluate live C# over SSH.
---

# Unity Headless CLI: setup and use

This skill has two jobs. First, **bootstrap** the current project so it can be driven headless. Second, **drive** it with `unity command <group> <name>`. A round trip takes about 40 ms, with no recompile and no domain reload.

Verified on 2026-12-26 with Unity CLI 1.4.0. The package was `com.unity.pipeline` 1.2.0 on Unity 6000.7.1f1, and 1.1.0 on Unity 6000.3.10f1. If your version disagrees with this text, trust `unity <command> --help` and `unity command <group>`.

The package ships Unity's own `unity-pipeline` skill for the daily loop: edit, compile, test, Play Mode, simulated input. Read it for those tasks. This skill covers what is around that loop: headless setup, the package version for each editor, waits, CI and the traps.

If CLAUDE.md points at `docs/unity-cli-ref.md` and the package is present, skip the bootstrap and go to "Drive it". One exception: if that file mentions `eval_file` or package 0.9.0, it is out of date. Then do steps 3 to 5 again.

## Bootstrap (run once per project)

Do these steps in order. Ask before you install software or edit files. You can repeat each step safely.

### 1. Resolve the project root

Use the root of the git repo (`git rev-parse --show-toplevel`), or the directory that the user names. Confirm the path with the user. Call it `<root>`. Then read the editor version in `<root>/ProjectSettings/ProjectVersion.txt`. Step 3 needs it.

### 2. Ensure the Unity CLI is installed

```bash
unity --version    # this skill needs 1.4.0 or newer
```

If the CLI is missing or older, tell the user and ask to proceed. The CLI is machine level, so never install it silently. If the user declines, stop and report what is missing. On yes, run one of these:

```bash
curl -fsSL https://unity.com/install.sh | UNITY_CLI_SKIP_SETUP=1 bash   # macOS, Linux
brew install --cask unity-cli                                           # Homebrew
winget install Unity.CLI                                                # Windows
unity self-update                                                       # update a script or winget install
```

Keep `UNITY_CLI_SKIP_SETUP=1`. Without it, the script also installs Unity's skills into every AI agent on the machine.

The script installs to `~/.unity/bin` on macOS and to `~/.local/bin` on Linux. Make sure that this folder is on `PATH` in non-login shells (SSH, CI). If `unity --version` shows an old version after an update, run `which -a unity`. A script copy and a Homebrew copy can exist together, and the old one can come first.

### 3. Add the pipeline package to the project

Select the package version from the editor version:

| Unity version | `com.unity.pipeline` |
|---|---|
| 6000.3.11f1 and newer | latest (1.2.0) |
| 6000.3.0f1 to 6000.3.10f1 | **1.1.0**. Version 1.2.0 does not compile there, and the editor exits at start |
| 6000.5.0 to 6000.5.2 | none. The CLI refuses, so update the editor to 6000.5.3f1 or newer first |
| 6000.0 to 6000.2 | latest. Unity supports it, but this skill did not test it |

```bash
unity pipeline install --project-path <root>                    # latest
unity pipeline install --version 1.1.0 --project-path <root>    # a fixed version
```

CAUTION: Do not run `unity pipeline upgrade` on 6000.3.0f1 to 6000.3.10f1. It installs 1.2.0 with exit code 0 and no warning, and the project does not compile until you go back to 1.1.0.

- The command also writes the `unity-pipeline` skill into the project, for example `.claude/skills/unity-pipeline`. Tell the user. To prevent it, add `--no-skill`.
- From 1.2.0 on, the package does not bring in `com.unity.test-framework`. The test commands need it. If the manifest does not have it, add it after step 6 (see "Packages" below).
- Version 1.2.0 does not migrate settings from 0.x. If the project is on 0.x, install 1.1.0 and open the project once. If the table permits 1.2.0, install it after that.

### 4. Write the reference doc

Copy the bundled reference into the project so it lives with the code:

```bash
mkdir -p <root>/docs
cp "${CLAUDE_PLUGIN_ROOT}/references/unity-cli-ref.md" <root>/docs/unity-cli-ref.md
```

(`${CLAUDE_PLUGIN_ROOT}` is the installed plugin's directory. If it is not set, use this skill's own folder as the source.) If `docs/unity-cli-ref.md` already exists, ask before you overwrite it. The copy names its versions near the top.

### 5. Wire up CLAUDE.md

- If `<root>/CLAUDE.md` does not exist, create it with the section below.
- If it has no "Headless Unity CLI" section, append the section.
- If the section names a 0.x package version, replace it with the section below.

```markdown
## Headless Unity CLI

This project can be driven headless from the terminal (no GUI, no MCP server) via the
Unity CLI + the `com.unity.pipeline` package. Every command has a group:
`unity command <group> <name> --project-path <p>`, for example
`unity command script eval "<C#>" --project-path <p>`. Full reference, install, waits,
exit codes, custom commands, and traps: [docs/unity-cli-ref.md](docs/unity-cli-ref.md).
```

### 6. Start the headless editor

```bash
unity open <root> --batchmode --until-ready --args "-logFile <absolute-path>/editor.log"
```

This command starts the editor with no window, waits until the editor is ready, and leaves it running. Stop it with `unity close <root>`.

`unity open` needs the Unity sign-in. If it stops with `OPEN_LAUNCH_TIMEOUT`, read "A command hangs" below. You can start the editor directly in the meantime:

```bash
# macOS path. NO -quit, the editor must stay alive to accept commands
/Applications/Unity/Hub/Editor/<version>/Unity.app/Contents/MacOS/Unity \
  -batchmode -projectPath <root> -logFile <absolute-path>/editor.log &
unity status --project-path <root> --until-ready
```

- If the command exits 6 with "exited before it was ready", run `grep 'error CS' editor.log`. A compile error stops a batchmode editor at start.
- If the CLI does not know the editor version, add `--editor-path <path to Unity.app>`. `unity close` does not see such an editor: it exits 0 with `not_open`. Stop it with `unity command editor quit`.
- Do not add `-nographics` if you need the `capture` commands.

### 7. Report

Print a short summary: the package version, the files that changed (manifest, lock file, `docs/unity-cli-ref.md`, CLAUDE.md, `.claude/skills/unity-pipeline`), and whether the headless editor runs.

## Drive it

Set these once per shell:

```bash
export UNITY_PROJECT_PATH=<root>   # replaces --project-path on every call
export UNITY_NO_PAGER=1            # long output opens `less` and blocks an agent
export UNITY_NON_INTERACTIVE=1
```

Always name the project, or run from inside its folder. Without it, the CLI scans all processes. The scan takes a second or more, and it can find a different editor.

```bash
# discover: do not guess names or flags
unity command                                      # the groups
unity command gameobject                           # the commands of one group, with flags
unity command gameobject create --help             # one command
unity command --query prefab --limit 5             # search

# work
unity command gameobject create --name Spawner
unity command component add --target Spawner --type Rigidbody
unity command asset find --name GameConfig         # or --type <TypeName> / --label <label>
unity command script eval "return Application.unityVersion;"
unity command script eval --file AgentScripts/snippet.cs
unity command script recompile --wait
unity command test run --filter MyFixture
```

Keep C# files for `eval` outside `Assets/`, so that a write does not start an import. The code is a script: `using` lines, local functions and `await` are legal.

### Wait for work to end

Many commands answer before their work ends. Select the correct wait:

| Work | How to wait |
|---|---|
| Recompile, async test run, player build | add `--wait` |
| Bake | `unity wait operation --status-command "lighting bake_status"` |
| Package add or remove | `unity wait operation --status-command "package status"`, then `unity wait ready` |
| Long `eval` or EditMode run | `--detach`, then `unity job wait <jobId>` |
| Domain reload | `unity wait ready` |

CAUTION: Do not write `--wait true`. The CLI reads `--wait`, and the word `true` goes to the next free parameter. For `package add` this parameter is `dry-run`: the command exits 0 and installs nothing. The `unity-pipeline` skill of package 1.2.0 shows this form, so do not copy it from there.

`--wait` and `--detach` do not wait for a bake. The command ends with `"status":"baking"` while the bake runs.

### Packages

```bash
unity command package add --name com.unity.test-framework --confirm true
unity wait operation --status-command "package status"
unity wait ready
```

### Exit codes

Use the exit code in scripts. With `--json`, stdout holds only the result of the command, with no `success` field. The error text goes to stderr.

| Code | Meaning |
|---|---|
| `0` | Success |
| `2` | Wrong arguments, or no test matches the filter. Nothing ran |
| `6` | The command ran and failed: compile error, exception, failed test, failed build |
| `8` | `unity test` only: tests failed |
| `12` | No editor answers for this project |
| `13` | No command with this name |
| `14` | Timeout. The command can still run, so look at the result before you repeat it |
| `17`, `18` | The editor is busy, or a dialog blocks it |

### Many projects

The same terminal drives many editors at the same time:

```bash
for P in game-alpha puzzle-proto runner-3d; do
  unity command gameobject create --name Spawner --project-path "$P"
done
```

### Custom commands

If you write the same `eval` three times, make it a command. Tag a static method in an Editor assembly with `[CliGroupCommand(group, description)]`. No registration is necessary. Return `ExitCode`: a method that returns `int` always exits 0, and the number is only printed. A tested example is in the reference.

## Without a running editor (CI)

```bash
unity test <root> --mode EditMode --report-format junit
unity build <root> --target StandaloneOSX --output Builds/Game.app
unity run <root> --command "mytool validate_content" -- --strict true
unity ci init --project-path <root> --dry-run      # prints a complete GitHub Actions workflow
```

- If an editor has the project open, `unity test` refuses with exit 6. `unity build` uses the open editor and switches its build target.
- CAUTION: Make sure that a `--filter` matches. `unity test` with a filter that matches nothing exits 0, so CI passes with zero tests.
- `unity build` needs at least one scene in the build list: `unity command scene add_to_build --path Assets/Scenes/Main.unity`.
- In CI, sign in with a service account (`UNITY_SERVICE_ACCOUNT_ID`, `UNITY_SERVICE_ACCOUNT_SECRET`). The editor license is separate. The `unity ci init` output explains both.

For a fast loop, use the open editor. On a real project, the EditMode tests took 7 seconds through `unity command test run` and 42 seconds as a separate batch run.

## Traps

- **A command hangs.** On a headless Mac, macOS shows a keychain window that nobody sees, and the CLI waits for it. These commands hang: `unity auth status`, `unity license status`, `unity cloud status`, `unity preflight`, `unity projects create`, `unity test`. `unity open` stops with `OPEN_LAUNCH_TIMEOUT`. Run `unity doctor --json`, which does not hang. If `data.auth.sessionState` is `unreadable`, this is the cause. Ask the user to open the desktop of that Mac (Screen Sharing), run `unity auth status`, and allow the access. `unity command` does not need the sign-in and continues to work.
- **`test run` refuses.** It does not start while a scene has unsaved changes. Add `--save` to save them. A new batchmode editor starts with an untitled scene, and `--save` cannot save that one. Before you change objects, open a saved scene: `unity command scene open --path Assets/Scenes/Main.unity`. To drop the changes, add `--discard` to `scene open`.
- **Old names.** `script eval_file` is now `script eval --file`, `capture screenshot` is now `capture game_view`, and `--enable` is now `--enabled`. The flat names (`create_gameobject`) are gone.
- **`eval` runs arbitrary C#.** The server answers only on `127.0.0.1` with a bearer token. Treat `eval` with the same care as project code.

Full detail lives in `docs/unity-cli-ref.md` after bootstrap, or in `references/unity-cli-ref.md` in this skill.

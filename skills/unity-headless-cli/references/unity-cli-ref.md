# Unity headless CLI reference

Drive a running Unity Editor from the terminal, also over SSH. No window and no MCP server. `unity command` reaches everything that your project code can reach. A round trip takes about 40 ms.

**Written for:** Unity CLI 1.4.0 and `com.unity.pipeline` 1.2.0 (1.1.0 on Unity 6000.3.0f1 to 6000.3.10f1). Tested on 2026-12-26.

**Your versions:** run `unity --version`, and read `com.unity.pipeline` in `Packages/packages-lock.json`. If yours are newer and disagree with this file, trust the live help: `unity <command> --help`, `unity command <group>` and `unity command <group> <name> --help`.

## The stack

| Layer | What it does |
|---|---|
| Unity CLI | One `unity` binary. It manages editors, projects, builds and tests, and it talks to the pipeline |
| `com.unity.pipeline` | A package in the project. It opens a local API inside the editor, on `127.0.0.1` only, with a bearer token |
| `unity command <group> <name>` | Runs one command in the editor. `script eval` runs live C# |

## Install

```bash
curl -fsSL https://unity.com/install.sh | UNITY_CLI_SKIP_SETUP=1 bash   # macOS, Linux
brew install --cask unity-cli                                           # Homebrew
winget install Unity.CLI                                                # Windows
unity --version
```

Without `UNITY_CLI_SKIP_SETUP=1`, the script also installs Unity's skills into every AI agent on the machine.

Update with `unity self-update` (script or winget install) or `brew upgrade unity-cli`. The script installs to `~/.unity/bin` on macOS and `~/.local/bin` on Linux. Non-login shells (SSH commands, CI steps) do not read `.zshrc`, so export that folder on `PATH` there. If an old version answers, run `which -a unity`: two copies can exist together.

Shell setup for agents and CI:

```bash
export UNITY_PROJECT_PATH=<project>   # replaces --project-path on every call
export UNITY_NO_PAGER=1               # long output opens `less` and blocks
export UNITY_NON_INTERACTIVE=1
export UNITY_NO_UPDATE_CHECK=1 UNITY_NO_CRASH_REPORT=1
export UNITY_NO_AGENT_HINTS=1         # no tips for agents on stderr
```

## Package version for each editor

| Unity version | `com.unity.pipeline` |
|---|---|
| 6000.3.11f1 and newer | latest (1.2.0) |
| 6000.3.0f1 to 6000.3.10f1 | 1.1.0 |
| 6000.5.0 to 6000.5.2 | none. Update the editor to 6000.5.3f1 or newer |
| 6000.0 to 6000.2 | latest. Unity supports it, but it is not tested here |

```bash
unity pipeline install                    # latest
unity pipeline install --version 1.1.0    # a fixed version
unity pipeline list-versions
```

Version 1.2.0 uses `PanelSettings.renderMode`, which became public in 6000.3.11f1. On older 6000.3 editors it fails with `error CS1061`, and a batchmode editor exits at start. `unity pipeline install` and `unity pipeline upgrade` do not warn about this: they install 1.2.0 with exit code 0.

- `unity pipeline install` also writes Unity's `unity-pipeline` skill into the project. To prevent it, add `--no-skill`.
- Version 1.2.0 does not bring in `com.unity.test-framework`. Add it if you run tests.
- Version 1.2.0 does not migrate settings from 0.x. Install 1.1.0, open the project once, and then install 1.2.0.

## Start and stop the editor

```bash
unity open <project> --batchmode --until-ready --args "-logFile <absolute-path>/editor.log"
unity status --project-path <project>
unity close <project>              # refuses if scenes have unsaved changes
unity close <project> --save       # or --discard
```

For an editor outside the install folders that the CLI knows, add `--editor-path <path to Unity.app>` to `unity open`. `unity close` does not see such an editor: it exits 0 with `"reason": "not_open"`. Stop it with `unity command editor quit` (`--save` or `--discard`), or register it once with `unity editors add <path>`.

`unity open` needs the Unity sign-in. This direct start does not:

```bash
# macOS path. NO -quit, the editor must stay alive to accept commands
/Applications/Unity/Hub/Editor/<version>/Unity.app/Contents/MacOS/Unity \
  -batchmode -projectPath <project> -logFile <absolute-path>/editor.log &
unity status --project-path <project> --until-ready
```

The first start of a cold `Library` can take minutes. On a machine with no display, always use batchmode, because the editor with a window hangs at start. Do not add `-nographics` if you need the `capture` commands: they fail with "No GPU available".

## Drive it

```bash
# discover
unity command                                      # the groups
unity command gameobject                           # one group, with flags
unity command gameobject create --help             # one command
unity command --query prefab --limit 5             # search

# scene, objects, assets
unity command scene open --path Assets/Scenes/Main.unity
unity command gameobject create --name Spawner
unity command component add --target Spawner --type Rigidbody
unity command gameobject delete --target Spawner
unity command asset find --name GameConfig         # or --type <TypeName> / --label <label>
unity command editor save_all

# C# in the editor
unity command script eval "return Application.unityVersion;"
unity command script eval --file AgentScripts/snippet.cs
unity command script run --file AgentScripts/Grid.cs --entry Grid.Build --args '[4, 3]'

# compile, test, look
unity command script recompile --wait
unity command test run --filter MyFixture
unity command console get --level error --json
unity command capture game_view --output-path Screenshots/check.png

# Play Mode
unity command editor.playmode start --wait
unity command editor.playmode stop --wait
```

Always name the project with `--project-path` or `UNITY_PROJECT_PATH`, or run from inside its folder. Without it, the CLI scans all processes. The scan takes a second or more, and it can find a different editor.

- **`script eval`** compiles the code as a script. `using` lines, local functions, types and `await` are legal. For a missing `using`, the error names it, or `--auto-import` adds it. `--dry-run` only compiles. The default timeout is 30 seconds (`--timeout`).
- **`script run`** calls one static method of a normal C# file, with arguments.
- Keep both kinds of file outside `Assets/`. A write there does not start an import or a domain reload.
- **Destructive commands** need `--confirm true`. `--dry-run true` shows the plan first.
- **Flags** are kebab-case (`--output-path`). An on/off switch is `--enabled`, for example `editor set_auto_tick --enabled true`.
- **Auto tick** is for an editor with a window that is not in focus. A batchmode editor ran Play Mode without it.

### Several commands in one call

```bash
unity command job batch --operations '[
  {"command":"gameobject create","params":{"name":"Ball"}},
  {"command":"component add","params":{"target":"$0.instanceId","type":"Rigidbody"}}]'
```

`$0` is the result of the first operation.

### Many projects, one terminal

```bash
for P in game-alpha puzzle-proto runner-3d; do
  unity command gameobject create --name Spawner --project-path "$P"
done
```

## Wait for work to end

Many commands answer before their work ends.

| Work | How to wait |
|---|---|
| Recompile, async test run, player build | add `--wait` (default limit 600 s, `--timeout <seconds>`) |
| Bake | `unity wait operation --status-command "lighting bake_status"` |
| Package add or remove | `unity wait operation --status-command "package status"`, then `unity wait ready` |
| Long `eval` or EditMode run | `--detach`, then `unity job wait <jobId>` |
| Domain reload | `unity wait ready` |

```bash
unity command package add --name com.unity.test-framework --confirm true
unity wait operation --status-command "package status"
unity wait ready

unity command test run --mode all --async-tests true --wait     # Play Mode tests must be async
unity command build run --confirm true --output-path Builds/Game.app --wait

unity command test run --detach --json                          # the jobId is in data.jobId
unity job status <jobId>
unity job wait <jobId>
unity job cancel <jobId>
```

CAUTION: Do not write `--wait true`. The CLI reads `--wait`, and the word `true` goes to the next free parameter. For `package add` this parameter is `dry-run`: the command exits 0 and installs nothing. The `unity-pipeline` skill of package 1.2.0 shows this form.

- `--wait` on `package add` returns when the editor is ready. The download can still run at that time.
- `--wait` and `--detach` do not wait for a bake. The command ends with `"status":"baking"` while the bake runs.
- A job lives in the memory of the editor. A domain reload removes it.

## Output and exit codes

`--format human|json|tsv|ndjson|github` works on every command, and `--json` is the short form. Output to a pipe is TSV by default. Errors go to stderr.

For `unity command`, `--json` prints only the result, with no `success` field. The error text goes to stderr, so use the exit code. A failed command can still print a result, for example the list of failed tests. Commands of the CLI itself, for example `unity status --json`, print an envelope with `success`, `data` and `errors`.

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | General error |
| `2` | Wrong arguments, or no test matches the filter. Nothing ran |
| `3` | The sign-in failed |
| `6` | The command ran and failed: compile error, exception, failed test, failed build |
| `7` | A Unity service does not answer. A retry is safe |
| `8` | `unity test` only: tests failed |
| `11` | Not found: project, release, module or editor |
| `12` | No editor answers for this project |
| `13` | No command with this name, or the command found nothing |
| `14` | Timeout. The command can still run, so look at the result before you repeat it |
| `17` | The editor is busy: import, compile or reload |
| `18` | A dialog blocks the editor |
| `130`, `143` | Ctrl+C, SIGTERM |

## Custom commands: any static method becomes a command

No registration is necessary. Put the class in an `Editor` folder, then run `unity command script recompile --wait`:

```csharp
using UnityEngine;
using Unity.Pipeline.Commands;   // assembly: Unity.Pipeline.Attributes

static class MyPipelineCommands
{
    const string Group = "mytool";

    [CliGroupCommand(Group, "Validate all content definitions", Effect = CommandEffect.ReadOnly)]
    internal static ExitCode ValidateContent(
        CommandContext cmd,
        [CliArg("strict", "Fail on warnings")] bool strict = false)
    {
        var warnings = 2;   // run your own checks here
        cmd.Result.Write(new { warnings });
        if (strict && warnings > 0)
        {
            cmd.Log.Error($"{warnings} content warnings. Fix them, or run without --strict.");
            return ExitCode.Failed;   // exit code 6, so the CI step fails
        }
        return ExitCode.Success;
    }

    [CliGroupCommand(Group, "Create a marker GameObject", Effect = CommandEffect.Additive)]
    internal static ExitCode SpawnMarker(
        CommandContext cmd,
        [CliArg("name", "Name of the new GameObject")] string name = "Marker")
    {
        var go = new GameObject(name);
        cmd.Result.Write(new { name = go.name });
        return ExitCode.Success;
    }
}
```

```bash
unity command mytool validate_content --strict true
unity command mytool spawn_marker --name Waypoint
```

- The command name comes from the method name: `ValidateContent` becomes `validate_content`. If you rename the method, you rename the command.
- **Return `ExitCode`.** A method that returns `int` or `string` still works, but the value is only printed. It always exits 0, so a CI step cannot fail on it.
- If the code lives in an assembly definition, reference `Unity.Pipeline.Attributes`. Scripts outside an assembly definition need no reference.
- `MainThreadRequired` is true by default. Set it to false only for pure C# with no engine calls.
- Do not name a parameter `format`, `json`, `fields`, `verbose`, `omit-nulls`, `log-level` or `log-format`. The pipeline reads these names first.
- `[CliCommand(group, name, description)]` also works.
- For a command that waits or works over many frames, return `Task<ExitCode>` and use `await Task.Yield()`.

## Without a running editor (CI)

```bash
unity test <project> --mode EditMode --report-format junit --output results.xml
unity build <project> --target StandaloneOSX --output Builds/Game.app
unity run <project> --command "mytool validate_content" -- --strict true
unity ci init --project-path <project> --dry-run    # prints a complete GitHub Actions workflow
```

- `unity test` refuses if an editor has the project open. `unity build` uses the open editor and switches its build target.
- CAUTION: Make sure that a `--filter` matches. `unity test` with a filter that matches nothing exits 0. Through the open editor, `test run` exits 2 for the same filter.
- Do a retry only on exit 6 or 7. Exit 8 means that the tests failed.
- `unity build` needs a scene in the build list: `unity command scene add_to_build --path Assets/Scenes/Main.unity`. For a Unity 6 build profile, use `--profile <name>`.
- In CI, sign in with a service account: `UNITY_SERVICE_ACCOUNT_ID` and `UNITY_SERVICE_ACCOUNT_SECRET`. The editor license is separate. The output of `unity ci init` explains both.
- For a fast loop, use the open editor. On a real project, the EditMode tests took 7 seconds through `test run` and 42 seconds as a separate batch run.

## Built-in commands

Package 1.2.0 has 204 commands in 38 groups on Unity 6000.7.1f1. `unity command <group>` shows the flags. Commands stay stable until the next major version of the package.

| Group | Commands |
|---|---|
| asset | copy, create, create_folder, delete, find, get_import_settings, import, move, read_text, refresh, rename, set_import_settings, write_text |
| scene | add_to_build, create, get_hierarchy, list_open, open, remove_from_build, save, set_active |
| gameobject | create, create_many, delete, find, get_selection, rename, set_active, set_layer, set_parent, set_selection, set_tag, set_transform |
| component | add, get_fields, get_properties, remove, set_field, set_properties |
| prefab | apply_overrides, create, create_variant, instantiate, revert_overrides, save_contents, unpack |
| material | get_properties, get_shader_properties, list_shaders, set_properties |
| script | attach, create, eval, recompile, recompile_status, run |
| script.methodreload | cleanup, generate_link_xml, reload, reload_editor, reload_player, status |
| animation.animator | add_layer, add_parameter, add_state, add_transition, create_controller, get_controller |
| animation.clip | create, get, remove_curve, set_curve |
| animation.timeline | add_clip, add_track, create, get |
| lighting | bake, bake_status, cancel_bake, clear_bake, get_settings, set_settings |
| navmesh | bake, bake_status, bake_surfaces, cancel_bake, clear_bake, get_settings, set_settings |
| occlusion | bake, bake_status, cancel_bake, clear_bake |
| capture | editor_element, editor_window, game_view, runtime_element, scene_view |
| build | activate_profile, create_profile, export_status, get_settings, list_platforms, list_profiles, run, set_profile, set_settings, status |
| build.target | list, switch, switch_status |
| test | cancel, list, run, status |
| package | add, list, remove, resolve, search, status |
| editor | focus, get_bug_report_args, invoke_menu, quit, save_all, save_project, search, set_auto_tick, skill_info, status |
| editor.playmode | list_instances, pause, set_run_in_background, start, stop |
| console | clear, get, status, write |
| job | batch, wait, wait_cancel, wait_status |
| diagnostics | audit_status, command_log, get_performance, memory_snapshot, memory_snapshot_status, profiler_close, profiler_connect, profiler_counters, profiler_frame, profiler_markers, profiler_record, profiler_record_status, profiler_record_stop, profiler_sample, profiler_session, profiler_summary, profiler_targets, recent_analytics, record_analytics, run_audit |
| settings.audio, settings.graphics, settings.input, settings.multiplayer_roles, settings.physics, settings.player, settings.quality, settings.runtime_pipeline, settings.tags_layers, settings.time | get, set |
| multiplayer.role | get_active, get_build, get_component, get_game_object, list_component_types, set_active, set_build, set_component, set_component_type, set_game_object |
| authoring | get_root, set_root |
| pipeline | list_commands, progress |
| runtime (development Player) | quit, set_target_frame_rate, set_time_scale, simulate_key, simulate_pointer, status |

Some commands appear only with a package or a newer editor: `terrain` (Unity 7), `multiplayer.role` (6000.6), and the Play Mode scenarios (`com.unity.multiplayer.playmode`).

`runtime simulate_key` and `simulate_pointer` need `com.unity.inputsystem`. Code that reads the old `UnityEngine.Input` cannot be tested this way.

### Names that changed

| Old | Now |
|---|---|
| `script eval_file <file>` | `script eval --file <file>` |
| `capture screenshot` | `capture game_view` or `capture scene_view` |
| `--enable true` | `--enabled true` |
| `--async_tests` | `--async-tests true` |
| `unity pipeline list` | `unity pipeline editors` |
| `unity pipeline install --package-version` | `unity pipeline install --version` |
| `create_gameobject`, `run_tests` and other flat names | `gameobject create`, `test run` |

A name without its group (`unity command eval`) still runs if it is unique. It prints a warning, and the next major version removes it. Always write the group.

## Traps

- **A command hangs with no output.** On a headless Mac, macOS shows a keychain window that nobody sees, and the CLI waits for it. These commands hang: `unity auth status`, `unity license status`, `unity cloud status`, `unity preflight`, `unity projects create`, `unity test`. `unity open` stops with `OPEN_LAUNCH_TIMEOUT` (exit 10).
  1. Run `unity doctor --json`. It does not hang. If `data.auth.sessionState` is `unreadable`, this is the cause.
  2. Open the desktop of that Mac, for example with Screen Sharing.
  3. Run `unity auth status`, and allow the access in the keychain window.

  `unity command`, `unity status`, `unity wait` and `unity job` do not need the sign-in. In scripts, put a time limit on the others: `perl -e 'alarm 60; exec @ARGV' unity auth status`.
- **The editor exits at start.** A compile error stops a batchmode editor. Run `grep 'error CS' editor.log`. If the errors are in `com.unity.pipeline`, the package version does not fit the editor.
- **`test run` refuses.** It does not start while a scene has unsaved changes. Add `--save` to save them. A new batchmode editor starts with an untitled scene, and `--save` cannot save that one. Before you change objects, open a saved scene. To drop the changes, run `unity command scene open --path <scene> --discard`.
- **`localhost` gives 400.** For direct HTTP calls, use `127.0.0.1`. The port and the token are in `Library/Pipeline/.unity-pipeline-port`.
- **`eval` runs arbitrary C#.** The token controls who can call the server, not what a command does. Treat `eval` with the same care as project code, and never enable the runtime server in a release build.

## Docs

- Unity CLI: https://docs.unity.com/en-us/unity-cli (add `.md` to a page address for plain Markdown)
- Output formats and exit codes: https://docs.unity.com/en-us/unity-cli/reference/output-formats
- Release notes: https://docs.unity.com/en-us/unity-cli/release-notes
- Pipeline package: https://docs.unity3d.com/Packages/com.unity.pipeline@latest
- The same package pages, for your version: `Library/PackageCache/com.unity.pipeline@*/Documentation~/`

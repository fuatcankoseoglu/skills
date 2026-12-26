# Verification record

Newest section first. Older sections keep the command names of their
date; from 0.9.0-exp.1 on, every command is `<group> <name>`.

## CLI 1.4.0, package 1.2.0 and 1.1.0 (RE-RUN 2026-12-26)

Sources: the Unity CLI docs as published on 2026-12-26, the CLI release
notes 1.0.0 to 1.4.0, and the changelog, `Documentation~` and `unity-pipeline`
skill inside the 1.2.0 package. Where the docs and the editor disagreed, the
editor decided.

Rig, on one macOS arm64 machine that is used over SSH:

- **B (main):** Unity 6000.7.1f1, com.unity.pipeline 1.2.0
- **A:** Unity 6000.3.10f1, com.unity.pipeline 1.1.0
- Unity CLI 1.4.0 (Homebrew cask), scratch projects, batchmode editors

All `unity command`, `unity wait` and `unity status` lines in the `bash` blocks of
SKILL.md and unity-cli-ref.md were extracted and run on rig B. Lines that need
a different state (a saved scene, a real path) were repeated in that state. The
C# example was extracted from the reference, compiled and run on both rigs.

### Package version for each editor

- [x] 1.2.0 on 6000.3.10f1: `RuntimeHitTest.cs(104,26): error CS1061:
      'PanelSettings' does not contain a definition for 'renderMode'`. The
      batchmode editor exits. `unity status --until-ready` exits 6 in 13 s
- [x] 1.1.0 on 6000.3.10f1: compiles, editor ready in 15 s
- [x] The boundary comes from the UnityCsReference tags: `renderMode` is
      internal in 6000.3.0f1 to 6000.3.10f1 and public from 6000.3.11f1. It is
      also public in 6000.4.0b11, 6000.5.0a8, 6000.6 and 6000.7
- [x] `unity pipeline install` and `unity pipeline upgrade` put 1.2.0 into the
      6000.3.10f1 project with exit 0 and an empty `warnings` list
- [x] `--version` pins a version. `--package-version` still parses and prints
      "is deprecated. Use --version instead."
- [x] `pipeline install` writes `.claude/skills/unity-pipeline` into the
      project and nothing into the home folder. `--no-skill` prevents it. A
      second run reports `alreadyInstalled: true`
- [x] 1.2.0 without com.unity.test-framework: `test run` and `test list` exit
      6 and name the package
- [x] Source check: `EditorPipelineConfig.cs` has the settings migration from
      0.x in 1.1.0 and does not have it in 1.2.0

### Start, stop, address

- [x] `unity open --batchmode --until-ready`: 6 to 25 s, exit 0, editor stays
      alive. With a compile error it exits 6 after 10 s. `--args "-logFile
      <path>"` and `--editor-path` work
- [x] Direct start of the Unity binary, then `unity status --until-ready`
- [x] `unity close` refuses unsaved scenes (exit 6). `--save` and `--discard`
      work
- [x] `unity close` on an editor from an unregistered folder (`--editor-path`):
      exit 0, `closed: false`, `reason: not_open`, and the editor still runs.
      `unity command editor quit --discard` stopped it in 3 s. `unity editors
      add` as a fix is from the docs, not run
- [x] `-nographics`: `capture game_view` exits 6, "No GPU available"
- [x] Two editors at the same time, addressed with `--project-path`
- [x] No project named: the CLI warns that it scanned all processes
- [x] `unity status`, `unity editors running` and `unity pipeline editors` list
      batchmode editors. The old "the lists show zero rows" trap is gone
- [x] Direct HTTP: `127.0.0.1` 200, `localhost` 400, no token 401

### Drive

- [x] 204 commands in 38 groups on rig B. The table in the reference was
      compared with the live catalog: no name missing, no name extra
- [x] Gone since 0.9.0: `script eval_file` and `capture screenshot` (exit 13)
- [x] `--enable` is refused (exit 2, "Did you mean --enabled?")
- [x] Round trip, median of 15 calls: `script eval` 35 to 39 ms,
      `editor status` 22 ms, `gameobject create` 39 ms
- [x] `script eval`: inline, `--file`, `using`, local functions, `await`,
      `--auto-import`, `--dry-run`. Compile error and exception exit 6. A
      timeout exits 14
- [x] `script run --entry --args`, `job batch` with `$0`, `capture game_view`
      with a path, Play Mode start and stop with `--wait`
- [x] `--json` prints the bare result, and the error text goes to stderr. A
      compile error leaves stdout empty. A failed test run still prints its
      records. The docs promise an envelope for errors. `unity command` does
      not write one
- [x] `unity command <group> <name> --help` prints the parameters of that
      command. The `unity-pipeline` skill of package 1.2.0 says that it does not

### Waits

- [x] `lighting bake --detach` + `unity job wait`, and `lighting bake --wait`,
      both return with `"status":"baking"`. The 0.9.0 version of this skill
      showed the first one as the way to wait. It was wrong
- [x] `unity wait operation --status-command "lighting bake_status"` waits and
      prints `"status":"completed"`
- [x] `package add --confirm true --wait` returned while the download of
      Addressables still ran (`package status`: `in_progress`)
- [x] `package add --confirm true --wait true` exits 0 with `"status":
      "dry_run"` and installs nothing. `test run --wait true` reads `true` as
      the filter (exit 2). The `unity-pipeline` skill of package 1.2.0 shows
      this form for `package add`
- [x] `package add`, `unity wait operation --status-command "package status"`,
      `unity wait ready`: the types of the package load after it
- [x] `script recompile --wait` and `test run --async-tests true --wait` also
      work with package 1.1.0
- [x] `--detach`, `unity job status`, `wait` and `cancel`

### Custom commands

- [x] `[CliGroupCommand]` with `CommandContext` and `ExitCode`: `--strict true`
      exits 6
- [x] The example of the 0.9.0 version (`return strict ? 1 : 0; // non-zero
      fails CI`) prints `1` and exits 0. It never failed CI. Replaced
- [x] `[CliCommand(group, name, description)]` and the two-argument form run.
      An async command with `await Task.Yield()` runs. A parameter named
      `format` never gets its value
- [x] In an assembly definition: CS0234 without a reference to
      `Unity.Pipeline.Attributes`, compiles with it

### Closed editor (rig A)

- [x] `unity test`: 9 s, exit 0. A failing test exits 8. A filter that matches
      nothing exits **0**. With the project open it refuses (exit 6)
- [x] `unity run --command "mytool validate_content" -- --strict true`: 11 s,
      exit 6. This was "not verified" since 2026-08-22
- [x] `unity build --target StandaloneOSX`: builds with the editor closed, and
      through the open editor (`viaRunningEditor: true`). An empty build list
      fails with "'' is an incorrect path for a scene file"
- [x] `unity projects create --bare --no-cloud`, `unity ci init --dry-run`
- [x] The same two tests: 0.7 to 1.9 s through the open editor, 9 s with `unity
      test`, 5 s with `Unity -runTests`. The 7 s and 42 s in SKILL.md are from
      a real project of the author, not from this rig

### Commands that hang

The cause of the hang with CLI 1.4.0 is the macOS keychain. The 2026-08-22
record (CLI beta.5 and beta.6) ruled the keychain out and suspected the
licensing client. That can be a different fault, which this rig did not show.

- [x] With CLI 1.4.0, `auth status`, `license status`, `cloud status`,
      `preflight`, `projects create` and `unity test` gave no output until the
      time limit (60 s, 420 s for `projects create`). `unity open` stopped with
      `OPEN_LAUNCH_TIMEOUT` at the "refresh-sign-in" step
- [x] A `SecurityAgent` process started at the same moment. `unity doctor`
      answered in 1.7 s with `sessionState: unreadable` and
      `DOCTOR_CHECK_AUTH_KEYCHAIN_DENIED`
- [x] After the user allowed the keychain access on the screen of the Mac,
      the same commands ran in 1.1 to 2.5 s, and `sessionState` was `fresh`

### Install

- [x] `curl -fsSL https://unity.com/install.sh | UNITY_CLI_SKIP_SETUP=1 bash` in
      an isolated home folder: installs 1.4.0, no agent skills. The script runs
      `unity skill install --all` without the variable (read, not run)
- [x] The Homebrew cask 1.4.0 runs. The hang of the 1.0.0-beta.6 cask is gone

### Not verified (2026-12-26)

- Windows and Linux: install lines and paths are from the docs.
- Unity 6000.0 to 6000.2, and the refusal on 6000.5.0 to 6000.5.2: from the
  release notes.
- Exit codes 3, 7, 17 and 18: from the docs.
- Service account sign-in, floating licenses, `unity test --coverage`, `unity
  build --profile`.
- The runtime server in a development Player.

## Package 0.9.0-exp.1 catch-up (RE-RUN 2026-10-27)

Rig: Unity 6000.3.10f1 batchmode editor (`-batchmode -nographics`,
no `-quit`) on macOS arm64, scratch project created with `-createProject`,
`unity pipeline install --package-version 0.9.0-exp.1`. Unity CLI
1.0.0-beta.8 (`~/.unity/bin/unity`, curl install). The brew cask is
beta.6, the CDN latest-beta.json says beta.14. The CLI upgrade is a
machine change and was NOT done for this record.

Grouped commands, all exit 0 with the expected result:

- [x] `script eval "return 2+2;"` returns 4; `script eval_file <file>`
      returns the file's value
- [x] `gameobject create --name Spawner` creates `/Spawner`.
      NOTE: `--components` no longer exists ("gameobject has no
      parameter --components", exit 2). Removed from the docs. Add
      components with `component add`.
- [x] `component add --target Spawner --type Rigidbody` (and `Light`)
- [x] `asset find --name MyPipelineCommands` returns path, GUID, type
- [x] `gameobject delete --target Spawner`
- [x] `test list`, `test run --mode EditMode` (0 tests, Summary block),
      `test run --mode PlayMode --async_tests` (result "running"),
      `test status` ("completed"), `test cancel` ("cancelled")
- [x] `lighting bake --detach --json` returns a jobId; `unity job wait
      <id> --json` returns `"command": "lighting bake"`
- [x] `script recompile` ("up_to_date"), `script.methodreload status`
      ("Method Reload Status", the new name)
- [x] `editor status` (ready, playMode, runInBackground fields),
      `editor set_auto_tick --enable true`,
      `editor.playmode set_run_in_background --enable true`,
      `editor.playmode start` (status "playing"), `editor.playmode stop`
      NOTE: the switch is `--enable`, not `--enabled` (exit 2 with a
      "Did you mean --enable?" hint).
- [x] `build list_platforms` lists installed platforms with ids
- [x] `capture screenshot` answers (success:false, "No camera found",
      scratch scene has no camera; the command itself resolves)
- [x] `unity command script` lists the group with full names and the
      `script.methodreload` subgroup. `unity command --query gameobject
      --limit 3` filters.
- [x] `--omit-nulls` drops `"output":null` from the eval result.
      `--verbose` and `--timeout 5` are accepted on beta.8 (both are also
      global CLI flags there, so no visible change on a passing call).

Old names:

- [x] `unity command create_gameobject --name Old` exits 6: "Command Not
      Found. No command named 'create_gameobject' is available. It was
      renamed: run 'unity command gameobject create'."
- [x] `unity command eval "return 2+2;"` STILL RUNS (bare name that
      matches exactly one command). Documented as a trap, not a feature:
      always write the group.
- [x] `unity command --obsolete-command-names` on beta.8: flag ignored,
      prints the plain list. The list on beta.8 shows bare names with no
      group column. The server endpoint
      `/api/commands?detail=obsolete_names` returns 170 rows, same as
      `Editor/ObsoleteCommandNames.json` in the package tarball.

Custom commands (file in `Assets/Editor`, no asmdef):

- [x] `[CliCommand("mytool", "validate_content", "...", MainThreadRequired = false)]`
      runs as `unity command mytool validate_content --strict true`
      (returns 1); `[CliCommand("mytool", "spawn_marker", "...")]` as
      `mytool spawn_marker --name Waypoint` (creates the object)
- [x] `[CliCommand("legacy_ping", "...")]` (two arguments) compiles with
      `warning CS0618: ... obsolete: 'Name the command's group:
      [CliCommand(group, name, description)]. With only a name the
      command is registered in the 'global' group.'` and runs as both
      `unity command legacy_ping` and `unity command global legacy_ping`
- [x] The namespace is still `Unity.Pipeline.Commands`; the assembly is
      `Unity.Pipeline.Attributes`. `using Unity.Pipeline.Attributes;`
      fails with CS0234. There is no `[MainThreadRequired]` attribute
      type in 0.9.0: it is a property of `CliCommand`. The old example
      in this skill used the attribute form and was fixed.
- [x] A compile error in `Assets/Editor` made the batchmode editor exit
      during start-up with only `error CS...` lines in the log and no
      pipeline descriptor. Added as a gotcha.

Server:

- [x] `curl http://127.0.0.1:7801/api/status` with the bearer token: 200.
      Same request to `http://localhost:7801`: 400. Same request to
      127.0.0.1 with `Host: evil.test`: 400 "Bad Request (Invalid host)".
- [x] The descriptor `Library/Pipeline/.unity-pipeline-port` carries
      `capabilities` including `commands.obsoleteNames` and an
      `endpoints` list.

Observed, not in the docs:

- `script eval "return nope;"` exits 0 on CLI beta.8 with
  `"success":false,"error":"Compilation Failed"` inside the result. The
  2026-08-22 record saw exit 6 on beta.5. Treat the exit code of eval
  compile errors as CLI-version dependent and parse the JSON.
- `unity pipeline list-versions` listed 0.9.1-exp.1 (2026-10-22) as
  latest on the record date. Its changelog un-deprecates the
  two-argument `[CliCommand]`: a dotted name is read as group plus name.
  The rename table is identical to 0.9.0. Not run.

### Not verified (2026-10-27)

- Unity CLI 1.0.0-beta.14: not installed. `--obsolete-command-names`
  output, and the grouped `unity command` listing, are documented from
  the package docs and the 0.9.0 changelog only.
- `unity run --command`: still hangs on this rig (see 2026-08-22). Not
  re-run.
- Play Mode runtime server listed in the Editor descriptor: not checked,
  not claimed in the docs.
- The Addressables snippets were not re-run on 0.9.0; see that skill's
  record.


## beta.5 catch-up (RE-RUN 2026-08-22, flat command names of 0.5.0)

Rig: Unity CLI 1.0.0-beta.5, same editor version. Two editors: a real
project on com.unity.pipeline 0.4.0-exp.1, and a scratch project on
0.5.0-exp.1 launched with `Unity -batchmode -projectPath <p> -logFile <l>`.

- [x] `UNITY_PROJECT_PATH=<p> unity command eval "return Application.unityVersion;"`
      works with no `--project-path` flag
- [x] `unity command eval "return nope;"` exits 6 (compile error)
- [x] `unity command eval ...` with no editor running exits 6
- [x] `unity --format bogus editors list` exits 2 (usage error)
- [x] `--json`, `--no-pager`, `UNITY_NO_PAGER` are in `--help` of every command
- [x] `unity command --query gameobject --limit 3` filters the list on
      0.5.0. On 0.4.0 the same call fails: "does not support the listing
      flags. Update the package with unity pipeline install."
- [x] `unity command eval --code "..." --detach --json` returns a jobId
      on 0.5.0. On 0.4.0: "does not support detached jobs."
- [x] `unity job status <id>` shows running, `unity job wait <id> --json`
      blocks and returns the command result (42). `unity job cancel`
      exists in `--help`, not run.
- [x] `unity pipeline list-versions` lists 0.5.0-exp.1 as latest;
      `unity pipeline upgrade --project-path` exists
- [x] `unity editors running` and `unity pipeline list` both returned
      ZERO rows with two batchmode editors answering commands. The
      "trust unity command, not the list" gotcha now covers both.
- [x] `brew info --cask unity-cli` resolves (showed 1.0.0-beta.6)
- [x] `unity test --help` shows `--report-format nunit|junit`,
      `--junit-output`, `--coverage`, `--coverage-output`
- [x] `unity build --help` shows `--profile` and marks
      `--execute-method` optional
- [x] `unity run --help` shows `--command <name>` with args after `--`

### Not verified (2026-08-22)

- `unity run <project> --command eval -- --code "..."`: hung for 6 min
  with no editor process spawned. `unity doctor`, `unity auth status`,
  `unity license status`, `unity cloud status`, `unity projects create`
  hang the same way on this rig: no output, no CLI log line after
  startup, no socket, no child process, with `--non-interactive` and
  under a pty. Keychain reads succeed without a prompt, so this is NOT
  the stale-keychain case. Same on CLI 1.0.0-beta.6. A stack sample
  shows the .NET licensing SDK blocked on a unix socket. The only
  licensing endpoint on the machine was a 4 day old orphaned
  `Unity.Licensing.Client` owned by the running editors. Prime suspect,
  not yet confirmed by a restart. `unity run --command` is documented
  from `--help` only.
- `brew install --cask unity-cli` (1.0.0-beta.6): installs, but the
  binary hangs in dyld at its Caskroom path, with or without xattrs. A
  plain copy of the same file runs. Keep the curl install as primary.
- `unity test --coverage`, `unity build --profile`: not run, documented
  from `--help`.

## Drive commands (RE-RUN 2026-07-28)

- [x] `unity --version` → `1.0.0-beta.2`
- [x] `unity command --project-path <p>` lists the built-in tools
      (get_serialized_fields, find_assets, create_gameobject,
      delete_gameobject, set_component_properties, bake commands, ...)
- [x] Custom `[CliCommand]` methods appear in the same list with no
      registration step (5 project-defined tools visible next to the
      built-ins on the test project)
- [x] `create_gameobject --name X --components Light` creates the object
      and returns its GlobalObjectId and hierarchy path
- [x] `add_component --target X --type Rigidbody` adds the component.
      NOTE: parameters are `--target` and `--type`. An earlier version of
      this skill showed `--gameobject` / `--component`, which the server
      rejects with 400 Parameter Validation Failed. Fixed 2026-07-28.
- [x] `find_assets --name <n>` / `--type <TypeName>` / `--label <l>`
      return matches with paths and GUIDs; at least one filter is
      required. NOTE: an earlier version showed `--query "t:Prefab"`;
      there is no `--query` parameter and "Prefab" is not a resolvable
      type filter. Fixed 2026-07-28.
- [x] `delete_gameobject --target X` removes it (used as cleanup; the
      scene was not saved, so the project stayed untouched)
- [x] `unity command eval "return Application.unityVersion;"` returns
      the editor version; round-trips measured 200 to 600 ms all day
      under real load (dozens of eval and eval_file calls)
- [x] `eval_file <file.cs>` compiles multi-statement snippets with local
      functions and full engine API access on the editor main thread
- [x] The `unity pipeline list` quirk is real and verified in a stronger
      form: with TWO batchmode editors running and answering commands,
      the list showed zero reachable rows. Trust `unity command`, not
      the list.

## Bootstrap steps (verified at machine setup, not re-run)

- [x] CLI install via the official install script (this machine runs the
      result; the script itself was not re-executed for this record)
- [x] `unity pipeline install --project-path <p>` added
      `com.unity.pipeline` to the manifest of the projects on this
      machine; idempotence claim comes from the package being present
      and the command documented as a no-op, not from a re-run
- [x] Batchmode launch (`Unity -batchmode -projectpath <p> -logFile ...`
      with NO `-quit`) is the daily workflow on this rig; the
      GUI-hangs-over-SSH gotcha and the keychain-prompt hang were both
      hit for real on this machine before being written down

## Not verified

- `run_tests` was not re-run for this record (it runs the project's
  full test suite; exercised in past sessions, not on the record date).
- The install script and pipeline install were not re-executed (see
  above); re-verify on the next fresh machine.

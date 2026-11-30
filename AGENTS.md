# AGENTS.md

This file contains the full engageLively engineering style guide so coding assistants can read it without opening any other files. The [canonical guide](https://github.com/engageLively/.github/blob/main/CONTRIBUTING.md) remains the source of truth for later revisions and adoption status. This embedded copy reflects [the guide at revision `db8fe1d`](https://github.com/engageLively/.github/tree/db8fe1d1ee9e68d1229d88b1c7ccfc51a4ff3ec3); carrying a copy into another repository does not update it automatically.

Follow any applicable repository or directory instructions. In a code repository, add its exact lint, test, and build commands and any local exceptions near the top of this file. If they are not listed, use that repository's documentation and CI configuration to find them.

## engageLively Engineering Style Guide

> **Draft for discussion.** Nothing here is in force yet. Comments welcome, especially from the people who will be writing to it.

These conventions are built on John Ousterhout's [*Tcl/Tk Engineering Manual*](https://www.tcl-lang.org/doc/engManual.pdf) (1994), which grew out of the Sprite operating system project at Berkeley. Read it. It is 23 pages, and most of what follows is that manual applied to the languages we use today. The Tcl C source code is the best demonstration of the manual in practice: open any file and see how far you get without having seen it before.

### Four rules that apply everywhere

1. **We all do things the same way.** The manual says the exact conventions matter less than everyone following the same ones. Nobody here claims these are the best possible rules; they are the rules we follow.
2. **Don't be weird.** Every language community has its own conventions for naming, layout, where documentation goes, and which tools check it. We follow them. Python code should look like Python, PowerShell like PowerShell. So there is no single set of syntax rules. There is one page of shared principles, plus one page per language that maps those principles onto that language's conventions.
3. **Document the contracts callers rely on.** Public interfaces and operations with meaningful side effects need a summary, results, and side effects in the same PR as the code. A short note is enough for an obvious private helper when it adds useful context. Missing or misleading documentation for a required contract blocks review.
4. **Every branch and PR has a ticket.** The issue describes the problem the change solves, and the PR links it.

This file lives in the organization's `.github` repository, so GitHub shows it on every engageLively repository that doesn't have its own `CONTRIBUTING.md`. A repository can add its own conventions by adding a `CONTRIBUTING.md` that links back here.

### Pages

| Page | Covers |
| --- | --- |
| [Code](#shared-code) | Shared principles: interface documentation, naming, comments, clean code |
| [Testing](#shared-testing) | Shared principles: what tests must do, fault injection, canaries, CI |
| [Python](#python) | PEP 8, Google-style docstrings, ruff, pytest |
| [Bash](#bash) | Google Shell Style Guide, shellcheck, bats |
| [PowerShell](#powershell) | Verb-Noun naming, comment-based help, PSScriptAnalyzer, Pester |
| [Ansible](#ansible) | ansible-lint, argument specs, check mode |
| [JavaScript](#javascript-and-typescript) | Community naming, JSDoc, ESLint |

### Enforcement

A rule that is not enforced is a suggestion. Each language page names the linter that checks what can be checked mechanically, and CI must pass before merge. Whether documentation explains the *why* cannot be linted; that is the reviewer's job.

### Working with coding assistants

Keep a short checklist in the repository's `AGENTS.md` and link to this guide. Include the rules and checks that matter in that repository, such as the lint and test commands. Use CI for mechanical checks and review to judge whether the contracts and tests tell readers what they need to know.

### Applying the guide to existing code

Apply these rules to new code and to the behavior a PR changes. Add or update the contract when the change affects a documented interface or its side effects. Keep existing filenames and command names when callers depend on them. Renaming a published entry point needs its own compatibility plan.

### Open questions

- Do we adopt a dated `CHANGES` log per repository (manual §9.1), with incompatible changes flagged so the next person deploying sees them?

<a id="shared-code"></a>

## Code: shared principles

These principles hold in every language. The language pages say *where* each one goes; this page says *what* and *why*. Section numbers (§) refer to the [Engineering Manual](https://www.tcl-lang.org/doc/engManual.pdf).

### 1. Every interface says what a caller needs to know, and nothing else (§3.2)

Document public interfaces, including operator-facing scripts, roles and playbooks, and any operation with meaningful side effects in three parts:

- **Summary:** what it does and why you would call it. Write a high-level summary, not a description of the implementation. For callbacks and entry points, also say who calls it and when.
- **Results:** what the caller can see right away: the return value or exit status, output, and anything written back through arguments.
- **Side effects:** what it changes that the caller won't see right away but that affects later behavior. For example, files written, services restarted, units enabled, mounts touched, caches updated, messages sent. Write "None." if there are none.

Side effects matter most in our code. Our scripts restart services, move test data and run as root on hosts that people depend on. A reader should never have to read a function's body to find out whether calling it is safe.

A short private helper with an obvious purpose can use a one-line description when it adds context. For documented interfaces, describe what each argument and exposed data field, config key or inventory variable *means*. Its type is not enough. Where a language has types (type hints, typed parameters), the type goes there and the comment carries only the meaning.

### 2. Write the documentation first (§1, §6.5)

Sketch the required interface contracts before writing the implementation. This helps you decide how the pieces fit together and what callers can rely on. Update the contract as the implementation changes, and include both in the same PR.

### 3. If it is hard to document, it is not clean yet (§6.4)

When a function's documentation is hard to write, the function is usually doing too much. A Side effects section that runs to six items is a design problem, not a documentation problem. Clean code is built on a few simple ideas, and documenting those ideas is enough.

### 4. Don't repeat the code (§6.2)

A comment should tell the reader something the code can't. `# Increment i` is noise. `# Probe the hash table to see if the symbol exists` is useful. Avoid reusing the words in the name: "Map a page" says nothing new about `VmMapPage`, while "Make the given physical page addressable in the kernel's virtual address space" does.

### 5. Document each decision in exactly one place (§6.3)

Put the explanation next to the code that implements the decision: the structure's rules beside the structure, and the function's contract in its docstring. Elsewhere, refer back to it rather than repeating it. Copies drift out of sync.

### 6. Document what has wide impact; keep local things local (§6.1)

Public interfaces, data structures, config keys and globals always need documentation. Local variables in a short function usually don't. In a long function, put a comment before each major block to explain the overall flow.

### 7. Document tricky code, especially code that came from a bug (§6.6)

If correct code depends on something a first-time reader won't know, write that thing down. A bug fix almost always qualifies. Examples from our own systems: systemd never reports `Result=failed`. A timer's next trigger is empty while its service is running. A timeout from `mountpoint` does not mean "not mounted".

### 8. Names (§4.1)

Pick names that convey as much as possible, and challenge them as a devil's advocate would. Use the same name for the same thing everywhere. Don't use two names for one thing, or one name for two things (Sprite lost four months to a variable that sometimes meant a physical disk block and sometimes a logical one). Don't use generic names like `s`, `data` or `tmp` when a specific one exists. Capitalization follows the language community's conventions; see the language pages.

### 9. Small, consistent files

Each file holds one related set of functions and opens with a header comment saying what the file is for. If a file grows past what a reader can hold in their head, split it. The manual suggests 500–2000 lines for C; scripts should usually be much shorter.

### 10. Isolate the system-specific parts (§8)

Put platform differences (Windows versus Linux, network storage versus cloud storage, one instrument vendor versus another) behind one interface, with one implementation per platform. Don't scatter `if host == ...` branches through the code. If you find yourself adding many such branches, the structure needs rethinking.

### Reviewing

A reviewer can reject a change for missing or misleading interface documentation without saying anything else. A reviewer should also ask "what does this change besides its return value?" about any function that runs commands, writes files or talks to a service, and check that the Side effects section answers it.

<a id="shared-testing"></a>

## Testing: shared principles

Section numbers (§) refer to the [Engineering Manual](https://www.tcl-lang.org/doc/engManual.pdf). Each language page names its test framework. This page says what the tests must do.

### 1. Tests live in files and run on every change (§7)

If you checked something by hand, turn it into a test. A test typed into a terminal is lost once it has run. Every PR that changes behavior adds or updates tests, and CI runs them all.

### 2. Make tests easy to find (§7.2)

A test file named after its source file is a good default (`sync_timer.py` → `test_sync_timer.py`). Group tests by feature or workflow when that makes the behavior easier to find and understand. Use descriptive names and follow the repository's existing layout.

### 3. Tests must tell correct from incorrect, not just run every line (§7.3)

Test the behavior a caller or operator relies on, including failure paths. Use these cases where they can uncover a bug:

- Exercise branches that change results, side effects, or recovery behavior.
- Try zero, one, and multiple items when those cases can behave differently.
- Test boundary positions in a collection when position matters.
- Every test asserts something specific. A test that only checks "did not crash" is rarely enough.

Coverage is reported on each PR, but there is no minimum percentage. A percentage target rewards tests that run code without checking it. Instead, reviewers look at the lines in the diff that no test covers and ask why.

### 4. Reproduce the bug before fixing it (§7.5)

A bug means the test suite was incomplete. Write a test that fails because of the bug, watch it fail, then fix the code and watch it pass. The ticket describes the bug, and the PR includes the test. Then ask what kind of test would have caught it earlier.

### 5. Protect tricky code (§7.6)

If code is deliberately not the obvious version, write a test that fails when someone "simplifies" it back to the obvious version. The test explains the code to the next reader, and the comment says why.

### 6. Tests are independent (§7.7)

Each test can run alone and be understood alone. Set up once, then run a group of tests against that setup. Don't build a chain where each test changes the setup for the next one.

### 7. Give hard-to-reach code a way in (§7.3)

If a code path can't be reached from outside, add a hook that exists only for testing, the way Tcl's `tclTest.c` adds commands only to the test build. Today this usually means injection. Pass in the command runner, the clock, the filesystem root and the config path rather than reaching for globals. Code designed this way is easier to test and easier to reason about.

### Beyond unit tests

Our code controls real machines, and most of our failures come from the environment: a hung mount, a timer in an unexpected state, a full disk, a corrupt cache. Unit tests alone don't catch those. Use these as well:

#### Fault injection

Put fake versions of external commands (`systemctl`, `mountpoint`, `virsh`, `rclone`) first on `PATH`, and run the real code against sandboxed configs and directories. Test each way the environment can fail, not just the healthy case. Keep the harness in the repository next to the tests, so the next change can reuse it.

#### Comparison against the previous version

When a change claims to preserve behavior (a refactor, a port, a rewrite), run the old and new versions on the same inputs and compare their outputs. Pin the old version so the comparison doesn't drift.

#### Canary host before merge

A change to production monitoring, deployment or data shipping runs on one real host before merge. The steps:

1. Choose a host with no active tests, and tell the owner.
2. Record a baseline from the current version.
3. Deploy the PR's exact commit with the normal deploy tooling.
4. Compare the results, leave it running for a day or so, and post the results on the PR.

The host is now running code that isn't on main. Record that, so the next fleet-wide deploy doesn't silently roll it back, and redeploy the host when the PR merges.

#### CI blocks the merge

A test that can't stop a bad change from merging doesn't protect anything. All tests and linters run in CI, and a failure blocks the merge.

### What tests can't cover

Some things can't be fully faked: lab instruments, VMs under real load, storage-appliance firmware. Fault injection and canary hosts reduce that risk; they don't remove it. When a PR's behavior depends on something its tests can't exercise, the PR description says so.

<a id="python"></a>

## Python

Follow [PEP 8](https://peps.python.org/pep-0008/) and [PEP 257](https://peps.python.org/pep-0257/). Write docstrings in [Google style](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings). The [shared principles](#shared-code) say what to document; this page says where.

### Naming

| Thing | Convention | Example |
| --- | --- | --- |
| Modules, packages | `snake_case` | `sync_timer.py` |
| Functions, methods, variables | `snake_case` | `next_trigger_usec` |
| Classes, exceptions | `CapWords` | `CheckResult`, `ProbeTimeout` |
| Constants | `UPPER_SNAKE_CASE` | `DEFAULT_TIMEOUT_SECONDS` |
| Internal to a module | leading `_` | `_parse_show_output` |

### Module docstring

Every file starts with a docstring that names what the module is for. If the module holds design decisions that several functions share, explain them here once (principle 5).

```python
"""Health check: the sync timer is scheduled and firing.

A timer is healthy when it is enabled and either waiting with a valid next
trigger or running. While its service runs, systemd reports SubState=running
and clears NextElapseUSecRealtime, so a missing next trigger is only a fault
in the waiting state.
"""
```

### Function docstring

The docstring goes in the first line of the body. Types go in the type hints, not in the docstring. `Args:` gives each argument's meaning, and `Returns:` and `Raises:` cover the Results. Side effects go in a `Side Effects:` section, which Google style doesn't define. Configure Sphinx's napoleon to recognize it with `napoleon_custom_sections = ["Side Effects"]`.

```python
def restart_sync_service(runner: CommandRunner, unit: str, *, dry_run: bool = False) -> bool:
    """Restart the sync service so that it picks up a changed configuration.

    Called by the installer after it writes a new sync config. Not for use
    as a recovery action: a failing service should be diagnosed, not bounced.

    Args:
        runner: Runs commands with a time limit; injected so tests can fake it.
        unit: Full systemd unit name, e.g. "data-sync.service".
        dry_run: Report what would happen without restarting anything.

    Returns:
        True if the unit is active after the restart (or would be, under
        dry_run); False if systemd reports it failed to start.

    Raises:
        ProbeTimeout: systemctl did not answer within the runner's limit.

    Side Effects:
        Restarts the unit unless dry_run is set, interrupting any copy in
        progress. The service resumes from its queue on its next run, so no
        data is lost, but a large file may be copied twice.
    """
```

Short private helpers whose purpose is obvious from their name and signature can have a one-line docstring. Public functions, and anything that has side effects, get the full form.

These docstrings are also read by tools: `help()`, Sphinx, IDEs, and MCP servers, which use a function's docstring and type hints as the description a model reads before calling it as a tool. A model deciding whether to call `restart_sync_service` needs the Side Effects section more than any human reader does.

### Comments in code

Comments go on their own line above the code they explain, written as full sentences. Don't put explanations at the ends of lines; keep end-of-line comments for short notes such as units (`timeout = 30  # seconds`).

### Tools

- **ruff** for linting and formatting. Select at least `E`, `F`, `I`, `B`, `UP` and `D`, with `[tool.ruff.lint.pydocstyle] convention = "google"`, so that a missing docstring fails CI.
- **Type hints** on all public functions. Running a type checker (mypy or pyright) is encouraged; pick one per repository.
- **pytest** for tests. Use names such as `test_<module>.py` or a feature name that readers can find, and use fixtures for setup. Use `tmp_path` and `monkeypatch` rather than touching the real filesystem or environment.

<a id="bash"></a>

## Bash

Follow the [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html). The [shared principles](#shared-code) say what to document; this page says where.

If a script grows past a couple of hundred lines, or needs data structures beyond simple arrays, consider writing it in Python.

### Naming

| Thing | Convention | Example |
| --- | --- | --- |
| Script files | `kebab-case.sh` (executables may drop `.sh`) | `install-health-monitor.sh` |
| Functions | `snake_case` | `check_sync_timer` |
| Local variables | `snake_case`, declared with `local` | `local next_trigger` |
| Constants and exported variables | `UPPER_SNAKE_CASE`, `readonly` where possible | `readonly CONFIG_ROOT` |
| Library-internal functions | a package prefix, `::` or `_` | `hm::emit_metric`, `hm_emit_metric` |

Indent with 2 spaces, never tabs. Keep lines under 80 characters, and break long pipelines one stage per line.

### File header

After the shebang and `set -euo pipefail`, every script starts with a comment saying what it does, and a `usage` function if it takes arguments.

```bash
#!/usr/bin/env bash
#
# Installs the Ubuntu health monitor, its systemd timers and its
# logrotate policy. An existing /etc/health-monitor/config.json is kept
# unless --force-config is given.

set -euo pipefail
```

### Function header

Google's function-comment sections (`Globals:`, `Arguments:`, `Outputs:`, `Returns:`) match the manual's Results almost exactly. We add `Side effects:`.

```bash
#######################################
# Report whether a path is a responsive mount point.
# Globals:
#   OPERATION_TIMEOUT_SECONDS
# Arguments:
#   Path that should be a mount point.
# Outputs:
#   Nothing on success; a one-line reason on stderr otherwise.
# Returns:
#   0 if mounted and responsive, 1 if not a mount point, 2 if the
#   mount did not answer within the timeout (usually a stale NFS mount).
# Side effects:
#   None. Probes run under timeout(1), so a hung mount cannot hang the
#   caller.
#######################################
mount_status() {
  ...
}
```

Exit codes are part of the interface. If a function or script uses more than "zero for success", list every code.

### Practices that matter in our scripts

- Quote every expansion: `"$var"`, `"${array[@]}"`.
- Use `[[ ... ]]` and `(( ... ))`, not `[ ... ]` or `expr`.
- Put any command that can hang (anything touching a mount, a network service, or `virsh`) under `timeout`.
- Make side-effecting scripts support `--dry-run`, and test it.
- Never parse `ls`. Use globs, `find -print0`, or `stat`.
- Wherever the system state is tested, it can be faked: call commands by name, not absolute path, so tests can put fakes first on `PATH`.

### Tools

- **shellcheck**: every warning is fixed or disabled at that one spot, with a comment saying why.
- **bats** for tests. Keep tests in a discoverable `tests/` directory. A `.bats` file named after the script or library is a good default. Group workflow tests where readers can find them by behavior. Use fake commands on `PATH` to simulate `systemctl`, `mountpoint` and similar commands.

<a id="powershell"></a>

## PowerShell

Follow the PowerShell community's conventions, as described in the [PowerShell Practice and Style guide](https://poshcode.gitbook.io/powershell-practice-and-style/) and enforced by PSScriptAnalyzer. The [shared principles](#shared-code) say what to document; this page says where.

Scripts that run on Windows machines without PowerShell 7 installed must run under **Windows PowerShell 5.1**. In those scripts, don't use PowerShell 7-only syntax (`??`, `?.`, ternaries, `ForEach-Object -Parallel`).

### Naming

| Thing | Convention | Example |
| --- | --- | --- |
| Functions, cmdlets | `Verb-Noun`, approved verb (`Get-Verb`), singular noun | `Get-ServiceHealth`, `Install-MetricsExporter` |
| Parameters | `PascalCase` | `-ConfigPath`, `-WhatIf` |
| Local variables | `camelCase` | `$nextRun` |
| Script files | `Verb-Noun.ps1` for commands; module files `PascalCase.psm1` | `Move-ExportToQueue.ps1`, `ServiceHealth.psm1` |

The hyphens are there so commands can be discovered: given the approved verbs and a noun, a reader can guess a command's name, and `Get-Command -Noun ServiceHealth` finds all of them. Write aliases only for interactive use, never in scripts.

### Comment-based help

Use comment-based help for operator-facing scripts, public functions, and operations with meaningful side effects. Put it at the top of a script or as the first thing in a function body so `Get-Help` and editors can read it. Use `.SYNOPSIS` for the summary, `.OUTPUTS` for results, and a `Side effects:` paragraph in `.NOTES`. An obvious private helper can use a short comment where it adds context.

```powershell
function Restart-ExportCopyTask {
    <#
    .SYNOPSIS
    Restarts the scheduled task that copies instrument exports to the upload queue.

    .DESCRIPTION
    Called by the installer after it changes the copy task's settings.
    Not a recovery action: diagnose a failing copy rather than bouncing it.

    .PARAMETER TaskName
    Name of the scheduled copy task.

    .OUTPUTS
    System.Boolean. $true if the task is running afterward.

    .NOTES
    Side effects: stops and starts the scheduled task, interrupting any copy
    in progress. Supports -WhatIf and -Confirm.
    #>
    [CmdletBinding(SupportsShouldProcess)]
    param(
        [Parameter(Mandatory)]
        [string] $TaskName
    )
    ...
}
```

Anything with side effects declares `SupportsShouldProcess` and wraps each change in `if ($PSCmdlet.ShouldProcess(...))`. Then `-WhatIf` gives a dry run for free, and the side effects are visible in the code itself.

Indent with 4 spaces. Put the opening brace at the end of the line (One True Brace Style, which is the community default).

### Tools

- **PSScriptAnalyzer** with the default rules, plus `PSUseApprovedVerbs` and `PSProvideCommentHelp`. Each suppression gets a `SuppressMessageAttribute` with a justification.
- **Pester 5** for tests. Use discoverable `*.Tests.ps1` files grouped by script, module, or workflow. Use `Describe` to group related behaviors and `It` for individual cases. Use `Mock` for external commands. Remember that variables set in an `It` block are visible to mocks through dynamic scope; say so in a comment where a test depends on it.
- CI parses every script that must run under Windows PowerShell 5.1 with Windows PowerShell 5.1 itself, not just `pwsh`.

<a id="ansible"></a>

## Ansible

Follow the [Ansible community's good practices](https://docs.ansible.com/ansible/latest/tips_tricks/ansible_tips_tricks.html), as enforced by ansible-lint's default profile. The [shared principles](#shared-code) say what to document; this page says where.

### Naming

| Thing | Convention | Example |
| --- | --- | --- |
| Roles, variables | `snake_case` | `health_monitor`, `deployment_revision` |
| Role variables | prefixed with the role name | `health_monitor_config_dir` |
| Playbooks | `kebab-case.yml` | `deploy-health-monitor.yml` |
| Modules | fully qualified collection names | `ansible.builtin.systemd_service` |
| Task names | a sentence in the imperative, capitalized | `Render the host-health config for this host` |

### Where documentation goes

- **Playbooks:** a header comment saying what the playbook does, which hosts it targets, which variables it requires, and its side effects (what it installs, restarts or removes). It should also say how to preview it and how to roll it back.
- **Roles:** `meta/argument_specs.yml` documents each input variable: its meaning, type, whether it is required, and its default. Ansible validates role inputs against this file automatically, so the documentation can't drift from what is checked. Give each role a short `README.md` covering its purpose and side effects.
- **Tasks:** the `name:` is the summary, and it appears in every run's output, so make it say what the task changes. Add a YAML comment above any task whose reason isn't obvious, especially `command`/`shell` tasks, `ignore_errors`, and `changed_when`/`failed_when` overrides.

### Side effects are explicit

- Prefer modules to `command`/`shell`. When you must shell out, set `changed_when` so reported changes are honest, and add `creates`/`removes` or a guard so the task is idempotent.
- Support `--check --diff` as a safe preview, and document what it can validate. If a mutating task cannot be previewed, skip it with `when: not ansible_check_mode`. Ansible executes a task with `check_mode: false` normally even under `--check`. Reserve that override for deliberate read-only probes and explain why the probe must run.
- Production plays require an explicit confirmation variable (for example `confirm_production_deploy=true`) and a pinned revision, so nothing reaches production by accident or from an unknown commit.

### Tools

- **ansible-lint** in CI. Every entry in `skip_list`, and every inline `# noqa`, carries a comment saying why.
- **Tests:** each role has a test inventory and playbook under `tests/` that runs it against fixtures. The tests cover a second run that reports no changes (idempotence), and check mode. Before merging a production change, run it on a canary host (see [Testing](#shared-testing)).

<a id="javascript-and-typescript"></a>

## JavaScript and TypeScript

Follow the community conventions that ESLint's recommended rules and Prettier enforce. The [shared principles](#shared-code) say what to document; this page says where. Where a project uses TypeScript, types go in the type system and comments carry only meaning.

### Naming

| Thing | Convention | Example |
| --- | --- | --- |
| Variables, functions, methods | `camelCase` | `nextRun`, `fetchReportData` |
| Classes, components, types | `PascalCase` | `ReportSummary`, `HealthPanel` |
| Constants that never change | `UPPER_SNAKE_CASE` | `MAX_RETRIES` |
| Files | follow the framework's convention; otherwise `kebab-case.js` | `report-summary.js` |

### Documentation

Use JSDoc comments placed immediately before each exported function, class and module. The summary is the description. `@param` and `@returns` cover the Results, and `@throws` covers errors. JSDoc has no standard tag for side effects, so write a `Side effects:` paragraph in the description.

```js
/**
 * Upload an instrument export to the server, replacing any earlier upload of the
 * same file.
 *
 * Side effects: overwrites the stored object for this file ID and clears
 * the server's cached summary for its project, so dashboards recompute on the
 * next view.
 *
 * @param {string} fileId - Server identifier of the export, not its filename.
 * @param {Blob} contents - Raw export bytes, as read from disk.
 * @returns {Promise<UploadReceipt>} Resolves when the server has stored the file.
 * @throws {QuotaError} The project's storage quota would be exceeded.
 */
export async function uploadExport(fileId, contents) { ... }
```

Editors and TypeScript read JSDoc, so these comments show up wherever the function is used.

### Tools

- **ESLint** (recommended config plus `eslint-plugin-jsdoc`'s `require-jsdoc` rule for exported functions) and **Prettier** in CI.
- Tests use the framework's standard runner (Vitest, Jest or `node:test`), with tests next to the module or in `tests/`. Group by module or feature, following the repository's layout.

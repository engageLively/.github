# AGENTS.md

This is the shared starting point for coding assistants in engageLively repositories. Read this file and any applicable repository or directory instructions before editing. In a copy of this file, keep the links below and add only the details specific to that repository.

## Before editing

- Read the current [engageLively Engineering Style Guide](https://github.com/engageLively/.github/blob/main/CONTRIBUTING.md), its [code](https://github.com/engageLively/.github/blob/main/style-guide/code.md) and [testing](https://github.com/engageLively/.github/blob/main/style-guide/testing.md) pages, and the linked language pages that apply to the change. Use the central guide for current wording and adoption status; this checklist does not override its draft status. If you cannot access it, say so instead of assuming what changed.
- Tie each branch and pull request to the issue that describes the work. Link the issue in the PR.
- Follow the repository's existing layout, naming, and tooling. Keep the change focused on new code and changed behavior. Preserve filenames and commands that callers depend on unless the change includes a compatibility plan.

## Before requesting review

- Document public interfaces and operations with meaningful side effects in the same PR. Explain what the caller gets back and what changes outside the call. For operations that can fail partway through, explain what remains changed and how to recover or retry safely. For obvious private helpers, a short note is enough when it adds useful context.
- Test observable behavior and meaningful failure and recovery paths. For bug fixes, write a regression test that fails before the fix and passes afterward. Use the testing guide's fault-injection and canary criteria for operational changes.
- Run the repository's applicable lint and test commands and report the results. Call out anything you could not verify. CI handles mechanical checks; reviewers judge whether the contracts and tests explain what matters.

## Repository-specific checks

If this file is copied into a code repository, replace this paragraph with the exact lint, test, and build commands that apply there, plus any required environment, deployment precautions, or approved exceptions. If that section has not been filled in, check the repository's README, contributing instructions, and CI workflows for the commands. Do not guess or claim a check passed if it did not run.

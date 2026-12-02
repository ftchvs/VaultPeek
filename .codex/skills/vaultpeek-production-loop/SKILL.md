---
name: vaultpeek-production-loop
description: Keep VaultPeek moving through multi-hour production-readiness improvement loops. Use when asked to keep improving VaultPeek, make it production ready, or run /goal.
---

# VaultPeek Production Loop

> Formerly `plaidbar-production-loop`. SwiftPM targets, executables, and
> `PLAIDBAR_*` environment variables intentionally keep the PlaidBar name.

Use this skill when Felipe asks to keep improving VaultPeek, make it production
ready, or run the repo-local `/goal` command.

## Goal

VaultPeek should become a local-first macOS menu bar dashboard for Plaid data:
RepoBar/CodexBar for personal finance. Favor a dense, trustworthy, heatmap-first
menu-bar instrument over new feature breadth.

## Rules

- Work locally by default. Use a scoped VaultPeek approval for push, PR
  creation, and merge only when the current task is clearly inside that scope.
- Merge only after local gates pass, GitHub checks are green, review feedback is
  addressed, and a final safety read finds no secrets, real financial data,
  generated artifacts, or local-first boundary violations.
- Do not add hosted backend, telemetry, cloud sync, multi-user support, or
  cloud AI over private transaction data.
- Do not grow past the shipped category budgets into full budgeting
  workflows (envelope budgeting, bill reminders, goal coaching). See
  `GOAL.md` and `PRD.md` non-goals.
- Keep optional AI local-only, off by default, explainable, reversible, and
  non-blocking when no local model runtime is configured.
- Do not overclaim security. If tokens are stored in SQLite, say that plainly.
- Keep changes small, reviewable, and backed by verification evidence.

## Loop

1. Inspect `git status --short --branch`, `GOAL.md`, `README.md`,
   `DESIGN.md`, and the files likely to change.
2. Choose one unfinished task from the current backlog, combining adjacent
   tasks only when the PR remains easy to review.
3. Implement using existing SwiftUI, `AppState`, `ServerClient`, settings,
   status, and `PlaidBarCore` patterns.
4. Run:
   - `git diff --check`
   - `swift build --target PlaidBar --skip-update --disable-keychain`
   - focused Swift tests when logic changed and the local toolchain supports it
   - a secret scan over docs, sources, tests, `commands`, and `.codex`
5. Commit only one coherent slice at a time.
6. When scoped approval applies, push the branch, open or update the PR, request
   review, wait for green checks, address feedback, and merge only after the
   safety gate passes.
7. Report progress with branch, task IDs, changed files, validation, warnings,
   PR/check/merge status, and next slice.

## Picking The Next Slice

When no focus is supplied, read `GOAL.md` ("Current Slash-Goal Direction",
"Design Improvements To Implement", then "Worth Implementing") and pick the
first item that is not already in `Sources/`. Check the code before starting:
do not rebuild shipped work.

Already shipped (as of 2026-12-02), so do not re-implement:

- the GitHub-style heatmap popover header (`MainPopover`),
- All/Cash/Credit/Savings/Debt/Investments/Status filters (`DashboardNavBand`),
- the account/card detail surface (`AccountDetailFlyout`),
- confirmation-gated "Reset Local Data" in Settings (`SettingsView`),
- category budgets and the Budgets workspace.

Use `https://repobar.app` and `https://github.com/steipete/RepoBar` as visual
references when a slice touches the popover layout.

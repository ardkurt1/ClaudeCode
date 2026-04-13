# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository

GitHub: https://github.com/ardkurt1/ClaudeCode  
Every meaningful change should be committed and pushed to `origin/main`.

## Stack

Static web projects — plain HTML, CSS, and JavaScript. No build step, no package manager, no framework. Files open directly in a browser.

## Git workflow

Commit and push frequently throughout work — after every meaningful unit of progress (new feature, bug fix, file added, significant edit). Never leave a session without committing and pushing the current state. This ensures work is never lost and any change can be reverted.

- Use a concise imperative subject line (e.g. `Add score reset button to Tic Tac Toe`)
- Push to `origin/main` immediately after each commit
- Use `gh` CLI (authenticated as `ardkurt1`) for any GitHub operations

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository

Personal GitHub Pages site (`iamicess.github.io`). It contains one file, `portfolio.md`, a Korean retirement-portfolio sheet: ETF allocations for 연금저축 (pension savings) and IRP/DC accounts, asset-class rollups, and stop-loss rules. No source code, build system, package manager, lint, or tests exist.

## Commands

None. Nothing to build, lint, or test. Edit `portfolio.md` directly.

## Structure

`portfolio.md` — three tables (allocation by fund, allocation by asset class, stop-loss rules) plus notation examples. Percentages in each account column (연금저축, IRP/DC) must sum to 100%.

## How to work here

1. Open `portfolio.md`.
2. Edit numbers or Korean text; keep table markdown valid and column sums at 100%.
3. Commit to `main` — GitHub Pages publishes the repo.

Do not look for `src/`, tests, `package.json`, or a README — none exist.

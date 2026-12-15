# push_swap — 12-Day Sprint Tracker (1337 / 42 Common Core)

Live app: https://zgourrag.github.io/push-swap-12day-sprint/ *(update after enabling GitHub Pages)*

## Overview

A single-file web tracker built for 1337 / 42 cadets working on `push_swap` over 12 days. It structures daily theory prerequisites alongside coding tasks so you and a partner do not duplicate work, miss edge cases, or lose track of evaluation benchmarks (`< 700` ops for 100 numbers, `< 5500` ops for 500 numbers).

## What Is Inside

- **English / Moroccan Darija toggle:** Switch task descriptions and notes between English and Darija while keeping C and 42 terms intact.
- **Role & sync view:** Filter tasks by Person A, Person B, or both.
- **Theory + coding checklists:** Daily theory topics to read before coding, paired with concrete implementation milestones.
- **XP, ranks, and benchmark log:** Track move counts for 3, 5, 100, and 500 numbers against 42 thresholds.
- **GitHub sync and JSON backup:** Save progress to `localStorage`, export/import JSON manually, or sync a `progress.json` file to a GitHub repository.

## Running the App

- **Web:** Open the GitHub Pages link once enabled in **Settings -> Pages** (`main` branch, `/ (root)`).
- **Local:** Download `index.html` and open it directly in your browser. No build step or dependencies required.

## Syncing Progress With a Partner via GitHub

1. Create a separate **private** repository for progress data (for example, `push-swap-progress`) so your tracking stays separate from your submission repository.
2. Add your teammate under **Settings -> Collaborators** if needed.
3. Create a **Fine-grained personal access token** on GitHub:
   - Scope it only to your progress repository.
   - Set **Repository permissions -> Contents** to **Read and write**.
4. Open **GitHub Sync** in the tracker, enter the repository owner, repository name, branch (`main`), file path (`progress.json`), and token.
5. Click **Pull from Git** before starting a session and **Push Progress to Git** after updating tasks.

Your token is stored only in browser `localStorage` and is never written into this repository. Clear it if you use a shared cluster machine.

## Files

- `index.html` — Standalone tracker application.
- `README.md` — Usage and GitHub sync guide.

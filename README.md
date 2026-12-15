# push_swap — 12-Day Sprint Tracker (1337 / 42 Common Core)

**Live App:** [https://zgourrag.github.io/push-swap-12day-sprint/ *(replace with your exact GitHub Pages URL from Settings -> Pages)*](http://zakaryae.me/1337-push-swap-tracker/)

## Overview

A standalone, single-file web tracker built for 1337 / 42 cadets working on `push_swap` over 12 days. It structures daily theory prerequisites alongside coding tasks so you and your teammate do not duplicate work, overlook edge cases, or fall behind on evaluation benchmarks (`< 700` ops for 100 numbers, `< 5500` ops for 500 numbers).

## Features

- **English / Moroccan Darija toggle:** Switch task descriptions and notes between English and natural 1337-style Darija while keeping C and 42 terms intact.
- **Role and sync views:** Filter tasks by Person A, Person B, or both.
- **Theory-first checklists:** Daily theory concepts to review before writing code, paired with concrete implementation milestones.
- **XP, ranks, and benchmark tracker:** Log move counts for 3, 5, 100, and 500 random numbers and compare them against 42 evaluation thresholds.
- **Offline storage and GitHub sync:** Saves automatically in browser `localStorage`, supports manual JSON export/import, and can commit a `progress.json` save file directly to a private GitHub repository.

---

## Quick Start

You do not need a domain or paid hosting. Use either option below:

### Option A: Open the Live Link (Recommended)
1. Open the live GitHub Pages link at the top of this page.
2. Select your view (**Person A**, **Person B**, or **Both**) and language (**EN** or **Darija**).
3. Start checking off Day 1—progress saves automatically in your browser.

### Option B: Run Locally Offline
1. Download `index.html` from this repository.
2. Double-click `index.html` to open it in Firefox or Chrome on any cluster workstation. Zero installation or internet connection required.

### Hosting Your Own Copy on GitHub Pages
If you fork this repository and want your own live URL:
1. Make sure `index.html` is at the root of your repository.
2. Go to **Settings -> Pages** in your repository.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Set **Branch** to **`main`** and folder to **`/ (root)`**, then click **Save**.
5. Wait 30–60 seconds and refresh the page to see your live link at the top.

---

## Syncing Progress With a Teammate via GitHub

If you and your partner work on two different machines and want shared progress without a backend server, the tracker uses the GitHub REST API to read and write a JSON file (`progress.json`) inside a repository you control.

### 1. Create a Separate Private Repository
1. Create a **new private repository** on GitHub (for example, `push-swap-progress`).
   - Keep this separate from your official 42 / Vogsphere submission repository so no tracking files end up in your evaluation repo.
2. *(Optional)* To share progress with a partner, open that private repository, go to **Settings -> Collaborators -> Add people**, and invite their GitHub username.

### 2. Generate a Fine-Grained Personal Access Token
Each person using GitHub sync should generate their own token:
1. Click your profile avatar in the top-right corner of GitHub and open **Settings**.
2. Scroll down the left sidebar and click **Developer settings**.
3. Go to **Personal access tokens -> Fine-grained tokens** and click **Generate new token**.
4. Configure the token:
   - **Token name:** `push-swap-tracker`
   - **Expiration:** `30 days`
   - **Resource owner:** Your GitHub account
   - **Repository access:** Choose **Only select repositories** and select your private `push-swap-progress` repository.
5. Expand **Repository permissions**, set **Contents** to **Read and write**, and click **Generate token**.
6. Copy the token immediately (GitHub will not show it again).

### 3. Connect Inside the App
1. Open the tracker and click **GitHub Sync** (or the settings icon).
2. Enter your repository details:
   - **Repository Owner:** Username of the account that owns the private progress repo.
   - **Repository Name:** `push-swap-progress` (or the name you chose).
   - **Branch:** `main`
   - **File Path:** `progress.json` *(no need to create this file manually—the first push creates it automatically)*.
   - **GitHub Token:** Paste your fine-grained token.
3. Click **Push Progress to Git** to save your initial `progress.json` file.

### 4. Daily Sync Workflow
- **Before coding:** Click **Pull from Git** so your browser loads any tasks your teammate completed.
- **After coding:** Click **Push Progress to Git** to commit your updated checklist and benchmark scores.

---

## Security Notes

- Your Personal Access Token is stored only in your browser's `localStorage` and is never written into `index.html` or committed to GitHub.
- If you use a shared cluster workstation, click **Clear Token** inside the GitHub Sync panel before logging out.
- Use **Export / Import JSON** anytime as a local file backup.

## Repository Files

- `index.html` — Complete self-contained tracker application (HTML, CSS, and JavaScript).
- `README.md` — Setup, hosting, and GitHub sync guide.

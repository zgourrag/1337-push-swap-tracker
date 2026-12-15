# 🔄 push_swap — 12-Day Gamified Sprint & Roadmap (1337 / 42 Common Core)

![42 Common Core](https://img.shields.io/badge/42%20Common%20Core-push__swap-00babc?style=for-the-badge)
![Campus](https://img.shields.io/badge/1337-Rabat%20%7C%20Khouribga%20%7C%20Ben%20Guerir%20%7C%20Tetouan-black?style=for-the-badge)
![Bilingual](https://img.shields.io/badge/Language-English%20%7C%20Darija-success?style=for-the-badge)

> **Built for fellow 1337 / 42 cadets** who want a structured, realistic, and motivating way to crush `push_swap` in **12 days**—whether you're grinding solo or splitting the workload with a partner.

🔗 **Live Tracker App:** [Open the Interactive Sprint Dashboard](https://zgourrag.github.io/push-swap-12day-sprint/) *(replace with your GitHub Pages URL once enabled)*

---

## 💡 Why I Built This

Starting `push_swap` right after `get_next_line` and `ft_printf` can feel overwhelming. Between choosing the right sorting algorithm (Turk algorithm, Radix sort, chunking), hitting strict **100-number (< 700 ops)** and **500-number (< 5500 ops)** evaluation benchmarks, handling edge-case parsing without leaks, and keeping everything 100% **Norminette-clean**, it's easy to lose track of time—or duplicate work if you're planning with a peer.

I put together this **gamified, zero-dependency single-page web app** to turn the 12-day grind into a clear day-by-day quest map—complete with **Moroccan Darija** and **English** explanations, daily theory prerequisites before writing a single line of C, and real-time GitHub sync so two teammates can track progress across different cluster workstations.

---

## ✨ Key Features

* **🌍 Bilingual Mode (English & Moroccan Darija):** Switch languages on the fly. All daily tasks, milestones, and explanations are written in clear English and natural 1337-style Darija (keeping technical C/42 terms intact).
* **🤝 Two-Person & Solo Modes:** View tasks split cleanly between **Person A** (e.g., parsing, stack initialization, basic operations, checker/edge cases) and **Person B** (e.g., cost calculation, sorting algorithm, optimization), or toggle **Sync / Both View** to track everything together.
* **📚 Theory-First Daily Checklists:** Every day starts with the **exact theory concepts** to understand before coding (Big-O complexity, doubly linked lists vs. arrays, bitwise logic, Turk cost mechanics, memory cleanup) followed by concrete coding deliverables.
* **🏆 42-Themed Gamification:**
  * Earn **XP** as you complete theory items and coding milestones.
  * Rank up from **Pisciner** → **Stack Apprentice** → **Pointer Wrangler** → **Complexity Slayer** → **100% Benchmark Legend**.
  * Unlock badges for critical 42 milestones (*Norminette Clean*, *Zero Valgrind Leaks*, *< 700 Ops on 100*, *< 5500 Ops on 500*).
* **📊 Evaluation Benchmark Tracker:** Log your current move counts for **3, 5, 100, and 500 random numbers** and immediately see where you stand against 42 evaluation thresholds (80% minimum vs. 100% full score).
* **☁️ Built-in GitHub Sync (No Backend Needed):** Sync your progress JSON directly to a private GitHub repository using a Fine-Grained Personal Access Token, or use **Export / Import JSON** + `localStorage` completely offline.

---

## 🚀 How to Use It

### Option 1: Use the Live Web App (Recommended)
1. Open the **[Live Sprint Dashboard](https://zgourrag.github.io/push-swap-12day-sprint/)**.
2. Pick your view (**Person A**, **Person B**, or **Both**) and preferred language (**EN** or **Darija**).
3. Start checking off Day 1—your progress saves automatically in your browser's `localStorage`.

### Option 2: Run Locally Offline
1. Download `index.html` from this repository.
2. Double-click it to open in Firefox or Chrome on any cluster workstation—zero installation, zero dependencies.

---

## 🔄 How to Sync Progress with a Teammate via GitHub

Want to share live progress between two machines without setting up a database? The app uses the **GitHub Contents REST API** to save a `progress.json` file directly inside a private repo you control.

1. **Create a Separate Private Repo:** Make a small private repository on GitHub (e.g., `push-swap-progress`). *(Keep it separate from your official Vogsphere / evaluation repo so your submission stays clean!)*
2. **Add Your Partner (Optional):** Go to your private repo's **Settings → Collaborators** and invite your teammate.
3. **Generate a Fine-Grained Token:**
   * Go to **GitHub Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
   * Scope it **only** to your private `push-swap-progress` repository.
   * Under **Repository permissions**, set **Contents** to **Read and write**.
4. **Connect in the App:**
   * Click **⚙️ Sync with GitHub** inside the tracker.
   * Enter your **Repo Owner**, **Repo Name**, **Branch** (`main`), **File Path** (`progress.json`), and paste your token.
   * Click **Pull from Git** before starting a coding session, and **Push Progress to Git** when you finish!

> **🔒 Security Note:** Your token is never stored in this codebase—it stays strictly in your own browser's `localStorage`. If you use a shared cluster machine, remember to click **Clear Token** before logging out.

---

## 🛠️ Project Structure

```text
├── index.html   # Complete self-contained HTML/CSS/JS gamified tracker app
└── README.md    # Documentation & setup guide

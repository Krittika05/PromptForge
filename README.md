# ⚡ PromptForge

**Craft better AI prompts — analyze, optimize, and save.**

A single-file web app for writing, grading, optimizing, and storing prompts you send to ChatGPT, Claude, Gemini, or any AI tool. No account, no backend — everything lives in your browser via `localStorage`.

🔗 **Live demo:** [enable GitHub Pages and add the link here]

---

## ✨ Features

- **Real-time analyzer** — Grades every prompt on Readability, Specificity, and Clarity (A–D scale)
- **One-click Optimizer** — Auto-rewrites vague prompts into a proven Role/Task/Context/Format/Constraints structure
- **Prompt library** — Save, tag, categorize, favorite, search, and drag-to-reorder
- **5 built-in templates** — Pre-written skeletons for Coding, Writing, Analysis, Creative, Business
- **Shareable links** — Encode any prompt into a URL anyone can open
- **Import / Export** — Move your library between machines as JSON
- **Tag cloud** — Visualize your most-used topics
- **Dark / Light themes** — Persisted to localStorage
- **Keyboard shortcuts** — `Ctrl+S` to save, `Ctrl+K` to search
- **Onboarding** — Step-by-step intro card on first visit with "Try an example" button
- **Auto-save drafts** — Never lose work
- **Glassmorphism UI** — Animated background, smooth transitions, fully responsive

---

## 🚀 Getting started

### Option 1 — Just open the file
Download `index.html` and double-click it. That's it.

### Option 2 — Run a local server (recommended for development)
```bash
python -m http.server 8765
```
Then visit http://localhost:8765

### Option 3 — Host it on GitHub Pages
1. Go to your repo's **Settings → Pages**
2. Source: `Deploy from a branch` → `main` → `/ (root)`
3. Save. Your app will be live at `https://<username>.github.io/promptforge/`

---

## 🧠 How the analyzer works

The analyzer scores three dimensions:

| Metric | What it checks |
|--------|---------------|
| **Readability** | Length sweet spot (~100–200 words) |
| **Specificity** | Output format defined? Examples included? Constraints set? |
| **Clarity** | Penalized for vague words ("stuff", "things", "general", "good") |

Then it generates prioritized suggestions:
- 🔴 **Critical** — Missing output format
- 🟠 **High** — Missing examples or too short
- 🔵 **Medium** — Missing constraints or vague language
- 🟢 **Good** — Well-structured

---

## ✨ How the Optimizer works

It's a **rule-based rewriter** — no API key, no cost, runs entirely in your browser:

1. **Detects intent** from keywords (`write`, `code`, `analyze`, `review`) → assigns a matching expert role
2. **Replaces vague words** with `[PLACEHOLDERS]` you fill in
3. **Injects missing sections** (Role, Task, Context, Output Format, Constraints, Example, Quality bar)
4. **Adapts to category** — Coding gets code-block formatting, Analysis gets structured headings, etc.
5. **Shows full diff** — Before/After view with score delta and changelog

---

## 🛠 Tech

- **Vanilla JavaScript** — no frameworks
- **localStorage** — all data persistence
- **Google Fonts** — Inter, Manrope, Poppins
- **Single file** — all CSS and JS inline in `index.html`
- **Zero dependencies** beyond fonts

---

## 📝 License

[MIT](LICENSE) — free to use, modify, and distribute.

---

## 🤝 Contributing

PRs welcome. The whole app is one HTML file, so changes are simple to review.

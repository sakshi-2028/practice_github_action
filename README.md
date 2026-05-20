<h1 align="center">⚙️ Practice GitHub Actions</h1>

<p align="center">
  <em>A small React + Vite playground I built to learn <strong>GitHub Actions</strong> — CI/CD basics, workflows, jobs, and steps.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License" />
</p>

<p align="center">
  <img src="https://github.com/sakshi-2028/practice_github_action/actions/workflows/greeting.yml/badge.svg" alt="Greeting workflow" />
  <img src="https://img.shields.io/github/last-commit/sakshi-2028/practice_github_action?style=flat-square" />
  <img src="https://img.shields.io/github/repo-size/sakshi-2028/practice_github_action?style=flat-square" />
</p>

---

## 🚀 About

This is my hands-on lab for **GitHub Actions** — the CI/CD platform built into GitHub. The project itself is a minimal **React + Vite** app (so I have something real to build, test, and deploy), but the focus is the `.github/workflows/` folder where the actions live.

---

## 🔧 What I'm Learning

- ✅ Writing my first workflow file (`.yml`)
- ✅ Triggering workflows on `push`, `pull_request`, manual dispatch
- ✅ Defining `jobs` and `steps`
- ✅ Using `runs-on` to pick the runner OS
- 🔲 Caching `node_modules` for faster builds
- 🔲 Running unit tests (Vitest) automatically on every push
- 🔲 Linting on PRs (ESLint)
- 🔲 Building and deploying the React app
- 🔲 Using secrets and environment variables
- 🔲 Matrix builds across multiple Node versions

---

## 📂 Workflow Files

### `.github/workflows/greeting.yml`

A simple "hello world" workflow that runs on every push.

```yaml
name: Greeting
on: push
jobs:
  greet:
    runs-on: ubuntu-latest
    steps:
      - name: "greet user"
        run: echo "Hello world!"
```

**What it does:**
1. Listens for any `push` to the repo
2. Spins up a fresh Ubuntu runner
3. Prints `Hello world!` in the logs

> Tiny, but it teaches the four core concepts: **trigger → job → runner → step**.

---

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| **Frontend** | React 18, Vite 5 |
| **Testing** | Vitest, @testing-library/react |
| **Linting** | ESLint |
| **CI** | GitHub Actions |

---

## 🚀 Running Locally

```bash
# 1. Clone
git clone https://github.com/sakshi-2028/practice_github_action.git
cd practice_github_action

# 2. Install dependencies
npm install

# 3. Run dev server
npm run dev

# 4. Run tests
npm test

# 5. Build for production
npm run build
```

---

## 🎯 Roadmap

- [x] Hello-world workflow on push
- [ ] Build & test workflow (`npm ci` → `npm test` → `npm run build`)
- [ ] Lint workflow on pull requests
- [ ] Deploy to GitHub Pages
- [ ] Cache `node_modules` via `actions/cache`
- [ ] Notification to Slack / Discord on failures
- [ ] Reusable workflow + composite actions

---

## 📜 License

This project is licensed under the **MIT License** — see [LICENSE](./LICENSE) for details.

---

<p align="center">Built with ❤️ by <a href="https://github.com/sakshi-2028">Sakshi Upadhyay</a></p>

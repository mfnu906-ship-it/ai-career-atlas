# AI Career Atlas

A living field guide to emerging careers in the growing AI industry: what roles like forward deployed engineer, AI engineer, and AI evaluation engineer involve, how titles overlap, and what to look for in real job descriptions.

## Website

**Website:** https://mfnu906-ship-it.github.io/ai-career-atlas/

## IS117 Portfolio Plan

**Portfolio Plan:** https://mfnu906-ship-it.github.io/ai-career-atlas/revisions/plan

The plan documents my target roles, portfolio design decisions, user stories, testing approach, and peer feedback revisions.

## Explore the guide

- [Emerging role map](docs/roles/index.md)
- [Forward deployed engineer](docs/roles/forward-deployed-engineer.md)
- [AI engineer](docs/roles/ai-engineer.md)
- [AI evaluation engineer](docs/roles/evaluation-engineer.md)
- [How to read a job description](docs/research/reading-job-descriptions.md)

## Run locally

Requires Node.js 20 or later.

```sh
npm ci
npm run docs:dev
```

Build or preview the production site with `npm run docs:build` and `npm run docs:preview`.

## Publish

The GitHub Actions workflow in `.github/workflows/deploy.yml` builds the VitePress site and deploys it to GitHub Pages whenever a commit is pushed to `main`. In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**.

## Research approach

This project compares recurring work patterns across changing AI titles. Role descriptions are synthesis, not universal definitions. Examples link to employer descriptions; job postings change or close, so check the original source for current details. The guide is independent career research and is not employment advice.

## IS117 Review 3 — Portfolio Build A/B

Two portfolio layouts are published from the `docs/public/` folder:

- [Build A — Professional layout](https://mfnu906-ship-it.github.io/ai-career-atlas/build-a/)
- [Build B — Modern layout](https://mfnu906-ship-it.github.io/ai-career-atlas/build-b/)

Both layouts include the PUREFORM individual project, the CAMPUS LOOP group project and Member 1 contribution record, profile links, and a résumé placeholder. The résumé PDF must be uploaded and linked before peer testing. The two layouts are drafts for the class comparison; record real classmate test results and the final choice in the Review 3 project record.

**Repository setup:** VitePress source lives in `docs/`; static portfolio pages live in `docs/public/build-a/` and `docs/public/build-b/`. The existing GitHub Actions Pages workflow publishes the site when changes are pushed to `main`. See [GitHub Pages settings](https://github.com/mfnu906-ship-it/ai-career-atlas/settings/pages) and [deployment runs](https://github.com/mfnu906-ship-it/ai-career-atlas/actions).

Portfolio Build A/B pages added on December 2, 2026. Deployment and live-page checks are pending the next successful GitHub Pages workflow run.

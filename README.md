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

I created and published two portfolio layouts on GitHub Pages to compare their design and usability.

### Published Layouts

- [Build A — Professional](https://mfnu906-ship-it.github.io/ai-career-atlas/build-a/)
- [Build B — Modern](https://mfnu906-ship-it.github.io/ai-career-atlas/build-b/)

I selected **Build B — Modern** as my final design because I prefer its modern appearance, organized project sections, and easy-to-find navigation.

### Projects and Portfolio Content

Both layouts include:

- PUREFORM — my individual T-shirt Brand Studio project.
- CAMPUS LOOP — my group backpack business research project, including my individual contribution.
- My résumé PDF.
- My LinkedIn and GitHub profiles.
- Links to my project repositories and portfolio source code.

### Testing and Peer Feedback

I tested both layouts on my phone and checked the résumé and Portfolio Source Code links.

My classmate reviewed both versions, checked the projects and individual contribution, and tested the résumé, professional profiles, and repository links. She also suggested adding a direct Portfolio Source Code link to both layouts. I made this change, and she confirmed that the links worked.

My classmate recommended Build B because it looked more modern, organized, and visually engaging. I agreed with this feedback and selected Build B.

### AI Assistance

I used AI to help with drafting, organizing content, and implementing parts of the portfolio layout. I reviewed the suggestions, checked the website links, tested the pages, and made the final design decision myself.

### Repository and Testing Record

- [Portfolio Repository](https://github.com/mfnu906-ship-it/ai-career-atlas)
- [Review 3 Testing and Peer Feedback — Issue #6](https://github.com/mfnu906-ship-it/ai-career-atlas/issues/6)
- [Portfolio Plan and Build Record](https://mfnu906-ship-it.github.io/ai-career-atlas/revisions/plan)

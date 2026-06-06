# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

A 12-week, 26-lesson curriculum on **classic machine learning** (Scikit-learn-based, no deep learning) published by Microsoft. Lessons use world cultures as a thematic thread. The repo is primarily educational content—Jupyter notebooks and Markdown—rather than a software product.

## Commands

### Quiz App (Vue.js SPA in `quiz-app/`)

```bash
cd quiz-app
npm install
npm run serve    # dev server
npm run build    # production build
npm run lint     # ESLint
```

### Documentation (Docsify)

```bash
# Serve docs locally at localhost:3000
docsify serve .

# Generate PDF of curriculum
npm run convert
```

### Python Notebooks

There is no centralized test runner or requirements file. Individual lessons may list their own dependencies in the lesson README. The devcontainer uses Python 3 with pylint, flake8, mypy, and autopep8 available via `/usr/local/py-utils/bin/`.

## Architecture

### Curriculum Structure

Each numbered section (`1-Introduction/` through `9-Real-World/`) contains numbered lesson subdirectories. The canonical layout per lesson:

```
N-LessonName/
├── README.md              # lesson content, objectives, quiz links
├── notebook.ipynb         # starter notebook for students (often empty/scaffolded)
├── assignment.md
└── solution/
    ├── notebook.ipynb     # completed Python solution
    └── R/
        ├── lesson_N.Rmd
        ├── lesson_N-R.ipynb
        └── lesson_N.html
```

Data files live in a `data/` subdirectory within each section. Time series lessons share utilities under `7-TimeSeries/common/`.

### Quiz App

A Vue.js 2 SPA (`quiz-app/src/`) with Vue Router and vue-i18n. Quiz questions are stored as JSON in `quiz-app/src/assets/translations/` keyed by locale. The app is deployed to Azure Static Web Apps on every push to `main` via `.github/workflows/azure-static-web-apps-gray-sand-07a10f403.yml`. Routing for Azure is configured in `quiz-app/public/routes.json`.

### Translations

Each lesson has a `translations/` subdirectory for localized Markdown files (10+ languages). Translated images live at the repo root in `translated_images/`. **Contributions must use human translation — machine translation is explicitly prohibited per CONTRIBUTING.md.**

### Documentation

Docsify-based docs are in `docs/`. The root `package.json` script converts them to PDF via `docsify-to-pdf`.

## Lesson Conventions

- Lesson folders follow the `N-TopicName` pattern (1-indexed)
- Student notebooks are named `notebook.ipynb`; solutions go in `solution/notebook.ipynb`
- R variants mirror Python lessons in `solution/R/` as `.Rmd` + rendered `.html`
- Pre- and post-lecture quizzes are hosted in the quiz app and linked from lesson READMEs
- Lesson 9 (`3-Web-App`) and Lesson 13 (`4-Classification/4-Applied`) are applied "build a web app" capstones using Flask

## Contributing

Contributors must sign a Microsoft CLA before PRs can be merged. Translation PRs require a templated issue to track progress — do not submit machine-translated content.

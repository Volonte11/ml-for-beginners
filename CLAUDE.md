# CLAUDE.md - AI Assistant Guide for ML-For-Beginners Repository

**Last Updated:** 2026-01-12
**Repository:** microsoft/ML-For-Beginners
**License:** MIT

This document provides comprehensive guidance for AI assistants (like Claude) working with the ML-For-Beginners curriculum repository. It covers codebase structure, development workflows, conventions, and best practices.

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Project Structure](#project-structure)
3. [Development Environment](#development-environment)
4. [Code Conventions](#code-conventions)
5. [Content Organization](#content-organization)
6. [Translation Workflow](#translation-workflow)
7. [Quiz Application](#quiz-application)
8. [Common Tasks](#common-tasks)
9. [Contributing Guidelines](#contributing-guidelines)
10. [Testing and Deployment](#testing-and-deployment)
11. [Important Notes for AI Assistants](#important-notes-for-ai-assistants)

---

## Repository Overview

### Purpose
ML-For-Beginners is a 12-week, 26-lesson curriculum focused on **classic machine learning** using primarily Scikit-learn. Created by Microsoft Cloud Advocates, it teaches ML fundamentals through project-based learning with world cultural themes.

### Key Features
- **26 structured lessons** across 9 major modules
- **Multi-language support:** Python (primary), R, Julia (experimental)
- **14+ human translations** (es, fr, ja, ko, zh, hi, and more)
- **Interactive quiz application** (Vue.js, deployed to Azure)
- **Project-based pedagogy** with real-world datasets
- **Multiple learning formats:** Jupyter notebooks, videos, sketchnotes, quizzes

### Technology Stack
- **Primary Language:** Python 3.10+ with Scikit-learn, Pandas, NumPy
- **Alternative Languages:** R (select lessons), Julia (experimental)
- **Quiz App:** Vue.js 2.6, vue-i18n, vue-router
- **Documentation:** Markdown, Docsify
- **Deployment:** Azure Static Web Apps (quiz app)
- **CI/CD:** GitHub Actions

---

## Project Structure

### Root Directory Layout

```
ml-for-beginners/
├── 1-Introduction/          # Module 1: ML fundamentals (4 lessons)
├── 2-Regression/            # Module 2: Regression models (4 lessons)
├── 3-Web-App/               # Module 3: Flask web app (1 lesson)
├── 4-Classification/        # Module 4: Classification (4 lessons)
├── 5-Clustering/            # Module 5: Clustering (2 lessons)
├── 6-NLP/                   # Module 6: Natural Language Processing (5 lessons)
├── 7-TimeSeries/            # Module 7: Time series forecasting (3 lessons)
├── 8-Reinforcement/         # Module 8: Reinforcement learning (2 lessons)
├── 9-Real-World/            # Module 9: Real-world ML applications (2 lessons)
├── quiz-app/                # Standalone Vue.js quiz application
├── translations/            # Complete curriculum translations (14+ languages)
├── sketchnotes/             # Hand-drawn visual lesson summaries
├── docs/                    # Docsify documentation configuration
├── images/                  # Shared image assets
├── translated_images/       # Localized image versions
├── .devcontainer/           # VS Code dev container config
├── .github/                 # GitHub Actions workflows & templates
├── pdf/                     # PDF export capability
├── README.md                # Main curriculum guide
├── TRANSLATIONS.md          # Translation guidelines
├── CONTRIBUTING.md          # Contribution requirements (CLA)
├── for-teachers.md          # Classroom integration guide
├── package.json             # Root npm config (Docsify PDF)
└── index.html               # Docsify documentation site config
```

### Lesson Directory Structure

Each lesson follows this consistent pattern:

```
[N-Module]/[X-LessonName]/
├── README.md                # Main lesson content (10-15KB)
├── assignment.md            # Practice assignment
├── notebook.ipynb           # Starter Jupyter notebook (often template)
├── images/                  # Lesson-specific images
├── solution/                # Completed solutions
│   ├── notebook.ipynb       # Python solution
│   ├── R/                   # R implementations
│   │   ├── lesson_N.Rmd     # R Markdown source
│   │   ├── lesson_N.ipynb   # R Jupyter notebook
│   │   └── lesson_N.html    # Rendered HTML output
│   └── Julia/               # Julia implementations (select lessons)
└── translations/            # Localized versions
    ├── README.es.md         # Spanish README
    ├── README.ja.md         # Japanese README
    ├── assignment.es.md     # Spanish assignment
    └── ...
```

### Module-Level Organization

Some modules share data and utilities:

- **Shared datasets:** `/home/user/ml-for-beginners/2-Regression/data/US-pumpkins.csv`
- **Common utilities:** `/home/user/ml-for-beginners/7-TimeSeries/common/utils.py`
- **Module README:** Each module has a top-level README explaining the learning path

---

## Development Environment

### Recommended Setup

1. **VS Code with DevContainer** (preferred)
   - Configuration: `.devcontainer/devcontainer.json`
   - Base image: Python 3.10-bullseye
   - Extensions: Pylance, Python, Jupyter
   - Linters: pylint, flake8, mypy, bandit
   - Formatters: autopep8, black, yapf

2. **Local Python Environment**
   - Python 3.10+ recommended
   - Virtual environment strongly recommended
   - Install Jupyter: `pip install jupyter`
   - Install Scikit-learn: `pip install scikit-learn`

3. **Docsify (for documentation)**
   - Install: `npm i docsify-cli -g`
   - Serve locally: `docsify serve` (port 3000)

### Key Dependencies

**Python (lesson-specific):**
- scikit-learn (ML models)
- pandas (data manipulation)
- numpy (numerical operations)
- matplotlib/seaborn (visualization)
- flask (web app module)

**Quiz App:**
- vue@^2.6.11
- vue-i18n@^8.26.7
- vue-router@^3.5.3
- @vue/cli-service@~5.0.8

**Build Tools:**
- docsify-to-pdf@0.0.5 (documentation export)

---

## Code Conventions

### Python Standards

1. **Jupyter Notebooks as Primary Medium**
   - Use `.ipynb` files for all lesson exercises
   - Include markdown cells for documentation
   - Keep code cells focused and executable
   - Empty starter notebooks in lesson directories
   - Complete solutions in `solution/` directories

2. **Scikit-learn Patterns**
   ```python
   from sklearn.model_selection import train_test_split
   from sklearn.linear_model import LinearRegression

   # Standard train/test split
   X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)

   # Model instantiation and training
   model = LinearRegression()
   model.fit(X_train, y_train)
   ```

3. **Data Processing with Pandas**
   ```python
   import pandas as pd

   # Load data
   df = pd.read_csv('data/dataset.csv')

   # Clean and prepare
   df.dropna(inplace=True)
   df['feature'] = df['feature'].apply(lambda x: process(x))
   ```

4. **Naming Conventions**
   - Use lowercase with underscores: `notebook.ipynb`, `assignment.md`
   - Numbered directories: `1-Tools`, `2-Data`, `3-Linear`
   - Solution files mirror lesson structure

### R Conventions

1. **R Markdown Structure**
   - File extension: `.Rmd`
   - YAML header for output configuration
   - R code chunks with documentation
   - Render to HTML for viewing

2. **Naming Pattern**
   - Format: `lesson_[number].Rmd`
   - Example: `lesson_1.Rmd`, `lesson_10.Rmd`

3. **Output Files**
   - Generate both `.ipynb` and `.html` versions
   - Store in `solution/R/` directory

### JavaScript (Quiz App)

1. **Vue.js 2.6 Patterns**
   - Single File Components (.vue)
   - Composition: components in `/components`
   - Views in `/views`
   - Router configuration in `/router/index.js`

2. **Internationalization**
   - Translation files: `src/assets/translations/[lang].json`
   - Use `$t()` for translated strings
   - Locale switcher in App.vue

---

## Content Organization

### Lesson Structure

Every lesson follows this pedagogical pattern:

1. **Sketchnote** - Visual summary at top of README
2. **Pre-lecture quiz** - Link to Azure-hosted quiz
3. **Introduction** - Context and objectives
4. **Learning objectives** - Bulleted list
5. **Installation/Setup** - Tools and configuration
6. **Step-by-step exercises** - Hands-on practice with code
7. **Knowledge checks** - ✅ Think for a minute... callouts
8. **Challenge** - Extended practice
9. **Post-lecture quiz** - Link to quiz
10. **Assignment** - Linked from assignment.md
11. **Supplemental reading** - Additional resources

### Markdown Formatting

```markdown
# Lesson Title

![Sketchnote](../../sketchnotes/ml-topic.png)

> Sketchnote by [Artist Name](https://twitter.com/handle)

## [Pre-lecture quiz](https://gray-sand-07a10f403.1.azurestaticapps.net/quiz/N/)

> ### [This lesson is available in R!](./solution/R/lesson_N.html)

## Introduction

[Content...]

## Learning Objectives

- Objective 1
- Objective 2

## Installation and Configuration

[Setup instructions...]

## Exercise - hands-on practice

[Step-by-step guide...]

✅ Knowledge check: Think for a minute about...

## 🚀 Challenge

[Extended practice...]

## [Post-lecture quiz](https://gray-sand-07a10f403.1.azurestaticapps.net/quiz/N/)

## Review & Self Study

[Additional resources...]

## Assignment

[Assignment](assignment.md)
```

### Video Integration

- YouTube videos embedded as linked images
- Format: `[![Title](https://img.youtube.com/vi/VIDEO_ID/0.jpg)](https://youtu.be/VIDEO_ID "Title")`
- Include "🎥 Click the image above" prompt

### Cross-References

- Use relative paths: `[Related lesson](../2-NextLesson/README.md)`
- Link to solution files: `[Solution](solution/notebook.ipynb)`
- Reference main README: `[Main curriculum](../../README.md)`

---

## Translation Workflow

### Translation Standards

**CRITICAL RULES:**
1. **NO machine translation** - Human translation only
2. **Community verification required** - Translations verified by native speakers
3. **Do NOT translate code** - Only translate README, assignments, and quizzes
4. **Maintain formatting** - Preserve all markdown formatting and structure

### File Naming Convention

Follow ISO 639-1 standard:

```
README.[language].md       # e.g., README.es.md (Spanish)
assignment.[language].md   # e.g., assignment.ja.md (Japanese)
```

Special cases:
- Brazilian Portuguese: `README.pt-br.md`
- Chinese Simplified: `README.zh-cn.md`

### Translation Locations

1. **Root-level translations:** `/translations/[language]/`
   - Complete curriculum copy: `1-Introduction/`, `2-Regression/`, etc.
   - Translated main README: `README.md` (in language directory)

2. **Lesson-level translations:** `[lesson]/translations/`
   - Individual lesson files: `README.[lang].md`, `assignment.[lang].md`

3. **Quiz translations:** `quiz-app/src/assets/translations/`
   - JSON format: `[lang].json`
   - Do NOT localize words 'true' or 'false'

### Adding a New Translation

1. **Translate lesson content**
   ```bash
   # Create translation file
   [lesson]/translations/README.[lang].md
   [lesson]/translations/assignment.[lang].md
   ```

2. **Translate quiz**
   ```bash
   # Add translation file
   quiz-app/src/assets/translations/[lang].json

   # Update index.js
   quiz-app/src/assets/translations/index.js

   # Add locale to dropdown
   quiz-app/src/App.vue
   ```

3. **Update quiz links**
   - Change: `https://gray-sand-07a10f403.1.azurestaticapps.net/quiz/1`
   - To: `https://gray-sand-07a10f403.1.azurestaticapps.net/quiz/1?loc=[lang]`

4. **Create tracking issue**
   - Use template: `.github/ISSUE_TEMPLATE/translations-checklist.md`

---

## Quiz Application

### Architecture

- **Framework:** Vue.js 2.6
- **Router:** vue-router 3.5.3
- **i18n:** vue-i18n 8.26.7
- **Deployment:** Azure Static Web Apps

### Directory Structure

```
quiz-app/
├── public/
│   └── routes.json              # Route configuration
├── src/
│   ├── App.vue                  # Main component with locale switcher
│   ├── main.js                  # Vue initialization
│   ├── router/index.js          # Router configuration
│   ├── components/
│   │   └── Quiz.vue             # Quiz component
│   ├── views/
│   │   ├── Home.vue             # Home page
│   │   └── NotFound.vue         # 404 page
│   └── assets/translations/
│       ├── index.js             # Language imports
│       ├── en.json              # English translations
│       ├── fr.json              # French translations
│       └── [lang].json          # Other languages
└── package.json                 # Dependencies
```

### Quiz Data Format

```json
{
  "id": 1,
  "title": "Introduction to Machine Learning: Pre-Lecture Quiz",
  "quiz": [
    {
      "questionText": "What is machine learning?",
      "answerOptions": [
        {"answerText": "Correct answer", "isCorrect": "true"},
        {"answerText": "Wrong answer 1", "isCorrect": "false"},
        {"answerText": "Wrong answer 2", "isCorrect": "false"}
      ]
    }
  ]
}
```

### Local Development

```bash
cd quiz-app
npm install
npm run serve     # Development server (localhost:8080)
npm run build     # Production build
npm run lint      # Lint and fix
```

### Deployment

- **Automatic deployment** via GitHub Actions
- Workflow: `.github/workflows/azure-static-web-apps-gray-sand-07a10f403.yml`
- Triggers: Push/PR to main branch
- App location: `/quiz-app`
- Output location: `dist`

---

## Common Tasks

### Adding a New Lesson

1. **Create lesson directory**
   ```
   [N-Module]/[X-LessonName]/
   ```

2. **Add required files**
   ```
   README.md          # Main content
   assignment.md      # Assignment
   notebook.ipynb     # Starter notebook
   images/            # Images directory
   solution/          # Solutions directory
   ```

3. **Update module README**
   - Add lesson to module's README
   - Include learning objectives

4. **Update main README**
   - Add to lesson table (/home/user/ml-for-beginners/README.md:98-126)
   - Include lesson number, topic, grouping, objectives, link, author

5. **Create quiz entries**
   - Add pre/post lecture quizzes to quiz-app
   - Update quiz data files

### Updating a Lesson

1. **Read existing content first**
   ```bash
   # Always read before editing
   Read tool: [lesson]/README.md
   ```

2. **Make targeted changes**
   - Use Edit tool for specific updates
   - Preserve existing structure and formatting
   - Don't add unnecessary improvements

3. **Update translations if needed**
   - Mark translations as needing update
   - Create issue for translation community

### Adding Code Examples

1. **Jupyter Notebooks (preferred)**
   ```python
   # Keep cells focused and executable
   # Include markdown cells for explanations
   # Test all code before committing
   ```

2. **Inline code blocks**
   ````markdown
   ```python
   # Well-commented example
   from sklearn.linear_model import LinearRegression
   model = LinearRegression()
   ```
   ````

3. **Solution organization**
   - Place complete solutions in `solution/notebook.ipynb`
   - Include R versions if applicable
   - Test all solutions thoroughly

### Working with Data Files

1. **Large datasets**
   - Store in module-level `data/` directory
   - Use CSV format when possible
   - Document data sources in README

2. **Data loading patterns**
   ```python
   import pandas as pd

   # Relative path from lesson directory
   df = pd.read_csv('../data/dataset.csv')
   ```

3. **Shared utilities**
   - Place in module-level `common/` directory
   - Example: `/home/user/ml-for-beginners/7-TimeSeries/common/utils.py`

### Building Documentation

1. **Serve locally with Docsify**
   ```bash
   docsify serve
   # Access at localhost:3000
   ```

2. **Generate PDF**
   ```bash
   npm run convert
   # Output in pdf/ directory
   ```

3. **Update sidebar**
   - Edit: `docs/_sidebar.md`
   - Maintain hierarchy

---

## Contributing Guidelines

### Microsoft CLA Requirement

**All contributions require a Contributor License Agreement (CLA):**
- First-time contributors: CLA-bot will provide instructions in PR
- Sign at: https://cla.microsoft.com
- One-time process across all Microsoft repos

### Code of Conduct

- Follows: [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/)
- FAQ: https://opensource.microsoft.com/codeofconduct/faq/
- Contact: opencode@microsoft.com

### Pull Request Process

1. **Fork the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/ML-For-Beginners.git
   ```

2. **Create feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make changes**
   - Follow code conventions
   - Test thoroughly
   - Update documentation

4. **Commit with clear messages**
   ```bash
   git commit -m "Add: description of changes"
   git commit -m "Fix: description of bug fix"
   git commit -m "Update: description of update"
   ```

5. **Push and create PR**
   ```bash
   git push origin feature/your-feature-name
   # Create PR on GitHub
   ```

6. **Respond to reviews**
   - Address feedback promptly
   - CLA-bot will verify CLA status

### Issue Templates

- **Bug report:** `.github/ISSUE_TEMPLATE/bug_report.md`
- **Feature request:** `.github/ISSUE_TEMPLATE/feature_request.md`
- **Translation checklist:** `.github/ISSUE_TEMPLATE/translations-checklist.md`

---

## Testing and Deployment

### Local Testing

1. **Jupyter notebooks**
   ```bash
   jupyter notebook
   # Open and run all cells
   # Verify no errors
   ```

2. **Quiz app**
   ```bash
   cd quiz-app
   npm run serve
   # Test all routes and translations
   ```

3. **Docsify site**
   ```bash
   docsify serve
   # Check all links and navigation
   ```

### Automated Workflows

**GitHub Actions (`.github/workflows/`):**

1. **azure-static-web-apps-gray-sand-07a10f403.yml**
   - Deploys quiz-app to Azure
   - Triggers: push/PR to main
   - Auto-deployment on merge

2. **stale.yml**
   - Manages stale issues/PRs
   - 60-day inactivity threshold

3. **lock.yml**
   - Locks resolved threads
   - 30-day threshold

4. **generator-generic-ossf-slsa3-publish.yml**
   - SLSA3 security compliance
   - Automated security scanning

### Manual Deployment

Quiz app manual deployment (if needed):
```bash
cd quiz-app
npm run build
# Upload dist/ to Azure Static Web Apps
```

---

## Important Notes for AI Assistants

### When Working with This Repository

1. **ALWAYS read files before editing**
   - Never propose changes to unread code
   - Understand context and existing patterns

2. **Respect the educational nature**
   - Content is designed for beginners
   - Keep explanations clear and simple
   - Don't add advanced concepts unnecessarily

3. **Maintain consistency**
   - Follow established lesson structure
   - Use existing code patterns
   - Match tone and style of existing content

4. **Test everything**
   - Run all code before committing
   - Verify links and references
   - Check cross-platform compatibility (Python/R)

5. **Translation sensitivity**
   - NEVER use machine translation
   - Only suggest human translations when proficient
   - Preserve cultural context

6. **Avoid over-engineering**
   - Don't add features beyond requirements
   - Keep solutions simple and beginner-friendly
   - Focus on teaching, not production code

7. **Documentation updates**
   - Update this CLAUDE.md when structure changes
   - Keep README tables accurate
   - Document new conventions

### Common Pitfalls to Avoid

1. **Don't break existing translations**
   - Changes to English README may invalidate translations
   - Flag translation updates needed

2. **Don't change quiz IDs**
   - Quiz links throughout curriculum depend on consistent IDs
   - Update all references if quiz structure changes

3. **Don't add dependencies lightly**
   - Keep lesson dependencies minimal
   - Scikit-learn, pandas, numpy are standard
   - Document any new requirements

4. **Don't modify working code unnecessarily**
   - If code works, don't "improve" it
   - Focus on requested changes only

5. **Don't skip the solution directory**
   - Always provide complete working solutions
   - Test solutions independently

### Helpful Context

**Repository Stats (as of 2026-01-12):**
- 26 lessons across 9 modules
- 51+ Jupyter notebooks
- 243 translated README files
- 14+ language translations
- 52 quizzes (3 questions each)
- ~30,000 characters per comprehensive lesson

**Key Contributors:**
- Jen Looper (primary author)
- Stephen Howell, Francesca Lazzeri, Tomomi Imura
- Cassie Breviu, Dmitry Soshnikov, Chris Noring
- Multiple Microsoft Student Ambassadors

**Related Curricula:**
- AI for Beginners: https://aka.ms/ai-beginners
- Data Science for Beginners: https://aka.ms/datascience-beginners
- Generative AI for Beginners: https://aka.ms/genai-beginners

### Quick Reference Commands

```bash
# Clone repository
git clone https://github.com/microsoft/ML-For-Beginners.git

# Serve documentation
docsify serve

# Quiz app development
cd quiz-app && npm run serve

# Generate PDF documentation
npm run convert

# Find all notebooks
find . -name "*.ipynb" -type f

# Search for specific content
grep -r "search term" --include="*.md"

# Check Python version
python --version

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
```

---

## Feedback and Updates

This document should be updated when:
- New modules or lessons are added
- Code conventions change
- Translation workflows evolve
- Build/deployment processes change
- New tools or dependencies are introduced

**Maintainers:** Please keep this file current to ensure AI assistants have accurate guidance.

**Contributors:** If you notice outdated information, please submit a PR or create an issue.

**Last comprehensive review:** 2026-01-12

---

## Additional Resources

- **Main Repository:** https://github.com/microsoft/ML-For-Beginners
- **Quiz App (live):** https://gray-sand-07a10f403.1.azurestaticapps.net/
- **Microsoft Learn Collection:** https://learn.microsoft.com/collections/qrqzamz1nn2wx3
- **Discussion Board:** https://github.com/microsoft/ML-For-Beginners/discussions
- **Issue Tracker:** https://github.com/microsoft/ML-For-Beginners/issues
- **Scikit-learn Documentation:** https://scikit-learn.org/stable/
- **Pandas Documentation:** https://pandas.pydata.org/docs/
- **Vue.js 2 Documentation:** https://v2.vuejs.org/

---

**End of CLAUDE.md**

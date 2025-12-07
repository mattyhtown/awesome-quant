# CLAUDE.md - AI Assistant Guide for Awesome Quant

This document provides guidance for AI assistants working with the Awesome Quant repository.

## Project Overview

**Awesome Quant** is a curated list of libraries, packages, and resources for quantitative finance. It follows the "Awesome List" format and is indexed on [awesome.re](https://awesome.re).

The repository serves as a comprehensive reference guide for quantitative finance practitioners, organizing hundreds of tools across multiple programming languages and finance-specific categories.

## Repository Structure

```
awesome-quant/
├── README.md                 # Main curated list (primary content file)
├── CLAUDE.md                 # This file - AI assistant guide
├── pyproject.toml            # Poetry configuration (Python 3.11+)
├── poetry.lock               # Locked dependencies
├── parse.py                  # GitHub metadata extraction script
├── cranscrape.py             # R CRAN package scraper
├── topic.py                  # GitHub topic search utility
├── cran.csv                  # R CRAN package data
├── legacy.txt                # Deprecated/legacy resource links
├── quants.md                 # Minimal resource file
├── styles.css                # CSS styling for site
├── .gitignore                # Git ignore file
├── .nojekyll                 # Disable GitHub Jekyll processing
├── .github/
│   └── workflows/
│       └── build.yml         # GitHub Actions CI/CD workflow
└── site/                     # Quarto static website source
    ├── _quarto.yml           # Quarto configuration
    ├── index.qmd             # Homepage (mirrors README)
    ├── projects.qmd          # Interactive projects table (R/Quarto)
    ├── CODE_OF_CONDUCT.qmd   # Contributor Covenant 2.0
    ├── about.qmd             # About page
    ├── projects.csv          # Auto-generated project metadata
    └── styles.css            # Site styling
```

## Key Files

| File | Purpose |
|------|---------|
| `README.md` | **Primary content file** - The curated list organized by language and category |
| `parse.py` | Parses README links and queries GitHub API for last commit dates |
| `site/projects.csv` | Auto-generated metadata (name, section, last commit, URL, description) |
| `.github/workflows/build.yml` | Automated daily site building and deployment |

## README.md Structure

The curated list is organized hierarchically:

```
# Awesome Quant                    (H1 - Title)
## Languages                       (H2 - Table of Contents)
## Python                          (H2 - Language Section)
### Numerical Libraries            (H3 - Category)
- [project](url) - Description.   (List item format)
```

### Supported Languages/Sections

- Python (largest section with most subsections)
- R
- Matlab
- Julia
- Java
- JavaScript
- Haskell
- Scala
- Ruby
- Elixir/Erlang
- Golang
- CPP
- CSharp
- Rust
- Frameworks
- Reproducing Works, Training & Books

### Python Subsections

The Python section has the most detailed categorization:
- Numerical Libraries & Data Structures
- Financial Instruments and Pricing
- Indicators
- Trading & Backtesting
- Risk Analysis
- Factor Analysis
- Sentiment Analysis
- Quant Research Environment
- Time Series
- Calendars
- Data Sources
- Excel Integration
- Visualization

## Formatting Conventions

### List Item Format

Always use this exact format for new entries:

```markdown
- [Project Name](URL) - Brief description of the project.
```

**Rules:**
- Project name should match the official name (case-sensitive)
- URL should link to GitHub repo, official docs, or package repository
- Description should be concise (single sentence)
- Description ends with a period
- One entry per line

### Special Markers

- `*ARCHIVED*` - For archived/deprecated projects: `- [project](url) - Description. *ARCHIVED*`
- `[GUI :neckbeard:]` - For projects with graphical interfaces

### Link Preferences

1. GitHub repository (preferred for open-source)
2. Official documentation site
3. PyPI/CRAN/npm package page
4. Official project website

## Development Workflow

### Dependencies

```toml
# pyproject.toml
python = "^3.11"
PyGithub = "^2.2.0"
pandas = "^2.2.0"
mypy = "^1.14.0"
```

### Local Setup

```bash
# Install Poetry
pip install poetry

# Install dependencies
poetry install --no-root

# Run parser (requires GITHUB_ACCESS_TOKEN)
export GITHUB_ACCESS_TOKEN=your_token
poetry run python parse.py
```

### Automated CI/CD Pipeline

The GitHub Actions workflow (`.github/workflows/build.yml`):
1. **Trigger**: Daily at 1 AM UTC or on push to master
2. **Steps**:
   - Install Python and Poetry
   - Run `parse.py` to extract GitHub metadata
   - Setup R 4.2.0 and install packages (knitr, rmarkdown, DT)
   - Render Quarto site
   - Deploy to GitHub Pages

## Adding New Resources

### Checklist for New Entries

1. **Verify the resource**:
   - Is it actively maintained? (check last commit date)
   - Is it relevant to quantitative finance?
   - Does it add value not covered by existing entries?

2. **Find the correct section**:
   - Choose appropriate language section
   - Choose appropriate category within language
   - Maintain alphabetical order if applicable

3. **Format correctly**:
   ```markdown
   - [Project Name](https://github.com/user/repo) - Clear, concise description.
   ```

4. **Quality checks**:
   - URL is valid and accessible
   - Description accurately reflects the project
   - No duplicate entries exist

### Common Mistakes to Avoid

- Adding URLs that redirect or are broken
- Duplicating existing entries
- Adding projects that aren't related to quantitative finance
- Using inconsistent formatting
- Adding personal/toy projects without significant community value

## Code Style

### Python (parse.py)

- Standard Python conventions
- Uses threading for parallel GitHub API requests
- Regex patterns for URL and markdown parsing
- pandas for data output

### Markdown (README.md)

- GitHub-flavored markdown
- Consistent heading hierarchy (# > ## > ###)
- Links use standard markdown format: `[text](url)`
- Lists use dash `-` prefix

## Important Notes for AI Assistants

### Do

- Verify URLs before suggesting additions
- Check for duplicates before adding new entries
- Maintain consistent formatting
- Place entries in the correct language/category section
- Preserve existing structure and organization
- Mark archived projects appropriately

### Don't

- Add entries without proper verification
- Change the overall structure without explicit request
- Remove entries without justification
- Add promotional or low-quality resources
- Break the list item format

### When Editing README.md

1. Read the current structure first
2. Identify the correct section for changes
3. Maintain alphabetical ordering within sections (when applicable)
4. Ensure new entries follow the exact format
5. Verify all links are functional

## Build & Site Information

- **Static Site Generator**: Quarto
- **Hosting**: GitHub Pages
- **Site Output**: `site/docs/`
- **Data Source**: `site/projects.csv` (auto-generated)

## Contact & Governance

- **Code of Conduct**: Contributor Covenant 2.0
- **Enforcement Contact**: awesom3quant@gmail.com
- **Contributions**: Via Pull Request to master branch

## Commit Message Style

Based on repository history, use:
- Direct updates: `Update README.md` or `Update [specific area]`
- New additions: `Add [project/package name]`
- Corrections: `Fix [what was fixed]`
- Keep messages concise and descriptive

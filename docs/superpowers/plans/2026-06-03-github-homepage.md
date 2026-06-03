# GitHub Homepage Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a deployable bilingual Jekyll personal homepage that follows the structure and visual tone of `https://haoranli525.github.io/`, using `yaoyao-liu/minimal-light` as the base and placeholder content/assets that can go live immediately.

**Architecture:** Use GitHub Pages-compatible `remote_theme` configuration and keep the site as a single-page Jekyll homepage. Store structured publication and project content in `_data`, render repeated sections through `_includes`, and add only a thin local stylesheet override plus placeholder static assets.

**Tech Stack:** Jekyll, GitHub Pages remote theme, Markdown, YAML, CSS, static image assets, PDF asset

---

## File Structure

Planned files and responsibilities:

- Create: `_config.yml`
  - Site metadata, theme configuration, links, avatar paths, and GitHub Pages settings.
- Create: `index.md`
  - Homepage section order and bilingual main content.
- Create: `_data/publications.yml`
  - Placeholder publication entries with metadata and links.
- Create: `_data/projects.yml`
  - Placeholder project entries.
- Create: `_includes/publications.md`
  - Publication list renderer using Jekyll loops.
- Create: `_includes/projects.md`
  - Project list renderer using Jekyll loops.
- Create: `_includes/services.md`
  - Service list content in Markdown.
- Create: `assets/css/custom.css`
  - Lightweight local visual overrides only.
- Create: `assets/img/avatar-placeholder.svg`
  - Placeholder avatar image.
- Create: `assets/img/favicon.svg`
  - Placeholder favicon for light mode.
- Create: `assets/img/favicon-dark.svg`
  - Placeholder favicon for dark mode.
- Create: `assets/img/publication-1.svg`
- Create: `assets/img/publication-2.svg`
- Create: `assets/img/publication-3.svg`
- Create: `assets/img/project-1.svg`
- Create: `assets/img/project-2.svg`
  - Placeholder thumbnails for publication and project items.
- Create: `assets/files/curriculum_vitae.pdf`
  - Placeholder CV file.

## Task 1: Create Jekyll Site Skeleton

**Files:**
- Create: `_config.yml`
- Create: `index.md`

- [ ] **Step 1: Write the base Jekyll config**

```yaml
title: "林北北 / Beibei Lin"
position: "AI Researcher & Builder"
affiliation: "Independent Research Portfolio / Placeholder Lab"
email: "hello (at) example.com"
keywords: "academic homepage, jekyll, github pages, bilingual portfolio"
description: "A bilingual placeholder academic-style personal homepage built with Jekyll and Minimal Light."
canonical: "https://example.github.io/"
google_scholar: "https://scholar.google.com/"
cv_link: "assets/files/curriculum_vitae.pdf"
github_link: "https://github.com/example"
linkedin: "https://www.linkedin.com/in/example/"
twitter: "https://twitter.com/example"
avatar: "./assets/img/avatar-placeholder.svg"
favicon: "./assets/img/favicon.svg"
favicon_dark: "./assets/img/favicon-dark.svg"
enable_footnote: true
auto_dark_mode: true
font: "Serif"
remote_theme: yaoyao-liu/minimal-light
plugins:
  - jekyll-remote-theme
include:
  - _includes
exclude:
  - Gemfile
  - Gemfile.lock
  - README.md
```

- [ ] **Step 2: Write the homepage content scaffold**

```markdown
---
layout: homepage
title: Home
---

<link rel="stylesheet" href="{{ '/assets/css/custom.css' | relative_url }}">

## About Me

我是一个用于演示的中英双语主页占位角色，目前以 **AI Researcher & Builder** 的身份进行研究、开发与知识整理。

I am a bilingual placeholder profile for a Jekyll-based GitHub homepage. This page is designed to be directly deployable and easy to replace with real personal information later.

目前的页面内容、图片、链接、论文与项目均为可上线的占位信息，重点是先搭建一套接近学术主页风格、结构清晰、后续易替换的个人站点。

This homepage follows an academic personal website structure, with emphasis on clarity, publications, selected projects, and professional services.

## Research Interests

- **Computer Vision / 计算机视觉:** visual understanding, representation learning, image analysis
- **Generative AI / 生成式人工智能:** controllable generation, creative tooling, content systems
- **Multimodal Learning / 多模态学习:** text-image alignment, retrieval, structured knowledge
- **Human-AI Interaction / 人机交互:** practical interfaces for research and productivity

## News

- **[Jun. 2026]** Launched this bilingual placeholder academic homepage on GitHub Pages.
- **[May. 2026]** Released a reusable homepage structure for publications, projects, and service records.
- **[Apr. 2026]** Finished a design pass inspired by Minimal Light and academic profile pages.
- **[Mar. 2026]** Prepared placeholder assets and content blocks for future personal customization.

{% include_relative _includes/publications.md %}
{% include_relative _includes/projects.md %}
{% include_relative _includes/services.md %}
```

- [ ] **Step 3: Verify the two files exist and contain expected keys**

Run: `Get-Content _config.yml, index.md`

Expected: `_config.yml` contains `remote_theme: yaoyao-liu/minimal-light`, and `index.md` contains `layout: homepage` plus the homepage sections.

- [ ] **Step 4: Commit the skeleton**

```bash
git add _config.yml index.md
git commit -m "feat: add jekyll homepage skeleton"
```

## Task 2: Add Structured Placeholder Data and Reusable Sections

**Files:**
- Create: `_data/publications.yml`
- Create: `_data/projects.yml`
- Create: `_includes/publications.md`
- Create: `_includes/projects.md`
- Create: `_includes/services.md`

- [ ] **Step 1: Write placeholder publication data**

```yaml
- title: "A Placeholder Study on Bilingual Research Homepage Design"
  image: "assets/img/publication-1.svg"
  venue: "ArXiv Preprint"
  year: "2026"
  authors: "Beibei Lin, Example Collaborator, Advisor Name"
  summary: "A placeholder publication entry demonstrating title, authors, venue, and link layout."
  pdf: "https://example.com/paper-1.pdf"
  code: "https://github.com/example/project-1"
  project: "https://example.com/project-1"

- title: "Minimal Academic Layouts for Personal Branding and Research Communication"
  image: "assets/img/publication-2.svg"
  venue: "Demo Conference"
  year: "2025"
  authors: "Beibei Lin, Teammate Name"
  summary: "A second publication placeholder for card/list rendering validation."
  pdf: "https://example.com/paper-2.pdf"
  code: "https://github.com/example/project-2"
  project: "https://example.com/project-2"

- title: "Structured Content Blocks for GitHub Pages Personal Websites"
  image: "assets/img/publication-3.svg"
  venue: "Journal of Web Prototypes"
  year: "2024"
  authors: "Beibei Lin, Contributor Name"
  summary: "A third placeholder entry used to verify list spacing and repeated metadata sections."
  pdf: "https://example.com/paper-3.pdf"
  code: "https://github.com/example/project-3"
  project: "https://example.com/project-3"
```

- [ ] **Step 2: Write placeholder project data**

```yaml
- name: "Academic Homepage Starter"
  image: "assets/img/project-1.svg"
  period: "2026"
  description: "A bilingual starter kit for building a research-style GitHub Pages homepage."
  link: "https://github.com/example/homepage-starter"

- name: "Research Notes Archive"
  image: "assets/img/project-2.svg"
  period: "2025"
  description: "A placeholder project for documenting papers, experiments, and technical writing."
  link: "https://github.com/example/research-notes"
```

- [ ] **Step 3: Write the publication include**

```markdown
## Selected Publications

* Placeholder entries for layout demonstration. Replace with real papers later.

{% for item in site.data.publications %}
<div class="entry">
  <div class="entry-thumb">
    <img src="{{ item.image | relative_url }}" alt="{{ item.title }}">
  </div>
  <div class="entry-body">
    <div class="entry-meta">{{ item.venue }} · {{ item.year }}</div>
    <div class="entry-title">{{ item.title }}</div>
    <div class="entry-authors">{{ item.authors }}</div>
    <div class="entry-summary">{{ item.summary }}</div>
    <div class="entry-links">
      <a href="{{ item.pdf }}">PDF</a>
      <a href="{{ item.code }}">Code</a>
      <a href="{{ item.project }}">Project</a>
    </div>
  </div>
</div>
{% endfor %}
```

- [ ] **Step 4: Write the project include**

```markdown
## Projects

{% for item in site.data.projects %}
<div class="entry">
  <div class="entry-thumb">
    <img src="{{ item.image | relative_url }}" alt="{{ item.name }}">
  </div>
  <div class="entry-body">
    <div class="entry-meta">{{ item.period }}</div>
    <div class="entry-title">{{ item.name }}</div>
    <div class="entry-summary">{{ item.description }}</div>
    <div class="entry-links">
      <a href="{{ item.link }}">Repository</a>
    </div>
  </div>
</div>
{% endfor %}
```

- [ ] **Step 5: Write the services include**

```markdown
## Services

#### Community and Reviewing

- Placeholder Reviewer, CVPR Workshop 2026
- Placeholder Reviewer, ACM MM Workshop 2025
- Placeholder Mentor, Open Source Study Group 2025
- Placeholder Organizer, AI Reading Circle 2024
```

- [ ] **Step 6: Verify include and data references line up**

Run: `Get-Content _data\\publications.yml, _data\\projects.yml, _includes\\publications.md, _includes\\projects.md, _includes\\services.md`

Expected: include files reference `site.data.publications` and `site.data.projects`, and all image paths match planned assets.

- [ ] **Step 7: Commit structured content**

```bash
git add _data _includes
git commit -m "feat: add homepage data and reusable content sections"
```

## Task 3: Add Minimal Local Styling

**Files:**
- Create: `assets/css/custom.css`

- [ ] **Step 1: Write the lightweight local overrides**

```css
.entry {
  display: flex;
  gap: 16px;
  margin: 0 0 24px;
  align-items: flex-start;
}

.entry-thumb {
  width: 132px;
  flex: 0 0 132px;
}

.entry-thumb img {
  width: 100%;
  display: block;
  border: 1px solid #ddd;
  border-radius: 6px;
  background: #fafafa;
}

.entry-body {
  flex: 1 1 auto;
}

.entry-meta {
  font-size: 0.82rem;
  color: #777;
  margin-bottom: 4px;
}

.entry-title {
  font-size: 1.05rem;
  font-weight: 700;
  line-height: 1.35;
  margin-bottom: 6px;
}

.entry-authors,
.entry-summary {
  font-size: 0.95rem;
  line-height: 1.65;
  margin-bottom: 6px;
}

.entry-links a {
  display: inline-block;
  margin-right: 12px;
  font-size: 0.92rem;
}

@media (max-width: 680px) {
  .entry {
    display: block;
  }

  .entry-thumb {
    width: 100%;
    margin-bottom: 10px;
  }
}
```

- [ ] **Step 2: Verify the stylesheet is referenced from `index.md`**

Run: `Select-String -Path index.md -Pattern "custom.css"`

Expected: one match for `<link rel="stylesheet" href="{{ '/assets/css/custom.css' | relative_url }}">`

- [ ] **Step 3: Commit the styling layer**

```bash
git add assets/css/custom.css index.md
git commit -m "style: add lightweight homepage overrides"
```

## Task 4: Add Placeholder Assets

**Files:**
- Create: `assets/img/avatar-placeholder.svg`
- Create: `assets/img/favicon.svg`
- Create: `assets/img/favicon-dark.svg`
- Create: `assets/img/publication-1.svg`
- Create: `assets/img/publication-2.svg`
- Create: `assets/img/publication-3.svg`
- Create: `assets/img/project-1.svg`
- Create: `assets/img/project-2.svg`
- Create: `assets/files/curriculum_vitae.pdf`

- [ ] **Step 1: Create SVG-based placeholder images**

Use simple SVGs with large labels and neutral colors so they render reliably on GitHub Pages. Each file should contain its own label text, for example:

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="480" height="360" viewBox="0 0 480 360">
  <rect width="480" height="360" fill="#f4f1ea"/>
  <rect x="24" y="24" width="432" height="312" rx="18" fill="#ffffff" stroke="#d8d1c4"/>
  <text x="240" y="150" text-anchor="middle" font-family="Georgia, serif" font-size="28" fill="#333333">Publication</text>
  <text x="240" y="195" text-anchor="middle" font-family="Georgia, serif" font-size="18" fill="#777777">Placeholder Cover</text>
</svg>
```

Create similar SVG files for avatar, favicon, dark favicon, and project thumbnails with file-appropriate labels.

- [ ] **Step 2: Create a minimal placeholder CV PDF**

Use a small single-page PDF named `assets/files/curriculum_vitae.pdf` containing a visible placeholder heading such as `Placeholder CV`.

- [ ] **Step 3: Verify all referenced assets exist**

Run: `Get-ChildItem assets\\img, assets\\files`

Expected: all eight SVG files and one PDF are present, and filenames match `_config.yml`, `_data/publications.yml`, and `_data/projects.yml`.

- [ ] **Step 4: Commit placeholder assets**

```bash
git add assets/img assets/files
git commit -m "feat: add placeholder homepage assets"
```

## Task 5: Run Focused Verification

**Files:**
- Verify only

- [ ] **Step 1: Check repository tree**

Run: `Get-ChildItem -Recurse`

Expected: `_config.yml`, `index.md`, `_data`, `_includes`, `assets/css`, `assets/img`, `assets/files`, and `docs/superpowers` exist.

- [ ] **Step 2: Attempt a local Jekyll build if available**

Run: `bundle exec jekyll build`

Expected: successful build into `_site`, or a clear environment error such as missing `bundle`/Ruby gems.

- [ ] **Step 3: If build fails due to missing environment, verify static references manually**

Run: `Select-String -Path _config.yml, index.md, _includes\\*.md, _data\\*.yml -Pattern "avatar-placeholder|publication-|project-|curriculum_vitae|custom.css"`

Expected: all references resolve to existing filenames with no mismatches.

- [ ] **Step 4: Review git diff before handoff**

Run: `git status --short` and `git diff --stat`

Expected: only the planned homepage, asset, and docs files are changed.

- [ ] **Step 5: Final commit**

```bash
git add .
git commit -m "feat: build bilingual github homepage placeholder"
```

## Self-Review

### Spec coverage

- Jekyll + GitHub Pages compatibility: covered by `_config.yml` and `remote_theme`.
- Reference-style academic single-page structure: covered by `index.md` and included sections.
- Publishable bilingual placeholder content: covered by `index.md`, `_data`, and `_includes`.
- Minimal local visual override: covered by `assets/css/custom.css`.
- Placeholder avatar, thumbnails, favicon, CV: covered by `assets/img` and `assets/files`.
- Focused verification: covered by Task 5.

### Placeholder scan

No `TODO`, `TBD`, or unresolved “appropriate handling” language remains in implementation steps. Every created file has an explicit target path and expected contents or format.

### Type consistency

The plan consistently uses:

- `site.data.publications`
- `site.data.projects`
- `assets/img/avatar-placeholder.svg`
- `assets/files/curriculum_vitae.pdf`
- `assets/css/custom.css`

No later step renames these identifiers.

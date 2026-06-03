# GitHub Personal Homepage Design

## Goal

Build a deployable personal GitHub homepage with Jekyll that closely follows the structure and presentation style of `https://haoranli525.github.io/`, while using the `yaoyao-liu/minimal-light` theme as the technical baseline.

This first delivery uses publishable placeholder content in Chinese and English. It should be easy to replace later with real personal information, images, links, and publications.

## Constraints

- Use Jekyll and stay compatible with GitHub Pages.
- Keep implementation close to `minimal-light` instead of rebuilding a custom theme.
- Reproduce the reference site's information architecture and overall academic-homepage feel, not the original person's identity content.
- Make only the smallest local overrides needed for layout fidelity and placeholder completeness.

## Chosen Approach

Use `remote_theme: yaoyao-liu/minimal-light` as the base, then add a small set of local content files, data files, assets, and lightweight style overrides.

This approach is chosen because it preserves GitHub Pages compatibility, keeps the codebase small, and still allows the homepage to resemble the reference site more closely than theme defaults alone.

## Site Structure

The site will be implemented with these parts:

- `_config.yml`: site metadata, theme settings, personal links, avatar, SEO text.
- `index.md`: homepage content and section order.
- `_includes/`: reusable section partials for publications, services, and optional project content.
- `_data/`: structured placeholder data for publications and projects.
- `assets/img/`: avatar, favicon, and placeholder thumbnails.
- `assets/files/`: placeholder CV PDF.
- Local stylesheet override file: limited adjustments for spacing, cards, buttons, and bilingual content readability.

## Content Plan

The homepage will contain these sections in this order:

1. Header
2. About Me
3. Research Interests
4. News
5. Selected Publications
6. Projects
7. Services

### Header

The header will include:

- Placeholder Chinese name and English name
- Placeholder position and affiliation
- Placeholder email
- Social and profile links: GitHub, LinkedIn, Google Scholar, CV
- Placeholder avatar

### About Me

This section will be bilingual and modeled after the reference page's narrative style:

- Current role and affiliation
- Short academic or technical background
- Summary of current focus
- Short note that this is placeholder text ready for replacement

### Research Interests

This section will use short bilingual bullet points and keep an academic tone, for example:

- Computer Vision / 计算机视觉
- Multimodal Learning / 多模态学习
- Generative AI / 生成式人工智能
- Human-AI Interaction / 人机交互

### News

This section will include several placeholder entries formatted like academic homepage updates, with month and year markers.

### Selected Publications

This section will imitate the reference site's main showcase:

- Multiple publication entries
- Thumbnail image per item
- Title
- Author line
- Venue and year
- Links such as PDF, Code, Project

Entries will be placeholder-only and stored in `_data` for easy replacement later.

### Projects

This section is a small addition for a more generally useful personal homepage. It will visually align with the publication section and remain secondary in emphasis.

### Services

This section will list placeholder reviewer, mentor, or community-service items in a concise academic format.

## Visual Design

The visual direction is:

- Keep the `minimal-light` white-background academic style
- Match the reference site's clean typography, narrow reading width, and dense but readable sections
- Use only light CSS overrides for:
  - section spacing
  - bilingual line rhythm
  - publication and project item presentation
  - simple link/button treatment

No large custom layout system, JavaScript interaction, or animation will be introduced.

## Assets

The first delivery will include ready-to-use placeholder assets:

- One placeholder avatar
- Several placeholder publication or project thumbnails
- Favicon pair if needed by the theme
- A placeholder CV PDF

## Verification Plan

Success will be verified by:

1. Confirming the repository contains a valid Jekyll + GitHub Pages structure
2. Confirming all referenced local files exist
3. Running a focused local Jekyll build if the environment supports it
4. If local build is unavailable, documenting that limitation and still ensuring GitHub Pages-compatible file layout

## Out of Scope

These are explicitly not part of this task:

- Writing real personal biography content
- Importing real publications from external profiles
- Building multi-page navigation
- Adding blog functionality
- Creating a fully custom Jekyll theme
- Adding analytics, CMS integration, or advanced interaction

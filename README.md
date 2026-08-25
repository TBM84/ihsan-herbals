# Ihsan Herbals

Brand website for a Moroccan-inspired herbal wellness line. Single-page storefront with product showcase, brand story, and contact. Companion site to Ihsan Elixirs.

## What It Does

A self-contained landing page and brand presence for the herbals line. The page is designed around Moroccan zellige tilework aesthetics with careful attention to WCAG contrast compliance and responsive layout.

Features:
- Product showcase with descriptions and imagery
- Brand story and founder narrative
- Contact section
- Mobile-first responsive design
- WCAG-compliant color palette (measured contrast ratios)

## Included Documentation

This repo includes the brand guidelines and content plan that were developed alongside the site:

- `brand-guidelines.md` / `.pdf` -- Visual identity, color palette, typography, voice and tone
- `content-plan.md` / `.pdf` -- Content strategy, editorial calendar, channel-specific guidance

These documents show the full scope of the brand build, not just the technical implementation.

## Stack

- **Backend**: Python 3, Flask (minimal -- serves one template)
- **Frontend**: Single HTML page with inline CSS, responsive design
- **Design**: Moroccan zellige-inspired palette, WCAG AA contrast

## Setup

```bash
pip install flask
python3 run.py
```

Serves on port 5041 by default.

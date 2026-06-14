# Campus Dining Portal — WCAG 2.1 AA Remediation

**Role:** Accessibility Lead / Frontend Developer  
**Stack:** React · HTML5 · CSS3 · WCAG 2.1 AA · USWDS · ARIA · JIRA  
**Type:** Accessibility Remediation · Compliance · UI Rebuild

---

## Overview

Led a full WCAG 2.1 AA audit and remediation of a campus dining web portal serving hundreds of daily users. Identified and resolved critical accessibility violations that were blocking users with disabilities from accessing meal plans, menus, and dining hours.

## Problem

The existing portal failed multiple WCAG 2.1 AA checkpoints:
- Missing or incorrect ARIA labels on interactive elements
- Insufficient color contrast ratios (below 4.5:1 for normal text)
- Broken keyboard navigation — users could not tab through menus
- Non-descriptive link text ("click here", "read more")
- Images missing meaningful alt text

## What I Did

- Conducted a full manual + automated audit using Lighthouse and axe DevTools
- Rebuilt non-compliant UI components in React using USWDS-aligned accessible design patterns
- Fixed all ARIA label issues, restored keyboard navigation order, rewrote link text
- Validated all color contrast ratios to meet 4.5:1 (normal text) and 3:1 (large text) minimums
- Tested fixes using screen readers (NVDA, VoiceOver) across desktop and mobile
- Managed the remediation backlog in JIRA using user stories
- Delivered a compliance report to the operations team documenting all findings and fixes

## Outcome

- Achieved full WCAG 2.1 AA compliance across all portal pages
- Improved keyboard navigability for all interactive components
- Zero critical accessibility violations in final Lighthouse audit

## Key Principles Applied

- WCAG 2.1 AA (Perceivable, Operable, Understandable, Robust)
- USWDS design system patterns
- ARIA authoring practices
- Mobile-first, device-responsive validation

---

*Part of the digital portfolio of [Sai Deepika Thammireddy](https://saideepika10.github.io/portfolio/) — Webmaster & Frontend Web Developer*

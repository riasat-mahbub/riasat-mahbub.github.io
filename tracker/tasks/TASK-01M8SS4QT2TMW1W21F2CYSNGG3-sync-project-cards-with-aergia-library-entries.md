---
SCHEMA: 4
FORMAT: project-tracker
ID: TASK-01M8SS4QT2TMW1W21F2CYSNGG3
TYPE: task
STATUS: DONE
PRIORITY: null
SEVERITY: null
EFFORT: S
OWNER: null
CONFIDENCE: Medium
TAGS: null
RELATIONS: null
AFFECTS:
  files:
  - astro.config.mjs
  - src/components/projects.astro
  - src/lib/social.ts
  - src/pages/index.astro
LINKS: null
VERIFIED_BY: null
CREATED_BY: null
UPDATED_BY: null
CREATED_AT: '2026-12-01T21:46:00.386747+00:00'
UPDATED_AT: '2026-12-01T21:46:00.386747+00:00'
---

# Sync project cards with Aergia Library entries

## Background

Port the updated Aergia Library project entries into the portfolio: refreshed highlights and tags for Aergia, Tandnevis, Project Tracker, and MBuddy, short links on all cards, new /tandnevis redirect, and the current LinkedIn URL. The Library itself was updated first: MBuddy now says 350,000+ entries from seven sources, and Project Tracker points to the unified repository.

## Investigation


## Decision


## Implementation


## Verification

npm run build passed (astro check + astro build); dist/tandnevis/index.html redirects to the Tandnevis repository. Prettier reports no new formatting issues in the edited files.

## Follow-up

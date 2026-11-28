---
id: TASK-201
title: 'Browsers open tiled, not floating'
status: In Progress
assignee:
  - '@claude'
created_date: '2026-11-28 11:36'
updated_date: '2026-11-28 11:36'
labels:
  - desktop
dependencies: []
ordinal: 205000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Every browser (firefox, qutebrowser, vimb) has a for_window rule in sway/config.d/40-window-rules.conf that floats it at 1500x900. The user wants browsers to open tiled by default: a browser is a window you work in, which is what the file's own header says tiling is for. Floating is still available per window ($mod+Shift+space) and, once it exists, per workspace.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Opening firefox, qutebrowser or vimb on a workspace in the default mode produces a tiled window, observed in swaymsg -t get_tree
- [ ] #2 No floating or resize rule for a browser app_id remains in 40-window-rules.conf, and the comments no longer describe browsers as floating
- [ ] #3 The manual no longer says the browser opens floating
<!-- AC:END -->

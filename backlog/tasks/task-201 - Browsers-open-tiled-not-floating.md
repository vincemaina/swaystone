---
id: TASK-201
title: 'Browsers open tiled, not floating'
status: Done
assignee:
  - '@claude'
created_date: '2026-11-28 11:36'
updated_date: '2026-11-28 11:42'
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
- [x] #1 Opening firefox, qutebrowser or vimb on a workspace in the default mode produces a tiled window, observed in swaymsg -t get_tree
- [x] #2 No floating or resize rule for a browser app_id remains in 40-window-rules.conf, and the comments no longer describe browsers as floating
- [x] #3 The manual no longer says the browser opens floating
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Remove the floating and resize rules for firefox, qutebrowser and vimb; update the comments that described them, the browser helper's comment, and the manual.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Verified live after applying: ~/.local/bin/browser on a headless workspace in tiling mode produced firefox as a tiled con (get_tree). sync.sh stopped at its sudo step (no terminal for the password), so the dotfiles were applied with chezmoi --source ./setup apply, which is the step sync.sh runs; no machine-wide file changed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Browsers tile: the six firefox/qutebrowser/vimb rules are gone from 40-window-rules.conf, replaced by a comment saying why. Updated the browser helper comment and manual chapters 2 and 4. Verified by opening firefox through ~/.local/bin/browser on a headless workspace and reading it back from get_tree as tiled.
<!-- SECTION:FINAL_SUMMARY:END -->

---
id: TASK-202
title: Choose per workspace whether new windows tile or float
status: In Progress
assignee:
  - '@claude'
created_date: '2026-11-28 11:36'
updated_date: '2026-11-28 11:36'
labels:
  - desktop
dependencies: []
ordinal: 206000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Sway has no setting for 'new windows on this workspace float'. COSMIC does, and the user wants the same: a key that switches the focused workspace between tiling and floating, so every window opened there afterwards follows that workspace's mode. The case that raised it is Reaper, whose plugin windows tile when they should float. Per-app rules in 40-window-rules.conf stay as they are; this is the general mechanism, and a Reaper-specific rule is only worth writing if this does not cover it.

A mode nobody can see is this repository's characteristic bug, so the bar has to show when a workspace is floating. Session components are systemd user units bound to wayland-session@sway.target, never sway exec lines.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A keybinding toggles the focused workspace between tiling and floating mode
- [ ] #2 On a workspace in floating mode, a newly opened window is floating; on one in tiling mode, behaviour is unchanged
- [ ] #3 The mode is remembered per workspace across a sway restart
- [ ] #4 Waybar shows when the focused workspace is in floating mode, and clicking it switches back
- [ ] #5 Whatever watches for new windows runs as a user unit wanted by wayland-session@sway.target with Restart=always
- [ ] #6 checks/session.sh, checks/sway-commands.sh and checks/sway-bindings.sh pass, and the manual describes the mode
<!-- AC:END -->

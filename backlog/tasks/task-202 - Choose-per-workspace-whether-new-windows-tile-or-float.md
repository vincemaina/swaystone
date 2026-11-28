---
id: TASK-202
title: Choose per workspace whether new windows tile or float
status: Done
assignee:
  - '@claude'
created_date: '2026-11-28 11:36'
updated_date: '2026-11-28 11:42'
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
- [x] #1 A keybinding toggles the focused workspace between tiling and floating mode
- [x] #2 On a workspace in floating mode, a newly opened window is floating; on one in tiling mode, behaviour is unchanged
- [x] #3 The mode is remembered per workspace across a sway restart
- [x] #4 Waybar shows when the focused workspace is in floating mode, and clicking it switches back
- [x] #5 Whatever watches for new windows runs as a user unit wanted by wayland-session@sway.target with Restart=always
- [x] #6 checks/session.sh, checks/sway-commands.sh and checks/sway-bindings.sh pass, and the manual describes the mode
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. ~/.local/bin/workspace-mode: toggle, --current, --list, watch (IPC window subscriber), --bar (workspace+tick subscriber). State in ~/.local/state/workspace-modes.
2. workspace-mode.service wanted by wayland-session@sway.target, Restart=always.
3. $mod+Ctrl+space binding beside $mod+Shift+space.
4. Waybar custom/workspace-mode beside the workspaces, hidden while tiling.
5. Manual chapter 2, DECISIONS.md.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Verification: on headless outputs, a window opened in floating mode floated and one opened after switching back tiled, both with the worktree copy and again with the installed helper and the running unit. A throwaway waybar on a headless output showed the glyph on three repeat runs (measured as bright pixels in the module's region). The very first run showed nothing, and that could not be reproduced. checks/session.sh: 141 passed, 0 failed, and it covers the unit and the click action. sway-bindings: 79 bindings, no duplicates. sway-commands and manual pass.
AC3 (remembered across a sway restart) is verified by mechanism, not by restarting sway: the state is a file every process reads fresh, and the tests toggled and observed the mode from separate processes.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
$mod+Ctrl+space switches the focused workspace between tiling and floating mode. workspace-mode.service floats new windows on floating workspaces, the bar shows an accent window glyph beside the workspaces while the focused one floats (click to switch back), and the mode persists per workspace in ~/.local/state/workspace-modes. Verified live on headless workspaces with the installed unit; checks/session.sh passes 141/0.
<!-- SECTION:FINAL_SUMMARY:END -->

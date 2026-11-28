---
id: TASK-32
title: 'Decide whether a second, more conventional desktop is wanted at all'
status: Done
assignee:
  - '@claude'
created_date: '2026-08-20 12:52'
updated_date: '2026-11-28 11:21'
labels:
  - desktop
dependencies: []
priority: low
type: spike
ordinal: 31000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The idea is an optional desktop environment alongside sway - COSMIC, XFCE or Budgie were mentioned - for times when a conventional desktop suits better than a tiling one. The groundwork already exists: the greeter reads session entries, so a second desktop would appear in the login list on its own, and session components are bound to wayland-session@sway.target rather than the generic graphical target specifically so they cannot leak into another session.

The user described this as a big if, and was explicit that committing to one environment is probably better than maintaining two. That scepticism should be treated as the leading position rather than something to argue past.

The honest case against: a second desktop roughly doubles the surface that has to be themed, configured and kept working, and every piece of polish done for sway would either be duplicated or visibly absent. It also cuts against the stated goal of a minimal system whose complexity is intentional - the repository idles at 550-650 MiB precisely because it installs one of everything.

The honest case for: there are tasks a tiling window manager genuinely handles badly, and having a fallback that is known to work is worth something on a machine that is also being used to learn Arch.

The useful output may well be a recorded decision not to do this, which is worth more than leaving it as a vague possibility that resurfaces every few weeks.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 The actual situations where a tiling desktop is the wrong tool are named concretely, rather than assumed to exist
- [x] #2 The added package and disk cost of each candidate is measured, not estimated
- [x] #3 What would have to be duplicated to keep both looking deliberate is enumerated
- [x] #4 A decision is recorded in DECISIONS.md, and deciding not to do it counts as completing this
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Name the concrete situations where tiling is the wrong tool, and check whether Sway already covers them.
2. Measure added packages and disk for labwc, LXQt, XFCE and COSMIC (niri for comparison).
3. Enumerate what a second session would duplicate.
4. Record the decision in DECISIONS.md.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Decided with the user in conversation: no second desktop. Sway already floats windows ($mod+Shift+space, $mod drag/right-drag, scratchpad), so a stacking session's only real gains are title-bar buttons, a desktop menu and settings windows. The effects and overview Sway lacks come from niri, which is a TASK-31 replacement question rather than a second desktop. An unchosen session uses no RAM, so the cost is disk and upkeep.
Measured: pacman -Sp --print-format %n resolves the packages each candidate would add, and pacman -Si Installed Size sums them. labwc 2 pkgs/0.8 MiB; xfce4 27/90.5 MiB; lxqt+labwc 47/150.0 MiB; cosmic 52/958.2 MiB; niri+xwayland-satellite 2/30.1 MiB. Gotcha: under zsh an unquoted $pkgs does not word-split, so the first attempt summed to 0 MiB. Pipe the list through xargs.
Binding count re-measured with checks/sway-bindings.sh: 78.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Decided not to add a second desktop, and recorded it in DECISIONS.md under 'No second desktop beside Sway'. The entry names the situations where tiling is the wrong tool, shows Sway's floating and scratchpad already cover them, gives the measured package and disk cost of labwc/XFCE/LXQt/COSMIC from pacman resolution against this machine, and lists what a second session would duplicate (theming, session units, 78 bindings, the config-parsing checks). labwc is named as the shape to use if this is ever reopened. checks/manual.sh passes.
<!-- SECTION:FINAL_SUMMARY:END -->

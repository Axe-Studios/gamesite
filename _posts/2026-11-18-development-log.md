---
title: "Development Log - November 18, 2026"
date: 2026-11-18
categories:
  - development
tags:
  - unity
  - save-system
  - scenes
  - characters
---

Save/load flows and scene-based character spawning received a substantial round of implementation and fixes.

## Highlights

- Added double-click loading for save slots and updated save displays to use scene descriptions.
- Updated save metadata and time handling, and continued character spawn-position work.
- Added a spawn-point key to save metadata and corrected cases where characters could appear inside or above the ground.
- Added safeguards for scene unloading and world entities whose parent objects have been destroyed.
- Updated the HUD and main menu, and added timestamp support to console output.
- Disabled screen-space shadows.

## Commit Summary

Ten Unity project commits were recorded, covering save/load behavior, scene and character spawning, world-entity stability, HUD and console updates, and rendering settings.

## Development Notes

The save/load system is gaining clearer scene information and more reliable character placement. Several defensive fixes also address timing and object-lifetime cases that can occur during scene transitions.

---
title: "Development Log - November 25, 2026"
date: 2026-11-25
categories:
  - development
tags:
  - unity
  - save-system
  - game-state
  - user-interface
---

The week closed with new-game flow and day progression work, supported by menu and logo assets.

## Highlights

- Added an interaction at the player's bed to advance the day and expanded the grocery-clerk quest to reach day two.
- Updated the main menu background, logo, and new-game behavior; removed the menu instance from the bootstrap scene.
- Made player state persistent through transitions and added save processing for player name and gender.
- Fixed inventory resets, a disabled new-game button, and input issues; refined menu layout and HUD quest text.
- Added character despawn flags and support for destination day-part details and suppressing selected prompts.
- Added a placeholder logo and menu background to EncounterAssets, along with an alternate generated logo concept.

## Commit Summary

Four Unity project commits and two EncounterAssets commits were recorded, covering new-game and day-progression behavior, player persistence, UI fixes, and menu artwork.

## Development Notes

The latest work ties sleeping at home to the next day of the prototype's first-week sequence. New-game setup, player identity, and persistent state are also being connected so that the menu and save flow support that progression.

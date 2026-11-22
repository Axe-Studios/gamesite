---
title: "Development Log - November 20, 2026"
date: 2026-11-20
categories:
  - development
tags:
  - unity
  - save-system
  - player-home
  - assets
---

The PlayerHome scene gained more environmental detail while gameplay state tracking and UI behavior continued to expand.

## Highlights

- Added a porch light and reflection probe to PlayerHome, with quality settings updated for real-time reflection probes.
- Added trash-can, dumpster, and fence meshes and prefabs.
- Added a daily activity type for tracking flags that reset or persist by day, along with a new game-state effect type.
- Added dawn to the street-light day parts and removed an inspector workaround for a Unity bug fixed in 6.6.9.
- Updated the project to Unity 6.6.10 and adjusted UI button highlights.
- Added more LPI assets and a work-in-progress compass PSD and porch-light model to EncounterAssets.

## Commit Summary

Five Unity project commits and two EncounterAssets commits were recorded, spanning PlayerHome lighting and props, daily state tracking, UI, and environment source assets.

## Development Notes

The work adds lived-in detail to the player house while introducing a way to track activities on a daily cycle. The porch light also ties environment presentation to the project's time-of-day system.

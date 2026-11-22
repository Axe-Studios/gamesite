---
title: "Development Log - November 21, 2026"
date: 2026-11-21
categories:
  - development
tags:
  - unity
  - save-system
  - lighting
  - environment-art
---

Save/load windows began taking shape while lighting settings were refined for the town areas.

## Highlights

- Started work on save and load windows and their behaviors; save handling is mostly complete, with metadata caching still in progress.
- Added a lighting-settings file for town areas and adjusted tall street-light geometry and placement.
- Updated environment lighting settings and disabled global-illumination contribution from trees and bushes after they caused light baking problems.
- Made environmental material settings more consistent and adjusted material instancing.
- Updated the tall street-light source mesh in EncounterAssets.

## Commit Summary

Three Unity project commits and one EncounterAssets commit were recorded, covering save/load UI, town lighting, and street-light geometry.

## Development Notes

The save/load interface is now under active development, while the lighting pass addresses a major bake issue caused by foliage. Town-specific settings and street-light adjustments provide a more controlled base for further scene work.

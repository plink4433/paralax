# Foreground / Depth Pack Spec

## Goal

Current hybrid `Three.js + PixiJS` scene has reached the limit of what can be extracted from the original flat paintings.

The next quality step is not stronger camera movement.
It is a new asset pack with cleaner foreground separation and explicit depth roles.

This document defines exactly what new assets are needed so the scene can gain more volume without exposing crop edges.

## Why This Is Needed

Right now the illusion depends too much on camera drift.
That creates a hard tradeoff:

- stronger camera motion = better sense of depth, but crop edges become visible
- weaker camera motion = safer composition, but volume disappears

A new foreground/depth pack solves this by moving more of the depth effect into the art itself.

## Priority Order

If time is limited, do these in order:

1. `branches_left_near.png`
2. `branches_right_near.png`
3. `left_foreground_cluster_v2.png`
4. `right_foreground_cluster_v2.png`
5. `top_beams_near.png`
6. `left_mid_occluder.png`
7. `right_mid_occluder.png`

The first four files give the biggest visual improvement.

## Required Assets

### 1. `branches_left_near.png`

Purpose:
- nearest left foreground silhouette
- anchored to the left/top edge of frame
- carries a lot of the perceived depth

Content:
- left branch mass only
- rope included if it belongs visually to the branch silhouette
- no empty giant center area

Rules:
- transparent PNG
- tightly cropped around visible branch shape
- leave a little extra paint margin on the inner side for safe deformation
- should read clearly even when only the left 20-30% of the frame is visible

### 2. `branches_right_near.png`

Purpose:
- nearest right foreground silhouette
- anchored to the right/top edge of frame

Content:
- right branch mass only
- side twig clusters included
- no giant transparent central area

Rules:
- transparent PNG
- tightly cropped
- keep enough inner paint margin for slight deformation and camera bias

### 3. `left_foreground_cluster_v2.png`

Purpose:
- left desk / sign / rope / clutter as a real near card

Content:
- desk shape
- `INFO` sign
- rope where it belongs to the desk silhouette
- any objects that visually belong to this cluster

Do not include:
- large chunks of floor
- wall behind the object
- unrelated left-edge room paint

Rules:
- transparent PNG
- bottom edge should be clean and readable
- object must have a clear ground contact point
- avoid huge transparent padding

### 4. `right_foreground_cluster_v2.png`

Purpose:
- horn / boards / right clutter as the near-right depth carrier

Content:
- horn
- nearby wooden pieces
- roots or protrusions only if they belong to the same silhouette

Do not include:
- large floor sections
- wall behind it

Rules:
- transparent PNG
- clear base/contact point
- tighter crop than the current extracted version

### 5. `top_beams_near.png`

Purpose:
- optional extra near-depth layer above the room shell
- gives the camera something architectural to move against

Content:
- ceiling beam silhouettes that should feel slightly closer than the flat ceiling plane

Rules:
- transparent PNG
- should not duplicate the entire ceiling artwork
- only include beam pieces that benefit from slight depth separation

### 6. `left_mid_occluder.png`

Purpose:
- optional middle-depth object between wall and near foreground

Content ideas:
- left poster edge
- partial beam edge
- hanging object

Rules:
- only if it helps depth
- should not feel like decorative noise

### 7. `right_mid_occluder.png`

Purpose:
- same role as left mid occluder, but on the right side

## Optional Support Assets

### `room_wall_clean.png`

Purpose:
- a cleaner wall plate with fewer embedded objects that should actually live on their own planes

Use when:
- doors, signs, lamps, and decor need cleaner spatial separation later

### `floor_clean.png`

Purpose:
- floor without near clutter contamination

Use when:
- floor perspective should remain stable while new foreground cards move more strongly

### `depth_guide_paintover.png`

Purpose:
- a manually corrected paintover showing intended depth bands

Not for runtime.
Only for placement reference.

## Art Rules

### Crop philosophy

Do not crop like a texture atlas for generic packing.
Crop for scene staging.

That means:
- keep the visible silhouette tight
- leave small safe margins only where deformation or camera bias may reveal more edge
- avoid giant transparent fields

### Alpha edges

Must be clean.

No:
- white fringe
- black fringe
- semi-random matte leftovers

### Perspective consistency

Do not repaint objects with a different camera angle.
These are still parts of the same original scene.

The goal is not to redraw perspective.
The goal is to separate depth roles while preserving the original look.

### Contact points

Every object that sits on the floor should have an obvious “where it touches the ground” point.

This is important for stable placement in the 2.5D scene.

## Runtime Use Plan

When these assets exist, the scene should change like this:

- `branches_left_near.png` and `branches_right_near.png`
  - become edge-anchored foreground elements
  - can use slight inward deformation
  - should carry more motion than the room shell

- `left_foreground_cluster_v2.png` and `right_foreground_cluster_v2.png`
  - replace the current extracted clusters
  - move on their own depth planes
  - can tolerate a little more camera reaction than today

- `top_beams_near.png`
  - optional near ceiling pass
  - gives additional parallax cue without exposing wall/floor crop edges

- `left_mid_occluder.png` / `right_mid_occluder.png`
  - optional middle layer for subtle depth stacking

## What Not To Do

Do not spend more time trying to get strong volume from:

- the current `branches_near.png` as one giant wide banner
- the current foreground crops without repaint / tighter separation
- larger camera amplitude
- global mesh deformation of the whole room

Those directions are already near their ceiling.

## Minimal Deliverable

If only one short pass is possible, deliver:

- `branches_left_near.png`
- `branches_right_near.png`
- `left_foreground_cluster_v2.png`
- `right_foreground_cluster_v2.png`

That is the smallest pack that should let the scene recover visible depth without immediately exposing its construction.

# Property3D

Property3D is an interactive house-modeling prototype that combines blueprint photos, building footprints, and LiDAR to help users explore a property in 3D. It is designed for conversations with builders, real estate professionals, and homeowners about layout and geometry.

## What the prototype does

- Reconstructs exterior geometry from building footprints and LiDAR, including roof planes and terrain.
- Provides interactive 3D and blueprint views with selectable components, measurements, layers, and annotations.
- Extracts candidate dimensions and labels from blueprint photos. Draft geometry can be checked against dimension chains, elevations, and reference images.

## Example workflow

For a hypothetical walkout house, start with the footprint and terrain, reconstruct the roof and exterior shell, then use the floor plans to place openings and interior walls. In the viewer, select a window or wall and compare its displayed dimensions with the plans. Flag unresolved conflicts for review.

## Engineering decisions

Use LiDAR and blueprint measurements as different kinds of evidence. LiDAR helps estimate exterior geometry, while plan dimensions help constrain features that are difficult to see in point clouds. Preserve source references and make uncertain measurements visible instead of silently resolving conflicts.

Photographs of folded plans can remain distorted after straightening. Some roof, stair, and opening details still require review. The prototype supports exploration and measurement review. Architectural and as-built validation are pending.

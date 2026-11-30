# Lulu & Dolf — Character standard v1.0

Status: production reference, based on the project source 27FD4D04-5123-4EE9-8276-90F6027E699D.jpeg. Original image remains unchanged in the project; binary master is not yet mirrored here.

## Canonical appearance
- Both: low, horizontal resting silhouette, face on left, warm cream body, dark cocoa outlines, tiny dot eyes, raised tail on right.
- Lulu: triangular ears with gray-beige patches, two back stripes, two tail bands, W-shaped mouth, two whisker strokes per cheek.
- Dolf: floppy rounded tan ears, tan back patch, dark oval nose, unstriped raised tail.
- Preserve proportions, markings, outline weight and face placement. Do not substitute generated character art or mirror the master by default.
- Seasonal accessories are separate layers. Temporary game deformation must restore the original silhouette on release.

## Asset architecture
- assets/master/: immutable source and approved extracted sprites.
- assets/seasonal/: costumes and props.
- assets/games/: derived animation assets, with provenance.
- releases/: verified distributable files or links to versioned releases.

## Release gates
1. Compare sprites against the master visually; verify transparency and aspect ratio.
2. Test homepage and game navigation on mobile and desktop, including both orientations.
3. Preserve Santa Flight local records and existing URLs.
4. Verify actual iOS .ktheme and signed Android APK installation before enabling downloads.
5. Check GitHub Pages deployment and live browser behavior separately.

Current gaps: binary master/sprites not uploaded; Squishy integration and theme installers not verified. Do not mark these as released.

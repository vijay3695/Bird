# Bird Artwork and Asset Specification

## Art direction
Create original cute 2.5D bird characters viewed from the side. Use rounded silhouettes, expressive eyes, readable beaks, soft painted shading and subtle highlights. Depth comes from layered artwork, shadows and overlap; do not build a 3D model.

Initial colour identities: blue, red and brown. Distinguish birds by silhouette and facial details as well as colour.

## First-bird-first policy
Complete one production-quality bird rig before creating a full catalogue. Validate every pivot and animation on device before producing the other species.

## Layer model
A bird may contain body, belly, head, eye whites, iris/pupils, eyelids/blink layer, beak, left wing, right wing, tail and feet. Each species manifest must satisfy the required rig contract even if its layer count differs.

## Image requirements
- Transparent PNG for layered components.
- Consistent logical canvas and coordinate origin per species.
- Explicit pivot for every independently transformed layer.
- Enough transparent padding to avoid clipping during rotation.
- No accidental opaque background.
- Keep source artwork separate from runtime exports.
- Optimize runtime dimensions and file sizes.
- Avoid excessive texture resolution for small on-screen birds.

Sprite sheets may be added for complex effects; layered parts remain the default for idle animation.

## Manifest
Each species has a versioned JSON manifest containing species ID, version, canvas dimensions, character anchor, layer IDs, relative paths, pivots, z-order, default transforms and optional animation metadata.

Example (pivots are illustrative and must be measured from final artwork):
~~~json
{
  "id": "blue_bird",
  "version": 1,
  "canvas": {"width": 512, "height": 512},
  "anchor": {"x": 256, "y": 360},
  "layers": {
    "body": {"file": "body.png", "pivot": [256, 256], "z": 10},
    "left_wing": {"file": "left_wing.png", "pivot": [180, 260], "z": 15},
    "head": {"file": "head.png", "pivot": [240, 300], "z": 20},
    "right_wing": {"file": "right_wing.png", "pivot": [320, 260], "z": 25},
    "beak": {"file": "beak.png", "pivot": [380, 300], "z": 30}
  }
}
~~~

## Naming and folders
~~~text
assets/birds/blue/
  manifest.json
  body.png belly.png head.png
  eye_white.png iris.png eyelid_closed.png
  beak.png left_wing.png right_wing.png
  tail.png feet.png
~~~

Use stable lowercase snake_case IDs. Do not tie runtime names to a temporary art tool.

## Branch art
Create reusable side-view branch assets with main silhouette, optional twigs/leaves, landing anchors and a bend pivot. Start with a small number of variants.

## Environment art
Each chapter has background and optional foreground/midground decorations. Initial themes:
1. Spring Meadow.
2. Sunny Orchard.
3. Autumn Woods.
4. Winter Forest.
5. Cherry Blossom Valley.
6. Tropical Paradise.
7. Moonlit Forest.

Keep gameplay readable. Use subtle layered depth rather than heavy effects.

## Preview and validation
Create a developer preview tool showing all layers and pivots, visibility toggles, z-order and basic wing/head rotation. Automated checks cover missing files, malformed JSON, duplicate IDs, missing pivots, invalid dimensions, empty images and bad animation references.

## Provenance and licenses
Record source/creator, date, license/permission, attribution requirements, commercial-use status and modifications for every external, commissioned or generated asset. Do not bundle assets with unclear rights. Repository source license and asset licenses are separate.

## First asset delivery
- [ ] Blue bird concept and layered export.
- [ ] Red bird concept and layered export.
- [ ] Brown bird concept and layered export.
- [ ] Verified manifests and pivots.
- [ ] Main branch.
- [ ] First chapter background.
- [ ] Basic foliage.
- [ ] UI icon set.
- [ ] Selection/invalid feedback.
- [ ] Flight particles.
- [ ] Provenance/license records.

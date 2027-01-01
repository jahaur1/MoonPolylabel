# jahaur1/polylabel

A proposed MoonBit port of [Mapbox Polylabel](https://github.com/mapbox/polylabel).
Find a point inside a polygon that maximizes the distance to the nearest edge,
including edges around holes. Use that distance to decide whether a map symbol fits.

[中文申报书](PROPOSAL.md) · [接口设计](docs/DESIGN.md) · [验收计划](docs/VALIDATION.md) · [Example data](examples/cases.json)

> **API preview** · This proposal describes the intended package and calls.
> MoonPolylabel has no installable release or runnable example yet.

The compatibility target is the JavaScript implementation at
[`c42103e`](https://github.com/mapbox/polylabel/tree/c42103e00ff06eda287d25a0980541bb107571d9).
The port will cover signed distance, priority-queue search and precision-based pruning.

## Imports

After release, add the module dependency and import the package in `moon.pkg`.

```moonbit
import {
  "jahaur1/polylabel" @polylabel,
}
```

## Minimal example

Pass the outer ring first. Coordinates and precision use the same units.

```moonbit
let outer : Array[(Double, Double)] = [
  (0.0, 0.0), (10.0, 0.0), (10.0, 10.0), (0.0, 10.0),
]
let result = @polylabel.polylabel([outer], precision=0.001)
```

For this square the exact optimum is the center. The expected fields of the
successful result are shown in JSON for readability.

```json
{ "x": 5.0, "y": 5.0, "distance": 5.0 }
```

## Label a lake with an island

Add the island as a second ring. The old center now falls on land.

```moonbit
let island : Array[(Double, Double)] = [
  (4.0, 4.0), (4.0, 6.0), (6.0, 6.0), (6.0, 4.0),
]
let lake = @polylabel.polylabel([outer, island], precision=0.001)
```

![A square lake with a central island. Four points have equal clearance. The lower-left circle touches the two shores and a corner of the island.](docs/courtyard.svg)

One optimal point is approximately `(2.343, 2.343)`. A circular marker of
radius 2 fits there. A marker of radius 2.5 cannot fit anywhere in the lake.
The other three highlighted points are equally good.

## Scope and compatibility

| Input or behavior | Planned behavior |
| --- | --- |
| One planar polygon | An outer ring followed by zero or more holes. Either winding order is accepted. |
| Successful call | `Ok(label)` with `x`, `y` and `distance` in the input coordinate system. |
| Multiple optima | Any point satisfying the distance tolerance is valid. |
| Coarse precision | Require positive clearance for valid polygons. The [upstream tests](https://github.com/mapbox/polylabel/blob/c42103e00ff06eda287d25a0980541bb107571d9/test/test.js) allow a boundary point in this case. |
| Invalid inputs | Return `Err(...)` for empty input, degenerate rings, non-finite coordinates or invalid precision. |

Project geographic coordinates onto a plane before calling the library.
For a region with disconnected parts, evaluate each polygon separately.
The first release excludes topology repair and collision handling between labels.

## Precision and coordinates

`precision` bounds how much clearance the search may lose relative to the
optimum. It does not bound the coordinate error. In a 10 × 4 rectangle, every
point from `(2, 2)` to `(8, 2)` on the center line has the same clearance of 2.

The [eight reference cases](examples/cases.json) include that rectangle,
an L-shaped region whose centroid lies outside it, and the lake above
(`courtyard`). The [validation plan](docs/VALIDATION.md) gives the derivations.

## License

[ISC](LICENSE). The [upstream license](https://github.com/mapbox/polylabel/blob/c42103e00ff06eda287d25a0980541bb107571d9/LICENSE)
is also ISC. The repository contains original fixtures and documentation
prepared with AI assistance. No upstream source code or data files are bundled.

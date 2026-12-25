# geodesy

Use when you need dependency-light, pure geospatial math — WGS84 latitude /
longitude values, bounding boxes, Web Mercator slippy-tile addressing
(lon/lat <-> z/x/y <-> tile bounds), and flat-earth metres-per-degree /
radius-to-bbox windows — without pulling in a mapping stack.

Status: **v0.1.0** (Blood 0.0.19). Pure library: no services, no I/O, no
allocation; depends only on `geom` (for `clamp`, `deg_to_rad`, `rad_to_deg`).

## Contract

All items live in `namespace geodesy`. Inputs are values, every function is
total, and out-of-domain inputs clamp or wrap as documented below.

### Public constants

| Constant | Value | Meaning |
| --- | --- | --- |
| `MAX_ZOOM: u32` | `30` | Highest supported slippy zoom; inputs above clamp to it (2^30 tiles per axis fits `u32`). |
| `MERCATOR_MAX_LAT: f64` | `85.05112878` | Web Mercator latitude limit (`atan(sinh(pi))` to 8 decimals). |
| `METRES_PER_DEGREE: f64` | `111320.0` | Flat-earth metres per degree of latitude (reference `M_PER_DEG`). |
| `MIN_COS_LAT: f64` | `0.15` | Smallest cosine factor used for longitude scale near the poles (matches reference `max(0.15, cos(lat))`). |

### Public types

- `LatLon { pub lat_deg: f64, pub lon_deg: f64 }` — `@derive(Copy)` geographic
  point in degrees (WGS84 latitude `-90..=90`, longitude degrees). No
  normalization on construction.
  - `LatLon.new(lat_deg: f64, lon_deg: f64) -> LatLon` — build without validation.
- `BBox { pub min_lat: f64, pub min_lon: f64, pub max_lat: f64, pub max_lon: f64 }`
  — `@derive(Copy)` axis-aligned geographic box in degrees: south-west
  `(min_lat, min_lon)` and north-east `(max_lat, max_lon)` corners.
  - `BBox.new(min_lat: f64, min_lon: f64, max_lat: f64, max_lon: f64) -> BBox` —
    build from four bounds without reordering.
- `TileCoord { pub z: u32, pub x: u32, pub y: u32 }` — `@derive(Copy)` slippy
  tile address: zoom `z`, column `x` (west to east) and row `y` (north to
  south), both counted from the north-west corner.
  - `TileCoord.new(z: u32, x: u32, y: u32) -> TileCoord` — build without
    validation; tile maths clamps `z` to `0..=MAX_ZOOM` and `x`/`y` to the
    zoom's `0..2^z` index range.

### Functions

Web Mercator:

| Signature | Meaning |
| --- | --- |
| `lon_to_tile_x(lon_deg: f64, z: u32) -> f64` | Continuous tile X `(lon + 180) / 360 * 2^z`; longitude wraps into `[-180, 180)` first (`+180` behaves as `-180`), zoom clamps to `0..=30`. Result lies in `[0, 2^z)`. |
| `lat_to_tile_y(lat_deg: f64, z: u32) -> f64` | Continuous tile Y `(1 - ln(tan(phi) + sec(phi)) / pi) / 2 * 2^z`; latitude clamps to `±85.05112878`, result clamps to `[0, 2^z]`, zoom clamps to `0..=30`. Y grows southward (0 at north edge). |
| `tile_of(lat_deg: f64, lon_deg: f64, z: u32) -> TileCoord` | Floors `lon_to_tile_x`/`lat_to_tile_y` and clamps indices to `0..2^z - 1`; applies the same latitude, longitude and zoom guards. |
| `tile_bounds(coord: TileCoord) -> BBox` | Geographic extent of a tile (inverse of the two above): `min_lat` is the south edge, `max_lat` the north edge, `min_lon` west, `max_lon` east. Zoom and `x`/`y` clamp to the valid range first. |
| `tile_center(coord: TileCoord) -> LatLon` | Web Mercator centre: inverse at `(x + 0.5, y + 0.5)`; lies strictly inside `tile_bounds(coord)`. |

Flat-earth scale and radius windows:

| Signature | Meaning |
| --- | --- |
| `metres_per_deg_lat(lat_deg: f64) -> f64` | Constant `111320` (spherical flat-earth approximation). `lat_deg` exists for symmetry; a NaN latitude returns NaN. |
| `metres_per_deg_lon(lat_deg: f64) -> f64` | `111320 * max(0.15, cos(lat))`; latitude clamps to `±90`; NaN propagates. |
| `bbox_of_radius(lat_deg: f64, lon_deg: f64, radius_m: f64) -> BBox` | Window covering `radius_m` metres: half-height `r / 111320`°, half-width `r / metres_per_deg_lon(lat)°`. Non-positive or NaN radius collapses to a zero-area box at the point. |

### Guarantees

- **Pure and total.** No `needs { ... }`, no `fails { ... }`, no traps, no I/O,
  no heap allocation. Every function returns a value for every input.
- **Tile round-trip.** For every valid tile, `tile_of(tile_center(t).lat_deg,
  tile_center(t).lon_deg, t.z)` returns `t`. `tile_bounds` inverts the
  continuous coordinates up to floating-point rounding, and `min_lat < max_lat`,
  `min_lon < max_lon` hold for every coordinate.
- **Monotonicity.** On `[-180, 180)`, `lon_to_tile_x` is non-decreasing in
  longitude; `lat_to_tile_y` is non-increasing in latitude (y grows southward).
- **Consistency.** `tile_of`'s integer indices equal the floor of the
  continuous `lon_to_tile_x` / `lat_to_tile_y` values before the upper-edge
  clamp (`2^z - 1`).
- **Guards are total.** Latitude clamps to `±85.05112878` for tile math;
  longitude wraps into `[-180, 180)` with a single seam at `-180`; zoom clamps
  to `0..=30`; out-of-range tile `x`/`y` clamp to the zoom's valid index range.
- **Radius geometry.** `bbox_of_radius` always returns an ordered box containing
  the centre; half-height is exactly `radius_m / 111320` degrees and half-width
  `radius_m / metres_per_deg_lon(lat)` degrees (so at 60°N the box is twice as
  wide as tall, matching the reference flat-earth model).
- **NaN behavior.** NaN propagates through the continuous formulas and
  `metres_per_deg_*`; `tile_of` with a NaN coordinate saturates the affected
  index to `0`.

### Explicit limits

- **Flat-earth scale, not an ellipsoid.** `METRES_PER_DEGREE = 111320` is a
  spherical approximation used by the reference (`src/osm.ts` / `server/
  terrain.mjs`); it is not the WGS84 ellipsoid meridian radius, so distances
  drift by up to a few tenths of a percent from geodesic truth and latitude
  extent is constant instead of varying poleward.
- **Longitude scale floor.** `metres_per_deg_lon` floors `cos(lat)` at `0.15`,
  so boxes above ~81.4° latitude grow wider than a true tangent-plane box
  would; this prevents division by zero at the poles.
- **No antimeridian splitting.** `BBox` is a single rectangle: a radius window
  crossing `±180` clamps its edges to `±180` rather than splitting into two
  boxes, and `lon` values near the seam keep their side. Callers needing a
  wrapped window must split it themselves.
- **Mercator latitude cutoff.** Latitudes beyond `±85.05112878` map to the
  top/bottom tile row edge, not to the poles (Web Mercator has no poles).
- **No ellipsoidal or great-circle distance.** No haversine, Vincenty,
  geodesic, bearing, or destination-point functions; only the flat-earth
  metres-per-degree approximation.
- **No projections or CRS machinery.** Only Web Mercator tile addressing;
  no UTM, EPSG registry, local tangent plane, coordinate transforms, or datum
  shifts.
- **No geometry predicates on `BBox`.** No `contains`, `intersects`, `union`,
  `expand`, or `area`; `BBox.new` does not reorder or validate corners, and
  `LatLon` is not normalized on construction.
- **No serialization or formatting.** No JSON/GeoJSON derives, no WKT, no
  formatting helpers, no `Show` impls.
- **f64 only.** No `f32` twin; all angles in degrees at the API boundary
  (radians only inside the Mercator formula via `geom`).

## Non-goals

Rendering, map serving, tile fetching/caching, terrain/elevation sampling,
Overpass/geocoding clients, GeoJSON parsing, geofencing/polygon operations,
route finding, spherical astronomy, ellipsoidal geodesy, datum transforms,
and any I/O or network work. The library never reads files, paths, or
services; the only dependency is `geom` for scalar helpers.

## Named second consumer

The skiesabove terrain/OSM renderer (`server/terrain.mjs`, `src/osm.ts`,
read-only reference) — it needs Web Mercator tile extents to warm horizon
tiles, `tile_of`/`tile_bounds` to address tiles, and `bbox_of_radius` for the
local Overpass fetch window. `geodesy` has no knowledge of that app and does
not depend on it.

## Runnable Example

This is the exact body of the `readme example` test in
`tests/geodesy_tests.blood` (run it from the repo root):

```sh
blood test . -k "readme example"
```

```blood
test "readme example" {
    let coord = tile_of(41.88, -87.63, 15)
    assert coord.z == 15 && coord.x == 8407 && coord.y == 12178
    let box = tile_bounds(coord)
    assert box.min_lat < 41.88 && 41.88 < box.max_lat
    assert box.min_lon < -87.63 && -87.63 < box.max_lon
    let mid = tile_center(coord)
    let back = tile_of(mid.lat_deg, mid.lon_deg, 15)
    assert back.x == coord.x && back.y == coord.y
    let around = bbox_of_radius(41.88, -87.63, 350.0)
    assert around.min_lat < 41.88 && around.max_lat > 41.88
    assert approx((around.max_lat - around.min_lat) * 111320.0, 700.0, 1.0e-9)
    assert approx(metres_per_deg_lon(60.0), 55660.0, 1.0e-12)
}
```

## Testing

```sh
blood check .    # ok: check
blood test .     # ok listed=0 picked=15 executed=15 passed=15 failed=0 skipped=0 refused=0
blood lint .     # ok: 0 lint findings
```

`tests/geodesy_tests.blood` holds four fixture-driven tests (reading
`tests/fixtures/web_mercator.json`, generated by the independent Python
reference `tests/fixtures/generate_fixtures.py`; see
`tests/fixtures/NOTES.md`), contract tests for wrapping/clamping/degenerate
inputs, four seeded `std.Tape` property tests (8 cases per seed by default):
`tile_of` flooring consistency, longitude/latitude monotonicity, tile
bounds/center round-trip and ordering, and radius-box ordering/proportionality;
plus the readme example.

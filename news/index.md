# Changelog

## fishr 0.4.0

Skeletons and ROI meshes now have the correct scale again after a change
on the fish2 neuprint server. **All users of
[`read_fish_neurons()`](https://flyconnectome.github.io/fishr/reference/read_fish_neurons.md)
or
[`fish_roi_meshes()`](https://flyconnectome.github.io/fishr/reference/fish_roi_meshes.md)
should upgrade**: with earlier versions both functions now return
coordinates about 16x too large.

### What’s Changed

- Fix the scale of
  [`read_fish_neurons()`](https://flyconnectome.github.io/fishr/reference/read_fish_neurons.md)
  and
  [`fish_roi_meshes()`](https://flyconnectome.github.io/fishr/reference/fish_roi_meshes.md).
  Since September 2026 the fish2 neuprint server returns skeletons and
  ROI meshes in nm rather than 16 x 16 x 15 nm voxels, so earlier
  versions of fishr give the wrong result for every value of `units`.
  Skeleton radii are now converted along with the coordinates. By
  [@jefferis](https://github.com/jefferis) in
  <https://github.com/flyconnectome/fishr/pull/10>
- [`read_fish_neurons()`](https://flyconnectome.github.io/fishr/reference/read_fish_neurons.md)
  reads the skeleton units from the `skeletonCoordinateResolutionNm`
  field of the neuprint `Meta` node, assuming 16 x 16 x 15 nm voxels
  when it is absent. By [@jefferis](https://github.com/jefferis) in
  <https://github.com/flyconnectome/fishr/pull/12>
- [`fish_soma_side()`](https://flyconnectome.github.io/fishr/reference/fish_somapos.md)
  implements `method = "manual"`, which reads the neuprint `somaSide`
  column. The default `method = "auto"` now uses `somaSide` first, then
  `instance`, then `position`, so some bodies may be assigned a
  different side than before. By
  [@jefferis](https://github.com/jefferis)
- [`fish_ids()`](https://flyconnectome.github.io/fishr/reference/fish_ids.md)
  accepts a single string of comma or space separated ids, e.g. pasted
  from neuroglancer. Round numeric ids such as 100000 are no longer
  returned in scientific notation (`"1e+05"`). By
  [@jefferis](https://github.com/jefferis) in
  <https://github.com/flyconnectome/fishr/pull/8>
- Re-export
  [`flyem_shorten_url()`](https://natverse.org/malevnc/reference/flyem_shorten_url.html)
  and
  [`flyem_expand_url()`](https://natverse.org/malevnc/reference/flyem_shorten_url.html)
  from malevnc. By [@jefferis](https://github.com/jefferis) in
  <https://github.com/flyconnectome/fishr/pull/8>
- Fix
  [`fish_somapos()`](https://flyconnectome.github.io/fishr/reference/fish_somapos.md)
  error when none of the bodies has a soma location; it now returns rows
  of `NA`. Metadata with only a `tosomaLocation` column is also
  accepted. By [@jefferis](https://github.com/jefferis) in
  <https://github.com/flyconnectome/fishr/pull/11>

## fishr 0.3.0

Several new features including a L/R-side classifier, soma-position
helpers and a unified xyz coordinate converter, plus DVID body lookup at
points.

### What’s Changed

- Add
  [`fish_point_side()`](https://flyconnectome.github.io/fishr/reference/fish_point_side.md)
  to predict the L/R/M side of points in fish2 space by applying
  [`mirror_fish()`](https://flyconnectome.github.io/fishr/reference/mirror_fish.md)
  and measuring the signed y displacement across the midline; supports
  `units = "nm" / "raw" / "emraw" / "microns"`, a configurable midline
  `threshold` and `rval = "side" / "distance"`. By
  [@jefferis](https://github.com/jefferis) in
  <https://github.com/flyconnectome/fishr/pull/4>
- Add
  [`fish_somapos()`](https://flyconnectome.github.io/fishr/reference/fish_somapos.md)
  and
  [`fish_soma_side()`](https://flyconnectome.github.io/fishr/reference/fish_somapos.md)
  for soma queries against fish2 metadata.
  [`fish_somapos()`](https://flyconnectome.github.io/fishr/reference/fish_somapos.md)
  returns an Nx3 matrix of soma positions (preferring `somaLocation`,
  falling back row-wise to `tosomaLocation`) in the requested units;
  [`fish_soma_side()`](https://flyconnectome.github.io/fishr/reference/fish_somapos.md)
  classifies the logical side of each body via `auto` / `instance`
  (`_L`/`_R`/`_M`/`_U` suffix) / `position`
  ([`fish_point_side()`](https://flyconnectome.github.io/fishr/reference/fish_point_side.md)
  on the soma), with `manual` reserved for a future `somaSide` column.
  By [@jefferis](https://github.com/jefferis) in
  <https://github.com/flyconnectome/fishr/pull/4>
- Add
  [`fish_coords()`](https://flyconnectome.github.io/fishr/reference/fish_coords.md)
  as a single public converter between fish2’s voxel scales: nm, raw
  (the (16, 16, 15) nm grid stored in neuprint’s `somaLocation` and
  accepted by the DVID `segmentation/labels` endpoint), emraw (the (8,
  8, 30) nm acquisition grid used in Clio / Neuroglancer URLs) and
  microns. `as_character = TRUE` returns `"x,y,z"` strings via
  [`nat::xyzmatrix2str()`](https://rdrr.io/pkg/nat/man/xyzmatrix.html).
  By [@jefferis](https://github.com/jefferis) in
  <https://github.com/flyconnectome/fishr/pull/7>
- Add
  [`fish_xyz2bodyid()`](https://flyconnectome.github.io/fishr/reference/fish_xyz2bodyid.md)
  to look up the segmentation body id at each 3D point via
  [`malevnc::manc_xyz2bodyid()`](https://natverse.org/malevnc/reference/manc_xyz2bodyid.html),
  returning character ids. Default `units = "emraw"` matches the typical
  interactive case of pasting coordinates from a fish2 neuroglancer URL;
  `raw`, `nm` and `microns` are also accepted. By
  [@jefferis](https://github.com/jefferis) in
  <https://github.com/flyconnectome/fishr/pull/7>
- Fix `fish_neuprint_meta(NULL)` to return the same soma-related columns
  (`somaLocation`, `nsoma`, `somaSide`, …) as `fish_neuprint_meta(ids)`
  by passing the full `possibleFields` list to
  [`neuprintr::neuprint_get_meta()`](https://natverse.org/neuprintr/reference/neuprint_get_meta.html)
  on the all-bodies code path. By
  [@jefferis](https://github.com/jefferis) in
  <https://github.com/flyconnectome/fishr/pull/4>
- Refactor
  [`fish_point_side()`](https://flyconnectome.github.io/fishr/reference/fish_point_side.md)
  and
  [`fish_somapos()`](https://flyconnectome.github.io/fishr/reference/fish_somapos.md)
  to delegate unit conversion to
  [`fish_coords()`](https://flyconnectome.github.io/fishr/reference/fish_coords.md)
  (and both gain `"emraw"` as a `units` value).
  [`fish_somapos()`](https://flyconnectome.github.io/fishr/reference/fish_somapos.md)
  now returns matrices with natverse-standard uppercase `X`/`Y`/`Z`
  column names. By [@jefferis](https://github.com/jefferis) in
  <https://github.com/flyconnectome/fishr/pull/7>

## fishr 0.2.0

First versioned release with a NEWS file.

### What’s Changed

- Add
  [`fish_clio_annotations()`](https://flyconnectome.github.io/fishr/reference/fish_clio_annotations.md)
  to read live Clio body annotations for fish2 (wraps
  [`malevnc::manc_body_annotations()`](https://natverse.org/malevnc/reference/manc_body_annotations.html))
  by [@jefferis](https://github.com/jefferis) in
  <https://github.com/flyconnectome/fishr/pull/2>
- Add
  [`mirror_fish()`](https://flyconnectome.github.io/fishr/reference/mirror_fish.md)
  and the underlying `fish2_mirror_reg` thin plate spline registration
  for mirroring across the fish2 midline. Ported from Philipp Schlegel’s
  [navis-fishbrains](https://github.com/schlegelp/navis-fishbrains)
  landmarks; `data-raw/fish2_mirror_reg.R` recreates the registration
  from the upstream CSV. Verified against
  `navis.mirror_brain(template = "Fish2", mirror_axis = "y")` to
  sub-nanometre precision. By [@jefferis](https://github.com/jefferis)
  in <https://github.com/flyconnectome/fishr/pull/3>
- Stylise the dataset name as lowercase `fish2` throughout docs and
  titles
- Doc polishing and pkgdown reference index cleanup

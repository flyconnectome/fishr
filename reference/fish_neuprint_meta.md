# Fetch neuprint metadata for fish2 neurons

Fetch neuprint metadata for fish2 neurons

## Usage

``` r
fish_neuprint_meta(
  ids = NULL,
  conn = NULL,
  roiInfo = FALSE,
  simplify.xyz = TRUE,
  ...,
  dataset = fish_default_dataset()
)
```

## Arguments

- ids:

  Body ids, a query string (see
  [`fish_ids`](https://flyconnectome.github.io/fishr/reference/fish_ids.md)),
  or `NULL` to return all bodies known to neuprint.

- conn:

  Optional, a `neuprint_connection` object. Defaults to
  [`fish_neuprint`](https://flyconnectome.github.io/fishr/reference/fish_neuprint.md)
  to ensure that the query targets fish2.

- roiInfo:

  Whether to include ROI information (default `FALSE`).

- simplify.xyz:

  Whether to simplify columns containing XYZ locations to a simple
  `"x,y,z"` format (default `TRUE`).

- ...:

  Additional arguments passed to
  [`neuprint_get_meta`](https://natverse.org/neuprintr/reference/neuprint_get_meta.html).

- dataset:

  The name of the dataset as reported in Clio (default `"fish2"`).

## Value

A data.frame with one row for each unique input id and `NA`s for all
columns except `bodyid` when neuprint holds no metadata.

## See also

[`manc_neuprint_meta`](https://natverse.org/malevnc/reference/manc_neuprint_meta.html)

Other data-queries:
[`fish_connection_table()`](https://flyconnectome.github.io/fishr/reference/fish_connection_table.md),
[`fish_ids()`](https://flyconnectome.github.io/fishr/reference/fish_ids.md),
[`fish_somapos()`](https://flyconnectome.github.io/fishr/reference/fish_somapos.md),
[`register_fish_coconat()`](https://flyconnectome.github.io/fishr/reference/register_fish_coconat.md)

## Examples

``` r
# \donttest{
head(fish_neuprint_meta("RGC"))
#> Warning: Clio dataset lookup failed; falling back to baked-in neuprint settings for `fish2`. Clio-backed functionality may be unavailable in this session.
#>      bodyid post pre downstream upstream synweight axonIn dendriteIn axonOut
#> 1 112158645   44 280        294       44       338     34         10     294
#> 2 100044191   24 112        119       24       143     18          6     119
#> 3 100046022   21 194        202       21       223     19          2     202
#> 4 100047362   10  16         16       10        26      3          7      16
#> 5 100061403   36 168        177       36       213     34          2     177
#> 6 100063360   55 309        334       55       389     52          3     334
#>   dendriteOut nsoma connectivityTypeV11 group  name somaSide    statusLabel
#> 1           0     0                <NA>     0 RGC_R     <NA> Sensory Anchor
#> 2           0     0                <NA>     0 RGC_R     <NA> Sensory Anchor
#> 3           0     0                <NA>     0 RGC_R     <NA> Sensory Anchor
#> 4           0     0                <NA>     0 RGC_R     <NA> Sensory Anchor
#> 5           0     0                <NA>     0 RGC_R     <NA> Sensory Anchor
#> 6           0     0                <NA>     0 RGC_R     <NA> Sensory Anchor
#>   type proposedType perNodeSc rootSide keywords class comment somaLocation
#> 1  RGC         <NA>        NA        L     <NA>  <NA>    <NA>             
#> 2  RGC         <NA>        NA        L     <NA>  <NA>    <NA>             
#> 3  RGC         <NA>        NA        L     <NA>  <NA>    <NA>             
#> 4  RGC         <NA>        NA        L     <NA>  <NA>    <NA>             
#> 5  RGC         <NA>        NA        L     <NA>  <NA>    <NA>             
#> 6  RGC         <NA>        NA     <NA>     <NA>  <NA>    <NA>             
#>   somaId somaVoxels zapbenchId closestLandmarkDistanceMicrons nmfOverlap
#> 1     NA         NA         NA                             NA         NA
#> 2     NA         NA         NA                             NA         NA
#> 3     NA         NA         NA                             NA         NA
#> 4     NA         NA         NA                             NA         NA
#> 5     NA         NA         NA                             NA         NA
#> 6     NA         NA         NA                             NA         NA
#>   nmfTraceId tosomaLocation status  voxels  soma
#> 1         NA           <NA> Anchor 8875806 FALSE
#> 2         NA           <NA> Anchor 5430487 FALSE
#> 3         NA           <NA> Anchor 5945526 FALSE
#> 4         NA           <NA> Anchor 3220594 FALSE
#> 5         NA           <NA> Anchor 7070914 FALSE
#> 6         NA           <NA> Anchor 8442180 FALSE
# }
```

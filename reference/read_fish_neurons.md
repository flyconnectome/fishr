# Read neuron skeletons via neuprint

Read neuron skeletons via neuprint

## Usage

``` r
read_fish_neurons(
  ids,
  connectors = FALSE,
  units = c("nm", "raw", "microns"),
  heal.threshold = Inf,
  conn = NULL,
  ...,
  dataset = fish_default_dataset()
)
```

## Arguments

- ids:

  Body ids in any form compatible with
  [`fish_ids`](https://flyconnectome.github.io/fishr/reference/fish_ids.md).

- connectors:

  Whether to fetch synaptic connections for the neuron (default `FALSE`
  in contrast to
  [`neuprint_read_neurons`](https://natverse.org/neuprintr/reference/neuprint_read_neurons.html)).

- units:

  Units of the returned neurons: `"nm"` (default), `"raw"` (16 x 16 x 15
  nm voxels) or `"microns"`. Node radii are scaled by the x voxel size
  (16 nm) for `"raw"`.

- heal.threshold:

  The threshold for healing disconnected skeleton fragments. The default
  of `Inf` ensures that all fragments are joined together.

- conn:

  Optional, a `neuprint_connection` object. Defaults to
  [`fish_neuprint`](https://flyconnectome.github.io/fishr/reference/fish_neuprint.md)
  to ensure that the query targets fish2.

- ...:

  Additional arguments passed to
  [`neuprint_read_neurons`](https://natverse.org/neuprintr/reference/neuprint_read_neurons.html).

- dataset:

  The name of the dataset as reported in Clio (default `"fish2"`).

## Value

A [`neuronlist`](https://rdrr.io/pkg/nat/man/neuronlist.html) object
containing one or more neurons.

## Details

Since September 2026 the fish2 neuprint server returns skeletons with
coordinates and radii in nm (previously they were in 16 x 16 x 15 nm
voxels). The skeleton units are read from the
`skeletonCoordinateResolutionNm` field of the neuprint `Meta` node; when
this is absent (older releases) skeletons are assumed to be in 16 x 16 x
15 nm voxels.

## See also

[`manc_read_neurons`](https://natverse.org/malevnc/reference/manc_read_neurons.html),
and nat functions including
[`neuron`](https://rdrr.io/pkg/nat/man/neuron.html),
[`neuronlist`](https://rdrr.io/pkg/nat/man/neuronlist.html).

Other 3d-meshes-skeletons:
[`fish_roi_meshes()`](https://flyconnectome.github.io/fishr/reference/fish_roi_meshes.md),
[`fish_rois()`](https://flyconnectome.github.io/fishr/reference/fish_rois.md),
[`read_fish_meshes()`](https://flyconnectome.github.io/fishr/reference/read_fish_meshes.md)

## Examples

``` r
# \donttest{
rgcsk3 <- read_fish_neurons(fish_ids("RGC")[1:3])
#> Warning: Clio dataset lookup failed; falling back to baked-in neuprint settings for `fish2`. Clio-backed functionality may be unavailable in this session.
#> Warning: Clio dataset lookup failed; falling back to baked-in neuprint settings for `fish2`. Clio-backed functionality may be unavailable in this session.
plot(rgcsk3, WithNodes=FALSE)

# }
```

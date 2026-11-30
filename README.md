# geoarrow-go
GeoArrow Extension Types for https://github.com/apache/arrow-go

## Development

Conformance tests read the reference example files from
[geoarrow-data](https://github.com/geoarrow/geoarrow-data), included as a git
submodule at `testdata/geoarrow-data`

```sh
git clone --recurse-submodules <repo>
# or, in an existing clone:
git submodule update --init
```

To update the fixtures, check out a new tag inside the submodule and commit the
updated submodule pointer.

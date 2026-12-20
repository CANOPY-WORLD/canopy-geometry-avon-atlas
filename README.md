# Avon catchment geometry atlas

Version **v1.0.0** contains the display data for the Bristol Avon catchment, the Cam and Wellow brooks, Bath, Bristol and the Severn estuary. The 14,795 data files are byte-for-byte copies from [the public Avon viewer snapshot](https://github.com/SRST-by722/canopy-geometry-avon/tree/8bf3d6731232d2ceddaa46ed224e0e088914c4fd). The snapshot includes the matching viewer, tile indices, [export tools](https://github.com/SRST-by722/canopy-geometry-avon/tree/8bf3d6731232d2ceddaa46ed224e0e088914c4fd/tools) and instructions.

| Paths | Contents |
| --- | --- |
| `terrain`, `realm`, `coast` | Ground relief, mapped land and water, channels and tidal outlines |
| `buildings`, `building-evidence`, `aprons` | Building models, height provenance and ground connections |
| `details`, `atlas`, `districts` | Vegetation, street furniture, distant views and map sheets |
| `find`, `context`, `checks` | Search records, local labels and survey coverage |

Use the [data endpoint](https://srst-by722.github.io/avon-catchment-geometry-atlas/) with matching index entries, or pin a commit from the [release tags](https://github.com/SRST-by722/avon-catchment-geometry-atlas/tags). Check the decoded length and SHA-256 before using a tile. The display includes inferred geometry. The terrain and water layers have been processed for visualisation.

See [data credits and reuse](SOURCES.md) and the [complete methods and attribution record](https://github.com/SRST-by722/canopy-geometry-avon/blob/8bf3d6731232d2ceddaa46ed224e0e088914c4fd/SOURCES.md).

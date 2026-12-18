# Geo Lab

Reproducible experiments in geospatial observation and mapping. The lab turns
bounded remote-sensing, terrain and mapping workloads into correctness
evidence, measurements and adoption decisions for named consumers.

Geo Lab studies satellite, aircraft and drone imagery, GIS and terrain
products, maps, and geo foundation models. It asks whether sensor, coordinate
reference system, vertical datum, units, date and resolution information
actually reach embeddings, maps and derived products, and whether those
products match independent references.

## Current state

This repository is a planning skeleton. There is no executable experiment and
no retained run evidence yet. Work stays measure-first and default-off. Vendor
write-ups, X posts and marketing figures are related work, not lab results, and
are never imported as targets.

The first lane logs Locamage's Finch 1 write-up as related work and defines a
comparison protocol for geospatial foundation-model embeddings on frozen public
tasks. No model adapter is added until that protocol is specified and reviewed,
and until a pinned runnable model or API identity exists.

A second lane logs a public USGS lidar profile tool as related work and defines
a transfer check: elevations, slopes and coverage flags derived from public
lidar or DEM products must keep their declared reference system, datum and
units, and must be checked against an independent read of the same product.

## Ownership

| Repository | Owns |
| --- | --- |
| **Geo Lab** | Geospatial fixtures, research adapters, provenance and product-transfer checks, derived-product comparisons against independent references, measurement protocols and retained evidence |
| Named consumers | Operational mapping, product practice and whether to adopt a lab finding |

The lab does not own a satellite, a GIS vendor, model weights, a survey
license, or any flight, safety or regulatory certification. A lab report is
evidence for a consumer decision, not authority to change a product or to
certify a map or a survey.

Perception Lab retains close-range RGB and depth work and plant geometry.
Maker Lab retains design-to-build and fabrication checks. Data Lab retains
corpus lineage and selection. Inference Lab retains model-execution
measurements. Environment Lab retains task and checker contracts.

## Start here

- [Experiment and evidence protocol](docs/experiment-protocol.md)
- [Roadmap](docs/roadmap.md)
- [OpenSpec change structure](openspec/README.md)

Generated runs belong in ignored `runs/`; compact reviewed records belong in
`evidence/`. New experiments use the OpenSpec change structure. No experiment
adapter or harness is added until its change is reviewed.

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your
option.

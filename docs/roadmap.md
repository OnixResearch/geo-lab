# Research roadmap

## 1. Keep the lab a planning and evidence surface

Write the charter, protocol and first related-work notes before any adapter or
harness. Do not treat a vendor write-up, an X post or a marketing figure as a
lab result. Do not import those figures as targets.

## 2. Define the geospatial foundation-model comparison protocol

The first research lane is a default-off protocol: on a frozen set of public
tasks and splits, with the encoder identity, readout class and patch-size
policy declared in advance, how do pinned embeddings compare with independently
re-run baselines, and do sensor, resolution, date and coordinate provenance
survive into the embeddings and the reports?

Locamage's Finch 1 write-up is related work for this lane. That account is a
prompt for the protocol, not a source of numeric targets, and it is not a
reason to depend on an unpinned or invitation-only API. No adapter is added
until the protocol is reviewed and a pinned runnable model or API identity
exists.

## 3. Define the terrain profile-transfer check

The second lane is a default-off check on public USGS lidar or DEM products:
for a frozen path or polygon, do reported elevations, slopes and coverage
flags carry the declared coordinate reference system, vertical datum and
units, and do they match an independent read of the same product? Missing
tiles and no-data regions are unsupported, not silent fills.

The CutSheetRX app, which its author presents as a USGS lidar drainage and
profile viewer, is related work for this lane. The app's own page calls the
output an estimate, not a survey. That notice is a prompt for the check, not a
workload to automate against the vendor's interface.

## 4. Extend only for named consumers

| Area | First useful question |
| --- | --- |
| Geo foundation models | Under a frozen public task set, which pinned embeddings and readouts actually beat independently re-run baselines, and which sensor or resolution cases are unsupported? |
| Terrain and GIS products | Which elevations, slopes and coverage flags disagree with the source product once CRS, datum and units are held fixed? |
| Multi-sensor provenance | When two sensors describe the same place, which assumptions about date, resolution and alignment reach the combined product unchanged? |
| Derived maps | Does a land-cover, flood, burn or similar map stay consistent with its stated imagery identity and independent references? |

Each new lane needs a named consumer, a pinned baseline, independent
correctness conditions and finite resource limits. The lab does not invent
satellites, survey hardware or vendor accounts.

No roadmap item creates a production dependency, a survey procedure or a
qualification automatically.

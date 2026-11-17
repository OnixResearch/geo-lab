# Experiment protocol

## Evidence classes

Keep source inspection, related-work notes, authored fixtures, provenance
transfer checks, derived-product comparisons, and independent reference
measurements distinct. A vendor write-up or X post can motivate a lane. It is
not a lab measurement and it does not supply a target.

There is no passing experimental result until a reviewed adapter or harness
executes against a frozen fixture. The planning skeleton in this repository
establishes questions and publication rules only.

## Exact inputs before comparisons

A comparable run identifies the lab source revision, dirty-tree disposition,
imagery or terrain product identities, and the assumptions used. Product
identity includes collection or tile identifiers, sensor, acquisition date or
date range, ground resolution, coordinate reference system, vertical datum and
units where those apply. For model work it also includes checkpoint or API
revision, readout class, patch-size policy and the frozen task splits. A
product name or moving branch name alone is insufficient.

Unknown fields stay unknown. A development run with incomplete provenance may
help debugging but cannot become a qualified comparison by adding a label
later. Fields that do not apply to a paperwork-only check are explicitly
inapplicable, not invented sensor or survey identities. Identifiers and
measurements are different facts.

## Provenance and product transfer

The first correctness gate is transfer. Every assumption used to accept a
geospatial result must appear, with the same meaning, in the embeddings, maps
or derived products and in the settings that would actually be used. That
includes sensor, resolution, acquisition date, coordinate reference system,
vertical datum and units. A setting that is implied, defaulted, silently
reprojected, or left to the operator is a miss, not a pass.

A disagreement between a source product and a derived profile or map, such as
a path analyzed in one vertical datum and reported in another, or a no-data
hole filled without a coverage flag, is a failed transfer even if no field
survey is run. Physical or surveyed measurement, when it is later in scope, is
a separate evidence class. It may confirm or contradict the issued product; it
does not replace the paperwork and source-product check.

## Correctness before leaderboard scores

Freeze the fixture, the assumption list, the task splits, the readout and
patch-size policy, and the pass-or-fail rule before looking at results.
Required transfer and consistency gates pass before any accuracy, speed, cost
or throughput claim.

No score, lead, mean, resolution, frame count, or other figure from a vendor
write-up or X post is used as a threshold or as a lab result. A published
number from another paper is not a substitute for an independently re-run
baseline under the same protocol. Report complete populations, including
unsupported, incomplete and failed transfers. A missing tile, a missing split
or an unpinned model identity cannot disappear from the denominator.

## Physical measurements

Flights, drone sorties and field surveys are out of scope until a reviewed
change says otherwise. When they are added, predeclare the instrument, the
reference measurements, trial count, inspection method and decision
thresholds. Retain the issued product settings and the settings that were
actually used. A successful field check does not excuse a failed transfer
check. An untested region, sensor or setting is unsupported, not implied
success.

## Publication

Write each run to a new caller-selected directory under ignored `runs/`; never
overwrite an earlier trial. Retain inputs and provenance, transfer outcomes,
raw samples when measured, and a human-readable summary. Publish `COMPLETE`
last. Always read the report's outcome separately from the marker. Publication
completeness is not experiment success.

Commit only compact reviewed evidence with exact provenance and limitations.
Private imagery, credentials, vendor accounts and raw sensor logs stay outside
source. Report which commands and cohorts actually ran.

# SWYNEX Network Log Analysis

This repository documents an analysis of supplied network log data from a fictional authorized practice lab.

## Scope

- 24 event records across 6 fields
- Assets: `LAB-01`, `LAB-02`, and `LAB-03`
- No real systems or production environments were accessed
- Results describe the supplied data only

## Included Analysis Areas

The supplied analysis covers:

- Asset-level alert counts by severity
- Decision counts grouped by asset
- Event-level validation and review details
- Data quality checks and documented assumptions
- Explicit limitations for findings that cannot be confirmed from the available fields

## Interpretation

The supplied `decision` field contains `allow`, `deny`, and `review` values as recorded. These values are not evidence that an alert is a true or false positive. A candidate false-positive review requires supporting policy context and rule expectations that are not present in the provided data.

## Validation

Validation checks confirm that the sample contains 24 unique event records, 6 required fields, and no blank cells. Invalid or missing values are reported rather than silently corrected.

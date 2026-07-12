# Data Quality Report

## Import status

- Master rows: 4,871.
- Review/flagged rows: 98.
- Duplicate-review rows: 14.
- Validation checks in the workbook report record conservation and unique identifiers.

## Known issues

- Provisional historical schools may lack city, county, region, governance, mascot, or active/defunct status.
- City rankings are unavailable because city metadata is not populated consistently.
- Blank classifications may be legitimate for early or single-division championships.
- Historical classification formats vary and must not be forced into modern classes.
- Non-school records such as cancellations, unknown champions, and vacated titles require explicit treatment.
- Potential duplicates are retained pending manual review.
- Shared titles are school-title rows, so school-title counts can exceed championship-event counts.

## Normalization assumptions

- Stable SchoolIDs and RecordIDs are authoritative.
- Existing certain crosswalk mappings are used.
- Punctuation, whitespace, and capitalization may be normalized for search.
- Similar names are not merged without a documented crosswalk relationship.
- Missing values remain missing.

## Publication policy

Verified and profile-incomplete school championships may be public with clear status handling. Internal duplicate keys, review commentary, and source coordinates remain administrative.

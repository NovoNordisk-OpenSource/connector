## Release summary

This is an update of 'connector' from 1.0.0 to 1.1.0. See `NEWS.md` for the full list of changes. In short:

* `connectors()` and `nested_connectors()` are now S7 classes, compatible with S7 1.0.0.
* `connect()` now names the datasource that failed to connect.
* New `fs_ignore_case` option, and clearer file lookup messages for `ConnectorFS`.
* Fix for a test failure on R-devel, where `getNamespaceName()` returns unnamed strings.
* The function `datasources()`, deprecated in 1.0.0, is removed (replaced by `list_datasources()`).

## R CMD check results

0 errors | 0 warnings | 0 notes

Checked with `devtools::check(cran = TRUE)` on:

* macOS (aarch64), R 4.6.2

## Reverse dependencies

The reverse dependencies on CRAN are 'clinTrialData', 'connector.databricks' and 'connector.sharepoint'.
None of them uses the removed `datasources()` function.

* 'connector.databricks' and 'connector.sharepoint': their test suites pass with this version (tests that need credentials for the remote services are skipped).
* 'clinTrialData': no use of the removed function.

## Notes

* 'ADAM': Analysis Data Model, it is a Clinical Data Interchange Standards Consortium standard for submitting analysis data to the Food and Drug Administration.
* 'SDTM': Study Data Tabulation Model, SDTM provides a standard for organizing and formatting data to streamline processes in collection, management, analysis and reporting.

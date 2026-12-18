# report-file-upload Specification

## Purpose

Provide an API for retrieving full report data and calculated analysis status
by report ID.

CycloneDX upload requirements are documented in
[upload-cyclonedx-api](../upload-cyclonedx-api/spec.md).

## Requirements

### Requirement: Full Report Retrieval API

The system SHALL provide an API endpoint to retrieve full report data by report
ID, returning the report data and calculated analysis status as separate fields
in a structured response.

#### Scenario: Get full report by ID

- WHEN a client calls GET /api/v1/reports/{id} with a valid report ID
- THEN the API returns a JSON object with two fields: report and status
- AND the report field contains the full report data as a JSON object with all
  report fields: _id, input, output, info, and metadata
- AND the status field contains the calculated analysis status as a string
  value
- AND the status value is one of: completed, queued, sent, expired, failed,
  pending, or unknown
- AND the status is calculated using the same logic as the getStatus() method
  in ReportRepositoryService
- AND the status field is included even when the report data is incomplete
- AND the report data is returned without modification

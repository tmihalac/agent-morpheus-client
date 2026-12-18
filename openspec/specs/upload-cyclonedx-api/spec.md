<!--
SPDX-FileCopyrightText: Copyright (c) 2026, Red Hat Inc. & AFFILIATES. All rights reserved.
SPDX-License-Identifier: Apache-2.0
Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at
http://www.apache.org/licenses/LICENSE-2.0
Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

# upload-cyclonedx-api Specification

## Purpose

Accept CycloneDX 1.6 and 1.7 single-component SBOMs through one upload endpoint
for vulnerability analysis.

## Requirements

### Requirement: CycloneDX File Upload Endpoint

The system SHALL provide a REST endpoint at
POST /api/v1/products/upload-cyclonedx. The endpoint SHALL accept multipart form
data containing a CVE ID, a CycloneDX JSON file, and optional credentials
secretValue and userName for private repository access.

The endpoint SHALL parse the uploaded file, validate its structure, validate
the CVE ID against the official pattern ^CVE-[0-9]{4}-[0-9]{4,19}$, create a
report with an SBOM report ID, and queue the report for analysis. The generated
SBOM identifier SHALL use the sanitized name from metadata.component.name, the
optional metadata.component.version, and a timestamp. The report metadata SHALL
contain the SBOM name as sbom_name.

The endpoint SHALL validate and store optional credentials when provided, then
inject the stored credential ID into the generated report. Credential
validation failures SHALL return HTTP 400 with an error field. Credential
storage failures SHALL return HTTP 500 with an error field.

An accepted upload SHALL return HTTP 202 with report data. Validation failures
SHALL return HTTP 400 with field-specific errors. Queue capacity failures SHALL
return HTTP 429.

The endpoint SHALL create a product entry only after report construction,
persistence, and queue submission succeed. A failed parse or report
construction SHALL NOT persist a product or an orphan report for that attempt.

When metadata.component.version is present, the product SHALL use that value.
When it is absent, the product SHALL use an empty string as its version.

For structured SBOM metadata failures, each sbomValidationIssues entry SHALL
include code, configuredProperty, and expectedLabels. expectedLabels SHALL
contain the configured keys resolved from the backend property named by
configuredProperty. Human-readable errors SHALL state which source metadata is
missing and SHALL NOT consist solely of "SBOM metadata validation failed".

#### Scenario: Successful file upload and queuing

- WHEN a user submits a valid CVE ID and a valid CycloneDX JSON file containing
  metadata.component.name
- THEN the system parses and validates the file
- AND extracts the SBOM name
- AND generates an SBOM identifier from the name, optional version, and a
  timestamp
- AND creates report data with the generated ID and sbom_name metadata
- AND queues the report for analysis
- AND persists the accepted product
- AND returns HTTP 202 with the report data

#### Scenario: Successful upload with credentials

- WHEN a user submits a valid CycloneDX file with secretValue and optional
  userName
- THEN the system validates and stores the credential
- AND injects the stored credential ID into the generated report
- AND returns HTTP 202

#### Scenario: Post-parse validation failure does not create a product

- WHEN a file contains metadata.component.name but fails deeper report
  validation, such as missing components or source provenance
- THEN the system returns HTTP 400
- AND no new product document exists for that submission
- AND no orphan report exists for that submission

#### Scenario: Invalid JSON file rejection

- WHEN a user submits a file that is not valid JSON
- THEN the system returns HTTP 400
- AND the response maps the validation message to the file field

#### Scenario: Missing component name rejection

- WHEN a user submits valid JSON without metadata.component.name
- THEN the system returns HTTP 400
- AND the response maps the missing-field message to the file field

#### Scenario: Missing or invalid CVE ID rejection

- WHEN a user submits no CVE ID or a CVE ID that does not match
  ^CVE-[0-9]{4}-[0-9]{4,19}$
- THEN the system returns HTTP 400
- AND the response maps the validation message to the cveId field

#### Scenario: Missing file rejection

- WHEN a user submits no file
- THEN the system returns HTTP 400
- AND the response maps the validation message to the file field

#### Scenario: Missing image SBOM provenance is explicit

- WHEN a valid CycloneDX file has metadata.component.name but lacks a source
  URL, commit ID, or both
- THEN the system returns HTTP 400
- AND each sbomValidationIssues entry includes code, configuredProperty, and
  expectedLabels
- AND human-readable text identifies the missing source URL, commit ID, or
  both

### Requirement: CycloneDX Document Structure

A CycloneDX single-component SBOM SHALL:

- Set bomFormat to CycloneDX.
- Set specVersion to 1.6 or 1.7.
- Include metadata.component with a non-empty name.
- Include a components array containing packages discovered in the analyzed
  component.

The optional metadata.component fields type, version, bom-ref, purl, and
description SHALL be copied to report metadata when present. A component
without a usable package version SHALL fail report validation.

#### Scenario: Valid CycloneDX document

- WHEN a user submits a CycloneDX 1.6 or 1.7 document with metadata.component
  and a components array
- THEN the system accepts the document when all endpoint and provenance
  validation passes

#### Scenario: CycloneDX example fixture

- WHEN a user needs a complete example
- THEN the user can use
  src/test/resources/devservices/cyclonedx-sboms/nmstate-rhel8-operator.json
- AND the example contains metadata.component, source properties, and package
  components

### Requirement: CycloneDX Source Provenance

For image analysis, the backend SHALL resolve both a source repository URL and
a source commit or ref. It SHALL first inspect metadata.properties, then
accepted VCS external references and supported source purls.

Each metadata.properties entry SHALL contain a name and value. The accepted
property names SHALL come from deployment configuration. The default accepted
names are:

| Purpose | Accepted property names |
|--------|--------------------------|
| Source repository URL | image.source-location, io.openshift.build.source-location, upstream-source-url, org.opencontainers.image.source |
| Source commit or ref | image.source.commit-id, io.openshift.build.commit.id, upstream-source-ref, org.opencontainers.image.revision |

When Syft prefixes a label with syft:image:labels:, the backend SHALL accept
the property with or without that prefix. A VCS external reference SHALL use
type vcs and a source URL. Supported source purls SHALL provide enough
repository and revision data to derive both values.

The upload SHALL fail with HTTP 400 when the backend cannot resolve either
required value.

#### Scenario: Syft source properties are accepted

- WHEN metadata.properties contains Syft-prefixed source URL and commit
  properties
- THEN the backend resolves both values and accepts the provenance

#### Scenario: Unprefixed source properties are accepted

- WHEN metadata.properties contains configured source property names without
  the Syft prefix
- THEN the backend resolves both values and accepts the provenance

#### Scenario: VCS external reference supplies provenance

- WHEN the component or document contains a VCS external reference with a
  supported source URL and revision
- THEN the backend uses that reference when metadata properties do not provide
  the value


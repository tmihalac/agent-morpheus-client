# upload-spdx-api Specification

## Purpose
Accept SPDX 2.3 product SBOMs and standard single-image package inventories
through one upload endpoint while preserving the existing OCI product flow.
## Requirements
### Requirement: SPDX File Upload Endpoint
The system SHALL provide a REST endpoint at `/api/v1/products/upload-spdx` that accepts multipart form data containing a vulnerability ID, an SPDX 2.3 file, and optional credentials for private repository access. The endpoint SHALL parse the uploaded file, validate its structure, validate the vulnerability ID format using the official CVE regex pattern `^CVE-[0-9]{4}-[0-9]{4,19}$`, validate and store optional credentials when provided, and return HTTP 202 with a product ID for an accepted upload. When SPDX or CVE validation fails, the endpoint SHALL return HTTP 400 with a structured error response mapping the relevant `file` and/or `cveId` fields to error messages. Credential validation and storage failures SHALL use the credential-specific error responses described below.

The endpoint SHALL support two processing modes:

- Product mode SHALL process a `DESCRIBES` product with `PACKAGE_OF` child
  components whose accepted package-manager purls start with `pkg:oci/`. It
  SHALL make one generated image-analysis processing/report attempt per
  supported OCI child; a failed attempt MAY be recorded in
  `submissionFailures`. It SHALL retain the existing unsupported-component
  submission-failure behavior.
- Single-image package mode SHALL process Syft package relationships
  (`CONTAINS` or `DEPENDENCY_OF`) and relationship-free Catalog package lists.
  It SHALL accept standard non-OCI `pkg:<type>/...` package URLs and Catalog
  `rpm:<name>@<version>` locators, normalize the packages, create one manual
  SBOM report, and create one submitted product component. The manual report
  SHALL contain empty `source_info`; package references SHALL NOT be used as
  image references or as invented source provenance.

For package-manager purls, the parser SHALL treat `PACKAGE_MANAGER` and
`PACKAGE-MANAGER` equivalently. For relationship-free documents, a non-empty
top-level `name` and at least one recognized package reference are required. A
retained package MUST have an exact name, system, and version; missing package
identity or version SHALL result in HTTP 400 with the validation error mapped to
`file`.

The endpoint SHALL extract CPE (Common Platform Enumeration) information from a
product package's `externalRefs` array where `referenceCategory` is `SECURITY`
and `referenceType` is `cpe22Type`, and store it in the product's `metadata`
field with the key `cpe`. When credentials are provided, the endpoint SHALL
validate them, store them securely, and inject the credential ID into every
generated report, including the single manual report, before submission.

For ProductEndpoint structured SBOM metadata validation errors (returned as `sbomValidationIssues` by the shared exception mapper), each issue entry SHALL include `code`, `configuredProperty`, and `expectedLabels` so clients can render deployment-specific label guidance from backend configuration instead of static frontend lists.

#### Scenario: Successful SPDX upload with CPE extraction
- **WHEN** a user submits a multipart form to `/api/v1/products/upload-spdx` with a valid vulnerability ID (matching the official CVE regex pattern `^CVE-[0-9]{4}-[0-9]{4,19}$`) and a valid SPDX JSON file containing a product package with CPE information in externalRefs
- **THEN** the system validates the vulnerability ID matches the official CVE regex pattern
- **AND** parses the file as JSON
- **AND** validates that the file contains required SPDX structure (SPDXID, relationships, packages)
- **AND** identifies the product package via DESCRIBES relationship
- **AND** selects Product mode when the product has PACKAGE_OF child components with supported OCI purls
- **AND** extracts CPE from the product package's externalRefs where `referenceCategory` is `SECURITY` and `referenceType` is `cpe22Type`
- **AND** creates a product entry with the CPE value stored in the `metadata` field with key `cpe`
- **AND** starts async processing for supported OCI components only
- **AND** makes one generated image-analysis processing/report attempt per supported OCI component, with failures recorded in `submissionFailures` when applicable
- **AND** returns HTTP 202 (Accepted) with the product ID

#### Scenario: Successful Product-mode SPDX upload without CPE
- **WHEN** a user submits a multipart form to `/api/v1/products/upload-spdx` with a valid vulnerability ID and a valid Product-mode SPDX JSON file that does not contain CPE information in the product package's externalRefs
- **THEN** the system processes the upload as described in the successful upload scenario
- **AND** creates a product entry without the `cpe` key in metadata (or with `cpe` set to null)
- **AND** the product is accessible via the products API

#### Scenario: Successful Product-mode SPDX upload with credentials
- **WHEN** a user submits a multipart form to `/api/v1/products/upload-spdx` with a valid vulnerability ID, a valid Product-mode SPDX JSON file, and optional credentials (`secretValue` and optionally `userName`)
- **THEN** the system processes the upload as described in the successful upload scenario
- **AND** validates the provided credentials (SSH private key or Personal Access Token)
- **AND** stores the credentials securely associated with the user
- **AND** injects the credential ID into every generated report created from the SPDX file before submission
- **AND** returns HTTP 202 (Accepted) with the product ID

#### Scenario: Syft single-image package extraction
- **WHEN** a user submits an SPDX 2.3 document with a DESCRIBES relationship to an OCI root, direct CONTAINS or root-connected DEPENDENCY_OF package relationships, and package-manager purls including `pkg:rpm/...` and `pkg:golang/...`
- **THEN** the parser selects Single-image package mode because the document has no PACKAGE_OF child-image flow
- **AND** extracts each analyzable package exactly once
- **AND** derives the package system from the purl type (`rpm` or `golang`)
- **AND** derives an exact version from `versionInfo`, or from the purl when `versionInfo` is absent or an SPDX unknown marker
- **AND** excludes the described OCI root from the normalized package list

#### Scenario: Relationship-free Red Hat Catalog package fallback
- **WHEN** a user submits an SPDX 2.3 document with a non-empty top-level `name`, no `relationships` field, and packages whose `externalRefs` contain `OTHER` / `PackageType` locators such as `rpm:openssl@3.0.7`
- **THEN** the parser selects Single-image package mode
- **AND** normalizes each Catalog locator to a canonical `pkg:rpm/<name>@<version>` purl with system `rpm`
- **AND** submits the package inventory as one manual SBOM report
- **AND** does not require a DESCRIBES relationship or an OCI child-image pull

#### Scenario: Legacy DESCRIBES document without analyzable component relationships is rejected
- **WHEN** a user submits an SPDX 2.3 document with a DESCRIBES relationship but neither a PACKAGE_OF child nor an analyzable CONTAINS or DEPENDENCY_OF package relationship, while the document is not a relationship-free Catalog inventory
- **THEN** the parser preserves the legacy Product-mode validation behavior
- **AND** the endpoint returns HTTP 400 (Bad Request)
- **AND** the response includes `errors.file` equal to `At least one supported component is required. Supported components are packages with a PACKAGE_OF relationship to the product that have a purl (package URL) starting with pkg:oci. No such components were found.`

#### Scenario: Standard non-OCI purls stay in the SBOM path
- **WHEN** a single-image SPDX package inventory contains valid `pkg:rpm/...`, `pkg:golang/...`, or another standard `pkg:<type>/...` reference in either `PACKAGE_MANAGER` or `PACKAGE-MANAGER` form
- **THEN** the parser accepts the reference as a package inventory entry even though it is not an OCI purl
- **AND** the upload does not send the package URL to image generation or container-image processing
- **AND** the resulting report contains the normalized package data

#### Scenario: Single-image upload creates one manual report
- **WHEN** a valid Syft or Catalog single-image package inventory is uploaded
- **THEN** the system creates one product with `submittedCount` equal to `1`
- **AND** creates one report whose `input.image.sbom_info._type` is `manual`
- **AND** stores the normalized packages in the report
- **AND** sets `input.image.source_info` to an empty collection
- **AND** returns HTTP 202 (Accepted) with the product ID

#### Scenario: Credentials are injected into the manual report
- **WHEN** a valid single-image package inventory is uploaded with valid optional credentials
- **THEN** the system validates and stores the credentials
- **AND** injects the stored credential ID into the generated manual report before saving and submitting it
- **AND** does not require source repository metadata for that report

#### Scenario: Missing package identity or version is rejected
- **WHEN** a retained single-image package has no exact name, system, or version after applying `versionInfo` and package-reference fallback
- **THEN** the parser rejects the upload
- **AND** the endpoint returns HTTP 400 (Bad Request)
- **AND** the response maps the validation message to the `file` field

#### Scenario: Relationship-free package inventory without identity is rejected
- **WHEN** a relationship-free SPDX document has a blank top-level `name` or no recognized package reference
- **THEN** the endpoint returns HTTP 400 (Bad Request)
- **AND** the response maps a message explaining that the document has no usable product identity or analyzable package inventory to the `file` field

#### Scenario: Invalid credential rejection
- **WHEN** a user submits a multipart form to `/api/v1/products/upload-spdx` with invalid credentials (e.g., malformed SSH key or invalid token format)
- **THEN** the system validates the credentials
- **AND** returns HTTP 400 (Bad Request)
- **AND** the response body is a JSON object with an `error` field containing a descriptive error message
- **AND** the error message clearly describes the credential validation failure

#### Scenario: Credential storage failure handling
- **WHEN** a user submits a multipart form to `/api/v1/products/upload-spdx` with valid credentials
- **AND** credential storage fails (e.g., database error)
- **THEN** the system returns HTTP 500 (Internal Server Error)
- **AND** the response body is a JSON object with an `error` field containing a descriptive error message
- **AND** the error message indicates that credential storage failed

#### Scenario: Invalid SPDX file rejection with field mapping
- **WHEN** a user submits a multipart form to `/api/v1/products/upload-spdx` with a file that is not valid JSON or missing required SPDX fields
- **THEN** the system returns HTTP 400 (Bad Request)
- **AND** the response body is a JSON object mapping field names to error messages
- **AND** the response includes `"file": "error message"` indicating the validation failure
- **AND** the error message clearly describes the validation failure

#### Scenario: Missing vulnerability ID rejection with field mapping
- **WHEN** a user submits a multipart form to `/api/v1/products/upload-spdx` without providing a vulnerability ID
- **THEN** the system returns HTTP 400 (Bad Request)
- **AND** the response body is a JSON object mapping field names to error messages
- **AND** the response includes `"cveId": "error message"` indicating the vulnerability ID is required
- **AND** the error message clearly describes that the vulnerability ID is required

#### Scenario: Invalid vulnerability ID format rejection with field mapping
- **WHEN** a user submits a multipart form to `/api/v1/products/upload-spdx` with a vulnerability ID that does not match the official CVE regex pattern `^CVE-[0-9]{4}-[0-9]{4,19}$`
- **THEN** the system returns HTTP 400 (Bad Request)
- **AND** the response body is a JSON object mapping field names to error messages
- **AND** the response includes `"cveId": "error message"` indicating the vulnerability ID format is invalid
- **AND** the error message clearly describes the format requirement

#### Scenario: Missing file rejection with field mapping
- **WHEN** a user submits a multipart form to `/api/v1/products/upload-spdx` without providing a file
- **THEN** the system returns HTTP 400 (Bad Request)
- **AND** the response body is a JSON object mapping field names to error messages
- **AND** the response includes `"file": "error message"` indicating the file is required
- **AND** the error message clearly describes that the file is required

#### Scenario: Multiple field validation errors
- **WHEN** a user submits a multipart form to `/api/v1/products/upload-spdx` with both an invalid vulnerability ID and an invalid file
- **THEN** the system returns HTTP 400 (Bad Request)
- **AND** the response body is a JSON object mapping field names to error messages
- **AND** the response includes both `"cveId": "error message"` and `"file": "error message"`
- **AND** each field maps to its specific validation error message

#### Scenario: Structured SBOM metadata issue entries expose configured keys
- **WHEN** ProductEndpoint returns a structured SBOM metadata validation response containing `sbomValidationIssues`
- **THEN** each issue entry includes `code`, `configuredProperty`, and `expectedLabels`
- **AND** `expectedLabels` values are resolved from the backend property named by `configuredProperty`

### Requirement: Unsupported component handling
In Product mode, when parsing an SPDX file, the system SHALL classify each
`PACKAGE_OF` component linked to the product as supported or unsupported. A
component is supported only if it has a purl (package URL) that starts with the
OCI prefix `pkg:oci/`. When locating component purls in `externalRefs`, the
parser SHALL treat `referenceCategory` values `PACKAGE_MANAGER` and
`PACKAGE-MANAGER` equivalently (SPDX 2.3 schema allows both forms). Components
with no purl or with a purl that does not start with `pkg:oci/` SHALL be
considered unsupported. The SPDX parser SHALL add unsupported components to an
`unsupportedComponents` list in the parse result. When the parse result contains
zero supported Product-mode components, the SPDX parser SHALL throw a parse error
(validation exception) and the upload endpoint SHALL return HTTP 400 (Bad
Request) with the file field mapped to the exact error message: "At least one supported component is required. Supported components are packages with a PACKAGE_OF relationship to the product that have a purl (package URL) starting with pkg:oci. No such components were found." The upload flow SHALL add each
unsupported component to the product's `submissionFailures`; each entry's
`error` field SHALL state the expected OCI purl format and its `image` field
SHALL contain the actual purl, or be empty when the purl is missing. Async component
processing SHALL run only for supported OCI components; unsupported components
SHALL NOT be sent through the pipeline. The product's `submittedCount` SHALL be
the total number of Product-mode components (supported plus unsupported).

#### Scenario: Parser accepts PACKAGE-MANAGER referenceCategory for component purls
- **WHEN** the SPDX parser processes a document that contains a component package with an OCI purl in `externalRefs` where `referenceCategory` is `PACKAGE-MANAGER` (hyphen form)
- **THEN** the parser SHALL extract the purl and add the component to the `components` list
- **AND** the component SHALL NOT be added to `unsupportedComponents`

#### Scenario: Parser returns unsupported components list for non-OCI purls
- **WHEN** the SPDX parser processes a document that contains a component package with a purl that does not start with `pkg:oci/` (e.g. `pkg:maven/org.foo/bar@1.0`) or a component with no purl
- **THEN** the parser SHALL NOT add that component to the `components` list
- **AND** the parser SHALL add that component to the `unsupportedComponents` list in the parse result
- **AND** the parse result SHALL include both `components` (OCI-only) and `unsupportedComponents`

#### Scenario: Unsupported components recorded in submission failures
- **WHEN** a user submits a valid SPDX file to `/api/v1/products/upload-spdx` that contains at least one supported OCI component and one or more components whose purl is missing or does not start with `pkg:oci/`
- **THEN** the system SHALL create the product with `submittedCount` equal to the total number of components (supported + unsupported) and start async processing for supported components only
- **AND** for each unsupported component, the system SHALL add an entry to the product's `submissionFailures` whose `error` field states the expected OCI purl format and whose `image` field contains the actual purl, or is empty when the purl is missing
- **AND** the product SHALL be returned with those entries in `submissionFailures` and with `submittedCount` reflecting all components when the product is fetched via the products API

#### Scenario: No supported components returns parse error
- **WHEN** the SPDX parser processes a Product-mode document in which every PACKAGE_OF component has no purl or a non-OCI purl
- **THEN** the parser SHALL throw a parse error (validation exception)
- **AND** the upload endpoint SHALL return HTTP 400 (Bad Request)
- **AND** the response body SHALL include `"file": "At least one supported component is required. Supported components are packages with a PACKAGE_OF relationship to the product that have a purl (package URL) starting with pkg:oci. No such components were found."`

#### Scenario: OCI purl with URL-encoded sha256 separator is supported
- **WHEN** the SPDX parser processes a component whose OCI purl uses a URL-encoded colon in the version segment (for example `@sha256%3A<digest>` instead of `@sha256:<digest>`)
- **THEN** the parser SHALL treat the component as supported
- **AND** the parser SHALL normalize the image reference to use an unencoded `sha256:` digest separator for downstream container pull

#### Scenario: Existing PACKAGE_OF OCI behavior is preserved
- **WHEN** the SPDX parser processes the existing product-style document with DESCRIBES, PACKAGE_OF, and OCI child purls
- **THEN** it SHALL remain in Product mode
- **AND** it SHALL preserve one generated report attempt per supported OCI child
- **AND** unsupported non-OCI or missing-purl children SHALL remain submission failures rather than entering the manual package path


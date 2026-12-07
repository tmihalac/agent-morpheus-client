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

# SBOM Requirements

ExploitIQ supports two SBOM formats for analysis requests:

| Format | Use case |
|--------|----------|
| **SPDX 2.3** | Multi-component **product** or single-image package analysis
| **CycloneDX 1.6 or 1.7** | **Single-component** analysis

## SPDX 2.3 uploads

SPDX uploads support two processing modes. The backend selects the mode from the
document relationships and package references; callers continue to use the same
multipart endpoint and fields.

### Product mode

Product mode is used for a product package identified by a `DESCRIBES`
relationship with child images linked by `PACKAGE_OF`. Each supported child
package MUST have an OCI package URL (`purl`) in `externalRefs` with
`referenceCategory` `PACKAGE_MANAGER` or `PACKAGE-MANAGER` and
`referenceType` `purl`. Supported components use the form:

`pkg:oci/<name>@sha256:<digest>?repository_url=<registry>/<path>&tag=<tag>`

The colon in the digest may also be URL-encoded as `%3A` (for example,
`@sha256%3A<digest>`). The backend makes one generated image-analysis
processing/report attempt per supported OCI child image. If an attempt fails,
the failure may be recorded in `submissionFailures`. For an unsupported child,
the failure's `error` contains the expected OCI purl format and its `image`
contains the actual purl, or is empty when the purl is missing. Components
without an OCI purl are excluded from image analysis, recorded as submission
failures, and still count toward the product's submitted component count. At
least one supported OCI child is required.

For each referenced image, source labels identifying the Git repository and
commit (or ref) remain required because the backend pulls and analyzes the
image. The accepted labels are documented below. An optional product CPE in
`externalRefs` (`referenceCategory` `SECURITY`, `referenceType` `cpe22Type`) is
stored in product metadata.

### Single-image package mode

Single-image package mode is used for a package inventory rather than a list of
OCI child images. It accepts either:

- a `DESCRIBES` root with direct `CONTAINS` or root-connected `DEPENDENCY_OF`
  package relationships, as emitted by Syft; or
- a relationship-free document with a non-empty top-level `name` and recognized
  package references, as emitted by the Red Hat Catalog.

Package references are recognized as:

- `referenceCategory` `PACKAGE_MANAGER` or `PACKAGE-MANAGER`,
  `referenceType` `purl`, and any standard `pkg:<type>/...` locator (including
  non-OCI types such as `pkg:rpm/...` and `pkg:golang/...`); or
- `referenceCategory` `OTHER`, `referenceType` `PackageType`, and a Catalog
  locator in the form `rpm:<name>@<version>`.

The backend normalizes each retained package to its name, exact version, system,
and package URL, deduplicates by SPDX ID, and excludes the described OCI root.
`versionInfo` is preferred; when it is absent or an SPDX unknown marker, the
exact version in the package URL or Catalog locator is used. A package without
an exact name, system, or version is rejected with HTTP 400 and the error is
mapped to the `file` field.

The backend submits one manual SBOM report for the complete package inventory
and creates one submitted product component. This report contains the
normalized package data, has an empty `source_info`, and does not pull an image
or claim source-repository reachability. Package URLs MUST NOT be treated as
image references: when source repository and commit metadata are absent, the
result is SBOM-only and the backend MUST NOT invent a repository, commit, branch,
or image source. Optional credentials are validated and stored as usual; the
credential ID is injected into the generated manual report before submission.

Relationship-free uploads require both a non-empty document `name` and at least
one recognized package reference. Missing product identity, an empty package
inventory, or unusable package identity/version information returns HTTP 400 with
the validation message mapped to `file`.

A document with a `DESCRIBES` relationship but neither a `PACKAGE_OF` child nor
analyzable `CONTAINS` / `DEPENDENCY_OF` package relationships remains invalid and
returns the legacy no-supported-components HTTP 400 validation. This rule does
not apply to a relationship-free Catalog document, which uses the fallback above.

### Example

See [`gitops-1.19.json`](../src/test/resources/devservices/spdx-sboms/gitops-1.19.json) for a complete SPDX 2.3 document that follows the structure below.

### Product document structure

An SPDX product SBOM MUST:

- Set `spdxVersion` to `SPDX-2.3`.
- Include a `DESCRIBES` relationship from the document to a **product** package (the product name is taken from that package).
- List **component** packages linked to the product with `PACKAGE_OF` relationships.
- Give each component an OCI package URL (`purl`) in `externalRefs` with `referenceCategory` `PACKAGE_MANAGER` or `PACKAGE-MANAGER` and `referenceType` `purl`. Supported components use the form:

  `pkg:oci/<name>@sha256:<digest>?repository_url=<registry>/<path>&tag=<tag>`

  Per the [OCI purl specification](https://github.com/package-url/purl-spec/blob/main/docs/types/definitions/oci-definition.md), the colon in the digest may also be URL-encoded as `%3A` (for example `@sha256%3A<digest>`). Both forms are accepted.

### Container image labels

The SPDX file references container images by OCI `purl`; it does not embed source-code metadata itself. For each image referenced by a component, the image MUST carry OCI labels that identify the Git source repository and commit (or ref) used to build it. During processing, Syft scans each image and reads these labels; missing labels cause that component to fail validation and be excluded from analysis.

Each image MUST include:

| Purpose | Preferred OCI label | Accepted alternatives (deployment-configurable) |
|--------|---------------------|--------------------------------------------------|
| Source repository URL | `org.opencontainers.image.source` | `image.source-location`, `io.openshift.build.source-location`, `upstream-source-url` |
| Source commit / ref | `org.opencontainers.image.revision` | `image.source.commit-id`, `io.openshift.build.commit.id`, `upstream-source-ref` |

---

## CycloneDX 1.6 or 1.7 (single component)

### Example

See [`nmstate-rhel8-operator.json`](../src/test/resources/devservices/cyclonedx-sboms/nmstate-rhel8-operator.json) for a complete CycloneDX 1.6 or 1.7 document produced by Syft from a container image scan. It includes the required `metadata.component`, source-code properties, and a populated `components` list of packages found in the image.

### Document structure

A CycloneDX single-component SBOM MUST:

- Set `bomFormat` to `CycloneDX` and `specVersion` to `1.6` or `1.7`.
- Include `metadata.component` with a non-empty `name` (typically the container image reference). Optional fields such as `type`, `version`, `bom-ref`, and `purl` are copied to report metadata when present.
- Include a `components` array listing the packages discovered in the SBOM (for example, RPMs or libraries from a Syft image scan).

### Source-code metadata

Unlike SPDX, CycloneDX carries source-code metadata directly in the document. The backend reads `metadata.properties` and requires entries for the Git repository URL and commit (or ref) of the analyzed component.

Each property is a `{ "name": "...", "value": "..." }` pair in `metadata.properties`. The backend matches property names against the configured key lists (same labels as for container images):

| Purpose | Preferred property name | Accepted alternatives (deployment-configurable) |
|--------|-------------------------|--------------------------------------------------|
| Source repository URL | `org.opencontainers.image.source` | `image.source-location`, `io.openshift.build.source-location`, `upstream-source-url` |
| Source commit / ref | `org.opencontainers.image.revision` | `image.source.commit-id`, `io.openshift.build.commit.id`, `upstream-source-ref` |

When the SBOM is generated by Syft from a container image, OCI labels are copied into `metadata.properties` with a `syft:image:labels:` prefix (for example `syft:image:labels:io.openshift.build.source-location`). The backend accepts properties with or without that prefix, so both hand-authored and Syft-generated SBOMs work.

The nmstate example shows this pattern: `metadata.properties` includes `syft:image:labels:io.openshift.build.source-location` and `syft:image:labels:io.openshift.build.commit.id`, which satisfy the source URL and commit ID requirements.

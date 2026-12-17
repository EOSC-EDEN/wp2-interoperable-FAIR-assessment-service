# Interoperable FAIR Assessment Service

The **Interoperable FAIR Assessment Service** extends F-UJI with standards-based and interoperable FAIR assessment capabilities for research data and metadata.

It supports the **OSTrails Assessment Recommended API** and the **FAIR Testing Resource Vocabulary (FTR)** to enable consistent, machine-readable assessment results and integration with other FAIR assessment tools and infrastructures.

## Features

The service supports three assessment modes:

- **Online assessment:** Assess datasets and metadata identified by URIs.
- **Offline assessment:** Assess uploaded files and packages without requiring public accessibility. Supported formats include:
  - HTML landing pages
  - JSON, XML, and RDF metadata files
  - ZIP archives
  - Research Object Crates (RO-Crates)
- **Bulk assessment:** Assess multiple online resources identified by URIs in a single request.

Offline assessments evaluate the submitted file or package content without following outgoing links.

## Interoperability

The service supports community-developed standards to facilitate the integration and exchange of FAIR assessment results:

- **OSTrails Assessment Recommended API** for standardized API interactions.
- **FAIR Testing Resource Vocabulary (FTR)** for machine-readable representation of assessment results using RDF.

## Integration

The service builds on and extends F-UJI, preserving compatibility with existing assessment workflows and APIs while introducing the new interoperable API.

Both the existing F-UJI API and the OSTrails-compliant API are made available through the service, with separate Swagger UI / OpenAPI documentation.

Since this repository does not contain any code—as the project is intended to be fully integrated into F-UJI—it only includes specific documentation and customizations.

You can find the underlying source code and base files in the main project:

[Click here for F-UJI](https://github.com/pangaea-data-publisher/fuji)

## Scope

The service focuses on interoperable FAIR assessment, offline validation of metadata and research data packages, and efficient bulk assessment of online resources.

It does not introduce new FAIR metrics or support bulk assessment of uploaded files and packages.

## Project Status

This project is under development. The specification and implementation are subject to ongoing development.
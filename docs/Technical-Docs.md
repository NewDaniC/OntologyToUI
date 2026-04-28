# Technical Docs

## Core Modules

### `src/App.jsx`

Main application orchestrator.

Responsibilities:

- bootstrap layout configuration
- discover available views
- load business model ontologies
- extract API endpoint metadata
- render the selected ontology-based screen

### `src/lib/index.js`

#### `serializeOntologies(store, url, baseIRI, contentType)`

Fetches an ontology file, parses it with `rdflib`, and extracts Turtle prefixes.

#### `findEndpoints(store, existingPrefixes)`

Builds a runtime API description from ontology content.

Returns:

- `metadata`
- `businessModels`
- `parameters`
- `outputSchema`
- `endpointPaths`

### `src/lib/queries.js`

Defines the SPARQL queries used to discover:

- metadata resources
- business models
- business model parameters
- business model output metadata

### `src/lib/utils.js`

Helper utilities for:

- Turtle prefix extraction
- SPARQL prefix extraction
- URI to endpoint path conversion
- local-name extraction
- metadata key normalization
- rdflib SPARQL SELECT execution

### `src/render/ViewOntologyRenderer.js`

Parses a UI ontology and extracts a sorted list of UI element descriptors.

Recognized element families:

- standard elements: `Label`, `Table`, `Form`, `Image`, `LiveTable`
- graph families: `Graph`, `LinePlot`, `BarPlot`, `CircularPlot`

### `src/render/components/layout/LayoutOntologyRenderer.js`

Loads fixed configuration files from `/ontologies/app/`.

Main exported functions:

- `loadLayoutOntology()`
- `discoverViews()`

### `src/render/components/ui/UIRenderer.jsx`

Dynamic dispatcher that maps extracted ontology element types to React components.

## Runtime Assumptions

- ontologies are available as public static assets
- ontology files are expressed in Turtle
- backend API routes are discoverable from the business model ontologies
- the layout ontology declares the API base URL

## Current Extension Points

- add new ontology-backed UI component types in `UIRenderer.jsx`
- add extraction logic in `ViewOntologyRenderer.js`
- add new SPARQL discovery queries in `src/lib/queries.js`
- add new ontology files under `public/ontologies/`

# Ontology Reference

This page summarizes the ontology assets currently used by the frontend.

## Five-Ontology Architecture

Located in `public/ontologies/Ontological_Framework/`:

- `OntologyToAPI-BusinessModel.ttl`
- `OntologyToAPI-Communication.ttl`
- `OntologyToAPI-ExternalCode.ttl`
- `OntologyToAPI-Metadata.ttl`
- `OntologyToUI-UserInterface.ttl`

These five files define the reusable ontology vocabulary used by the application to describe communication technologies, external code, metadata, business models, and UI element types.

## SmartLEM API Ontologies

Located in `public/ontologies/SmartLEM_API/`:

- `BusinessModels/SmartLEM-ECModels.ttl`
- `BusinessModels/SmartLEM-SimulationModels.ttl`
- `Metadata/SmartLEM-LEMMembers.ttl`
- `Metadata/SmartLEM-WeatherFromData.ttl`

These ontologies define backend-facing business operations, parameters, and metadata sources used by the UI.

## SmartLEM UI Ontologies

Located in `public/ontologies/SmartLEM_UI/`:

- `SmartLEM-AddAsset_View.ttl`
- `SmartLEM-AddMember_View.ttl`
- `SmartLEM-CreateEC_View.ttl`
- `SmartLEM-GetEC_View.ttl`
- `SmartLEM-GetLastECConsProdBalance_View.ttl`
- `SmartLEM-GetLastECMarketBalance_View.ttl`
- `SmartLEM-GetMemberAssetOperation_View.ttl`
- `SmartLEM-GetMemberConsProdBalance_View.ttl`
- `SmartLEM-GetMember_View.ttl`
- `SmartLEM-SimulateEC_View.ttl`
- `SmartLEM-WeatherGraph_View.ttl`

These files define the SmartLEM view ontologies interpreted by the rendering engine at runtime.

## Additional View Ontologies

Located in `public/ontologies/UAB/`:

- `UAB-Dashboard_View.ttl`

## App Configuration Ontologies

Located in `public/ontologies/app/`:

- `layout.ttl`
- `manifest.json`

`layout.ttl` defines application-level configuration such as layout settings, API base URL, and business ontology sources.

`manifest.json` declares the view files that should appear in the application navigation.


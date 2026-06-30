# FulcrumDeed
> Traces real property ownership through cascading holding company structures so you can see who actually owns the building

FulcrumDeed is an early-stage prototype for real estate attorneys, fund managers, and title professionals who need to untangle multi-layer LLC ownership stacks before closing. It ingests public filing data to reconstruct beneficial ownership chains and surface title risks that standard searches miss.

## Features
- Parses county recorder XML feeds to build title chain histories
- Ingests SEC beneficial ownership filings to resolve holding company structures
- Renders ownership waterfall graphs showing the full entity stack
- Detects lien priority ordering across recorded encumbrances
- Flags UCC-1 fixture filings attached to real property
- Identifies FIRPTA exposure when a foreign person or entity appears in the ownership chain

## Integrations
- County recorder XML feeds (data format varies by jurisdiction)
- SEC EDGAR beneficial ownership filings

## Architecture
The prototype is organized around a data ingestion layer that normalizes county recorder and SEC filing formats, a graph-building module that links entities across the ownership chain, and a rendering layer that outputs the resulting waterfall visualization. The codebase is early-stage — data coverage, entity resolution logic, and the rendering pipeline are all works in progress.

## Status
> 🧪 Early prototype / concept. Not production-ready.

Four zombie title chains identified during initial beta testing, but the tool has not been validated at scale or across all jurisdictions.

## License
MIT
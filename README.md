# Alfresco Search Services (Solr) to Search Enterprise (Elasticsearch/OpenSearch) Migration

Architecture guide and whitepaper for customers migrating from Alfresco Search Services (Solr) to Alfresco Search Enterprise (Elasticsearch or OpenSearch).

**Document:** [Alfresco-Solr-to-Search-Enterprise-Migration-Guide.pdf](Alfresco-Solr-to-Search-Enterprise-Migration-Guide.pdf) (22 pages, version dated 2026-12-19)

## Contents

- Executive summary and the five decisions that shape a migration
- Whitepaper: business case, benefits, costs and risks
- Current-state (Solr) and target-state (Search Enterprise) architecture, with a data-flow diagram
- Side-by-side comparison and behaviour differences to test
- Migration strategy options (blue/green recommended)
- Runbook with exit gates, cutover checklist and rollback triggers
- Sizing, security, operations and a validation framework
- Risks, readiness checklist and appendices
- Verification update: findings checked against the Alfresco Supported Platforms and Search Enterprise 5.0 documentation, including unsupported features and the zero-downtime upgrade procedure

## Status and caveats

This is a working draft. Items marked *verify* in the document come from product knowledge and have not been confirmed against the release documentation for your versions. Not yet confirmed:

- Metadata, content, path and mediation component names, and the role of ActiveMQ in indexing
- Re-indexing job names beyond `reindexByIds`
- Sizing guidance, archive-store handling and the permission model
- Search Services end-of-life dates (reported by a community forum post, not an official page)

Check version compatibility in the current Alfresco Supported Platforms pages before sizing or procuring.

## Sources

Version and configuration statements come from the Hyland documentation site (docs.hyland.com) and Alfresco documentation, read on 2026-12-19. Links are listed in the document's appendix.

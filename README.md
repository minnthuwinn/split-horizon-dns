# Split-Horizon DNS for an ISP and Office Network

**Project type:** Anonymized production infrastructure engineering case study  
**Technologies:** PowerDNS, authoritative DNS, recursive DNS, conditional forwarding, Active Directory DNS

## Problem

An ISP and its internal office network needed to resolve selected service hostnames differently. Office users needed internal IP addresses, while FTTx subscribers and Internet users needed public IP addresses. Active Directory DNS responsibilities also needed to remain separate.

## My engineering contribution

I personally designed and implemented the original split-horizon DNS architecture in production. Instead of requiring different service hostnames, I separated the DNS resolution paths:

- Office recursive DNS conditionally forwarded selected service domains to private authoritative DNS servers, returning internal IP addresses.
- ISP subscribers and Internet users resolved those same service domains through the public DNS path, returning public IP addresses from the existing public authoritative DNS provider.
- The ISP subscriber resolver also maintained a separate forwarding path for another domain group.
- Active Directory DNS responsibilities were maintained separately.

## Logical architecture

```mermaid
flowchart TD
    O["Office users"] --> OR["Office recursive DNS"]
    F["FTTx subscribers"] --> IR["ISP recursive DNS"]
    I["Internet users"] --> PR["Public recursive DNS"]
    OR -->|"Conditional forwarding: selected service domains"| PA["Private authoritative DNS"]
    IR -->|"Selected service domains: public resolution"| PUB["Existing public authoritative DNS provider"]
    PR -->|"Selected service domains: public resolution"| PUB
    PA --> INT["service.example.com → 10.20.0.50"]
    PUB --> EXT["service.example.com → 203.0.113.50"]
    IR -.->|"Other domain group"| G["Separate forwarding path"]
    AD["Separate AD DNS responsibilities"]
```

This is a simplified logical illustration, not the production topology or a captured DNS response. Hostnames and addresses are synthetic. The separate AD DNS block deliberately does not imply an unconfirmed forwarding rule. The public resolution arrows abstract the DNS delegation process.

## Design trade-offs

The design retained consistent service hostnames while allowing network-appropriate DNS answers. Separate internal and public records and forwarding rules added operational responsibility: record consistency, cache and TTL behavior, and troubleshooting from the affected network's resolution path. DNS resolution is not a substitute for network access controls and does not itself establish service availability.

## Reported result and evidence scope

The original design was implemented and used in production for approximately four years, based on my operational recollection. This is an estimate, not a measured uptime figure or an independently established deployment date. Historical verification commands and test results are not documented in the retained case material.

## Supporting documentation

- [Architecture and DNS resolution flow](docs/architecture.md)
- [Engineering decisions and operational trade-offs](docs/design-decisions.md)
- [Evidence status and suggested verification](docs/validation.md)

## Scope and confidentiality

This case documents the original production design only. Subsequent migration work is not represented as completed. Client identities, actual domain names, IP addresses, endpoints, credentials and production configurations are excluded. No measured performance, availability, failover or feature-equivalence claims are made.

# DNS architecture and resolution flow

## DNS responsibilities

The original production design separated office recursive DNS, ISP subscriber recursive DNS, private authoritative DNS, existing public authoritative DNS and Active Directory DNS responsibilities.

## Office path

For selected service domains, the office recursive resolver conditionally forwarded requests to private authoritative DNS servers. Those servers returned internal IP addresses for office access.

## ISP subscriber and Internet paths

For those same selected domains, FTTx subscribers and Internet users received public IP addresses through the public DNS resolution path. The existing public authoritative DNS provider remained responsible for the public records.

The ISP subscriber recursive DNS infrastructure also maintained a separate forwarding path for another domain group. Exact rules for that group are outside the retained documentation.

## Active Directory DNS

Active Directory DNS responsibilities remained separate. Exact AD forwarding rules and domain-controller configurations are not established in this case.

## Illustrative resolution behavior

| Query context | Example hostname | Illustrative response |
| --- | --- | --- |
| Office | service.example.com | 10.20.0.50 (internal) |
| FTTx subscriber | service.example.com | 203.0.113.50 (public) |
| Internet | service.example.com | 203.0.113.50 (public) |

These are synthetic values illustrating the reported design, not original records or captured DNS answers.

See the [logical diagram in the README](../README.md#logical-architecture) and [evidence status](validation.md).

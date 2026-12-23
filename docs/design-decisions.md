# Engineering decisions and operational trade-offs

## Consistent service hostnames

The design retained the same service hostname for office and external users instead of requiring separate service URLs.

## Conditional forwarding and existing public DNS

Selected office service domains were directed to private authoritative DNS through conditional forwarding. The public DNS records remained with the existing public provider. This allowed different answers through distinct resolution paths without claiming source-IP-based DNS views on a single server.

## Separation of DNS responsibilities

Office, ISP subscriber and Active Directory DNS were separated to address their distinct resolution requirements.

## Operational considerations

- Internal and public DNS records must be maintained consistently where the service requires it.
- Forwarding rules and DNS caching/TTL behavior need to be considered during changes.
- Troubleshooting should distinguish the affected resolution path and application connectivity.
- Network access control is independent of DNS answers; internal addresses must not be inadvertently disclosed through public DNS.

These are engineering trade-offs and considerations, not claims of recorded historical incidents or verified checks.

Lowering TTL in advance of a planned cutover is a possible change-management practice; it is not recorded as an action taken during the original implementation.

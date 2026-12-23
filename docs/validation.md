# Evidence status and suggested verification

## Reported implementation

The author personally designed and implemented the original split-horizon DNS architecture in production. It was used for approximately four years according to the author's recollection.

The exact deployment date, historical DNS verification methods, command outputs and measured availability are undocumented in the retained material. No historical test is represented as having passed.

## Suggested future verification — not completed work

| Suggested check | Expected observation |
| --- | --- |
| Resolve selected service hostname via office recursive DNS | Internal IP address |
| Resolve the same hostname via ISP subscriber DNS | Public IP address |
| Resolve through external public DNS | Public IP address |
| Inspect office conditional forwarding | Selected service domains directed to private authoritative DNS |
| Check AD namespace resolution independently | Appropriate AD DNS records |
| Check service connectivity from each network | Access through the intended network path, subject to access controls |

DNS response behavior and application connectivity should be verified separately. Use synthetic examples for any public evidence.

## Migration and Verification (reserved follow-up)

Subsequent migration is outside the scope of the original completed design. Verified migration changes, observed results, actual checks and limitations may be added later without replacing the original architecture. No completed migration is asserted.
